# #263 Безопасность, RustSec/CVE, криптография, supply chain: актуальность и корректность на 2026-12-22

Задача: #263. Дата проверки: 2026-12-22. Метод: снимок ветки `main` репозитория rustsec/advisory-db (1653 записи, последняя RUSTSEC-2026-0704) сверен программно со всеми идентификаторами в `skill/`; версии взяты из API crates.io; документация из docs.rs; релизы и advisory из GitHub. Код не менялся, сборок и тестов не было.

## Key points

1. **P1. В §B12 нет ни слова о постквантовом переходе.** 2026-12-02 NSA, ONCD и CISA призвали ускорить переход; Chrome с 2027-03-15 намерен не доверять ключам УЦ на P-256; rustls 0.23.48 поставил P-384 выше X25519/P-256 и объявил провайдер `ring` устаревшим. Публично взлом P-256/X25519 **не подтверждён**.
2. **P1. Граница rustls 0.23.45 устарела.** 0.23.46 закрывает ещё 4 advisory, 0.23.47 закрывает дополнительный случай той же ошибки RUSTSEC-2026-0285. Последний релиз — 0.23.49.
3. **P1. Обязательный рецепт `.components().collect::<PathBuf>()` на Windows сам открывает выход из каталога** (сегмент `a/C:/x`). Тот же класс ошибки: RUSTSEC-2026-0587 в Wasmtime.
4. **P1. `zip` >= 9.0.5 сам по себе не закрывает CVE-2026-115905:** проверка выключена по умолчанию, её надо включать.
5. **P1. Рекомендуемый `astral-tokio-tar` заброшен** (RUSTSEC-2026-0440, 2026-11-03).
6. Все идентификаторы RUSTSEC, упомянутые в `skill/`, в базе существуют; отозванных среди них нет. Диапазоны cap-std/cap-primitives и serde_json верны.

## Details

### P1

**1. Постквантовая криптография и 256-битные кривые**
- Где: `skill/security-crypto.md:23-32` (список REQUIRED §B12). Поиск по `skill/` не находит ни ML-KEM, ни X25519MLKEM768, ни post-quantum.
- Что известно из первоисточников:
  - Совместное заявление ONCD/NSA/CISA от 2026-12-02: недавние достижения "do not present an immediate and widespread threat to that cryptography", при этом инфраструктуру надо обновлять "expeditiously". https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
  - Chrome: "As of March 15, 2027" перестанет доверять ключам УЦ на ECDSA P-256; локально доверенные частные PKI не затронуты; серверам советуют уйти с P-256 и включить X25519MLKEM768. https://blog.google/security/keeping-https-connections-safe-in-chrome/
  - Mozilla (2026-12-03): P-384 ставится выше X25519 и P-256, когда гибрид недоступен; природа открытия ей не раскрыта. https://blog.mozilla.org/en/mozilla/post-quantum-transition/
  - RFC 10024 (август 2026) стандартизует X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024. https://www.rfc-editor.org/rfc/rfc10024.txt
  - rustls 0.23.48 (2026-12-03): aws-lc-rs всегда предпочитает X25519MLKEM768 (раньше это терялось при `default-features = false`), P-384 выше X25519/P-256, `rustls::crypto::ring::default_provider()` устарел. https://github.com/rustls/rustls/releases/tag/v%2F0.23.48
  - Rust Foundation: ring без PQ; Cargo не включает PQ по умолчанию на Windows (rust-lang/cargo#17857) и macOS (#17864), оба issue открыты; rustup включил приоритет PQ в 1.29.4 (2026-12-17). https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/ , https://blog.rust-lang.org/2026/12/17/Rustup-1.29.4/
- Предлагаемая правка: новый пункт REQUIRED в §B12: «Обмен ключами TLS — гибрид X25519MLKEM768 (RFC 10024): rustls >= 0.23.48 с провайдером aws-lc-rs. Проверить согласованную группу тестом, а не по списку features. Новую подпись или обмен ключами только на P-256/X25519/Ed25519 не выбирать молча: назвать срок жизни данных и план замены (ML-KEM/ML-DSA; временно P-384 или RSA-3072)». Формулировать как меру предосторожности, не как «P-256 взломан».

**2. rustls: нижняя граница**
- Где: `skill/security-crypto.md:30`, `skill/references/sources.md:373`.
- Сказано: "The fix is 0.23.45 on the affected line".
- Верно:
  - 0.23.47 (2026-12-02): сервер TLS 1.3 с early data не проверял, что `EndOfEarlyData` завершает запись, — "an additional case of GHSA-2mjx-qc3c-rqvc", то есть той же RUSTSEC-2026-0285. RustSec указывает только `>= 0.23.45`, поэтому `cargo audit` на 0.23.45 и 0.23.46 об этом молчит. https://github.com/rustls/rustls/releases/tag/v%2F0.23.47
  - Все исправлены в 0.23.46: RUSTSEC-2026-0346 (`Debug` выдаёт секреты сессии), -0347 (данные уходят внешнему серверу при отказе ECH), -0348 (Brotli, до 1 GiB до аутентификации, feature не по умолчанию), -0349 (неаутентифицированный ServerHello понижает следующие соединения до классического обмена). https://rustsec.org/advisories/RUSTSEC-2026-0349.html
- Правка: «на линии 0.23 требовать >= 0.23.47; для PQ по умолчанию >= 0.23.48». Пример хорошо ложится в правило «база отстаёт от релиза».

**3. Восстановление пути через `components()` на Windows**
- Где: `skill/security-boundary.md:32` ("build every checked prefix **and** the final opened path from `components()` (e.g. `.components().collect::<PathBuf>()`)") и `:33` ("rebuild the path from `components()`").
- Проблема: префикс распознаётся только в начале пути, поэтому в `a/C:/x` компонент `C:` — это `Component::Normal`, и проверка первого компонента и `..` проходит. `FromIterator for PathBuf` вызывает `push` для каждого элемента, а `push` очищает буфер, если у элемента есть префикс (`path.is_absolute() || path.prefix().is_some()`). Итог — `C:x`: `base` потерян. Исходник: https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/path.rs (`_push`, `FromIterator`).
- Подтверждение класса: GHSA-f2pq-268w-886c / RUSTSEC-2026-0587 (2026-11-19, high, Windows) — `./C:foo` разобран как обычный компонент, а следующий слой принял его за путь относительно диска; полный выход из песочницы. https://github.com/bytecodealliance/wasmtime/security/advisories/GHSA-f2pq-268w-886c
- Вывод сделан по исходнику std, пример не запускался.
- Правка: «на Windows проверять **каждый** `Normal`-компонент: отклонять, если `Path::new(c).components().next()` даёт `Prefix`, проще — если в нём есть `:` (закрывает и альтернативные потоки NTFS)». Тест: `a/C:/x`, `./C:foo`, `a/C:foo`.

**4. `zip`: проверка согласованности включается вручную**
- Где: `skill/security-boundary.md:33`, `skill/SKILL.md:534`, `skill/references/sources.md:408`.
- Сказано: "`zip` ≤ 9.0.4 … patched 9.0.5".
- Верно (RUSTSEC-2026-0548): "The check is off by default, so upgrading alone does not change what `ZipStreamReader::new(...)` extracts". В 9.10.0 (последняя, 2026-12-18) конструктор по-прежнему ставит `enforce_header_consistency: false`. https://rustsec.org/advisories/RUSTSEC-2026-0548.html , https://github.com/zip-rs/zip2/blob/v9.10.0/src/read/stream.rs
- Правка: к версии добавить «и `ZipStreamReader::enforce_header_consistency(true)` (для `ZipArchive` — `ZipReadOptions::enforce_header_consistency(true)` или `validate_header_consistency()`)». При `visit` не действовать по записям, пока он не вернул `Ok`.
- Пин >= 9.0.5 покрывает и новые записи: RUSTSEC-2026-0367, -0368, -0369, -0429, -0545 (AES без проверки кода аутентификации), -0546 (выход через цепочку symlink), -0547.

**5. `astral-tokio-tar` заброшен**
- Где: `skill/security-boundary.md:33`, `skill/SKILL.md:534`, `skill/references/sources.md:408`.
- Сказано: "use `astral-tokio-tar`".
- Верно: RUSTSEC-2026-0440 (2026-11-03) — unmaintained, исправленных версий нет, репозиторий архивирован. Astral называет возможной заменой `tar-codec`, но README его репозитория: "**not** considered ready for production use" (0.0.22). https://rustsec.org/advisories/RUSTSEC-2026-0440.html , https://github.com/astral-sh/astral-codec
- Правка: основной вариант — синхронный `tar` >= 0.4.45 в `spawn_blocking`; `astral-tokio-tar` убрать из рекомендаций, `tar-codec` упомянуть с оговоркой о зрелости.

### P2

**6. `ring` среди вариантов по умолчанию** — `skill/security-crypto.md:28` ("Default to high-level libraries (`age`, `ring`, `rustls`)"). ring поддерживается, но без PQ; rustls объявил его провайдер устаревшим (0.23.48). В 0.23.49 устарели и `ClientConfig::builder()`/`ServerConfig::builder()` с неявным провайдером, нужен `builder_with_provider()`; §A1 требует считать deprecated ошибкой. Правка: заменить `ring` на `aws-lc-rs`, добавить `builder_with_provider()`. https://github.com/rustls/rustls/releases/tag/v%2F0.23.49

**7. Повтор nonce после `fork`** — `skill/security-crypto.md:26` и `:38` (сказано, что одного засеянного экземпляра достаточно для многих значений). RUSTSEC-2026-0594 (`cookie` < 0.18.3): после `fork()` родитель и потомок выдают одинаковые nonce AES-GCM из буфера `thread_rng()`. Документация rand 0.10: "ThreadRng is not automatically reseeded on fork", то же для снимков ВМ. Правка: добавить `fork` и восстановление снимка ВМ в список условий уникальности; для nonce брать `SysRng`/`getrandom` либо вызывать `reseed()` в потомке. https://rustsec.org/advisories/RUSTSEC-2026-0594.html , https://docs.rs/rand/latest/rand/rngs/struct.ThreadRng.html

**8. `aes-gcm` 0.11** — `skill/security-crypto.md:48` (nonce назван `GenericArray<u8, U12>`). В стабильной 0.11.1 это `hybrid_array::Array<u8, N>`; `from_slice` устарел (по-прежнему паникует), замена — `TryFrom`; в примере крейта есть `Nonce::generate()` (feature `getrandom`). Правка: указать обе линии, 0.10 и 0.11, и рекомендовать `TryFrom`. https://docs.rs/aes-gcm/latest/aes_gcm/ , https://docs.rs/hybrid-array/latest/hybrid_array/struct.Array.html

**9. Wasmtime: перечисленные версии уязвимы к следующим побегам** — `skill/security-boundary.md:32` (патчи RUSTSEC-2026-0269 приведены верно). RUSTSEC-2026-0352 (macOS/FreeBSD): тот же хвостовой `/`, но в `renameat`; исправлено в 36.0.18 / 48.0.6 / 49.0.3. RUSTSEC-2026-0587 (Windows): 36.0.22 / 48.0.10 / 49.0.7 / 50.0.3. Правка: добавить обе и вывод «исправление `open` не исправляет `rename`». https://github.com/bytecodealliance/wasmtime/security/advisories/GHSA-m9f7-9w4p-gv38

**10. Утечка окружения в `target/` — второй случай после Miri** — `skill/deps-supply-chain.md:27`, `skill/SKILL.md:557`. RUSTSEC-2026-0418: `libz-sys` 1.0.21–1.1.30 вместе с `cc` >= 1.6.0 на Unix печатает всё окружение в stdout build-скрипта, Cargo сохраняет его в `target/`. Исправлено в 1.1.31; старые кэши надо чистить и рассмотреть ротацию секретов. Подтверждает правило, стоит добавить как пример. https://rustsec.org/advisories/RUSTSEC-2026-0418.html

**11. Хранилище доверия TLS** — `skill/security-crypto.md:30` говорит только о rustls. RUSTSEC-2026-0382 (`rustls-webpki` >= 0.103.16) и RUSTSEC-2026-0381 (`webpki-roots` >= 1.0.10), CVE-2026-111943: доверие промежуточным сертификатам emSign, чьи закрытые ключи "are now well known". Правка: проверять в `Cargo.lock` и эти два крейта. https://rustsec.org/advisories/RUSTSEC-2026-0382.html

**12. Ускоренные бэкенды и PQ-крейты** — `skill/security-crypto.md:29`. Утверждение о `pqc_kyber` верно и на 2026-12-22 (0.7.1, патча нет), дополнительно он unmaintained (RUSTSEC-2026-0289). Новые примеры того же класса: `cosmian_kyber` RUSTSEC-2026-0288; `pqcrypto-mldsa` -0586 (AVX2 принимает неверные подписи) и -0657; `pqcrypto-mlkem` -0585 (нет проверок FIPS 203), исправлений нет; `curve25519-dalek` -0620 (AVX-512, патч 5.1.0). Advisory по pqcrypto рекомендуют крейты RustCrypto `ml-kem` и `ml-dsa`. https://rustsec.org/advisories/RUSTSEC-2026-0586.html

**13. Для #265/#266: `chrono` и `chrono-tz` unmaintained** — `skill/deps-ergonomics.md:78` советует `chrono-tz` в существующем проекте на chrono. RUSTSEC-2026-0543 и -0555 (выпущены в ноябре 2026): замены — `jiff`, `time`. Репозиторий не архивирован, автор называет это "soft-deprecating". https://rustsec.org/advisories/RUSTSEC-2026-0543.html , https://github.com/chronotope/chrono/issues/1768

### P3

- `skill/security-crypto.md:44`: сказано, что `insecure_decode` не найдена в документации 12.0.0. Она есть, как и `insecure_decode_claims`. Оговорку убрать. https://docs.rs/jsonwebtoken/latest/jsonwebtoken/dangerous/index.html
- `skill/security-crypto.md:11`: `generate_nonce()` назван несуществующей функцией. Это слова статьи, но `AeadCore::generate_nonce(rng)` реально есть в `aead` 0.5 (`aes-gcm` 0.10), а `Nonce::generate()` — в 0.11. Добавить оговорку, иначе модель отвергнет верный API. https://docs.rs/aead/0.5.2/aead/trait.AeadCore.html
- `skill/security-crypto.md:30,64`: RFC 8446 заменён RFC 9846 (июль 2026). Номера §5.1/5.2/5.4 и смысл обоих правил сохранились. https://www.rfc-editor.org/rfc/rfc9846.txt
- `skill/security-boundary.md:35` (CRLF): свежий популярный пример — `lettre` >= 0.11.26: RUSTSEC-2026-0668 (имена заголовков), -0669 (аргументы SMTP); ранее -0561.
- `skill/security-boundary.md:23` (SSRF): `rmcp` RUSTSEC-2026-0457 — проверялась строка хоста, а не адрес после DNS; исправлено резолвером с политикой. Подтверждает правило.
- `skill/security-crypto.md:70` (§B24): `slack-morphism` RUSTSEC-2026-0673 — ошибка проверки подписи содержала правильный HMAC. Хороший пример «не класть ожидаемую подпись в ошибку».
- `skill/deps-supply-chain.md:44-50`: нет защиты со стороны издателя. Trusted Publishing и режим "Trusted Publishing Only" отключают публикацию по API-токену. https://blog.rust-lang.org/2026/01/21/crates-io-development-update/ . Предупреждение от 2026-09-17 о целевых атаках через видеозвонки есть в `sources.md:376`, но не в правиле.
- `skill/deps-supply-chain.md:47` (проверка имени по реестру): с 2027-02-01 `GET /api/v1/crates/{name}` перестанет отдавать `versions`, а `/versions` будет постраничным; для списка версий лучше sparse index. https://blog.rust-lang.org/2026/12/18/crates-io-api-crate-versions/
- `skill/deps-supply-chain.md:49`: в пресете Renovate для крейтов появилось `minimumReleaseAgePackageManager: "3 days"`; действует только при экспериментальном `minimumReleaseAgePackageManagerSync: true`. Без него вывод спеки прежний. https://docs.renovatebot.com/presets-security/
- Для #266: `url` < 2.5.9 — переполнение стека в `Url::origin()` (RUSTSEC-2026-0592); `pulldown-cmark` >= 0.13.6 при `ENABLE_WIKILINKS` (-0414, -0433).

### Новости одной строкой
- После записей greentic RustSec добавил ещё около 26 записей о вредоносных крейтах (подсчёт по заголовкам), среди них `bsr58`/`hesk`, `pathfold`, `warm-cache`/`crate-seal`, семейство `numkeys*`. В просмотренных (`bsr58`, `pathfold`, `warm-cache`, `crate-seal`) следов реального использования нет.
- Новых CVE самого Rust и Cargo с мая 2026 в advisory rust-lang нет; последние — CVE-2026-5222/-5223.
- `p521` 0.14.0 с `ecdsa` 0.17.0-rc.23/0.17.0: возможна утечка ключа при подписи prehash от 66 байт (RUSTSEC-2026-0662). Парная запись по `ecdsa` -0675 отозвана 2026-12-15.
- Крупные серии исправлений: hickory 0.26.2 (DNSSEC), quinn-proto 0.11.19, actix-http 3.21.3, openssl 0.10.80, russh 0.65.0, zstd-safe 8.2.0.

### Проверено и верно
- Все RUSTSEC в `skill/` существуют и не отозваны; приведённые в трёх файлах и Version pins исправленные версии совпадают с TOML, кроме дополнений выше.
- RUSTSEC-2026-0482 / GHSA-hp8f-xmx4-4qrg: `>=3.4.6, <4.0.0` и `>=4.0.3`; в глобальной базе GitHub id по-прежнему даёт 404.
- serde_json: -0650 (с 1.0.29), -0649 (с 1.0.131) исправлены в 1.0.157; -0659 (с 1.0.105) — в 1.0.156. Пин >= 1.0.157 верен, это последняя версия.
- rsa >= 0.10.0; rand 0.8.6/0.9.3/0.10.1; tar >= 0.4.45; anyhow >= 1.0.103; suppaftp, rojo, zbus_polkit, azure_core, manzana.
- tokio -0384 и -0386: даты в `SKILL.md:533` — это даты выпуска записи (22 и 23 октября), они верны.
- OWASP: Argon2id 19 MiB, t=2, p=1; PBKDF2-HMAC-SHA256 600 000; PBKDF2 при требовании FIPS.
- cargo-deny: `yanked = "warn"`, `unsound = "workspace"` по умолчанию.
- Cargo `min-publish-age`: "Respected as of 1.100+", `incompatible-publish-age` по умолчанию `deny`. Dependabot: 3 дня, кроме security updates. Renovate `config:best-practices` включает только npm-пресет.
- reqwest 0.13.5: `tls_certs_only`, `tls_certs_merge`, `no_proxy`, лимит 10 редиректов, устаревшие имена. jsonwebtoken 12: `aud`/`iss` = `None`, обязателен только `exp`. `hmac::Mac::verify_slice`, `StdRng::try_from_rng`, `rand::make_rng`, `password_hash::generate_salt` существуют.

## Not verified

- PDF NSA (PP-26-4956) и пресс-релиз NSA отдают 403. Перечень «кривые кроме P-384/P-521, EdDSA» известен по цитатам Filippo Valsorda: https://words.filippo.io/nsa-advisory/ . Его вывод «256-битные кривые, вероятно, сломаны» — мнение эксперта, не факт.
- Сообщения о реакции NIST от 2026-12-03 и о сроках Firefox/Edge/Apple/Windows найдены только во вторичных источниках.
- Побег `a/C:/x` выведен из исходника std, на Windows не запускался.
- Есть ли в `rsa` 0.10.0 остаточная утечка, исправленная в форке `sad-rsa` (RUSTSEC-2026-0622), не установлено.
- Не перепроверялись по первоисточнику: CVE uutils (CVE-2026-353xx), Go CVE-2026-39822, большинство цифр arXiv, пробы поведения Linux и reqwest.
- Дата начала действия Dependabot (2026-07-14) не перепроверялась, только само значение 3 дня.

## Next steps

1. Сначала правки P1 №2, 4, 5: это точечные замены версий и рекомендаций в `security-crypto.md:30`, `security-boundary.md:33`, `SKILL.md:534`, `sources.md:373,408`.
2. P1 №3: подтвердить маленьким тестом на Windows (нужно разрешение пользователя на запуск), затем исправить рецепт в `security-boundary.md:32-33`.
3. P1 №1: согласовать с пользователем формулировку пункта о PQC, так как публичного подтверждения атаки нет; добавить строку в Version pins (rustls >= 0.23.48).
4. P2 внести одним проходом; №13 и последнюю строку P3 передать #265/#266.
5. Через 2–4 недели перепроверить новости по P-256/X25519 и статус `tar-codec`.
