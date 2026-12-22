# Task #266: крейты §C12, инструменты тестирования, производительность, исследования о Rust-коде от LLM

Задача: #266. Дата проверки: 2026-12-22. Репозиторий на коммите `73fac13`. Код проекта не менялся, тесты и сборки не запускались.

## Key points

1. **P1.** `chrono` и `chrono-tz` официально unmaintained: RUSTSEC-2026-0543 и RUSTSEC-2026-0555 (дата в базе 2026-09-14). `skill/deps-ergonomics.md:78` до сих пор предлагает `chrono-tz` для существующих проектов на `chrono`. Из-за этого `cargo deny`/`cargo audit` может упасть, а база часовых поясов обновляться не будет.
2. **P2.** `walkdir` 3.0.0 (декабрь 2026) переписан, чтобы закрыть TOCTOU: версия 2 могла пойти по подменённой символической ссылке даже при выключенном `follow_links`. Строка 73 рекомендует `walkdir` без версии. Крейт `ignore` 0.4.35 всё ещё зависит от `walkdir ^2.4.0`.
3. **P2.** В §C12 нет порогов версий для `url` (RUSTSEC-2026-0592, исправлено в 2.5.9) и `pulldown-cmark` (RUSTSEC-2026-0414 и -0433, исправлено в 0.13.5 и 0.13.6).
4. **P2.** Устарели сведения о `backon`: вышла 1.7.1 (2026-12-16), а в тексте «1.6.0, last publish Oct 2025».
5. `sefer-alloc` 0.3.0 **не вышел**: на crates.io последняя версия 0.2.1 (2026-06-30). Условие удержания не выполнено, ничего не применялось.
6. Самая полезная новая статья — arXiv:2611.23839: перепроверены 11 LLM-переводчиков C→Rust, у всех нашлись дефектные переводы. Это прямое подтверждение §D1a и §F1.
7. Проверенные цифры в разделах об исследованиях верны. Расхождений в числах не найдено; устарели дословные цитаты одной статьи (VeruSAGE v3), и одну запись можно дополнить цифрами из текста статьи.

## Details

### A. Находки, требующие правки

#### A1. P1 — `chrono-tz` рекомендован, хотя признан unmaintained
- **Где:** `skill/deps-ergonomics.md:78`; леджер `skill/references/sources.md:438-439` (запись от 2026-12-09, то есть уже после публикации advisory).
- **Сказано:** «`jiff`, or `chrono-tz` (>200M) in an existing `chrono` project».
- **Верно:**
  - RUSTSEC-2026-0555: «The chrono-tz crate is unmaintained; all versions are affected», `patched = []`.
  - RUSTSEC-2026-0543: то же про `chrono`; альтернативы — `jiff` и `time`.
  - README `chrono`: «Chrono is deprecated and no longer maintained. The companion chrono-tz crate will also no longer receive timezone database updates.»
  - Репозиторий `chronotope/chrono-tz` на GitHub архивирован. Последний релиз 0.10.4 — от 2025-07-11, а запрос на базу 2026a остался открытым.
  - Следствие для темы строки: при смене правил перехода на летнее время `chrono-tz` будет молча считать неверно. Это вывод из прекращения обновлений, отдельного источника на него нет.
- **Источники:** https://rustsec.org/advisories/RUSTSEC-2026-0555.html, https://rustsec.org/advisories/RUSTSEC-2026-0543.html, https://github.com/chronotope/chrono/issues/1768, https://github.com/chronotope/chrono
- **Правка строки 78:** «`jiff`; `chrono` and `chrono-tz` are unmaintained (RUSTSEC-2026-0543, RUSTSEC-2026-0555) and `chrono-tz` receives no further time-zone database updates, so do not add either to a new project; in an existing `chrono` project propose migrating the zoned arithmetic to `jiff`, and until then treat future zone-rule changes as an unsupported input».
- **Правка леджера:** дополнить строки 438-439 обоими advisory. В `sources.md:339` пометка blessed.rs «soft-deprecated» теперь слабее фактов: есть официальный advisory.

#### A2. P2 — `chrono` не внесён в список устаревших крейтов по умолчанию
- **Где:** `skill/deps-supply-chain.md:19`.
- **Сказано:** список крейтов, вошедших «on author archival or an explicit advisory»; `chrono` в нём нет.
- **Верно:** критерий теперь выполнен (A1). `chrono` — один из самых частых крейтов в обучающих данных (1,13 млрд загрузок).
- **Правка:** добавить «`chrono` / `chrono-tz` (RUSTSEC-2026-0543 / RUSTSEC-2026-0555, unmaintained → `jiff` or `time`)». Упоминание `chrono::Utc::now()` в `data-numeric-time.md:41` — пример запрета, менять не нужно.

#### A3. P2 — `walkdir` без версии, хотя версия 2 подвержена TOCTOU
- **Где:** `skill/deps-ergonomics.md:73`.
- **Сказано:** «`walkdir` (571M) for an unfiltered walk with an explicit link policy».
- **Верно:** changelog 3.0.0: «if directories were replaced by symbolic links at the right moment, it was possible to get walkdir to follow those symbolic links even when the setting to follow symbolic links was disabled. In walkdir 3, all of these problems are fixed». Последняя версия 3.1.1 (2026-12-12), MSRV 1.85. RustSec-записи нет.
- **Что ломается при переходе:** свои типы `Metadata`/`FileType` вместо `std::fs`; убран алиас `walkdir::Result`; `max_open` по умолчанию без ограничения, поэтому на глубоком дереве возможен рост числа открытых дескрипторов (последнее — мой вывод).
- **Оговорка:** `ignore` 0.4.35 зависит от `walkdir ^2.4.0`. Переход прямого пользователя на версию 3 не меняет `WalkBuilder`. Подвержен ли `WalkBuilder` той же гонке, я не проверял.
- **Источник:** https://github.com/BurntSushi/walkdir/blob/master/CHANGELOG.md, https://github.com/BurntSushi/walkdir/pull/226
- **Правка:** «`walkdir` ≥ 3 when another user can modify the tree during the walk: version 2 resolves by path and could follow a directory swapped for a symlink even with link following off (→ §C2 TOCTOU)».

#### A4. P2 — `url` без порога версии
- **Где:** `skill/deps-ergonomics.md:68` (строка сама ссылается на SSRF).
- **Верно:** RUSTSEC-2026-0592 (2026-11-20): в `url` ≤ 2.5.8 `Url::origin()` на вложенных `blob:` переполняет стек. Процесс аварийно завершается, `catch_unwind` не помогает. Исправлено в 2.5.9.
- **Источник:** https://rustsec.org/advisories/RUSTSEC-2026-0592.html
- **Правка:** «pin ≥ 2.5.9 when `Url::origin()` runs on untrusted input (RUSTSEC-2026-0592, stack overflow on nested `blob:` URLs)». Тема смежная с #263, возможен дубль.

#### A5. P2 — `pulldown-cmark` без порога версии
- **Где:** `skill/deps-ergonomics.md:91` (строка 🔴 про недоверенный Markdown).
- **Верно:** при включённом `Options::ENABLE_WIKILINKS`, в том числе через `Options::all()`:
  - RUSTSEC-2026-0414 — экспоненциальный рост числа событий, исправлено в 0.13.5;
  - RUSTSEC-2026-0433 — квадратичный разбор, исправлено в 0.13.6.
  - По умолчанию опция выключена. Затронуты версии с 0.13.0.
- **Источники:** https://rustsec.org/advisories/RUSTSEC-2026-0414.html, https://rustsec.org/advisories/RUSTSEC-2026-0433.html
- **Правка:** «pin ≥ 0.13.6 if wikilinks are enabled; do not pass `Options::all()` for untrusted input».

#### A6. P2 — устаревшие сведения о `backon`
- **Где:** `skill/deps-ergonomics.md:70`.
- **Сказано:** «`backon` (72M; 1.6.0, last publish Oct 2025)».
- **Верно:** 1.7.1 от 2026-12-16, 144,7 млн загрузок, MSRV 1.85. Версия 1.7.0 исправила переполнение и исчерпание `total_delay` у `ExponentialBackoff`, 1.7.1 — панику при jitter у `ConstantBackoff`. Обе касаются именно тех настроек, которые строка требует задавать.
- **Осталось верным:** `ExponentialBuilder::default()` имеет `jitter: false`, `max_times: 3`, `total_delay: None` (проверено по исходнику).
- **Источник:** https://github.com/Xuanwo/backon/releases
- **Правка:** заменить на «`backon` (≥ 1.7.1)» и убрать «last publish».

#### A7. P2 — cargo-nextest: ложный зелёный результат у stress-прогонов и уязвимость
- **Где:** `skill/testing-harness.md:57` советует воспроизводить зависание через «repeated runs»; порога версии нет.
- **Верно:**
  - До 0.9.148 (2026-10-07) stress-прогон с выключенным fail-fast возвращал код только последней итерации: «a stress run with failures in earlier iterations exited with code 0 if the last iteration passed».
  - RUSTSEC-2026-0412 / GHSA-vc25-qg58-w57c (high): 0.9.125–0.9.149, `cargo nextest run --rerun` на вредоносной переносимой записи выполняет произвольный код. Исправлено в 0.9.150. Нужна включённая экспериментальная запись прогонов.
  - 0.9.149 исключает из `self update` промежуточные центры сертификации eMudhra после утечки их ключей.
  - Последняя версия 0.9.154 (2026-12-14).
- **Источник:** https://nexte.st/changelog/
- **Правка в §D4:** «cargo-nextest stress runs before 0.9.148 with fail-fast disabled return the last iteration's status only: require ≥ 0.9.150 before trusting a repeated run's exit code».

#### A8. P3 — «current» и «newest» в строках уже не последние
- `skill/deps-ergonomics.md:83`: «current 0.42.0» → `quick-xml` 0.43.0 (2026-12-20, есть ломающие изменения). Порог ≥ 0.41.0 верен.
- `skill/deps-ergonomics.md:93`: 0.19.0 → последняя `lru` 0.19.2 (2026-11-23). Порог ≥ 0.18.2 верен.
- `skill/deps-ergonomics.md:90`: «issued 2026-11-13» → дата RUSTSEC-2026-0533 — 2026-11-12. Порог ≥ 4.2.5 верен для всех пяти advisory. Вышла `ammonia` 4.2.6 (2026-12-05): добавлена проверка URL в `srcset`/`cite` и во вложенных CSS-функциях, исправлен квадратичный разбор таблиц; по changelog, настройки по умолчанию уязвимостям не подвержены. Стоит рекомендовать ≥ 4.2.6 тем, кто разрешает `srcset` или `style`.
- **Предложение:** вместо «current X» писать только порог — такие слова устаревают за недели.
- **Источники:** https://github.com/tafia/quick-xml/blob/master/Changelog.md, https://github.com/jeromefroe/lru-rs/blob/master/CHANGELOG.md, https://github.com/rust-ammonia/ammonia/blob/master/CHANGELOG.md

#### A9. P3 — счётчики загрузок без даты
- **Где:** `skill/deps-ergonomics.md:62-93` и `:103-108`, подпись «at time of writing».
- **Верно:** почти все числа занижены примерно в 1,3–2 раза. Примеры: `csv` 228M → 329M, `semver` 921M → 1387M, `base64` 1.45B → 2.33B, `backon` 72M → 145M, `ammonia` 14M → 27M, `rusqlite` 94M → 200M, `redb` 9.4M → 20M, `fjall` 1.4M → 2.8M. На выбор крейтов это не влияет.
- **Правка:** поставить дату снимка или перейти на пороги («>200M»), как уже сделано для `ignore` и `notify`.

#### A10. P3 — MSRV многих рекомендованных крейтов выше 1.85
- **Верно (последние версии):** `notify` 9.0.1 — 1.91; `geo` 0.34, `redb` 5.0.1, `fjall` 3.1.13 — 1.90; `rusqlite` 0.44 — 1.89; `ignore`, `askama`, `textwrap`, `redis`, `proptest` 1.12 — 1.88; `quick-xml` 0.43, `criterion` 0.8 — 1.86; `serial_test` 4.0.1 — 1.93.1.
- **Правка:** одна фраза перед таблицей §C12: «latest releases of several crates below need a newer compiler than this spec's 1.85 floor; on an older MSRV select the newest compatible release and re-check the advisory floors».

#### A11. P3 — Criterion переехал, для инструкций-счётчиков нет живого имени
- **Где:** `skill/testing-harness.md:78`.
- **Сказано:** FAQ Criterion всё ещё указывает на `iai`, не поддерживаемый с 2021. Это верно: то же в книге новой организации.
- **Дополнение:** разработка Criterion перешла в `criterion-rs/criterion.rs` (последняя 0.8.2, 2026-02-04). Живой инструмент на Callgrind — `gungraun` (бывший `iai-callgrind`), 0.20.2 от 2026-12-22, MSRV 1.88.
- **Правка:** назвать `gungraun` как поддерживаемую реализацию и заменить ссылку на https://criterion-rs.github.io/book/faq.html.
- **Источники:** https://github.com/bheisler/criterion.rs, https://github.com/gungraun/gungraun

#### A12. P3 — Tera: включаемые шаблоны до 2.3.0
- **Где:** `skill/deps-ergonomics.md:77`.
- **Верно:** основные утверждения строки подтверждены. Но до 2.3.0 (2026-08-26) `.txt`, включённый через `include` в `.html`, экранировался по своему расширению, то есть не экранировался. С 2.3.0 решает место включения.
- **Правка:** добавить этот случай к «extension miss». Для askama список HTML-расширений в исходнике шире: ещё `askama`, `rinja`, `svg`.
- **Источник:** https://github.com/Keats/tera/blob/master/CHANGELOG.md

#### A13. P3 — `dirs` / `directories`: репозитории на GitHub архивированы
- **Где:** `skill/deps-ergonomics.md:81`.
- **Верно:** это переезд, а не прекращение поддержки: проект живёт на https://codeberg.org/dirs. `dirs` 7.0.0 (2026-09-05) меняет `preference_dir` на Windows с Local на Roaming. Метаданные `directories` 6.0.0 на crates.io всё ещё ведут на GitHub.
- **Правка:** короткая пометка, чтобы проверка по §A1 не приняла архив за заброшенность.

#### A14. P3 — цитаты VeruSAGE взяты из старой версии
- **Где:** `skill/testing-oracles.md:44`; `skill/references/sources.md:422`.
- **Верно:** 2026-11-14 вышла v3 под новым названием «VeruSAGE-Bench: A Benchmark Suite for Rust System Verification». Числа те же (849 задач; 14%, 7%, 2%; ниже 1,5%), но дословных фраз «has cheated in 14%…» и «did not drop to 0» в v3 нет, они есть в v2.
- **Правка:** в `testing-oracles.md:44` указать «v2» рядом с номером или перецитировать по v3.
- **Источник:** https://arxiv.org/abs/2512.18436

#### A15. P3 — запись о галлюцинациях крейтов можно дополнить
- **Где:** `skill/references/sources.md:101` («Only the abstract was read»).
- **Верно (arXiv:2606.08444v2, текст):** 16 764 фрагмента, 48 494 рекомендации крейтов, выдуманы 10 779 — **22,23%**. По моделям от 16,18% (Gemini 2.5 Pro) до 26,90% (Claude 4 Opus). 86,48% случаев находятся в пределах пяти правок от настоящего имени. Авторы предупреждают, что истинная доля, вероятно, чуть ниже.
- **Польза для §A1:** ошибки чаще похожи на реальные имена, а 32,96% — это пропущенный дефис.
- **Источник:** https://arxiv.org/html/2606.08444

### B. Новые исследования (сентябрь–декабрь 2026), кандидаты в леджер

| Работа | Что показано | Куда | Что прочитано |
|---|---|---|---|
| arXiv:2611.23839, 2026-11-18, «Re-Testing LLM-Based C-to-Rust Translations Against Their Original C» | Из 34 переводчиков 11 выложили исполняемые артефакты; у всех 11 есть дефектные переводы, 160 дефектов, 93 — явные ошибки на обычных входах. Собственные проверки приняли 86 дефектных переводов; для 81 проверка ни разу не сравнила программы на выявляющем дефект входе | §D1a, §F1 — **рекомендую добавить** | аннотация, части текста |
| arXiv:2611.05590, 2026-11-03, «Verified but Vacuous» | 99,1% принято верификатором, но лишь у 1,9% сертификат связан со спецификацией; 11,48% и 14,82% проверенных Rust-образцов не проходят скрытые тесты | §D1a, формальная верификация — **рекомендую добавить** | аннотация |
| arXiv:2609.25682, 2026-09-22, «C-to-Rust Fallacy» | 464 программы от четырёх инструментов: 342 не компилируются, 177 унаследовали ошибки памяти, 77 новых ошибок | вводная Tier B | аннотация |
| arXiv:2610.23044, 2026-10-16 | Переведённый Rust медленнее C более чем на 3% в 12 из 19 операций, до 62,2% | Tier E, контекст | аннотация |
| arXiv:2611.31813, 2026-11-23, аудит безопасных обёрток агентами | 19 крейтов: 269 находок, 213 — UB; сообщено 78, исправлено 24 | §B5/§B25, тема #265 | аннотация, части текста |
| arXiv:2612.19207, 2026-12-11, ruKLEE | 30 крейтов, 179 нарушений контрактов `unsafe`; 9 advisory RustSec | §B5, тема #265 | аннотация |
| arXiv:2608.22652, 2026-08-23 | Прежние методики завышают долю галлюцинаций (для Python до 9,4 п.п.), Rust среди четырёх языков | §A1, оговорка к цифрам | аннотация |

### C. Статус `sefer-alloc` (`docs/held/sefer-alloc.json`)
- crates.io: последняя версия 0.2.1 (2026-06-30), MSRV 1.88. Версии 0.3.0 нет, тега тоже.
- В ветке `main` стоит `version = "0.3.0"`, `rust-version = "1.93"`, в changelog — «[0.3.0] (unreleased)».
- **Условие `releaseWhen` не выполнено, текст остаётся удержанным.**
- На будущее: в changelog от 2026-12-22 записано, что на AMD EPYC 7763, 9V74 и 9V45 сборка не укладывается в границу 1,10 относительно mimalloc на ряде нагрузок. Фразу «competitive with mimalloc» при выпуске надо сверить заново.
- Источники: https://crates.io/crates/sefer-alloc, https://github.com/PHPCraftdream/sefer-alloc

### D. Проверено и верно
1. **Крейты §C12/§C12a:** все существуют; последние версии и даты сверены через API crates.io, флаг архивации — через API GitHub. Архивированы только `chrono-tz` (A1), `dirs` и `directories` (A13).
2. `backoff`: последний релиз 0.4.0 (2021-12-14), замена на `backon` обоснована.
3. `sled`: стабильная 0.34.7 (2021), дальше только `1.0.0-alpha`; фразы README про beta и ручную миграцию на месте.
4. Tera: автоэкранирование для `.html`/`.htm`/`.xml`, `autoescape_on` существует, контекстного экранирования нет — так и в документации 2.x. Askama: `md`/`none`/`txt`/`yml`/пустое расширение не экранируются.
5. `quick-xml` ≥ 0.41.0, `lru` ≥ 0.18.2, `ammonia` ≥ 4.2.5 (≥ 4.1.9 для 4.1.x) — пороги совпадают с данными OSV.
6. `notify`: 9.0.1 (2026-12-19) не меняет описанного поведения `PollWatcher`, судя по changelog.
7. `jiff` вышел в 1.x (1.1.1, 2026-12-09), рекомендация только усилилась. В 1.1.0 и 1.1.1 исправлены паники и неверное округление в зональной арифметике, разумно брать ≥ 1.1.1.
8. `captrack` 0.1.1 (MSRV 1.85), `bench-scale-tool` 0.1.0 (MSRV 1.71) — как в тексте.
9. Аллокаторы: `mimalloc` 0.1.52 (по умолчанию mimalloc v3) и `tikv-jemallocator` 0.8.0 (2026-12-06, jemalloc 5.4.0) поддерживаются.
10. Инструменты: `proptest` 1.12.0, `insta` 1.49.0, `cargo-mutants` 27.1.0, `loom` 0.7.3 — активны. У `divan` последний релиз 2025-04-10; спека его не рекомендует, менять нечего.
11. **Цифры исследований, сверенные с текстом:** RustEvo² (56,1% / 32,5%); SafeTrans (18%, 30%, 19–22%); SafeGenBench (30,05 / 6,24 / 61,12 / 2,59%); криптографический Rust (23,3%, 41,3%, 57,1%, 3,6%); Rust-SWE-bench (43,7 + 32,6%, 21,2%, 28,6%, 34,9%); AkiraRust (75%, 100%, ~92%, pass rate по Miri); «Importing Phantoms» (Rust 24,74%, JavaScript 14,73%, Qwen 43,08%, Granite 42,86%); USENIX 2025 (19,7%, 5,2%, 21,7%, 58%).
12. **Отчёты:** Faros +242,7%; uproger.com (34 из 50, 7 из 23, 13/9/18 из 40, 80 тыс. строк, 40%); README проекта cJSON (14 CVE, ~1,7 млрд запусков, остаточные дефекты).
13. **Цитаты в §D1a и §E6:** Dan Luu («four identical bitstreams», 10 из 160, «half the time») и Max Woolf («34,500x», отключённый физический движок, сокращение эпох) подтверждены.

## Not verified

1. Lightrun (`sources.md:88`): страница отчёта не открылась. 43% подтверждают вторичные публикации и блог Lightrun; «zero … very confident» первоисточником **не подтверждено**.
2. USENIX 2025: разбивка 51/38/13% в прочитанных фрагментах не найдена. «Importing Phantoms»: Python 23,14% и CodeGemma 42,20% отдельно не увидены.
3. Статья о cJSON на сайте MDPI не открывалась, сверен только README.
4. Раздел «Documented incidents» (`sources.md:110-158`) не перепроверялся, он пересекается с #263.
5. Статьи из раздела B с пометкой «аннотация» целиком не читались.
6. API arXiv отвечал 429, список собран через поиск на сайте по «Rust LLM»; работы без этих слов в аннотации могли выпасть.
7. Не проверялись: подверженность `ignore::WalkBuilder` гонке из A3; статус крейтов из списка «deliberately excluded», кроме версий `hashring` и `deadpool`.
8. BeautifulRust (рост оценки у Codex CLI на 27 п.п.) — известно только по агрегатору новостей, первоисточник не найден. Не использовать.

## Next steps

1. Исправить A1 и A2 одной правкой: §C12, §A1, леджер.
2. Добавить пороги и версии из A3–A7.
3. Решить судьбу чисел загрузок (A9): дата снимка или пороги.
4. Добавить в леджер arXiv:2611.23839 и arXiv:2611.05590, перед этим прочитав их целиком.
5. Косметику A8, A10–A15 внести тем же заходом.
6. `sefer-alloc` не трогать до публикации 0.3.0.
7. Свести A4, A5 и A7 с результатом #263, чтобы не править дважды.
