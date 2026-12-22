# #264: async-экосистема и конкурентность, новости, актуальность и корректность (2026-12-22)

Задача: #264. Дата проверки: 2026-12-22. Метод: чтение шести файлов сферы, changelog и исходников по тегам релизов (tokio 1.53.4 / 1.54.1 / 1.54.2 / 1.55.0, futures 0.3.34, std 1.100.1 и master, parking_lot master, dashmap 6.2.1, tracing v0.1.x), docs.rs, GitHub issues/PR. Ничего не компилировалось и не запускалось.

## Key points

1. **P1.** С tokio 1.54.0 `tokio::sync::Mutex::lock()` может вернуть `Pending`, уже удерживая permit, даже без конкуренции. Код с `FuturesUnordered`, тело цикла которого берёт тот же мьютекс, виснет навсегда. Мейнтейнеры закрыли отчёт как «working as intended» (tokio#8772, PR#8773); поведение сохраняется в 1.54.2, 1.55.0 и master. Спека советует `>= 1.54.1`, но об этом не говорит.
2. **P2.** `Atomic*::fetch_update` помечен deprecated с Rust 1.99.0 (переименован в `try_update`, стабилен с 1.95). Спека рекомендует старое имя в трёх местах.
3. **P2.** Условие «когда `futures::executor::block_on` внутри tokio безопасен» неполное: он виснет и на свободном `RwLock`/`Mutex`, если исчерпан кооперативный бюджет задачи.
4. **P2.** `block_in_place` паникует ещё и внутри `LocalSet`, даже на multi-thread runtime.
5. **P2.** Исправление hyper#4018 вышло в hyper 1.11.0, а второй баг потери flush (регрессия 1.10.0) исправлен в 1.11.1. Спека пишет, что версия неизвестна.
6. **P2, пробелы.** Guard от `Span::enter()` через `.await`; `flush` для `tokio::fs::File` и продолжение `tokio::fs`-операций после отмены; `JoinSet` при drop отменяет задачи (обратно `JoinHandle`); зависание «close и дочитать до `None`» на bounded `mpsc` до tokio 1.55.0.
7. Большинство проверенных утверждений о cancel safety, `Notify`, `select!`, `spawn_blocking`, каналах и AtomicWaker верны и в tokio 1.55.0.

## Details

### A. Новости (сентябрь — декабрь 2026), первоисточник прочитан

| Дата | Релиз | Что важно для спеки |
|---|---|---|
| 2026-10-03 | tokio 1.53.2 | Серия исправлений «waker будится/дропается под внутренней блокировкой» (`JoinSet`, таймер, broadcast), переполнение индекса mpsc |
| 2026-10-13 | tokio 1.53.3 | Депрекация `AsyncFd::new` (уже в спеке) |
| 2026-10-19 / 21 | tokio 1.54.0 (yanked) / 1.54.1 | #8371 меняет порядок «permit, затем бюджет» (находка 1); стабилизирован `runtime::worker_index()`; `Semaphore::blocking_acquire`; раздел Cancellation в документации `tokio::fs` |
| 2026-12-11 | tokio 1.54.2, 1.53.4, 1.51.7 | Обработка паникующих waker'ов (changelog 1.54.2 и 1.53.4; для 1.51.7 видел только дату в индексе) |
| 2026-12-20 | tokio 1.55.0 | `full` больше не включает `parking_lot`; с этой фичей MSRV 1.95; `#[cfg]` на ветках `select!`; исправлена утечка permit при `Semaphore::close`; `UnboundedReceiver::len` учитывает отправки «в пути»; документировано, что `block_in_place` паникует в `LocalSet` |
| 2026-10-09 | tokio-util 0.7.20 | Исправления `DelayQueue`, `StreamReader`, `CancellationToken` будит потомков вне блокировок |
| 2026-10-06 / 11-23 / 12-07 | hyper 1.12.0 / 1.13.0 / 1.13.1 | 1.13.0: слив запросов в полёте перед остановкой диспетчера (#4222); 1.13.1: порядок записи при 100 Continue |
| 2026-10-21 | parking_lot 0.13.0 | Убрана автоматическая eventual fairness; recursive read вынесен в `RecursiveRwLock`; MSRV 1.95 |
| 2026-11-07 (crates.io: 11-08) | loom 0.7.3 | `try_update`/`update` у атомиков, MSRV 1.73 |
| 2026-09-05 | crossbeam-channel 0.5.17, -utils 0.8.23, -epoch 0.9.21 | channel: исправлен UB при утечке `SelectedOperation` |
| 2026-12-11 / 14 | tracing-attributes 0.1.32, tracing 0.1.45, tracing-subscriber 0.3.24 | 0.1.32: можно отключить ANSI-санитизацию; tracing советует настроить `await-holding-invalid-types` |
| 2026-09-08 | reqwest 0.13.5 | На утверждения спеки не влияет |

- Без релизов с сентября: axum 0.8.9 (апрель), tower 0.5.3, futures 0.3.34 (август), async-trait 0.1.92 (август), trait-variant 0.1.3 (июль). Версия axum с breaking-изменениями пока в разделе Unreleased.
- dashmap: на GitHub есть тег v6.2.2 от 2026-10-21, но последняя 6.x в индексе crates.io, которую я видел, 6.2.1.
- RFC 4019 (открыт 2026-10-19, не принят): строгий контракт `Future`, запрещающий «snoozing», то есть переставать опрашивать начатый future. https://github.com/rust-lang/rfcs/pull/4019

Источники: https://github.com/tokio-rs/tokio/blob/master/tokio/CHANGELOG.md , https://github.com/tokio-rs/tokio/blob/master/tokio-util/CHANGELOG.md , https://github.com/hyperium/hyper/blob/master/CHANGELOG.md , https://github.com/Amanieu/parking_lot/blob/master/CHANGELOG.md , https://github.com/tokio-rs/loom/blob/master/CHANGELOG.md , https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-channel/CHANGELOG.md , https://github.com/tokio-rs/tracing/releases ; даты публикации из https://index.crates.io .

**Публичные разборы (все про futurelock, годятся в леджер к §B23):**
- krabka-client-rs PR#205 (2026-10-25): producer останавливался навсегда; запросы в `FuturesUnordered` и цикл отправки брали один `tokio::sync::Mutex`; исправлено переходом на `std::sync::Mutex`. https://github.com/krabka-io/krabka-client-rs/pull/205
- mezmo/aura#896 (2026-11-10): тело цикла слива `FuturesUnordered` ждёт мьютекс, который держит неопрашиваемый worker. https://github.com/mezmo/aura/issues/896
- dashpay/platform PR#5949 (ноябрь 2026): переход на tokio 1.54.1 вскрыл зависания; тест висел до 90-минутного таймаута CI. https://github.com/dashpay/platform/pull/5949
- e6data, «Deadlocking a Tokio Mutex without Holding a Lock»: обёртка перестала опрашивать внутренний future, и permit достался ему навсегда. Дата неясна: подпись 2026-03-23, метаданные 2026-11-12. https://e6data.com/blog/deadlocking-tokio-mutex-without-holding-lock

### B. Находки

**1. [P1] Futurelock стал воспроизводиться без внешней конкуренции начиная с tokio 1.54.0**
- Где: `skill/async-locks-cancel.md:193`; связано с `skill/concurrency-channels.md:23`, `skill/SKILL.md:479`, `skill/SKILL.md:533`.
- Сказано: зависание наступает, когда освобождённый lock/permit достаётся припаркованному future; «Tests pass, because the hang needs the parked future to reach the head of the wait queue». Пин: `>= 1.54.1`.
- Верно: с 1.54.0 (#8371) `Acquire::poll` сначала берёт permit, потом проверяет бюджет. При исчерпанном бюджете `lock()` возвращает `Pending`, уже владея permit. Сверено по `batch_semaphore.rs`: в 1.53.4 проверка бюджета идёт первой, в 1.54.1, 1.54.2, 1.55.0 и master второй. В репродукции из issue 50 futures проходят, примерно с 200 зависает всегда, на обоих видах runtime. Мейнтейнер указал, что тот же код мог зависать и раньше, если lock на миг берёт другая задача.
- URL: https://github.com/tokio-rs/tokio/issues/8772 , https://github.com/tokio-rs/tokio/pull/8773#issuecomment-6773220889 , https://github.com/tokio-rs/tokio/pull/8371
- Правка (в конец пункта Futurelock): «Since tokio 1.54.0 an uncontended `Mutex::lock()` can return `Pending` while already holding the permit (the task's coop budget ran out), so a `FuturesUnordered` whose members lock a mutex that the loop body also locks hangs without any other task involved; tokio closed the report as intended (tokio#8772). For data never held across `.await` use `std::sync::Mutex`; otherwise move the members to a `JoinSet`.» В `SKILL.md:533` добавить, что 1.54+ вскрывает скрытые futurelock'и и перед обновлением нужно проверить циклы слива `FuturesUnordered`/`buffered`.
- Вывод по коду, не из документации: тот же `Acquire` используют `Semaphore`, `RwLock` и bounded `mpsc` (`send`/`reserve`), поэтому эффект должен касаться и их. Отдельной репродукции не видел.

**2. [P2] `fetch_update` устарел**
- Где: `skill/concurrency-races.md:40`, `:41`; также `skill/data-numeric-time.md:18` (вне моих файлов).
- Верно: `#[deprecated(since = "1.99.0", note = "renamed to `try_update` for consistency")]` у атомиков; `try_update` и `update` стабильны с 1.95.0. На свежем toolchain с `-D warnings` совет спеки ломает сборку. MSRV-порог спеки 1.85, поэтому старое имя нужно оставить как вариант.
- URL: https://github.com/rust-lang/rust/blob/1.100.1/library/core/src/sync/atomic.rs , https://github.com/rust-lang/rust/blob/master/RELEASES.md (1.95.0)
- Правка: «`try_update` (stable since 1.95; on an older MSRV the same method is `fetch_update`, deprecated since 1.99)».

**3. [P2] `futures::executor::block_on` внутри задачи tokio: пропущен кооперативный бюджет**
- Где: `skill/async-machinery.md:67` (это не известный дубль из §B22).
- Сказано: на multi-thread обычно завершается; на `current_thread` виснет, «unless the awaited future can complete without needing the parked reactor … depends on no tokio-driven I/O/timer».
- Верно: при нулевом бюджете любой примитив tokio, включая свободный `RwLock`, возвращает `Pending`, а пробуждение откладывается через `context::defer` до возврата управления планировщику. `block_on` паркует именно этот поток, поэтому пробуждения не будет ни на одном flavor. Подтверждено кодом `coop::poll_proceed` / `register_waker`; есть полевой случай с тестом.
- URL: https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/task/coop/mod.rs , https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/runtime/context.rs , https://dev.to/cspinetta/a-deadlock-on-an-uncontended-tokio-rwlock-caused-by-futuresexecutorblockon-490i
- Правка: «…and even a lock nobody holds can hang it on any flavor: once the task's coop budget is spent, every tokio primitive returns `Pending` and defers its wakeup to the scheduler this thread is blocking.»

**4. [P2] `block_in_place` и `LocalSet`**
- Где: `skill/async-machinery.md:71`.
- Сказано: паника на current-thread runtime; `block_in_place(|| Handle::current().block_on(..))` допустим на multi-thread.
- Верно: «This function panics if called from a `current_thread` runtime or from within a `LocalSet`» (уточнено в 1.55.0, #8701; автор PR встретил панику на multi-thread runtime).
- URL: https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/task/blocking.rs , https://github.com/tokio-rs/tokio/pull/8701
- Правка: добавить «or inside a `LocalSet`, even on a multi-thread runtime» к условию паники и к исключению с `Handle::block_on`.

**5. [P2] Версии hyper для потери flush**
- Где: `skill/async-machinery.md:55`, `skill/references/sources.md:410` («names no fixed hyper release, so the spec pins none»), строка `skill/SKILL.md:464`.
- Верно: коммит #4018 входит в v1.11.0 (2026-07-20) и отсутствует в 1.10.1 (проверено сравнением тегов). Отдельно #4143: регрессия 1.10.0, терминатор chunked-тела остаётся в буфере и клиент ждёт конца сообщения; исправлено в 1.11.1.
- URL: https://github.com/hyperium/hyper/blob/master/CHANGELOG.md , https://github.com/hyperium/hyper/pull/4143
- Правка: «fixed in hyper 1.11.0; a second lost-flush bug introduced in 1.10.0 is fixed in 1.11.1, so require `hyper >= 1.11.1`»; обновить леджер и Version pins.

**6. [P2, пробел] Guard `Span::enter()` через `.await`**
- Где: §C9, `skill/async-tasks-blocking.md:107–114`. Поиск по `skill/` такого запрета не нашёл; единственный пример `span.enter()` (строка 122) синхронный и правильный.
- Верно: документация tracing предупреждает, что guard через `.await` даёт неверные трассы: другая задача выполняется, оставаясь внутри этого span.
- URL: https://github.com/tokio-rs/tracing/blob/v0.1.x/tracing/src/span.rs (раздел «In Asynchronous Code»)
- Правка: новый BANNED: «`let _guard = span.enter();` held across an `.await`: use `.instrument(span)` for the future or `span.in_scope(|| …)` for a synchronous section».

**7. [P2, пробел] `tokio::fs::File`: flush и отмена**
- Где: `skill/async-machinery.md:60` (только `BufWriter`), `skill/async-tasks-blocking.md:44` (замена `std::fs` на `tokio::fs`).
- Верно: (а) у `tokio::fs::File` «calls to `write` will return before the write has finished, and `flush` will wait for the write to finish»; ошибка записи сохраняется и возвращается следующей операцией, поэтому drop без flush может её скрыть (вывод по полю `last_write_err`). (б) отмена future из `tokio::fs` не останавливает операцию: отменённый `write()` после первого poll всё равно запишет данные.
- URL: https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/fs/mod.rs (разделы Cancellation и Using `File`)
- Правка: добавить оба факта; для (б) сослаться на пункт о `timeout` и `spawn_blocking` (`async-tasks-blocking.md:49`).

**8. [P2] «close, затем recv до `None`» может не завершиться до tokio 1.55.0**
- Где: `skill/async-machinery.md:83` (образец `mpsc::Receiver`).
- Верно: образец соответствует документации, но в bounded `mpsc` была гонка `close()` с повторным опросом стоящего в очереди `reserve()`/`send()`: permit терялся, и `recv()` не возвращал `None`, пока жив `Sender`. Найдено loom-тестом, частота в проде неизвестна. Исправлено в 1.55.0 (#8935).
- URL: https://github.com/tokio-rs/tokio/issues/8934 , https://github.com/tokio-rs/tokio/pull/8935
- Правка: короткая оговорка «on tokio < 1.55.0 bound the drain with a timeout (tokio#8934)».

**9. [P2, пробел] `JoinSet` при drop отменяет задачи**
- Где: `skill/async-tasks-blocking.md:71`, `:73`, `:78`; `skill/async-locks-cancel.md:193`.
- Верно: «When the `JoinSet` is dropped, all tasks in the `JoinSet` are immediately aborted», то есть обратно `JoinHandle`. Спека трижды советует `JoinSet` и не предупреждает, что ранний `?` оборвёт все задачи.
- URL: https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/task/join_set.rs
- Правка: «Unlike a dropped `JoinHandle`, a dropped `JoinSet` aborts every task in it: drain with `join_next()` when the work must finish, or call `detach_all()`».

**10. [P3] `biased;`**
- Где: `skill/async-machinery.md:103`, `:109`.
- Сказано: случайный порядок «surfaces as occasional starvation under load». По документации он, наоборот, «provides some level of fairness»; проблема в отсутствии приоритета. Голодание создаёт `biased;`, если первой стоит всегда готовая ветка.
- URL: https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/macros/select.rs (Fairness)
- Правка: заменить формулировку и добавить «under `biased;` put the rarely-ready arm first; an always-ready arm above it starves the rest».

**11. [P3] WASM**
- Где: `skill/async-machinery.md:118`.
- Сказано: любая фича вне пяти не компилируется; `tokio::net` с `tokio_unstable` на `wasm32-wasip1`/`wasm32-wasi`.
- Верно для 1.55.0: `wasm32-unknown-emscripten` исключён из этого запрета (поддержаны `fs`, `io-std`, `net`, `test-util`, а с `-pthread` и `rt-multi-thread`); `tokio::net` под `tokio_unstable` есть на wasip1, wasip2 и wasip3, а ограничение на создание сокетов только у wasip1.
- URL: https://github.com/tokio-rs/tokio/blob/tokio-1.55.0/tokio/src/lib.rs (WASM support)

**12. [P3] Неточная цитата про oneshot**
- Где: `skill/async-tasks-blocking.md:22`, цитата «the receiver is not interested in the value».
- Верно: в `oneshot.rs` 1.38.0, 1.53.1 и 1.55.0 её нет. Ближайший текст в руководстве: «This indicates the receiver is no longer interested in the response».
- URL: https://tokio.rs/tokio/tutorial/channels
- Правка: заменить цитату и указать руководство.

**13. [P3] Метрика длины очереди**
- Где: `skill/concurrency-channels.md:35`. До 1.55.0 `UnboundedReceiver::{len, is_empty, try_recv}` не учитывали уже принятые, но ещё публикуемые отправки. Для метрики роста это не важно; для решения «очередь пуста, можно завершаться» важно. https://github.com/tokio-rs/tokio/pull/8654

**14. [P3] Дополнить список cancel safety**
- Где: `skill/async-locks-cancel.md:142–145`. По документации 1.55.0: `read_line` не cancel-safe и теряет данные; `read_u16` и более широкие `read_*` не cancel-safe (`read_u8`/`read_i8` безопасны); `read_until` можно продолжить с тем же `buf`; `flush`, `fill_buf`, `read_buf` cancel-safe.
- URL: https://docs.rs/tokio/1.55.0/tokio/io/trait.AsyncBufReadExt.html , https://docs.rs/tokio/1.55.0/tokio/io/trait.AsyncReadExt.html

**15. [P3] parking_lot 0.13**
- Где: `skill/concurrency-locks-state.md:43`, `:53`, `:84`. Модуль и фича `deadlock_detection` на месте. Документация добавляет: отчёт разрушающий («remain blocked permanently»), ожидания с дедлайном не сообщаются. Для `:84`: `parking_lot::RwLock` при ждущем писателе тоже может зависнуть на рекурсивном чтении; в 0.13 для этого есть `RecursiveRwLock`.
- URL: https://github.com/Amanieu/parking_lot/blob/master/src/deadlock.rs , https://github.com/Amanieu/parking_lot/blob/master/src/rwlock.rs

**16. [P3] Линт для guard'ов DashMap**
- Где: `skill/async-locks-cancel.md:17`, `:30`. `await_holding_lock` их не ловит, но `clippy::await_holding_invalid_type` (группа `suspicious`) проверяет типы, перечисленные в `clippy.toml` (`await-holding-invalid-types`). Туда можно внести guard'ы DashMap и scc и `tracing::span::Entered`.
- URL: https://github.com/rust-lang/rust-clippy/blob/master/clippy_lints/src/await_holding_invalid.rs , https://github.com/tokio-rs/tracing/pull/3463

**17. [P3] `available_parallelism()` и лимит контейнера**
- Где: `skill/async-tasks-blocking.md:50`. Оговорка: если квота задана выше cgroup namespace контейнера (ECS на EC2), функция её не видит и возвращает число CPU хоста; помогает `TOKIO_WORKER_THREADS`. https://github.com/tokio-rs/tokio/issues/8607

**18. [P3] Текст паники вложенного `block_on`**
- Где: `skill/async-machinery.md:66`. Цитата точна для 1.53.4; с 1.54.0 после неё добавлен совет про `.await` (#8501). Правка не обязательна, но сравнение полного текста сломается.

**19. [P3] `Notify`**
- Где: `skill/async-machinery.md:88`. «Simply creating … does not arm it» верно для `notify_one()`. Для `notify_waiters()` созданный future получает пробуждение и без `enable()`; это сказано ниже, в строке 102. Достаточно добавить «for `notify_one()`».

### C. Проверено и верно (tokio 1.55.0, если не указано иное)

- `read`, `write`, `write_buf` cancel-safe; `read_exact`, `read_to_end`, `read_to_string`, `write_all` нет; `write_all_buf` продвигает буфер. Для `io::copy` cancel safety по-прежнему не документирована.
- `mpsc::Sender::send` в `select!` теряет сообщение; отмена `reserve`, `lock`, `acquire` теряет место в очереди; критерий «drop and recreate» совпадает с документацией.
- Паника `select!` без `else`, когда все ветки выключены; случайный выбор первой ветки по умолчанию.
- Цикл `Notify` с `enable()` и `set()` совпадает с примером tokio; цитата про два одновременных `recv` верна.
- `block_in_place`: приостанавливает соседние ветки `join!`; документирован `Handle::current().block_on` внутри него.
- `spawn_blocking`: abort не действует на запущенную задачу; пул 512, очередь без backpressure; длительные циклы лучше на отдельном потоке.
- `yield_now` и `consume_budget`: гарантии и путь `task::coop` верны.
- `interval`: первый tick сразу, по умолчанию `Burst`. `watch`: начальное значение считается seen.
- `broadcast`: ёмкость округляется до степени двойки, 0 паникует; `mpsc::channel(0)` паникует; `blocking_send` паникует в async-контексте.
- `OnceCell`: цитата о повторном запуске после отмены или паники точна. `RwLock` в tokio write-preferring.
- `kill_on_drop` = false, зомби собираются best-effort, `process_group` доступен на Unix.
- API `JoinSet`: перечисленные методы, `Extend` и `FromIterator` есть, `Stream` нет.
- `tokio::io::BufWriter` теряет буфер при drop.
- `AtomicWaker` (futures 0.3.34): «register before checking»; порядок регистрации Waker в §B15b верен. `futures::executor::block_on` действительно использует `enter().expect(..)`.
- `#[instrument(ret)]` без `err` записывает всё возвращаемое значение, включая `Err` (`expand.rs`, ветка v0.1.x).
- std: `clear_poison` стабилен с 1.77; poison не гарантия для `unsafe`; политика `RwLock` зависит от ОС; `std::sync::nonpoison` ещё нестабилен.
- dashmap 6.2.1: типы guard'ов и `try_entry -> Option<Entry>`. scc (docs.rs latest): `entry_*`, `get_*`, `begin_*`, `any_*`, `replace_*` и блокировка на bucket.
- `await_holding_lock` в группе `suspicious`.

## Not verified

1. Репродукцию tokio#8772 сам не запускал (запрет на сборку); опираюсь на issue, ответ мейнтейнера и чтение кода четырёх тегов и master.
2. Нижняя граница версий для tokio#8934 неизвестна; в issue указан master на базе 1.54.1.
3. Год поста на dev.to не указан (только «Feb 9»); дата статьи e6data противоречива.
4. Статус `dyn`-совместимости AFIT/RPITIT («in-flight RFC», `async-machinery.md:27`) первоисточником не подтвердил; tracking issue для return type notation открыт (rust-lang/rust#109417). Это ближе к теме #262.
5. Цифры ~30 % и ~50 % из полевого отчёта, инциденты PostHog, Cloudflare и Oxide RFD 609 заново не перечитывал.
6. Полного поиска по рассылкам и This Week in Rust не было: декабрьский выпуск поиск не нашёл. Официальных постмортемов компаний за ноябрь — декабрь 2026 не нашёл; найденное взято из issues и PR.
7. Группы `significant_drop_in_scrutinee` и `let_underscore_future` не проверил: запрос к списку линтов не дал данных.

## Next steps

1. Внести находку 1 (§B23 и Version pins): единственная P1.
2. Затем P2 с простыми правками: 2 (`try_update`), 4 (`LocalSet`), 5 (hyper), 9 (`JoinSet`).
3. P2 с новым текстом: 3 (coop-бюджет), 6 (`Span::enter`), 7 (`tokio::fs`), 8 (drain до 1.55.0). Находку 3 удобно править вместе с известной правкой `block_on` в §B22.
4. P3 одним проходом; в леджер добавить tokio#8772, PR#8773, krabka PR#205, aura#896, dashpay PR#5949.
5. Согласовать с #262 (`fetch_update`) и #263 (строки tokio в Version pins), чтобы не править одно место дважды.
