# ОПИСАНИЕ КОМАНД И ИХ РЕЗУЛЬТАТОВ

## Задание

Объединить три UART-сервиса из предыдущих работ (crypto — ключи AES-256 через mbedTLS; random — случайные байты через аппаратный CSRNG; hash — SHA-256 через аппаратный блок HMAC) в один сервис `uart_all`: один UART0, один протокол «строка до \n, первая цифра выбирает функцию». Написать хостовый клиент `uart_all_client` с интерактивным меню и режимом одного запроса. Сохранить, что при отказе аппаратуры или крипто библиотек сервис не падает.

## Что нужно сделать (по шагам)

1. Написать `sw/device/tests/uart_all.c` — единый сервер.
2. Инициализация трёх подсистем: mbedTLS, CSRNG и HMAC.
3. Зарегистрировать цель `uart_all` в `sw/device/tests/BUILD`.
4. Собрать: `./bazelisk.sh build //sw/device/tests:uart_all`.
5. Запустить: `./bazelisk.sh run //sw/device/tests:uart_all_sim_verilator -- --exec=""`.
6. Написать и скомпилировать хостовый клиент `uart_all_client.c` (обычным gcc).
7. Подключиться клиентом к `/dev/pts/N` и проверить все три функции: `1`, `1 new`, `2 64`, `3 htyuiko`; хеш сверить с `printf '%s' "htyuiko" | sha256sum`.

## Для чего это нужно

- Освоить эволюцию «тест → сервис → интеграция сервисов»: объединение трёх независимых сервисов в один с общим протоколом — типовой шаг при построении прошивки.
- Научиться проектировать протокол без состояния: префикс-цифра в каждом запросе устраняет коллизии между функциями (в hash-режиме слово «2» валидно, в random-режиме «3» — валидное количество байт), поэтому серверу не нужно помнить «текущий режим».
- Закрепить сразу на трёх подсистемах: mbedTLS → программный генератор ключей, CSRNG → программный генератор байтов, HMAC → программный SHA-256.
- Получить законченный демонстрационный стенд «криптомаркет» на одном порту: удобно показывать и тестировать.
- Разработать единый сервис, который в последствии будет использоваться для построения криптоалгоритмов: вместо обращения к каждому сервису отдельно и награмождения открытых портов, все будет выполняться и выдаваться единым сервисом.

## Где применяется

- **Встраиваемые криптосервисы**: единая точка входа (терминал/UART) для ключей, случайных чисел и хешей — так устроены интерфейсы HSM и secure element.
- **Протоколы «запрос-ответ» с маркерами**: формат `[ТЭГ]:<данные>[OK]` — простейший для машинного разбора; тот же принцип используется в AT-командах модемов.
- **Отказоустойчивые системы**: связка «аппаратный блок + программный» обязательна там, где отказ криптоблока не должен останавливать устройство.
- **Интеграционное тестирование**: единый сервис с меню — удобный объект для хостовых автотестов.

## Теория

В работах pz2–pz4 мы построили три отдельных UART-сервиса: crypto (ключи AES-256 через mbedTLS), random (случайные байты через CSRNG) и hash (SHA-256 через блок HMAC). У каждого был свой протокол: «1/2» у crypto, «число 1–1024» у random, «слово 1–64 символа» у hash. Если запустить их на одном порту, протоколы бы конфликтовали: например, для random-сервиса строка «3» — валидный запрос, а для hash-сервиса «3» — начало слова.

Решение — **префикс-цифра**: первая цифра каждой строки выбирает функцию, дальше идёт параметр.

```
запрос:                          ответ:
  1        — текущий ключ          [AES256]:<64 hex>[OK]
  1 new    — новый ключ            [KEY]:<64 hex>[OK]
  2 N      — N случайных байт      [RND]:<2N hex>[OK]
  3 word   — SHA-256 слова         [HASH]:<64 hex>[OK]
  ошибка                            [ERR]:<текст>
```

Такой протокол **не требует состояния**: серверу не нужно помнить, «в каком режиме» он находится — каждая строка самодостаточна. Слова с цифрами («2», «13») коллизий не создают: если первая цифра не 1/2/3 — сервер отвечает `[ERR]` с подсказкой.

**Graceful degradation** (плавная деградация) сохранена от исходных сервисов: каждая из трёх подсистем инициализируется «мягко» — без CHECK, обрывающего тест. При ошибках сервер продолжает отвечать на все запросы. Об отказе в логах появляется одна строка предупреждения и не спамим на каждый запрос.

Буферы результата (ключ 32 байта, случайные байты 1024, дайджест 32 байта) объявлены **статическими**, а не на стеке: 1 КБ случайных байтов на стеке — слишком расточительно.

## Этап 1. Написание единого сервера

**1)** `nano sw/device/tests/uart_all.c`

Пишем сервер, объединяющий три сервиса. Один UART0, основной цикл: принять строку до `\n` → разобрать префикс-цифру → выполнить функцию → отправить ответ с маркерами.

![](photo/pz5_image1.png)

Файл: ~/opentitan/sw/device/tests/uart_all.c

```
/*
 * Единый UART-сервис OpenTitan: три криптофункции в одном сервере.
 *
 * Объединяет uart_crypto_service.c (AES-256 ключи через mbedTLS),
 * uart_random_number.c (случайные байты через аппаратный CSRNG) и
 * uart_hash_sum.c (SHA-256 через аппаратный HMAC-блок). Один UART0,
 * один протокол — строка до '\n', первая цифра выбирает функцию:
 *
 *   запрос:
 *     1        — выдать текущий ключ AES-256  -> [AES256]:<64 hex>[OK]\r\n
 *     1 new    — сгенерировать новый ключ     -> [KEY]:<64 hex>[OK]\r\n
 *     2 N      — N случайных байт (1..1024)   -> [RND]:<2N hex>[OK]\r\n
 *     3 word   — SHA-256 слова (1..64 симв.)  -> [HASH]:<64 hex>[OK]\r\n
 *   при ошибке: [ERR]:<текст>\r\n
 *
 * Префикс-цифра в каждом запросе устраняет коллизии между функциями
 * (в hash-режиме слово "2" валидно, в random-режиме "3" — валидное
 * количество байт), поэтому серверу не нужно состояние "текущий режим".
 *
 * Каждый под-сервис при недоступности аппаратуры переходит на программный
 * fallback (graceful degradation, как в исходных сервисах):
 *   - mbedTLS  -> детерминированный программный генератор ключей;
 *   - CSRNG    -> детерминированный программный генератор байтов;
 *   - HMAC     -> программный SHA-256.
 *
 * Клиент: uart_tests/uart_service_client.c
 */

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#include "hw/top/dt/csrng.h"
#include "hw/top/dt/hmac.h"
#include "hw/top_earlgrey/sw/autogen/top_earlgrey.h"
#include "sw/device/lib/base/memory.h"
#include "sw/device/lib/base/mmio.h"
#include "sw/device/lib/dif/dif_csrng.h"
#include "sw/device/lib/dif/dif_hmac.h"
#include "sw/device/lib/dif/dif_uart.h"
#include "sw/device/lib/runtime/log.h"
#include "sw/device/lib/testing/csrng_testutils.h"
#include "sw/device/lib/testing/entropy_testutils.h"
#include "sw/device/lib/testing/hmac_testutils.h"
#include "sw/device/lib/testing/test_framework/check.h"
#include "sw/device/lib/testing/test_framework/ottf_main.h"

/* mbedTLS */
#include "mbedtls/entropy.h"
#include "mbedtls/ctr_drbg.h"

// функция 2: максимум случайных байт за один запрос и размер чанка CSRNG
#define MAX_RANDOM_BYTES 1024
#define RANDOM_CHUNK_SIZE 16
// функция 3: максимальная длина слова
#define MAX_WORD_LEN 64
// максимум строки запроса: "3 " + слово 64 символа + запас
#define MAX_LINE 96

OTTF_DEFINE_TEST_CONFIG();

// выбор аппаратных блоков (криптоблок SHA-2 и CSRNG), как в исходных сервисах
static const dt_csrng_t kTestCsrng = (dt_csrng_t)0;
static const dt_hmac_t kTestHmac = (dt_hmac_t)0;

// установки режима как и в штатном hash_sum.c
// (little-endian при записи сообщения в fifo и при чтении дайджеста)
static const dif_hmac_transaction_t kHmacTransactionConfig = {
    .digest_endianness = kDifHmacEndiannessLittle,
    .message_endianness = kDifHmacEndiannessLittle,
};

static dif_uart_t uart;
static dif_csrng_t csrng;
static dif_hmac_t hmac;
static bool csrng_ready = false;
static bool hmac_ready = false;

static mbedtls_entropy_context entropy;
static mbedtls_ctr_drbg_context ctr_drbg;
static bool mbedtls_ready = false;

// статические буферы результатов (не на стеке — 1КБ случайных байт)
static uint8_t aes_key[32];
static uint8_t random_buf[MAX_RANDOM_BYTES];
static uint8_t digest_bytes[32];

static size_t my_strlen(const char *str) {
    size_t len = 0;
    while (str[len]) len++;
    return len;
}

/* Посимвольная отправка с ожиданием места в FIFO и паузами.
 * dif_uart_bytes_send() НЕ блокируется и при полном FIFO вернёт sent=0 —
 * поэтому повторяем, пока байт не будет принят (борьба с потерями в Verilator) */
static void uart_putc(char c) {
    size_t sent = 0;
    while (sent == 0) {
        CHECK_DIF_OK(dif_uart_bytes_send(&uart, (uint8_t *)&c, 1, &sent));
        for (volatile int d = 0; d < 500; d++) {}
    }
}

static void uart_send_string(const char *str) {
    for (size_t i = 0; i < my_strlen(str); i++) {
        uart_putc(str[i]);
    }
}

/* Отправка байтового массива в HEX с паузами во избежание потерь */
static void uart_send_hex(const uint8_t *data, size_t len) {
    static const char hex[] = "0123456789ABCDEF";
    for (size_t i = 0; i < len; i++) {
        uart_putc(hex[data[i] >> 4]);
        uart_putc(hex[data[i] & 0x0F]);
        /* Пауза каждые 8 байт — борьба с потерей данных в Verilator */
        if ((i + 1) % 8 == 0) {
            for (volatile int d = 0; d < 1000; d++) {}
        }
    }
}

/* Чтение строки запроса из UART: печатные ASCII (0x20..0x7E, пробел —
 * разделитель функции и параметра), '\n' — конец запроса, '\r' игнорируется.
 * Недопустимые/лишние символы съедаются до конца строки, запрос отклоняется. */
static bool uart_receive_line(char *line, size_t *line_len) {
    size_t length = 0;
    bool invalid = false;

    while (true) {
        uint8_t ch;
        size_t received = 0;

        if (dif_uart_bytes_receive(&uart, 1, &ch, &received) != kDifOk) {
            return false;
        }
        if (received == 0) continue;
        if (ch == '\n') break;
        if (ch == '\r') continue;
        if (ch < 0x20 || ch > 0x7E || length >= MAX_LINE) {
            invalid = true;
            continue;
        }
        line[length++] = (char)ch;
    }

    if (invalid || length == 0) return false;

    line[length] = '\0';
    *line_len = length;
    return true;
}

/* ------------------ Функция 1: AES-256 ключи (mbedTLS) ------------------ */

/*
 * Программный источник энтропии (fake entropy source).
 * Используется вместо аппаратного ENTROPY_SRC/CSRNG, так как в симуляции
 * Verilator их настройка для mbedTLS требует значительных усилий и не
 * обязательна для демонстрации работы криптоподсистемы. В реальном железе
 * OpenTitan проблема решается штатными средствами — ENTROPY_SRC + CSRNG.
 */
static int fake_entropy_source(void *data, unsigned char *output,
                               size_t len, size_t *olen) {
    (void)data; /* источник не использует контекст */
    static size_t counter = 0;
    for (size_t i = 0; i < len; i++) {
        output[i] = (unsigned char)((counter + i) * 0x9D ^ 0xA5);
    }
    counter++;
    *olen = len;
    return 0;
}

/* Инициализация mbedTLS; при отказе сервис не роняется — ключи будет
 * выдавать детерминированный fallback-генератор (graceful degradation) */
static bool init_mbedtls(void) {
    LOG_INFO("mbedTLS: initializing entropy and DRBG...");
    mbedtls_entropy_init(&entropy);

    /* Регистрируем программный источник энтропии — это и есть
       graceful degradation: если бы мы пытались использовать аппаратный RNG
       и он бы не инициализировался, мы бы точно так же подставили запасной
       программный вариант */
    mbedtls_entropy_add_source(&entropy, fake_entropy_source, NULL, 32,
                               MBEDTLS_ENTROPY_SOURCE_STRONG);

    mbedtls_ctr_drbg_init(&ctr_drbg);

    const char *pers = "OpenTitan_mbedTLS_Demo";
    int ret = mbedtls_ctr_drbg_seed(&ctr_drbg, mbedtls_entropy_func,
                                    &entropy,
                                    (const unsigned char *)pers,
                                    my_strlen(pers));
    if (ret != 0) {
        LOG_ERROR("mbedTLS DRBG seed failed: %d", ret);
        return false;
    }

    mbedtls_ready = true;
    LOG_INFO("mbedTLS ready (using fake entropy for Verilator simulation)");
    return true;
}

/* Генерация ключа: mbedTLS, при отказе — детерминированный fallback */
static void generate_key(uint8_t *key, size_t len) {
    if (mbedtls_ready) {
        int ret = mbedtls_ctr_drbg_random(&ctr_drbg, key, len);
        if (ret == 0) return;
        LOG_ERROR("mbedTLS random failed: %d, using fallback", ret);
    }
    /* Аварийный fallback — отказало всё, генерируем хоть что-то */
    for (size_t i = 0; i < len; i++) {
        key[i] = (uint8_t)((i * 0x9D) ^ 0xA5);
    }
}

/* ------------------ Функция 2: случайные байты (CSRNG) ------------------ */

/* Инициализация: как в csrng_smoketest, но без CHECK — при отказе уходим
 * на программный fallback, а не роняем сервис (graceful degradation) */
static bool init_rng(void) {
    /* остановка предыдущей конфигурации генераторов */
    if (!status_ok(entropy_testutils_stop_all())) return false;
    /* инициализация аппаратного источника энтропии */
    if (!status_ok(entropy_testutils_entropy_src_init())) return false;
    if (dif_csrng_init_from_dt(kTestCsrng, &csrng) != kDifOk) return false;
    if (dif_csrng_configure(&csrng) != kDifOk) return false;
    if (!status_ok(csrng_testutils_cmd_ready_wait(&csrng))) return false;

    dif_csrng_seed_material_t seed_material = {0};
    if (dif_csrng_instantiate(&csrng, kDifCsrngEntropySrcToggleEnable,
                              &seed_material) != kDifOk) return false;
    if (!status_ok(csrng_testutils_cmd_ready_wait(&csrng))) return false;
    return true;
}

/* Генерация одного блока (до 16 байт) через CSRNG */
static bool csrng_generate_chunk(uint32_t *words, size_t words_count) {
    if (!status_ok(csrng_testutils_cmd_ready_wait(&csrng))) return false;
    if (dif_csrng_generate_start(&csrng, NULL, (uint32_t)words_count) != kDifOk) {
        return false;
    }
    if (!status_ok(csrng_testutils_cmd_generate_run(&csrng, NULL, words,
                                                    words_count))) {
        return false;
    }
    return true;
}

/* Аварийный fallback — детерминированный программный генератор */
static void software_generate(uint8_t *buf, size_t len) {
    static uint32_t counter = 0;
    for (size_t i = 0; i < len; i++) {
        buf[i] = (uint8_t)((i * 0x9D) ^ 0xA5 ^ (counter * 0x1B));
    }
    counter++;
}

/* Однократное предупреждение о переходе на fallback */
static void warn_fallback_csrng(void) {
    static bool warned = false;
    if (!warned) {
        LOG_ERROR("CSRNG unavailable - using deterministic software fallback");
        warned = true;
    }
}

/* Генерация len байт; при отказе CSRNG — fallback */
static void generate_random(uint8_t *buf, size_t len) {
    if (csrng_ready) {
        uint32_t words_buf[RANDOM_CHUNK_SIZE / sizeof(uint32_t)];
        bool ok = true;

        for (size_t off = 0; ok && off < len; off += RANDOM_CHUNK_SIZE) {
            size_t n = (len - off < RANDOM_CHUNK_SIZE) ? (len - off)
                                                       : RANDOM_CHUNK_SIZE;
            size_t words = (n + sizeof(uint32_t) - 1) / sizeof(uint32_t);

            ok = csrng_generate_chunk(words_buf, words);
            if (ok) {
                for (size_t i = 0; i < n; i++) {
                    buf[off + i] =
                        (uint8_t)(words_buf[i / sizeof(uint32_t)] >>
                                  ((i % sizeof(uint32_t)) * 8));
                }
            }
        }
        if (ok) return;
        csrng_ready = false; /* аппаратура отказала — дальше только fallback */
    }
    warn_fallback_csrng();
    software_generate(buf, len);
}

/* Разбор десятичного числа 1..MAX_RANDOM_BYTES без переполнения */
static bool parse_count(const char *s, size_t len, size_t *out) {
    size_t value = 0;
    if (len == 0) return false;
    for (size_t i = 0; i < len; i++) {
        if (s[i] < '0' || s[i] > '9') return false;
        size_t digit = (size_t)(s[i] - '0');
        /* проверка диапазона до умножения — защита от переполнения */
        if (value > (MAX_RANDOM_BYTES - digit) / 10) return false;
        value = value * 10 + digit;
    }
    if (value == 0 || value > MAX_RANDOM_BYTES) return false;
    *out = value;
    return true;
}

/* ------------------ Функция 3: SHA-256 слова (HMAC) ------------------ */

/* Вычисление SHA-256 аппаратным HMAC-блоком в режиме хеширования без ключа.
 * Без CHECK: при отказе возвращаем false и уходим на программный fallback,
 * не роняя сервис. */
static bool hw_sha256(const char *message, size_t len, dif_hmac_digest_t *digest) {
    /* запуск блока в режиме SHA-256 (без ключа — простой хеш, не HMAC) */
    if (dif_hmac_mode_sha256_start(&hmac, kHmacTransactionConfig) != kDifOk) {
        return false;
    }
    /* загрузка всего сообщения в fifo блока */
    if (!status_ok(hmac_testutils_push_message(&hmac, message, len))) {
        return false;
    }
    /* ожидание, пока блок выберет все данные из fifo */
    if (!status_ok(hmac_testutils_fifo_empty_polled(&hmac))) {
        return false;
    }
    /* контроль: блок должен получить ровно len*8 бит сообщения */
    if (!status_ok(hmac_testutils_check_message_length(&hmac, (uint64_t)len * 8))) {
        return false;
    }
    /* сигнал конца сообщения — блок дописывает паддинг и считает финальный хеш */
    if (dif_hmac_process(&hmac) != kDifOk) {
        return false;
    }
    /* ожидание завершения вычисления и чтение 256-битной хеш-суммы */
    if (!status_ok(hmac_testutils_finish_polled(&hmac, digest))) {
        return false;
    }
    return true;
}

/* ---- Программный SHA-256: fallback на случай отказа аппаратного блока ---- */

static uint32_t sw_rotr(uint32_t x, uint32_t n) {
    return (x >> n) | (x << (32 - n));
}

static void software_sha256(const uint8_t *msg, size_t len, uint32_t out[8]) {
    static const uint32_t k[64] = {
        0x428a2f98u, 0x71374491u, 0xb5c0fbcfu, 0xe9b5dba5u,
        0x3956c25bu, 0x59f111f1u, 0x923f82a4u, 0xab1c5ed5u,
        0xd807aa98u, 0x12835b01u, 0x243185beu, 0x550c7dc3u,
        0x72be5d74u, 0x80deb1feu, 0x9bdc06a7u, 0xc19bf174u,
        0xe49b69c1u, 0xefbe4786u, 0x0fc19dc6u, 0x240ca1ccu,
        0x2de92c6fu, 0x4a7484aau, 0x5cb0a9dcu, 0x76f988dau,
        0x983e5152u, 0xa831c66du, 0xb00327c8u, 0xbf597fc7u,
        0xc6e00bf3u, 0xd5a79147u, 0x06ca6351u, 0x14292967u,
        0x27b70a85u, 0x2e1b2138u, 0x4d2c6dfcu, 0x53380d13u,
        0x650a7354u, 0x766a0abbu, 0x81c2c92eu, 0x92722c85u,
        0xa2bfe8a1u, 0xa81a664bu, 0xc24b8b70u, 0xc76c51a3u,
        0xd192e819u, 0xd6990624u, 0xf40e3585u, 0x106aa070u,
        0x19a4c116u, 0x1e376c08u, 0x2748774cu, 0x34b0bcb5u,
        0x391c0cb3u, 0x4ed8aa4au, 0x5b9cca4fu, 0x682e6ff3u,
        0x748f82eeu, 0x78a5636fu, 0x84c87814u, 0x8cc70208u,
        0x90befffau, 0xa4506cebu, 0xbef9a3f7u, 0xc67178f2u,
    };

    /* при MAX_WORD_LEN = 64 паддинг занимает максимум два 64-байтных блока */
    uint8_t padded[128];
    size_t total = ((len + 9 + 63) / 64) * 64;

    memset(padded, 0, sizeof(padded));
    memcpy(padded, msg, len);
    padded[len] = 0x80;
    uint64_t bits = (uint64_t)len * 8;
    for (size_t i = 0; i < 8; i++) {
        padded[total - 1 - i] = (uint8_t)(bits >> (8 * i));
    }

    uint32_t h[8] = {
        0x6a09e667u, 0xbb67ae85u, 0x3c6ef372u, 0xa54ff53au,
        0x510e527fu, 0x9b05688cu, 0x1f83d9abu, 0x5be0cd19u,
    };

    for (size_t off = 0; off < total; off += 64) {
        uint32_t w[64];
        for (size_t t = 0; t < 16; t++) {
            w[t] = ((uint32_t)padded[off + 4 * t] << 24) |
                   ((uint32_t)padded[off + 4 * t + 1] << 16) |
                   ((uint32_t)padded[off + 4 * t + 2] << 8) |
                   ((uint32_t)padded[off + 4 * t + 3]);
        }
        for (int t = 16; t < 64; t++) {
            uint32_t s0 = sw_rotr(w[t - 15], 7) ^ sw_rotr(w[t - 15], 18) ^
                          (w[t - 15] >> 3);
            uint32_t s1 = sw_rotr(w[t - 2], 17) ^ sw_rotr(w[t - 2], 19) ^
                          (w[t - 2] >> 10);
            w[t] = w[t - 16] + s0 + w[t - 7] + s1;
        }

        uint32_t a = h[0], b = h[1], c = h[2], d = h[3];
        uint32_t e = h[4], f = h[5], g = h[6], hh = h[7];

        for (int t = 0; t < 64; t++) {
            uint32_t s1 = sw_rotr(e, 6) ^ sw_rotr(e, 11) ^ sw_rotr(e, 25);
            uint32_t ch = (e & f) ^ (~e & g);
            uint32_t temp1 = hh + s1 + ch + k[t] + w[t];
            uint32_t s0 = sw_rotr(a, 2) ^ sw_rotr(a, 13) ^ sw_rotr(a, 22);
            uint32_t maj = (a & b) ^ (a & c) ^ (b & c);
            uint32_t temp2 = s0 + maj;

            hh = g; g = f; f = e;
            e = d + temp1;
            d = c; c = b; b = a;
            a = temp1 + temp2;
        }

        h[0] += a; h[1] += b; h[2] += c; h[3] += d;
        h[4] += e; h[5] += f; h[6] += g; h[7] += hh;
    }

    for (int i = 0; i < 8; i++) {
        out[i] = h[i];
    }
}

/* Однократное предупреждение о переходе на fallback */
static void warn_fallback_hmac(void) {
    static bool warned = false;
    if (!warned) {
        LOG_ERROR("HMAC unavailable - using software SHA-256 fallback");
        warned = true;
    }
}

/* Перевод дайджеста из регистров HMAC в 32 байта стандартного порядка.
 * Слова в digest[] идут в обратном порядке относительно стандартной записи
 * SHA-256 (см. hash_sum.c): стандартное слово j лежит в digest[7-j]. */
static void digest_words_to_bytes(const dif_hmac_digest_t *digest,
                                  uint8_t out32[32]) {
    for (int j = 0; j < 8; j++) {
        uint32_t w = digest->digest[7 - j];
        out32[4 * j + 0] = (uint8_t)(w >> 24);
        out32[4 * j + 1] = (uint8_t)(w >> 16);
        out32[4 * j + 2] = (uint8_t)(w >> 8);
        out32[4 * j + 3] = (uint8_t)(w);
    }
}

/* Вычисление SHA-256 слова: аппаратный блок, при его отказе — fallback */
static void compute_hash(const char *word, size_t len, uint8_t out32[32]) {
    if (hmac_ready) {
        dif_hmac_digest_t digest;
        if (hw_sha256(word, len, &digest)) {
            digest_words_to_bytes(&digest, out32);
            return;
        }
        /* аппаратура отказала — дальше только fallback */
        hmac_ready = false;
        LOG_ERROR("HMAC block failed - switching to software fallback");
    }
    warn_fallback_hmac();

    uint32_t w[8];
    software_sha256((const uint8_t *)word, len, w);
    /* байты стандартного порядка: слово j -> big-endian */
    for (int j = 0; j < 8; j++) {
        out32[4 * j + 0] = (uint8_t)(w[j] >> 24);
        out32[4 * j + 1] = (uint8_t)(w[j] >> 16);
        out32[4 * j + 2] = (uint8_t)(w[j] >> 8);
        out32[4 * j + 3] = (uint8_t)(w[j]);
    }
}

/* ------------------ Разбор и обработка запроса ------------------ */

#define USAGE_MSG "[ERR]:unknown command. Use: 1 | 1 new | 2 N (1-1024) | 3 word\r\n"

static void handle_request(const char *line, size_t len) {
    char cmd = line[0];
    const char *payload = NULL;
    size_t plen = 0;
    if (len > 1) {
        if (line[1] != ' ') {
            uart_send_string(USAGE_MSG);
            return;
        }
        payload = &line[2];
        plen = len - 2;
    }

    if (cmd == '1') {
        if (payload == NULL) {
            /* выдача текущего ключа AES-256 */
            uart_send_string("[AES256]:");
            uart_send_hex(aes_key, 32);
            uart_send_string("[OK]\r\n");
        } else if (plen == 3 && payload[0] == 'n' && payload[1] == 'e' &&
                   payload[2] == 'w') {
            /* генерация нового ключа */
            generate_key(aes_key, 32);
            uart_send_string("[KEY]:");
            uart_send_hex(aes_key, 32);
            uart_send_string("[OK]\r\n");
        } else {
            uart_send_string("[ERR]:usage: 1 (get key) | 1 new (new key)\r\n");
        }
        return;
    }

    if (cmd == '2') {
        if (payload == NULL) {
            uart_send_string("[ERR]:usage: 2 N (N=1-1024 random bytes)\r\n");
            return;
        }
        size_t count = 0;
        if (!parse_count(payload, plen, &count)) {
            uart_send_string("[ERR]:invalid size (1-1024)\r\n");
            return;
        }
        generate_random(random_buf, count);
        uart_send_string("[RND]:");
        uart_send_hex(random_buf, count);
        uart_send_string("[OK]\r\n");
        return;
    }

    if (cmd == '3') {
        if (payload == NULL || plen == 0 || plen > MAX_WORD_LEN) {
            uart_send_string("[ERR]:usage: 3 word (1-64 printable chars, no spaces)\r\n");
            return;
        }
        for (size_t i = 0; i < plen; i++) {
            /* слово не должно содержать пробелов — это разделитель протокола */
            if (payload[i] <= 0x20 || payload[i] > 0x7E) {
                uart_send_string("[ERR]:invalid word (1-64 printable chars, no spaces)\r\n");
                return;
            }
        }
        compute_hash(payload, plen, digest_bytes);

        /* hex-строка результата для журнала (совпадает с sha256sum) */
        static const char kHexChars[] = "0123456789ABCDEF";
        char hexstr[65];
        for (int i = 0; i < 32; i++) {
            hexstr[2 * i] = kHexChars[digest_bytes[i] >> 4];
            hexstr[2 * i + 1] = kHexChars[digest_bytes[i] & 0x0F];
        }
        hexstr[64] = '\0';
        LOG_INFO("SHA-256(\"%s\"): %s", payload, hexstr);

        uart_send_string("[HASH]:");
        uart_send_hex(digest_bytes, 32);
        uart_send_string("[OK]\r\n");
        return;
    }

    uart_send_string(USAGE_MSG);
}

bool test_main(void) {
    /* Инициализация UART0 через DIF (консоль уже настроена OTTF) */
    mmio_region_t uart_base =
        mmio_region_from_addr(TOP_EARLGREY_UART0_BASE_ADDR);
    CHECK_DIF_OK(dif_uart_init(uart_base, &uart));

    LOG_INFO("=== Unified UART Service: 1=crypto | 2=random | 3=hash ===");

    /* Функция 1: mbedTLS; при отказе — детерминированный fallback ключей */
    if (!init_mbedtls()) {
        LOG_ERROR("Failed to init mbedTLS - will use fallback key generator");
    }
    /* начальный ключ AES-256 (как в uart_crypto_service) */
    generate_key(aes_key, 32);

    /* Функция 2: CSRNG; при отказе — детерминированный fallback */
    if (init_rng()) {
        csrng_ready = true;
        LOG_INFO("CSRNG initialized (hardware entropy source)");
    } else {
        LOG_ERROR("CSRNG init failed - software fallback will be used");
    }

    /* Функция 3: HMAC; при отказе — программный SHA-256 */
    if (dif_hmac_init_from_dt(kTestHmac, &hmac) == kDifOk) {
        hmac_ready = true;
        LOG_INFO("HMAC block initialized (SHA-256 mode, no key)");
    } else {
        LOG_ERROR("HMAC init failed - software fallback will be used");
    }

    /* Маркер готовности, который ищет клиент */
    LOG_INFO("Service ready. Commands: 1 | 1 new | 2 N | 3 word");

    /* Основной цикл обработки запросов */
    while (true) {
        char line[MAX_LINE + 1];
        size_t line_len = 0;

        if (!uart_receive_line(line, &line_len)) {
            uart_send_string(USAGE_MSG);
            continue;
        }

        handle_request(line, line_len);
    }
    return true;
}
```

## Этап 2. Регистрация в системе сборки

**2)** `nano sw/device/tests/BUILD`

Добавляем цель uart_all в Bazel: исходник `uart_all.c`, окружение sim_verilator и зависимости — как у трёх исходных сервисов вместе взятых.

![](photo/pz5_image2.png)

## Этап 3. Сборка

**3)** `./bazelisk.sh build //sw/device/tests:uart_all`

Собираем сервер.

![](photo/pz5_image3.png)

Сборка проходит успешно.

## Этап 4. Запуск сервиса на Verilator

**4)** `./bazelisk.sh run //sw/device/tests:uart_all_sim_verilator -- --exec=""`

Запускаем сервис на Verilator. Важно передать `--exec=""`, чтобы opentitantool не занимал виртуальный UART-порт — иначе клиент при подключении получит ошибку.

![](photo/pz5_image4.png)

Поднимается симуляция, создаётся виртуальный порт `/dev/pts/N`, сервер инициализирует все три подсистемы и печатает маркер готовности `Service ready`, который ищет клиент.

![](photo/pz5_image5.png)

В логах видно, какие подсистемы поднялись.

## Этап 5. Написание и компиляция клиента

**5)** `nano uart_tests/uart_all_client.c`

Пишем хостовый клиент: открывает порт, ждёт маркер готовности, отправляет запросы и разбирает ответы по маркерам `[AES256]`/`[KEY]`/`[RND]`/`[HASH]`/`[ERR]`. Есть режим одного запроса (аргументы) и интерактивное меню.

![](photo/pz5_image6.png)

```
/*
 * Единый клиент UART-сервисов OpenTitan (объединение трёх клиентов).
 *
 *   ./uart_service_client /dev/pts/N            — интерактивное меню (1/2/3)
 *   ./uart_service_client /dev/pts/N 1          — выдать текущий ключ AES-256
 *   ./uart_service_client /dev/pts/N 1 new      — сгенерировать новый ключ
 *   ./uart_service_client /dev/pts/N 2 64       — 64 случайных байта
 *   ./uart_service_client /dev/pts/N 3 htyuiko  — SHA-256 слова htyuiko
 *   ./uart_service_client -v /dev/pts/N ...     — показать весь UART-трафик
 *
 * Сервер: sw/device/tests/uart_service.c (OpenTitan: mbedTLS / CSRNG / HMAC).
 * Протокол — строка до '\n': 1 -> [AES256]:..., 1 new -> [KEY]:...,
 * 2 N -> [RND]:..., 3 word -> [HASH]:..., ошибки -> [ERR]:...
 */

#define _DEFAULT_SOURCE 1 /* CRTSCTS, usleep на glibc */

#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <termios.h>
#include <time.h>
#include <unistd.h>

#define BUFFER_SIZE      8192
#define MAX_RANDOM_BYTES 1024
#define MAX_WORD_LEN     64
#define MAX_HEX_CHARS    2048 /* максимум hex в ответе: 2 * 1024 байта */

typedef struct {
    int wait_for_ready;
    int verbose;
    int timeout_sec;
} options_t;

/* Проверка слова: 1..MAX_WORD_LEN печатных ASCII-символов без пробелов.
 * Должна совпадать с проверкой на сервере (handle_request, функция 3). */
static int word_valid(const char *w) {
    size_t len = strlen(w);
    if (len < 1 || len > MAX_WORD_LEN) return 0;
    for (size_t i = 0; i < len; i++) {
        unsigned char c = (unsigned char)w[i];
        if (c < 0x21 || c > 0x7E) return 0;
    }
    return 1;
}

/* Настройка последовательного порта: 115200 8N1, без управления потоком */
static int open_serial(const char *device) {
    int fd = open(device, O_RDWR | O_NOCTTY | O_SYNC);
    if (fd < 0) {
        if (errno == EBUSY) {
            fprintf(stderr,
                "ERROR: %s is busy - probably held by the opentitantool "
                "console.\n"
                "Run the simulator directly, without opentitantool "
                "(pty stays free):\n"
                "  cd bazel-bin/sw/device/tests/"
                "uart_service_sim_verilator.bash.runfiles/_main\n"
                "  hw/build.verilator_real/"
                "lowrisc_dv_top_earlgrey_chip_verilator_sim_0.1/sim-verilator/"
                "Vchip_sim_tb \\\n"
                "    --meminit=rom0,sw/device/lib/testing/test_rom/"
                "test_rom_sim_verilator.*.scr.vmem \\\n"
                "    --meminit=rram,sw/device/tests/"
                "uart_service.*.scr.vmem \\\n"
                "    --meminit=otp,sw/device/tests/"
                "uart_service.*.otp.rram.vmem\n"
                "(globs expand in bash) and connect to the /dev/pts/N from "
                "the line 'UART: Created /dev/pts/N for uart0'.\n", device);
        } else {
            perror("open");
        }
        return -1;
    }

    struct termios tty;
    memset(&tty, 0, sizeof(tty));
    tcgetattr(fd, &tty);

    cfsetospeed(&tty, B115200);
    cfsetispeed(&tty, B115200);
    tty.c_cflag |= (CLOCAL | CREAD);
    tty.c_cflag &= ~(tcflag_t)CSIZE; tty.c_cflag |= CS8;
    tty.c_cflag &= ~(tcflag_t)PARENB;
    tty.c_cflag &= ~(tcflag_t)CSTOPB;
    tty.c_cflag &= ~(tcflag_t)CRTSCTS;
    tty.c_lflag &= ~(tcflag_t)(ICANON | ECHO | ECHOE | ISIG);
    tty.c_iflag &= ~(tcflag_t)(IXON | IXOFF | IXANY);
    tty.c_oflag &= ~(tcflag_t)OPOST;
    tty.c_cc[VMIN] = 0;
    tty.c_cc[VTIME] = 5;
    tcsetattr(fd, TCSANOW, &tty);
    tcflush(fd, TCIOFLUSH);
    return fd;
}

/* Ожидание маркера готовности от сервиса */
static int wait_for_service(int fd, options_t opts) {
    if (!opts.wait_for_ready) {
        printf("Skipping service ready check (--no-wait)\n");
        return 1;
    }
    printf("Waiting for unified UART service to be ready");
    if (opts.timeout_sec > 0) printf(" (timeout: %ds)", opts.timeout_sec);
    printf("...\n");

    char buf[BUFFER_SIZE] = {0};
    int total = 0;
    time_t start = time(NULL);

    while (1) {
        int n = read(fd, buf + total, (size_t)(BUFFER_SIZE - total - 1));
        if (n > 0) {
            total += n; buf[total] = '\0';
            if (opts.verbose) { printf("%s", buf + total - n); fflush(stdout); }
            if (strstr(buf, "Service ready")) {
                printf("\n>>> Service is READY! <<<\n\n");
                return 1;
            }
        }
        if (total >= BUFFER_SIZE - 1) { total = 0; buf[0] = '\0'; }
        if (opts.timeout_sec > 0 && time(NULL) - start >= opts.timeout_sec) {
            printf("\n!!! Timeout waiting for service !!!\n");
            return 0;
        }
        usleep(100000);
    }
}

/* Сбор hex-символов из начала строки (до первого не-hex символа) */
static int collect_hex(const char *s, char *out, int cap) {
    int n = 0;
    while (n < cap && s[n] &&
           ((s[n] >= '0' && s[n] <= '9') ||
            (s[n] >= 'A' && s[n] <= 'F') ||
            (s[n] >= 'a' && s[n] <= 'f'))) {
        out[n] = s[n];
        n++;
    }
    out[n] = '\0';
    return n;
}

/* Печать hex-строки в рамке, по 32 символа на строку */
static void print_hex_block(const char *hex, int chars) {
    for (int i = 0; i < chars; i++) {
        putchar(hex[i]);
        if ((i + 1) % 32 == 0 && i + 1 < chars) printf("\n| ");
    }
}

/* Отправка строки запроса и приём ответа с разбором по маркерам.
 * expected_bytes: ожидаемое число байтов для "2 N" (-1 — не проверять). */
static int send_request(int fd, const char *request, int expected_bytes,
                        options_t opts) {
    /* Очистка буфера от остатков предыдущего обмена */
    char dummy[256];
    while (read(fd, dummy, sizeof(dummy)) > 0) { usleep(10000); }

    char req_line[MAX_WORD_LEN + 8];
    snprintf(req_line, sizeof(req_line), "%s\n", request);

    printf("Request: %s\n", request);
    if (write(fd, req_line, strlen(req_line)) != (ssize_t)strlen(req_line)) {
        perror("write");
        return 0;
    }

    char buf[BUFFER_SIZE] = {0};
    int total = 0, done = 0;
    time_t start = time(NULL);

    while (!done) {
        int n = read(fd, buf + total, (size_t)(BUFFER_SIZE - total - 1));
        if (n > 0) {
            total += n; buf[total] = '\0';
            if (opts.verbose) { printf("%s", buf + total - n); fflush(stdout); }
            if (strstr(buf, "[OK]") || strstr(buf, "[ERR]")) done = 1;
        }
        if (total >= BUFFER_SIZE - 1) { total = 0; buf[0] = '\0'; }
        if (opts.timeout_sec > 0 && time(NULL) - start >= opts.timeout_sec) {
            printf("\n!!! Timeout waiting for response !!!\n");
            if (total > 0) printf("Received so far:\n%s\n", buf);
            return 0;
        }
        usleep(50000);
    }

    /* Обработка ошибки сервиса */
    char *err = strstr(buf, "[ERR]");
    if (err) {
        printf("\nService error");
        if (strncmp(err, "[ERR]:", 6) == 0) printf(": %s", err + 6);
        printf("\n");
        return 0;
    }

    char hex[MAX_HEX_CHARS + 1] = {0};
    int chars = 0;
    char *marker;

    /* Функция 1: текущий или новый ключ AES-256 */
    if ((marker = strstr(buf, "[AES256]:")) != NULL ||
        (marker = strstr(buf, "[KEY]:")) != NULL) {
        chars = collect_hex(marker + (marker[1] == 'A' ? 9 : 6), hex,
                            MAX_HEX_CHARS);
        printf("\n+--------------------------------------------------+\n");
        printf("| AES-256 KEY (%s):\n| ",
               marker[1] == 'A' ? "current" : "new");
        print_hex_block(hex, chars);
        printf("\n+--------------------------------------------------+\n");
        printf("| Length: %d hex chars (%d bytes = AES-%d)\n",
               chars, chars / 2, chars * 4);
        printf("+--------------------------------------------------+\n\n");
        if (chars != 64) {
            printf("WARNING: expected 64 hex chars, got %d "
                   "(data may be lost)\n", chars);
            return 0;
        }
        return 1;
    }

    /* Функция 2: случайные байты */
    if ((marker = strstr(buf, "[RND]:")) != NULL) {
        chars = collect_hex(marker + 6, hex, MAX_HEX_CHARS);
        printf("\n+--------------------------------------------------+\n");
        printf("| RANDOM BYTES:\n| ");
        print_hex_block(hex, chars);
        printf("\n+--------------------------------------------------+\n");
        printf("| Length: %d chars (%d bytes)\n", chars, chars / 2);
        printf("+--------------------------------------------------+\n\n");
        if (expected_bytes >= 0 && chars / 2 != expected_bytes) {
            printf("WARNING: expected %d bytes, got %d (data may be lost)\n",
                   expected_bytes, chars / 2);
            return 0;
        }
        return 1;
    }

    /* Функция 3: SHA-256 слова */
    if ((marker = strstr(buf, "[HASH]:")) != NULL) {
        chars = collect_hex(marker + 7, hex, MAX_HEX_CHARS);
        const char *word = "";
        if (request[0] == '3' && request[1] == ' ') word = request + 2;
        printf("\n+--------------------------------------------------+\n");
        printf("| WORD: %s\n", word);
        printf("| SHA-256:\n| ");
        print_hex_block(hex, chars);
        printf("\n+--------------------------------------------------+\n");
        printf("| Length: %d hex chars (%d bytes)\n", chars, chars / 2);
        printf("+--------------------------------------------------+\n");
        printf("| Verify on host: printf '%%s' \"%s\" | sha256sum\n", word);
        printf("+--------------------------------------------------+\n\n");
        if (chars != 64) {
            printf("WARNING: expected 64 hex chars, got %d "
                   "(data may be lost)\n", chars);
            return 0;
        }
        return 1;
    }

    printf("No known data marker in response\n");
    if (opts.verbose) printf("Full response:\n%s\n", buf);
    return 0;
}

static void print_usage(const char *prog) {
    printf("Usage: %s [OPTIONS] /dev/pts/N [function [payload]]\n", prog);
    printf("\nOPTIONS:\n");
    printf("  --no-wait       Don't wait for service ready message\n");
    printf("  --wait          Wait for ready (default)\n");
    printf("  --timeout N     Wait timeout in seconds (0=infinite)\n");
    printf("  -v, --verbose   Show all UART output\n");
    printf("  -h, --help      This help\n");
    printf("\nFUNCTIONS (one-shot mode):\n");
    printf("  1               Get current AES-256 key (mbedTLS)\n");
    printf("  1 new           Generate a new key\n");
    printf("  2 N             Get N random bytes, N=1..%d (CSRNG)\n",
           MAX_RANDOM_BYTES);
    printf("  3 word          Get SHA-256 of word (HMAC)\n");
    printf("  (no function)   Interactive menu, q=quit\n");
    printf("\nEXAMPLES:\n");
    printf("  %s /dev/pts/4 1\n", prog);
    printf("  %s /dev/pts/4 1 new\n", prog);
    printf("  %s /dev/pts/4 2 64\n", prog);
    printf("  %s /dev/pts/4 3 hello\n", prog);
    printf("\nThe hash service returns the SHA-256 of the word, equal to\n");
    printf("  printf '%%s' \"<word>\" | sha256sum\n");
    printf("\nNOTE: run the simulator directly (without opentitantool) so the\n"
           "UART pty stays free; the opentitantool console locks it.\n");
}

/* Одноразовый запрос из аргументов командной строки */
static int run_one_shot(int fd, const char *fn, const char *payload,
                        options_t opts) {
    char request[MAX_WORD_LEN + 8];
    int expected = -1;

    if (strcmp(fn, "1") == 0) {
        if (payload != NULL && strcmp(payload, "new") != 0) {
            printf("ERROR: payload for function 1 must be 'new' (or omitted), "
                   "got '%s'\n\n", payload);
            return 0;
        }
        snprintf(request, sizeof(request), payload ? "1 new" : "1");
    } else if (strcmp(fn, "2") == 0) {
        if (payload == NULL) {
            printf("ERROR: function 2 needs a byte count 1-%d, "
                   "e.g. 2 64\n\n", MAX_RANDOM_BYTES);
            return 0;
        }
        char *end = NULL;
        errno = 0;
        long v = strtol(payload, &end, 10);
        if (errno != 0 || end == payload || *end != '\0' ||
            v < 1 || v > MAX_RANDOM_BYTES) {
            printf("ERROR: byte count must be a number 1-%d, got '%s'\n\n",
                   MAX_RANDOM_BYTES, payload);
            return 0;
        }
        snprintf(request, sizeof(request), "2 %ld", v);
        expected = (int)v;
    } else { /* function 3 */
        if (payload == NULL) {
            printf("ERROR: function 3 needs a word "
                   "(1-%d printable ASCII chars, no spaces)\n\n", MAX_WORD_LEN);
            return 0;
        }
        if (!word_valid(payload)) {
            printf("ERROR: word must be 1-%d printable ASCII characters "
                   "without spaces: '%s'\n\n", MAX_WORD_LEN, payload);
            return 0;
        }
        snprintf(request, sizeof(request), "3 %s", payload);
    }

    return send_request(fd, request, expected, opts);
}

/* Интерактивное меню трёх функций */
static void run_interactive(int fd, options_t opts) {
    char line[256];

    printf("=== OpenTitan Unified UART Service ===\n");
    printf(" 1 - Crypto: AES-256 key (mbedTLS)\n");
    printf(" 2 - Random: N random bytes (CSRNG)\n");
    printf(" 3 - Hash: SHA-256 of a word (HMAC)\n");
    printf(" q - Quit\n");

    while (1) {
        printf("> ");
        fflush(stdout);
        if (!fgets(line, sizeof(line), stdin)) break;
        line[strcspn(line, "\r\n")] = '\0';
        if (line[0] == 'q' || line[0] == 'Q') break;
        if (line[0] == '\0') continue;

        if (line[0] == '1' && line[1] == '\0') {
            printf("  (g) get current key, (n) generate new key > ");
            fflush(stdout);
            if (!fgets(line, sizeof(line), stdin)) break;
            line[strcspn(line, "\r\n")] = '\0';
            if (line[0] == 'g' || line[0] == 'G') {
                send_request(fd, "1", -1, opts);
            } else if (line[0] == 'n' || line[0] == 'N') {
                send_request(fd, "1 new", -1, opts);
            } else {
                printf("  Unknown key operation (g/n)\n");
            }
        } else if (line[0] == '2' && line[1] == '\0') {
            printf("  Number of random bytes (1-%d): ", MAX_RANDOM_BYTES);
            fflush(stdout);
            if (!fgets(line, sizeof(line), stdin)) break;
            char *end = NULL;
            errno = 0;
            long v = strtol(line, &end, 10);
            while (end && (*end == ' ' || *end == '\t' ||
                           *end == '\r' || *end == '\n')) end++;
            if (errno != 0 || end == line || *end != '\0' ||
                v < 1 || v > MAX_RANDOM_BYTES) {
                printf("  Must be a number 1..%d\n", MAX_RANDOM_BYTES);
                continue;
            }
            char request[32];
            snprintf(request, sizeof(request), "2 %ld", v);
            send_request(fd, request, (int)v, opts);
        } else if (line[0] == '3' && line[1] == '\0') {
            printf("  Word (1-%d printable ASCII chars, no spaces): ",
                   MAX_WORD_LEN);
            fflush(stdout);
            if (!fgets(line, sizeof(line), stdin)) break;
            line[strcspn(line, "\r\n")] = '\0';
            if (!word_valid(line)) {
                printf("  Word must be 1-%d printable ASCII chars "
                       "without spaces\n", MAX_WORD_LEN);
                continue;
            }
            char request[MAX_WORD_LEN + 4];
            snprintf(request, sizeof(request), "3 %.64s", line);
            send_request(fd, request, -1, opts);
        } else {
            printf("  Unknown command (1/2/3/q)\n");
        }
    }
}

int main(int argc, char *argv[]) {
    options_t opts = { .wait_for_ready = 1, .verbose = 0, .timeout_sec = 0 };
    char *device = NULL;
    char *fn = NULL;
    char *payload = NULL;

    for (int i = 1; i < argc; i++) {
        if (strcmp(argv[i], "--no-wait") == 0) opts.wait_for_ready = 0;
        else if (strcmp(argv[i], "--wait") == 0) opts.wait_for_ready = 1;
        else if (strcmp(argv[i], "--timeout") == 0 && i + 1 < argc)
            opts.timeout_sec = atoi(argv[++i]);
        else if (strcmp(argv[i], "-v") == 0 || strcmp(argv[i], "--verbose") == 0)
            opts.verbose = 1;
        else if (strcmp(argv[i], "-h") == 0 || strcmp(argv[i], "--help") == 0)
            { print_usage(argv[0]); return 0; }
        else if (argv[i][0] == '/') device = argv[i];
        else if (argv[i][0] == '-' ) {
            printf("ERROR: unknown option: %s\n\n", argv[i]);
            print_usage(argv[0]);
            return 1;
        }
        else if (fn == NULL && strlen(argv[i]) == 1 &&
                 argv[i][0] >= '1' && argv[i][0] <= '3') fn = argv[i];
        else if (fn != NULL && payload == NULL) payload = argv[i];
        else {
            printf("ERROR: bad argument: %s\n\n", argv[i]);
            print_usage(argv[0]);
            return 1;
        }
    }

    if (!device) {
        printf("ERROR: No device specified\n\n");
        print_usage(argv[0]);
        return 1;
    }
    if (payload != NULL && fn == NULL) {
        printf("ERROR: payload without function number\n\n");
        print_usage(argv[0]);
        return 1;
    }

    int fd = open_serial(device);
    if (fd < 0) return 1;
    printf("Connected to %s\n", device);
    if (opts.verbose) printf("Verbose mode ON\n\n");

    if (!wait_for_service(fd, opts)) { close(fd); return 1; }

    if (fn != NULL) {
        run_one_shot(fd, fn, payload, opts);
    } else {
        run_interactive(fd, opts);
    }

    close(fd);
    return 0;
}
```

**6)** `gcc -o uart_all_client uart_all_client.c`

Компилируем клиент обычным gcc из каталога uart_tests, где лежит исходник.

![](photo/pz5_image7.png)

## Этап 6. Проверка работы сервиса

**В соседнем терминале**

**7)** `./uart_all_client /dev/pts/N`

![](photo/pz5_image8.png)

Клиент подключился к порту, дождался маркера `Service ready` и вывел меню с тремя функциями.

**8)** Функция 1 — ключи AES-256:

```
> 1
  (g) get current key, (n) generate new key > g
```

![](photo/pz5_image9.png)

В ответ пришёл текущий ключ — 64 hex-символа (32 байта, AES-256). Команда `n` генерирует новый ключ и возвращает его с маркером `[KEY]`.

**9)** Функция 2 — случайные байты:

```
> 2
  Number of random bytes (1-1024): 64
```

![](photo/pz5_image10.png)

Пришли 64 случайных байта (128 hex-символов) с маркером `[RND]` — байты сгенерированы аппаратным CSRNG.

**10)** Функция 3 — SHA-256 слова:

```
> 3
  Word (1-64 printable ASCII chars, no spaces): htyuiko
```

![](photo/pz5_image11.png)

## Одноразовый режим (без меню)

В клиенте также предусмотрен **одноразовый режим** (без меню) — удобно для скриптов (интеграцию с ними):

```
./uart_all_client /dev/pts/N 1
./uart_all_client /dev/pts/N 1 new
./uart_all_client /dev/pts/N 2 64
./uart_all_client /dev/pts/N 3 htyuiko
```

В итоге мы получили единый UART-сервис, объединивший три криптофункции предыдущих работ: выдачу/генерацию ключей AES-256 (mbedTLS), генерацию случайных байт (CSRNG) и хеширование SHA-256 (HMAC), — с общим протоколом `1 | 1 new | 2 N | 3 word`, хостовым клиентом с меню и устойчивостью к отказам каждой подсистемы.

# Обоснование: почему из кода нельзя изменить аппаратную часть

## Задание

В работе pz5 на «чипе» OpenTitan (в симуляторе Verilator) работает сервис `uart_all.c` с тремя командами: выдать ключ AES-256, сгенерировать случайные байты, посчитать SHA-256. Требуется доказать, что как бы мы ни меняли наш код, аппаратную часть изменить нельзя. Код может только пользоваться тем, что уже встроено в чип. Менять из кода можно только другие программы. Сам наш сервис не способен нанести вред внутреней части.

## Содержимое

Есть две части — аппаратная и программная.

- **Аппаратная часть** чипа OpenTitan — это готовые блоки: UART (обмен данными), CSRNG (генератор криптостойких случайных чисел), HMAC (вычислитель хешей SHA-256). Их состав, набор регистров, алгоритмы и параметры определены на этапе проектирования чипа и записаны в аппаратном описании (RTL). Собранный чип — в нашей работе его исполняемая модель — изнутри не изменяется.
- **Программная часть** — это код: сервис `uart_all.c`, хостовый клиент, библиотека mbedTLS. Программы могут пользоваться блоками чипа, но не могут менять их устройство.

![](photo/pz5_image12.png)

## Теория простыми словами

В компьютере и в чипе есть два слоя:

1. **Аппаратная часть («железо»)** — физические устройства, работа которых определена заранее, на этапе проектирования. В OpenTitan вся схема описана в файлах RTL — описаниях на языке SystemVerilog. По этому описанию изготавливается чип: реальный (на заводе) или виртуальный (программная модель).
2. **Программная часть («софт»)** — последовательности команд, которые процессор читает из памяти и исполняет. Прошивка, библиотеки, клиенты. Программы — это всегда данные, а не детали устройства.

Программу можно переписать за минуту, аппаратную часть — только перепроектировать (изменить RTL-описание и изготовить заново).

У нас нет настоящего чипа OpenTitan. Вместо него используется Verilator — программа, которая компилирует RTL-описание в исполняемую модель чипа. Для нашей прошивки эта модель неотличима от настоящего чипа: в ней те же блоки, регистры и процессор.

Прошивка не является частью модели. При запуске симулятора она подключается снаружи как образы памяти — ключами `--meminit=rom0,...`, `--meminit=rram,...`, `--meminit=otp,...` (эти команды прямо видны в тексте нашего клиента `uart_all_client.c` — в сообщении об ошибке EBUSY). Замена прошивки меняет только содержимое памяти модели, сама модель, то есть аппаратная часть, остаётся той же.

### Как программа вообще «общается» с железом

У каждого аппаратного блока чипа (UART, CSRNG, HMAC) есть регистры — специальные ячейки, каждая из которых расположена по собственному фиксированному адресу в общем адресном пространстве устройства. Такой способ связи называется MMIO (Memory-Mapped I/O — «ввод-вывод через память»): блоки не подключаются отдельными кабелями или специальными шинами команд — они просто размещены по адресам наравне с обычной памятью.

![](photo/pz5_image13.png)

Регистры делятся на два вида:

- **регистры управления и данных** — в них программа записывает числа: команды («начать генерацию», «посчитать хеш»), настройки (режим работы, скорость обмена) и сами данные (байт для отправки, сообщение для хеширования);
- **регистры состояния и результата** — из них программа читает: готовность блока, признаки ошибок, принятые байты, вычисленный дайджест.

Другого способа обратиться к блоку у программы нет. Чтобы получить случайные числа, программа должна записать код команды Generate в командный регистр CSRNG и затем читать результат из регистра выдачи. Чтобы отправить байт в UART — записать байт в регистр WDATA. Чтобы получить хеш — прочитать регистры дайджеста HMAC. Именно так устроен весь код `uart_all.c`. Адреса и назначение всех регистров перечислены в справочных файлах, которые генерируются автоматически при сборке проекта (об этом — Причина 2).

## Причина 1. Все функции, работающие с железом, только читают и записывают его регистры

Любое обращение программы к аппаратному блоку через библиотеку DIF (Device Interface Functions — «функции интерфейса устройства») OpenTitan сводится к записи или чтению фиксированных ячеек памяти. Функций, которые меняют устройство блока, в этой библиотеке нет.

В `uart_all.c` с железом работают только функции DIF: `dif_uart_*`, `dif_csrng_*`, `dif_hmac_*` и вспомогательные `*_testutils_*`. Посмотрим, что эти функции делают внутри. Вот как в репозитории OpenTitan реализована отправка байта в UART (`sw/device/lib/dif/dif_uart.c`):

```
static void uart_tx_fifo_write(const dif_uart_t *uart, uint8_t byte) {
  uint32_t reg = bitfield_field32_write(0, UART_WDATA_WDATA_FIELD, byte);
  mmio_region_write32(uart->base_addr, UART_WDATA_REG_OFFSET, reg);
}
```

По-простому: «записать байт в регистр WDATA по фиксированному адресу» — и всё. Вот конфигурирование генератора CSRNG (`sw/device/lib/dif/dif_csrng.c`):

```
dif_result_t dif_csrng_configure(const dif_csrng_t *csrng) {
  ...
  mmio_region_write32(csrng->base_addr, CSRNG_CTRL_REG_OFFSET, reg);
  return kDifOk;
}
```

То же самое: «записать значение в регистр CTRL». Аналогично устроены все DIF-функции — отправка команды Generate, запуск SHA-256, чтение дайджеста, чтение байтов из UART: каждая — это одна или несколько операций «записать в регистр» / «прочитать из регистра».

Программно можно изменить значение в существующем регистре. Но в перечне функций DIF нет ни одной, которая добавляла бы регистр, меняла его назначение или иным образом изменяла устройство блока.

## Причина 2. Адреса и регистры генерируются автоматически — из того же описания, что и само железо

Файлы, в которых записаны адреса блоков и их регистры, не пишутся вручную: они создаются генераторами из единого описания чипа. Из этого же описания строится и само железо. Изменить их из программы нельзя.

В `uart_all.c` адрес UART0 берётся из файла `hw/top_earlgrey/sw/autogen/top_earlgrey.h`. Откроем его в репозитории OpenTitan — в шапке файла написано:

```
// ------------- W A R N I N G: A U T O - G E N E R A T E D   C O D E !! -------------//
// PLEASE DO NOT HAND-EDIT THIS FILE. IT HAS BEEN AUTO-GENERATED WITH THE FOLLOWING COMMAND:
// util/topgen.py -t hw/top_earlgrey/data/top_earlgrey.hjson
```

По-простому: «Автоматически сгенерировано из общего описания чипа. Не редактировать руками». Сам файл — справочник адресов:

```
#define TOP_EARLGREY_UART0_BASE_ADDR       0x40000000u
#define TOP_EARLGREY_HMAC_BASE_ADDR         0x41110000u
#define TOP_EARLGREY_CSRNG_BASE_ADDR        0x41150000u
#define TOP_EARLGREY_ENTROPY_SRC_BASE_ADDR  0x41160000u
```

Важная деталь: файлы `hw/top/csrng_regs.h` (карта регистров CSRNG) и `hw/top/dt/csrng.h` (подключается в нашем `uart_all.c` для типа `dt_csrng_t`) вообще не существуют в репозитории как рукописные файлы — они создаются системой сборки при каждой сборке автоматически из одного и того же описания.

Схема такая:

```
hw/top_earlgrey/data/top_earlgrey.hjson и hw/ip/*/data/*.hjson
        |                (одно описание чипа)
        |---► topgen/reggen/dtgen ---► ЖЕЛЕЗО: RTL-модули блоков
        |---► topgen/reggen/dtgen ---► СПРАВОЧНИКИ ДЛЯ ПРОГРАММ:
                                       top_earlgrey.h, *_regs.h, dt/*.h
```

Программные справочники и само железо создаются из одного источника. Отредактировать справочник из кода нельзя (при каждой сборке он создаётся заново), а если бы это и получилось — изменилось бы лишь представление программы об адресах, но не сами блоки: записи уходили бы не в тот блок или в пустоту. Чтобы реально поменять адреса или состав блоков, нужно менять само hjson-описание и пересобирать чип — это перепроектирование, а не программирование.

## Причина 3. Возможности каждого блока фиксированы при проектировании — код под них подстраивается

Набор режимов и параметры каждого блока заданы на этапе проектирования чипа. Из кода нельзя добавить блоку новый режим или изменить его характеристики — можно только выбрать один из готовых режимов и подстроить логику программы под ограничения.

Что именно фиксировано видно прямо в нашем коде:

- **CSRNG** (функция 2 «случайные байты») выдаёт числа порциями по 128 бит и понимает только пять команд из стандарта NIST SP 800-90A: Instantiate (включить), Generate (выдать), Reseed (обновить), Update, Uninstantiate (выключить). Никакой «шестой» команды не существует — железо её не распознает. Поэтому в `uart_all.c` стоит `RANDOM_CHUNK_SIZE = 16` байт (ровно 128 бит) и цикл: любой запрос нарезается на порции по 16 байт. Код подстраивается под фиксированную норму выдачи, потому что изменить её нельзя.
- **HMAC** (функция 3 «SHA-256 слова») умеет ровно два режима: HMAC (хеш с ключом) и SHA-256 (просто хеш). Результат всегда 256 бит — в справочнике OpenTitan это жёсткий тип «8 слов по 32 бита». Сделать из него SHA-512 или «удлинить» ответ невозможно: такого режима у блока нет, а включить несуществующий режим нельзя.
- **UART** (транспорт) имеет буферы-очереди (FIFO) фиксированной глубины — 32 байта. Именно поэтому в коде посимвольная отправка с повторами (`uart_putc`) и паузы каждые 8 байт: когда буфер полон, байты теряются, и код ждёт освобождения места. Увеличить буфер из кода нельзя — его размер задан при проектировании.

**Список режимов и все параметры блоков фиксированы на этапе проектирования. Программа может выбрать один из готовых режимов, но не может создать новый:** чего нет в наборе возможностей блока — того в блоке нет вовсе.

![](photo/pz5_image14.png)

## Причина 4. Прошивка — это только данные в памяти, доступа внутрь модели чипа у неё нет

Исполняющийся код не является частью аппаратуры и не имеет доступа к её внутреннему устройству. Единственный канал взаимодействия — чтение и запись регистров (Причина 1).

В нашей работе «железо» — это симулятор Verilator, скомпилированный из RTL-описания. Что важно:

- Прошивка — не часть симулятора. Она подключается снаружи как образы памяти (`--meminit=rom0/rram/otp`) и исполняется виртуальным процессором внутри модели.
- У исполняющегося кода есть только два способа взаимодействия с внешним миром: шина, по которой он читает и пишет регистры, и выводы UART. Всё.
- Доступа к внутренностям модели — к её коду, к структуре блоков, к состоянию вне адресного пространства — у прошивки нет: модель неотличима от настоящего чипа, а чип изнутри не перепрограммируется.
- Хостовый клиент отделён ещё одним уровнем: он работает не с чипом напрямую, а с псевдотерминалом `/dev/pts/N` — виртуальным последовательным портом, который создаёт симулятор.

Единственный способ изменить аппаратную часть — выйти за пределы программы: править RTL-описание, запускать генераторы и пересобирать симулятор (а для настоящего чипа — изготавливать новые маски на заводе). Ни одна функция из нашего кода этого не делает и не может.

## Причина 5. Программы менять можно — но это замена программной реализации, а не изменение железа

Программную часть можно заменить целиком — от отдельных функций до целых библиотек. Аппаратный блок из кода заменить нельзя: при его отказе программа может лишь перестать его использовать.

При отказе или недоступности аппаратного блока программа перестаёт его использовать. Аппаратные блоки при этом не меняются ни на бит.

У аппаратных блоков механизма подмены не существует и не может существовать. Программные библиотеки принимают указатели на функции-заглушки (callback-функции) — поэтому их можно подменять. DIF-функции принимают только дескриптор блока (фиксированный адрес из сгенерированного справочника) и значения конфигурации. Подставить «свой CSRNG» или «свой HMAC» через DIF невозможно — можно лишь перестать к ним обращаться и вычислять программно.

Граница проходит точно там, где заявлено: программное — заменяемо, аппаратное — только используемо.

## Итог — все команды меняли только программы

Сводная таблица что из кода можно и что нельзя

| Действие | Можно из кода? | Почему |
|---|---|---|
| Поменять прошивку/сервис `uart_all.c`, клиент, mbedTLS | да | это программы, аппаратуру они не затрагивают |
| Настроить скорость UART, режимы, сбросы FIFO | да | выбор из готовых значений, заданных в RTL |
| Запросить у CSRNG от 1 до 1024 байт | да | штатная команда Generate с лимитами |
| Изменить алгоритм, реализованный в блоке (например SHA-256 на SHA-512) | нет | такого режима у блока нет |
| Увеличить буфер FIFO (32 байта) или порцию CSRNG (128 бит) | нет | размеры фиксированы в RTL-описании |
| Добавить в чип новый блок, удалить старый | нет | требует перепроектирования чипа |
| Изменить адреса блоков «из программы» | нет | справочники генерируются автоматически и пересоздаются при сборке |
| «Перепрограммировать» симулятор изнутри исполняемого кода | нет | у прошивки нет доступа внутрь модели |

Отдельно подчеркнём, что **настройка ≠ изменение**. Записать в регистр CTRL другое допустимое значение (включить/выключить, выбрать готовый режим) — это выбор из предусмотренных опций. Недопустимое значение железо отбросит или зафиксирует recoverable alert — предупреждение в регистре статуса (полный список таких предупреждений для CSRNG приведён в `dif_csrng.h`). Множество допустимых значений задано железом и из кода не расширяется.

## Вывод

Пять причин, каждая независимо проверяемая по исходникам:

1. **Функции, работающие с железом (DIF), — это только чтение/запись регистров по фиксированным адресам.** Функций структурных изменений в API нет.
2. **Адреса и карты регистров генерируются автоматически из единого описания вместе с самим железом.** Правка справочников из кода невозможна или перегенерируется, а правка источника означает пересборку чипа.
3. **Возможности блоков фиксированы проектированием**: у CSRNG — пять команд NIST и порции по 128 бит, у HMAC — два режима и 256-битный результат, у UART — FIFO 32 байта. Код подстраивается под эти лимиты, а не наоборот.
4. **Прошивка — только содержимое памяти виртуального чипа**; доступа внутрь модели у неё нет. Каналы связи — регистры и UART.
5. **Программное заменяемо, аппаратное — только используемо**: все подмены в коде (fake entropy, программные SHA-256 и генераторы) — отказ от аппаратного блока в пользу программного расчёта, а не изменение железа.

По используемым в коде функциям изменение аппаратной части OpenTitan невозможно. Аппаратная конфигурация (состав блоков UART/CSRNG/ENTROPY_SRC/HMAC, их регистровые карты, алгоритмы и параметры) остаётся неизменной при любых модификациях `uart_all.c`, `uart_all_client.c`, конфигурации mbedTLS и сборочных файлов. Изменению из кода подлежит только программная часть — прошивка и хостовый клиент.
