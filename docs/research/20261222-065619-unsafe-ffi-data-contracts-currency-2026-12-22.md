# Unsafe, FFI, ABI, модель памяти, контракты данных: новости и проверка актуальности (2026-12-22, задача #265)

Задача: #265. Дата проверки: 2026-12-22. Файлы: `skill/unsafe-core.md`, `skill/unsafe-ffi-abi.md`, `skill/unsafe-sync-memory.md`, `skill/data-contracts.md`, `skill/semantics-and-conformance.md`. Код проекта не менялся, сборки и тесты не запускались.

## Key points

1. Утверждений уровня P1 (правило толкает к UB или к небезопасному коду) не найдено.
2. Четыре неточности P2 в тексте: что именно ловят линты runtime-символов и с какой версии; «Miri reports all three»; `#[non_exhaustive]` в 1.95; «Miri не может вызвать нативный код».
3. Три пробела P2: в сфере FFI нет `extern "C-unwind"` и исключений C++; нет правила о времени жизни указателя, который C-библиотека освобождает при следующем вызове; нет запрета `transmute` между указателем и целым.
4. Главные новости: препринт BorrowSanitizer (2026-12-11, 124 новых случая UB), аудит FFI-обёрток Crustify (2026-11-24, 213 случаев UB), правки Reference о `extern static` (2026-12-01) и режиме округления (2026-11-10), Rust 1.101 (дата выпуска в RELEASES.md — 2026-12-24, на момент проверки не вышел).
5. «Still nightly-only» про `read_buf` остаётся верным: FCP стабилизации отменён 2026-08-11.

## Details

### 1. Неточности в тексте

**1.1. P2. `skill/unsafe-ffi-abi.md:19` (повтор в `skill/SKILL.md:525`)**
- Сказано: с Rust 1.98 deny-линт `invalid_runtime_symbol_definitions` ловит `#[no_mangle]`-определение, «that would override a runtime symbol such as `malloc`/`memcpy`».
- Верно: (а) в 1.98 список — только `memcpy`, `memmove`, `memset`, `memcmp`, `bcmp`, `strlen`; `malloc`, `realloc`, `free`, `open`, `read`, `write`, `close`, `exit` добавлены в **1.99**, на UNIX-подобных целях и только если подключён `std`. (б) Линт проверяет **сигнатуру**: он срабатывает, когда она существенно расходится с ожидаемой. Определение `malloc` с правильной сигнатурой по описанию PR не нарушение, хотя символ подменяется.
- Источники: https://github.com/rust-lang/rust/pull/155521, https://github.com/rust-lang/rust/pull/158522, https://github.com/rust-lang/rust/blob/master/RELEASES.md
- Правка: «From Rust 1.98 `invalid_runtime_symbol_definitions` (deny) rejects a definition of `memcpy`/`memmove`/`memset`/`memcmp`/`bcmp`/`strlen` whose signature is wrong, and `suspicious_…` (warn) a subtler mismatch; 1.99 adds `malloc`/`realloc`/`free`/`open`/`read`/`write`/`close`/`exit` on Unix-like targets with std. A definition with the correct signature still overrides the symbol silently». Так же поправить SKILL.md:525.

**1.2. P2. `skill/unsafe-core.md:28`**
- Сказано: ссылка на неинициализированное, невыровненное (`packed`) или алиасящееся поле — «Miri reports all three».
- Верно:
  - Неинициализированное: по умолчанию Miri не проверяет значение за ссылкой. Для этого есть `-Zmiri-recursive-validation`, «*highly experimental* flag that makes validity checking recurse *one level* below references». Создание `&mut (*p).field` над неинициализированной памятью без этого флага не диагностируется, тест под Miri остаётся зелёным.
  - `&mut packed.field`: это ошибка компиляции E0793, если выравнивание поля может быть больше выравнивания структуры. До Miri дело не доходит.
  - Алиасинг: Miri ловит его при нарушении выбранной модели.
- Reference требует, чтобы ссылка указывала на валидное значение, но с оговоркой «this … remains a subject of some debate». Запрет в спеке правильный, неверно только обещание про Miri.
- Источники: https://github.com/rust-lang/miri/blob/master/README.md, https://doc.rust-lang.org/error_codes/E0793.html, https://doc.rust-lang.org/nightly/reference/behavior-considered-undefined.html, https://github.com/rust-lang/unsafe-code-guidelines/issues/414 (открыт)
- Правка: «Miri reports the aliasing case; it does not report a reference to uninitialized memory unless run with `-Zmiri-recursive-validation`; a direct reference to an under-aligned packed field is compile error E0793».
- Ту же оговорку стоит добавить в `skill/unsafe-sync-memory.md:26` (`Read` в неинициализированный буфер): зелёный Miri не доказывает корректность.

**1.3. P2. `skill/unsafe-ffi-abi.md:34` (последняя скобка)**
- Сказано: Rust 1.95 изменил matching по `#[non_exhaustive]` enum, «so an out-of-range discriminant minted on the C side now surfaces at the match itself».
- Верно: release notes 1.95 говорят только, что match «now reads the discriminant, even if the enum has only one variant. This can cause closures to capture values that they previously wouldn't». Чтение неверного дискриминанта — UB, а не диагностика. PR 150681 мотивирован тем, что Miri раньше не видел UB в таких случаях. Фраза стоит в списке «validate-before-mint helpers» и читается как защита во время выполнения.
- Источники: https://github.com/rust-lang/rust/pull/150681, https://github.com/rust-lang/rust/blob/master/RELEASES.md
- Правка: оставить `bool::try_from`, вторую половину удалить или написать: «reading the discriminant makes the UB visible to Miri; it is not a run-time check».

**1.4. P2. `skill/unsafe-ffi-abi.md:38`**
- Сказано: Miri «cannot execute a real `extern "C"` call into a C library … unless a shim exists».
- Верно по умолчанию, но не полностью: есть `-Zmiri-native-lib=<path>` — экспериментальный флаг, только Unix, только целые и указатели в аргументах и результатах. Он «**unsound**»: Miri перестаёт отслеживать инициализацию и provenance общей с C памяти.
- Источник: https://github.com/rust-lang/miri/blob/master/README.md
- Правка: одно предложение про флаг и его пределы плюс ссылка на BorrowSanitizer (п. 3.1) как на экспериментальное средство для нарушений через границу языков. Рекомендация изолировать вызов за `cfg(miri)` остаётся.

**1.5. P3. `skill/unsafe-core.md:49`**
- Наблюдение сделано на `serde` 1.0.229; эта версия отозвана (yanked) 2026-12-08, текущая 1.0.230. Release notes причину не называют; в serde-rs/serde#3141 участник указывает на #3088 (рассинхрон `rust-version`). Advisory в RustSec для `serde` нет.
- Источники: https://crates.io/api/v1/crates/serde/1.0.229, https://github.com/serde-rs/serde/issues/3141, https://github.com/serde-rs/serde/releases/tag/v1.0.230
- Правка: пометить «1.0.229 (since yanked)» или повторить наблюдение на 1.0.230; то же в `skill/references/sources.md:397`. Тут же можно заменить частное наблюдение реальным случаем: RUSTSEC-2026-0651 (`pqcrypto-falcon`) — производный `Deserialize` принимает длину без проверки, верификатор читает за границей массива, `from_bytes` длину проверяет. https://rustsec.org/advisories/RUSTSEC-2026-0651.html

**1.6. P3. `skill/semantics-and-conformance.md:21`**
- `bincode` используется как основной пример формата, но здесь не сказано, что крейт не поддерживается (это есть только в `skill/deps-supply-chain.md:19`). RUSTSEC-2025-0141: разработка прекращена навсегда, `patched = []`. Версия 3.0.0 содержит только `compile_error!`, поэтому «обновиться до последней» ломает сборку.
- Источники: https://rustsec.org/advisories/RUSTSEC-2025-0141.html, https://crates.io/crates/bincode/3.0.0
- Правка: короткая ссылка «`bincode` is unmaintained (§A1); 3.0.0 is a tombstone that does not compile; persisted data still needs a decoder, so plan the migration».

**1.7. P3. `skill/unsafe-core.md:39`**
- «the strict-provenance lints … warn/reject it» — не сказано, что линты доступны только на nightly (feature `strict_provenance_lints`, tracking issue открыт). Стабильны только API (1.84).
- Источник: https://github.com/rust-lang/rust/issues/130351
- Правка: добавить «(nightly-only lints)».

### 2. Пробелы, которые стоит закрыть

**2.1. P2. `skill/unsafe-ffi-abi.md` — нет `extern "C-unwind"` и чужих исключений**
- `C-unwind` упомянут только в `skill/SKILL.md:543`. В сфере §B25 описана лишь паника Rust наружу.
- Reference: если чужая функция, объявленная с не-unwind ABI (`"C"`, `"system"`), выпускает исключение в Rust, это UB; прямой пример — исключение C++. Поймать чужое исключение через `catch_unwind` можно с одним из двух неуказанных исходов: abort или `Err` с непрозрачным типом. Паника из другого экземпляра `std` тоже считается чужим исключением.
- Источник: https://doc.rust-lang.org/nightly/reference/panic.html (раздел Unwinding across FFI boundaries)
- Правка: пункт BANNED «importing a C++ function that can throw as `extern "C"`»; REQUIRED — ловить исключение на стороне C++ (`noexcept`-обёртка, `cxx`) либо объявлять `extern "C-unwind"` и не рассчитывать на `catch_unwind` как на обработчик.
- Связанный факт: в 1.101 `extern "C"` и `extern "C-unwind"` объявлены взаимно ABI-совместимыми для указателей на функции; сам unwind через `"C"` остаётся UB. https://github.com/rust-lang/rust/pull/161904

**2.2. P2. `skill/unsafe-ffi-abi.md:36` — срок жизни заимствованного указателя**
- Правило требует записать, кто выделяет, кто освобождает и заимствован ли указатель. Не требует записать, **какой следующий вызов его инвалидирует**. Обёртка `fn get(&self) -> &str` при этом компилируется и даёт use-after-free из безопасного кода.
- Пример: `ssh2`, `Session::auth_methods` и `host_key` — следующий вызов освобождает буфер, на который указывает первый результат (issue открыт). Это Listing 1 в статье Crustify.
- Источники: https://github.com/alexcrichton/ssh2-rs/issues/378, https://arxiv.org/abs/2611.31813
- Обратное направление: RUSTSEC-2026-0413 (`rustls-ffi` 0.12.0–0.15.6) — Rust сохранил ссылку на буфер вызывающего после возврата. https://rustsec.org/advisories/RUSTSEC-2026-0413.html
- Правка: «record which later call frees or overwrites the returned pointer; if any `&self` call can, return an owned copy or take `&mut self`; an exported fn copies an input it keeps after return, or documents the lifetime».

**2.3. P2. `skill/unsafe-core.md:16,39` — `transmute` между указателем и целым**
- §B5 говорит о касте `as` и о strict provenance, но не о `transmute`. Общий критерий строки 16 (равный размер и валидное значение) на вид его разрешает.
- std: указатель → целое в `const` — UB, вне `const` «should be avoided»; целое → указатель «likely *not* equivalent to an `as` cast», и доступ к памяти ненулевого размера через такой указатель «is currently considered undefined behavior». Круговой `transmute` не сохраняет указатель.
- С 2026-11-18 открыто предложение объявить указатель → целое через `transmute` UB всегда; решения нет.
- Источники: https://doc.rust-lang.org/std/mem/fn.transmute.html, https://github.com/rust-lang/unsafe-code-guidelines/issues/630
- Правка: в BANNED добавить `transmute` (и чтение через union) между указателем и `usize`; вместо него `addr`/`expose_provenance`/`with_exposed_provenance`.

**2.4. P3. `extern static` (нет ни в одном файле `skill/`)**
- Reference с 2026-12-01: UB — объявить `extern static`, если реальный объект меньше, хуже выровнен, «less mutable than declared» или лежит по адресу 0. Больший размер теперь разрешён (кроме `raw-dylib`). Неизменяемый `static`, который C меняет после старта Rust-кода, — UB вне `UnsafeCell`.
- Источники: https://github.com/rust-lang/reference/pull/2334, https://doc.rust-lang.org/nightly/reference/items/external-blocks.html
- Правка: короткий пункт в §B25 рядом с проверкой раскладки `#[repr(C)]`.

**2.5. P3. Режим округления и исключения FPU**
- Reference с 2026-11-10: на hard-float целях Rust предполагает roundTiesToEven и выключенные исключения; чужой код обязан восстановить режим до возврата. Кандидат в §B25a (глобальное состояние библиотеки).
- Источник: https://github.com/rust-lang/reference/pull/2387

**2.6. P3. Определение C-variadic функций стабильно с 1.99**
- `unsafe extern "C" fn f(mut ap: ...)` и `VaList::next_arg::<T>()`. Число и типы аргументов компилятор не проверяет — это контракт вызывающего. В спеке темы нет.
- Источник: https://github.com/rust-lang/rust/pull/155697

**2.7. P3. Новые помощники**
- `raw_borrows_via_references` — линт 1.99, allow по умолчанию, прямо покрывает строку 28 `skill/unsafe-core.md`; можно включить в CI. https://github.com/rust-lang/rust/pull/138230
- `<*const T>::try_cast_aligned` — в списке стабилизаций 1.101, подходит к строке 14 `skill/unsafe-core.md`. Добавлять после выпуска 1.101.
- `Box::leak`: с 1.99 документация советует не возвращать `Box` из утёкшей ссылки («grey area»), а брать `Box::into_raw` или `into_non_null`. https://github.com/rust-lang/rust/pull/160323

**2.8. P3. Свежие примеры к существующим правилам (по желанию)**

| Правило | Advisory | Суть |
|---|---|---|
| `skill/unsafe-core.md:26`, доверие к `Ord` | RUSTSEC-2026-0409 `skiplist` (≥ 1.3.0) | непостоянный компаратор даёт use-after-free |
| `skill/unsafe-core.md:27`, надёжность через `Drop` | RUSTSEC-2026-0453 `surrealdb` (≥ 3.3.0) | утечка future `spawn_local`; дополняет `rio` 2020 года |
| `skill/unsafe-sync-memory.md` §B18 | RUSTSEC-2026-0619 `hipstr` | `Send` у типа со счётчиком ссылок в `Cell` |
| `skill/unsafe-ffi-abi.md:37`, size-query | RUSTSEC-2026-0486 `rustix` (≥ 1.1.6) | ответ на запрос размера принят за число записанных байт |
| `skill/unsafe-ffi-abi.md`, код возврата | RUSTSEC-2026-0657 `pqcrypto-mldsa` (исправления нет) | ошибка C проигнорирована, `set_len` открыл неинициализированную память |

Страницы: `https://rustsec.org/advisories/<ID>.html`; прочитаны в копии репозитория https://github.com/RustSec/advisory-db.

### 3. Новости с сентября 2026

1. **BorrowSanitizer**, arXiv:2612.19480, 2026-12-11, препринт. LLVM-санитайзер нарушений Tree Borrows, работает через границу Rust/C/C++. По аннотации: в 5,6 раза быстрее Miri, воспроизводит 96% нарушений Tree Borrows, найденных Miri, 124 новых случая UB (Hurl, CXX, Bun, привязки AWS LibCrypto). README: «still in early development». Авторы называют ложные срабатывания на неинструментированном коде. https://arxiv.org/abs/2612.19480, https://github.com/BorrowSanitizer/bsan
2. **CXX 1.0.204** (2026-10-10): исправлен межъязыковой aliasing UB в `rust::String::c_str`, найден BorrowSanitizer. Advisory в RustSec на него нет. https://github.com/dtolnay/cxx/issues/1762
3. **Crustify**, arXiv:2611.31813, 2026-11-24 (v2 11-26), препринт. 213 случаев UB, 33 неполных контракта, 23 расхождения в крейтах и 11 случаев UB в ядре Linux; исправлены 24 из 78 отправленных. https://arxiv.org/abs/2611.31813
4. **FerroLens**, arXiv:2612.15912, 2026-12-09, препринт. 391 ошибочный safety-комментарий и 26 ошибок надёжности в Rust-for-Linux. Поддерживает `skill/unsafe-core.md:29`: наличие `// SAFETY:` не доказательство. https://arxiv.org/abs/2612.15912
5. **rust-lang/rust#164250** (2026-10-13, открыт, P-high, I-unsound): требования времени жизни структуры обходятся ковариантным присваиванием поля. По оценке участника типовой команды, для эксплуатации нужен намеренно вредоносный `Drop`. Правок спеки не требует. https://github.com/rust-lang/rust/issues/164250
6. **Rust 1.101** (по RELEASES.md 2026-12-24): ABI-совместимость `C`/`C-unwind`; ZST с C ABI (`repr(C)` и массивы) больше не считаются совместимыми с другими ZST; `fn_addr_eq` почти ничего не гарантирует; `Vec::into_boxed_slice` на месте при `len == capacity`.
7. **Rust 1.100**: volatile-доступ к памяти вне абстрактной машины может вызвать trap; `aligned_fields_in_packed` — deny-линт вместо ошибки. **1.99**: к содержимому `UnsafeCell` можно обращаться без `get`; аллокации могут расти на месте, но не уменьшаться. **1.98**: `repr(transparent)` строже к «тривиальным» полям. Противоречий с текстом спеки нет.
8. **Крейты** (crates.io, 2026-12-22): serde 1.0.230, serde_json 1.0.157, postcard 1.2.0 (2.0.0-rc.5 от 2026-12-13), rkyv 0.8.18, borsh 1.9.0, prost 0.14.6, zerocopy 0.8.66, bytemuck 1.25.2, bindgen 0.73.2, cbindgen 0.29.4, cxx 1.0.206, pyo3 0.30.1.
   - **rkyv**: RUSTSEC-2026-0233/-0234/-0235 — проверенные API `access`/`from_bytes` на вредоносном архиве дают use-after-free или чтение за границей; нужен ≥ 0.8.17, ветка 0.7 upstream не поддерживается. Если rkyv получит строку в Version pins, минимум — 0.8.17.
   - **borsh 1.9.0**: коллекции элементов, которые всегда кодируются в ноль байт, теперь дают ошибку при записи и чтении; для старых данных это изменение поведения.
   - **prost 0.14.5**: исправлено packed-кодирование proto3-полей с опциями; после перегенерации байты меняются, golden-fixtures надо пересмотреть. https://github.com/tokio-rs/prost/pull/1399
   - **pyo3** ≥ 0.29.0 закрывает RUSTSEC-2026-0176 и -0177.

### 4. Проверено и верно

| Где | Что сверено |
|---|---|
| `skill/unsafe-core.md:16` | `*const ()` ↔ `fn()` непереносимо — std `transmute` |
| `skill/unsafe-core.md:24` | #158387 открыт; reference#2303 влит 2026-07-09; текущий Reference запрещает тег и поле union в одном образце |
| `skill/unsafe-core.md:26` | #155708 влит 2026-04-27, #156491 закрыт |
| `skill/unsafe-core.md:27,49,50,52` | RUSTSEC-2020-0021, -2026-0294, -2026-0293: версии и суть; цитата serde `try_from` |
| `skill/unsafe-core.md:40` | `UnsafeCell` не ослабляет уникальность `&mut` — Reference: «with no exceptions» |
| `skill/unsafe-ffi-abi.md:15` | `i128`/`u128` убраны из `improper_ctypes_definitions` в 1.89; `Box<T>` ABI-совместим с `*mut T` |
| `skill/unsafe-ffi-abi.md:16` | `Allocator`, `Box::new_in`, `Vec::new_in` стабильны с 1.100 |
| `skill/unsafe-ffi-abi.md:20` | цитата Reference Linkage дословна; #104707 открыт |
| `skill/unsafe-ffi-abi.md:25` | abort при двойном закрытии с 1.80 (PR 124210), только с проверками UB; версии RUSTSEC-2026-0386 |
| `skill/unsafe-ffi-abi.md:26,34,37` | RUSTSEC-2024-0377, -2026-0302, -2026-0286; `bool: TryFrom` в 1.95 |
| `skill/unsafe-sync-memory.md:13` | 2 MiB для потоков std (документация: Tier-1 платформы) |
| `skill/unsafe-sync-memory.md:19` | предел 128 и `disable_recursion_limit` в исходнике serde_json 1.0.157; версии исправлений advisory |
| `skill/unsafe-sync-memory.md:26` | `read_buf` нестабилен на master 2026-12-22; дату 2026-11-15 можно обновить |
| `skill/unsafe-sync-memory.md:77` | `FIXME: Audit…` в текущем rustc; edition guide показывает старое `TODO` |
| `skill/data-contracts.md:28,41` | документация `BTreeMap` и `sort`; PR 155598 в 1.98; `Iterator::{min,max}` в 1.100 |
| `skill/data-contracts.md:32,34,36` | цитаты foldhash, `JoinHandle`, regex `O(m * n^2)` |
| `skill/data-contracts.md:55,60` | serde#2214 открыт; `flatten` + `deny_unknown_fields` не поддержано; в `Content` на master после 1.0.230 по-прежнему нет `i128`/`u128` |
| `skill/data-contracts.md:69` | serde_json пишет NaN и inf как `null` |
| `skill/semantics-and-conformance.md:21` | bincode 2.0.1 `docs/spec.md`: `bool` 0/1 с ошибкой на прочем, массивы без длины, порядок полей |
| `skill/semantics-and-conformance.md:74,81,85` | `Read::read` и буфер 0 байт; cancel safety `read`/`read_exact`; RUSTSEC-2026-0304 |

## Not verified

- Пункт 1.2 выведен из README и тестов Miri; сам Miri не запускался (запрет на запуск).
- Причина отзыва `serde` 1.0.229: только комментарий участника, не автора крейта.
- Совпадает ли формат байт postcard 2.0-rc с 1.x — не проверено.
- Полные тексты трёх препринтов не прочитаны: аннотации и часть статей BorrowSanitizer и Crustify.
- Вторичные обзоры из поиска (pbxscience, windowsforum, safeguard.sh) не использованы как источник.
- Не перепроверялись: цитаты FORGE и Bun, CVE-2025-68260, исследование 40 блоков `unsafe`, CVE-2020-26235, наблюдения «observed on rustc/clippy», число символов staticlib, `clippy::not_unsafe_ptr_arg_deref`.
- Известные §B6 и §B16 не разбирались, как указано в задании.

## Next steps

1. Исправить четыре неточности P2 (1.1–1.4); 1.1 — сразу в двух файлах.
2. Добавить три правила P2 (2.1–2.3) и строки триггеров к ним в SKILL.md.
3. Внести записи в `skill/references/sources.md`: BorrowSanitizer, Crustify, FerroLens, PR 155521/158522, PR 150681, Reference #2334 и #2387.
4. Пункты P3 — по решению сопровождающего; 1.5–1.7 правятся одной фразой.
5. После выпуска 1.101 перечитать release notes и добавить `try_cast_aligned` и совместимость `C`/`C-unwind`.
