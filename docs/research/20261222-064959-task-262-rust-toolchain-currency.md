# #262: Rust toolchain, язык, std, Cargo, Clippy — актуальность и корректность (2026-12-22)

Задача: #262. Дата проверки: 2026-12-22. Только чтение: код не менялся, сборки и тесты не запускались.

## Key points

1. **Стабильный Rust сегодня — 1.100.1** (2026-11-27). **Rust 1.101.0 назначен на 2026-12-24**, через два дня; его заметки уже лежат в `RELEASES.md` ветки master. До выхода это план, а не факт.
2. P1 не найдено. Есть две ошибки по существу (P2):
   - `skill/SKILL.md:556` приписывает Rust 1.100 изменение вывода `{:?}`. Вывод `{:?}` менялся в 1.98 и 1.99, а в 1.100 изменился только `str::escape_debug()`.
   - `skill/drop-and-raii.md:52` говорит, что `if let` в guard'е `match` не требует особой проверки порядка drop. По Reference временные значения такого guard'а живут до конца всей ветки, то есть лок держится всё тело.
3. Один пробел P2: §C10 советует `[workspace.dependencies]`, но не говорит, что `default-features = false` у члена workspace до Cargo 1.99 или вне edition 2024 может не действовать.
4. Остальное — P3: устаревшие снимки версий, новые линты, уточнения.
5. Проверенные даты стабилизации и уровни линтов в Version pins совпали с release notes (список ниже).

## Details

### Новости с сентября 2026

| Дата | Событие | Что важно для спеки |
|---|---|---|
| 2026-09-03 | Rust 1.98.1 | Ошибка генерации vtable; уже учтено |
| 2026-10-01 | Rust 1.99.0 | Переопределение `default-features` для workspace-зависимостей (edition 2024); инкрементальная сборка выключена в CI; изменено состояние исчерпанного `RangeInclusive`; устаревшие модули `std::i32` и подобные полностью deprecated; `unconditional_panic` ловит нулевой размер chunks/windows |
| 2026-10-15 | Rust 1.99.1 | FFI `bool` на x86_64; уже учтено |
| 2026-11-12 | Rust 1.100.0 | `!`, `Allocator`, `mem::DropGuard`, `[lints.cargo]` с `cargo::unused_dependencies`, `min-publish-age`, новая раскладка build-dir, Unicode 18 |
| 2026-11-27 | Rust 1.100.1 | Регрессия вывода типов с `Iterator`; ошибка компиляции, не тихий дефект |
| 2026-12-17 | rustup 1.29.4 | Постквантовый обмен ключами; правок не требует |
| 2026-12-18 | Анонс crates.io | С 2027-02-01 `GET /api/v1/crates/{name}` по умолчанию не отдаёт `versions`, а `/versions` всегда разбит на страницы (по 10) |
| 2026-12-24 (план) | Rust 1.101.0 | `let_underscore_drop_guard`, `profile.trim-paths`, `build.profile`, git CLI по умолчанию, `OUT_DIR` больше не протекает в `cargo run` |

Источники: <https://raw.githubusercontent.com/rust-lang/rust/master/RELEASES.md>, <https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html>, <https://blog.rust-lang.org/feed.xml>, <https://static.rust-lang.org/dist/channel-rust-stable.toml>.

### Находки P2

**F1. `skill/SKILL.md:556` — неверная версия и неверный механизм для `{:?}`.**
- Сказано: Rust 1.100 заставил `str::escape_debug` всегда экранировать grapheme extenders, "so a `{:?}` snapshot or golden string containing them changes with the toolchain bump".
- Верно: `impl Debug for str` экранировал их и раньше (`escape_grapheme_extended: true` есть уже в исходнике 1.85.0). PR #158303 описан так: "This matches the behavior of `impl Debug for str`". В 1.100 меняется вывод метода `str::escape_debug()`: раньше экранировался только extender в начале строки.
- Вывод `{:?}` реально менялся: в **1.98** ("More characters are escaped when printing strings and chars", #155527) и в **1.99** (U+FF9E и U+FF9F больше не экранируются, #158057). Unicode 18 в 1.100 тоже может изменить вывод для вновь назначенных символов: это мой вывод из проверки `is_assigned` в коде, примером не подтверждён.
- Источники: <https://github.com/rust-lang/rust/pull/158303>, <https://github.com/rust-lang/rust/pull/155527>, <https://github.com/rust-lang/rust/pull/158057>, `library/core/src/fmt/mod.rs` по тегам 1.85.0, 1.99.0, 1.100.0.
- Правка: "`{:?}` output of strings and chars is not stable across toolchains: Rust 1.98 escapes more characters (#155527) and 1.99 stopped escaping U+FF9E/U+FF9F (#158057), so a `{:?}` snapshot can change with the bump. Rust 1.100 changed only `str::escape_debug()`, which now escapes every grapheme extender, as `{:?}` already did."

**F2. `skill/drop-and-raii.md:52` — guard с `if let` удерживает временные значения всю ветку.**
- Сказано: у таких guard'ов нет опасности `if let … else`, "so no special drop-order review is needed there beyond normal guard-temporary scoping".
- Верно: Reference называет временной областью "The pattern-matching guard, if present, and body expression for a `match` arm", а в примере поясняет: "Pattern-matching guards' temporaries are dropped when leaving the arm's scope". Временные значения обычного булева guard'а, наоборот, уничтожаются сразу после вычисления условия.
- Следствие (вывод из правила, не запускалось): `Some(k) if let Some(v) = m.lock().unwrap().get(&k).copied() => { … }` держит `MutexGuard` всё тело ветки. Повторный `m.lock()` в теле — взаимоблокировка; `.await` в теле — случай §B2.
- Источник: <https://doc.rust-lang.org/reference/destructors.html#temporary-scopes>.
- Правка: заменить конец пункта на "these have no `else` arm, but temporaries of an `if let` guard live until the end of the arm **body** (a plain boolean guard's temporaries drop right after the condition), so a lock taken in the guard's scrutinee is held for the whole arm: bind the value in an inner block or before the `match`". Можно добавить признак в строку `skill/SKILL.md:403`.

**F3. `skill/deps-cargo-macros.md:48` (и пункт `:28`) — нет ловушки `default-features` при наследовании.**
- Сказано: объявлять общие зависимости в `[workspace.dependencies]` и наследовать через `dep.workspace = true`.
- Не сказано: `serde = { workspace = true, default-features = false }` отключает defaults только для пакета edition 2024 и только с Cargo 1.99. Cargo Book: "Before Rust 1.99, or in earlier editions, package-level `default-features = false` may be ignored or rejected unless the workspace dependency also disables default features". Для старых edition в заметках 1.99 указано, что настройка игнорируется с предупреждением.
- При MSRV 1.85 это затрагивает целевую аудиторию спеки.
- Источники: <https://doc.rust-lang.org/stable/cargo/reference/specifying-dependencies.html#inheriting-a-dependency-from-a-workspace>, <https://github.com/rust-lang/cargo/pull/17126>.
- Правка: добавить "Put `default-features = false` in `[workspace.dependencies]` and let members opt in; a member-level override works only for edition-2024 packages on Cargo ≥ 1.99. Verify with `cargo tree -e features`."

### Находки P3

**F4. `skill/drop-and-raii.md:28` — `let_underscore_drop_guard`, "milestone 1.101".** Верно на сегодня: PR влит 2026-11-04, уровень deny подтверждён в ветке beta. После 2026-12-24 заменить на "since Rust 1.101". <https://github.com/rust-lang/rust/pull/164414>

**F5. `skill/drop-and-raii.md:28`, `skill/SKILL.md:468` — `let _ = x` для уже существующей переменной.** Текст говорит, что значение уничтожается в конце инструкции. Это верно для выражения, создающего значение. Для переменной (`let _ = tx;`) шаблон `_` "does not copy, move, or borrow the value it matches", поэтому `tx` живёт дальше и канал не закрывается. Правка: одно предложение с этим различием; для освобождения — `drop(tx)`. <https://doc.rust-lang.org/reference/patterns.html#wildcard-pattern>

**F6. `skill/drop-and-raii.md` §B4 и `skill/SKILL.md:554` — не упомянут `std::mem::DropGuard`.** Стабилен с 1.100, выполняет замыкание на любом пути выхода с раскруткой стека, `DropGuard::dismiss` отменяет его. Это замена `scopeguard` из std. Правка: упомянуть в §B4 и добавить пин 1.100. <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

**F7. `skill/SKILL.md:526` — обзор Clippy кончается на 1.98.** Вышли 1.99 и 1.100. Из новых линтов к категориям спеки относится `block_scrutinee` (1.99, `suspicious`): срабатывает на edition 2021 и старше, когда scrutinee обёрнут в блок, — прямо §B4a. В 1.100 добавлены `option_zip_none` и `needless_nonzero_get`, к категориям не относятся. В разделах 1.99 и 1.100 changelog нет смены групп; `await_holding_lock` (`suspicious`), `unwrap_used` (`restriction`) и `cast_possible_truncation` (`pedantic`) проверены по тегу rust-1.100.0. Правка: расширить диапазон до 1.93–1.100 и добавить `block_scrutinee`. <https://github.com/rust-lang/rust-clippy/blob/master/CHANGELOG.md>

**F8. `skill/async-machinery.md:27` — "stabilization of `dyn`-compatible RPITIT is an in-flight RFC".** Суть верна: Reference по-прежнему исключает `async fn` и `-> impl Trait` из dyn-совместимых методов. Но открытого RFC я не нашёл. Есть эксперимент под `#![feature(async_fn_in_dyn_trait)]`, в трекинг-issue #133119 пункт "Accept an RFC" не отмечен. Правка: "is a nightly experiment (`async_fn_in_dyn_trait`, rust-lang/rust#133119) with no accepted RFC yet". Файл в зоне #264, правку согласовать. <https://github.com/rust-lang/rust/issues/133119>

**F9. `skill/drop-and-raii.md:51` — "tracked in an open rust-lang/rust issue" без номера.** Похоже, это #155010 (открыт): миграционные линты молчат на `if let Some(_x) = {SignificantDrop{}.take()} { … }` в хвосте функции. Пример автора issue — на 1.94.1. Правка: указать номер в тексте и в леджере. <https://github.com/rust-lang/rust/issues/155010>

**F10. `skill/drop-and-raii.md:46` (§B4a) — области временных значений меняет и сам компилятор, не только edition.** 1.91: временные из `pin!`, `format_args!`, `write!`, `writeln!` в scrutinee `if let` (edition 2024). 1.92: аргументы непродлеваемых `pin!` и форматирующих макросов (#145838). 1.98: отдельная область в `assert_eq!`/`assert_ne!` (#155739). Правка: одна строка "re-check on a toolchain bump too". Меняет ли это поведение молча в реальном коде, не проверял. Источник — `RELEASES.md`.

**F11. `skill/deps-cargo-macros.md:52` — снимок версий rustls на 2026-11-15 устарел.** Сейчас последний стабильный — 0.23.49 (2026-12-11), предрелиз — 0.24.0-dev.4 (2026-12-18); 0.24 не вышел, вывод абзаца верен. Правка: обновить числа или убрать их, оставив "0.24 is still pre-release". <https://index.crates.io/ru/st/rustls>

**F12. `skill/data-text-iter-cost.md:35` (§B29) — два дополнения.**
- С Rust 1.99 `unconditional_panic` ловит вызовы chunks/windows с размером, про который компилятор знает, что он ноль; размер из конфигурации он не увидит. <https://github.com/rust-lang/rust/pull/153563>
- `start()`/`end()` у `RangeInclusive` после полного обхода не определены, и в 1.99 фактические значения изменились (#155114). Код, который читает границы после цикла, может молча изменить результат. Правка: сохранять границы до обхода.

**F13. `skill/deps-cargo-macros.md` §C7 — можно упомянуть `[lints.cargo]`.** С 1.100 Cargo сам сообщает о неиспользуемых зависимостях (`cargo::unused_dependencies`, warn). Ограничение из анонса: предупреждение появляется, только когда собираются все цели, которые могут использовать запись, а для dev-dependencies его нет. <https://doc.rust-lang.org/stable/cargo/reference/lints.html>

**F14. Методика проверок репозитория.** Отчёты в `docs/reviews/` опираются на `crates.io/api/v1/crates/<name>`. С 2027-02-01 список версий там будет `null`; для версий, `yanked` и даты публикации брать sparse index. Правок в `skill/` не требует. <https://blog.rust-lang.org/2026/12/18/crates-io-api-crate-versions/>

### Проверено и верно

- **Стабилизации по `RELEASES.md`:** `new_uninit_slice` и `&raw` 1.82; `Vec::into_raw_parts` и `unchecked_shl/shr/neg` 1.93; `LazyLock` 1.80; strict provenance 1.84; беззнаковый `midpoint` 1.85; `File::lock` 1.89; `floor_char_boundary` и `strict_*` 1.91; `SystemTime::checked_sub` на Windows и `CARGO_BIN_EXE_*` во время выполнения 1.94; `if let` guards, `cfg_select!`, `bool: TryFrom` 1.95; `assert_matches!` 1.96; `build.warnings` 1.97; `NumBuffer`, `format_into`, `algebraic_*` 1.98; ядро `Allocator` 1.100.
- **Линты rustc:** `dangerous_implicit_autorefs` 1.88/1.89; `invalid_null_arguments` 1.88; `mismatched_lifetime_syntaxes` 1.89; `dangling_pointers_from_locals` и `integer_to_ptr_transmutes` 1.91; линты never type — deny в 1.92; `deref_nullptr` deny и `function_casts_as_integer` в 1.93; `c_void_returns` и `*_runtime_symbol_definitions` в 1.98.
- **Clippy:** все линты и смены групп из `SKILL.md:526` есть в changelog; `await_holding_lock` — `pedantic` в 1.60 и `suspicious` в 1.61; `redundant_clone`, `needless_collect`, `debug_assert_with_mut_call` — `nursery`; `arithmetic_side_effects` — `restriction`; `not_unsafe_ptr_arg_deref` — `correctness`.
- **never type:** fallback `!` на всех edition с 1.100; цитата "should largely be unnoticeable…" совпадает с анонсом.
- **Порядок `Ord`:** `derive(PartialOrd)` в 1.98 (#155598) и `Iterator::{min,max}` в 1.100 (#160203).
- **Cargo:** ключи, значения по умолчанию и оба пробела `min-publish-age`; `cargo install` берёт lockfile из пакета; `rerun-if-*`; цитата про target-specific features; выбор пакетов в `cargo test`.
- **Drop:** статики не уничтожаются; порядок для захваченных замыканием переменных не определён; правила edition 2024 для `if let` и хвостовых выражений; автоправка в `match`; `let_underscore_lock` в rustc покрывает только три типа std.
- **API и coherence:** условия dyn-совместимости; правило `Box<T>` для fundamental types; #120146 открыт; линты `trait_method_added` и `trait_no_longer_dyn_compatible` есть в cargo-semver-checks; `--mutually-exclusive-features` в cargo-hack.
- **Числа, время, коллекции:** оговорки об `algebraic_*`; у `Instant` нет `saturating_add`; `saturating_*` у `SystemTime` пока unstable; обход `HashMap` за O(capacity).

## Not verified

- Rust 1.101.0 ещё не вышел: дата и состав взяты из `RELEASES.md` и могут измениться.
- Ничего не компилировалось. Пример в F2 выведен из Reference, F1 — из исходников и описаний PR.
- Rust 1.100 точнее захватывает переменные `if let` в замыканиях (#154210). Заметки обещают возможные ошибки компиляции; меняется ли молча момент drop у `move`-замыканий, не проверял.
- Отсутствие RFC по dyn async (F8) — результат поиска по репозиторию rfcs, не доказательство.
- Не сверялись: пины 1.78 и 1.80 о debug-проверках std (их леджер уже помечает), наблюдения спеки на 1.97 и 1.98, драйверы БД в §B4, `captrack`, сравнения хешеров и конкурентных map.
- Новых advisory по std и Cargo после 2026-05-25 в GitHub advisories репозиториев rust и cargo не увидел; полная проверка — задача #263.

## Next steps

1. Исправить F1 и F2 — это неверные утверждения.
2. Добавить F3 в §C10.
3. Одним проходом внести F5–F12; F8 согласовать с #264.
4. После 2026-12-24 перечитать финальные заметки 1.101.0, затем обновить F4 и решить, нужны ли `trim-paths` и смена git-бэкенда Cargo.
5. Внести в `skill/references/sources.md` источники принятых правок и пересобрать зеркало.
