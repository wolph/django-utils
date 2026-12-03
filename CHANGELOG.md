# Changelog

## Unreleased

### Breaking

- Dropped support for Python 3.10, which reached end of life in October
  2026. Supported: Python 3.11-3.14, Django 4.2 / 5.2 / 6.0.

### Security

- The development lockfile pins `filelock` 4.3.1 for every supported
  Python. Its Python 3.10 resolution kept `filelock` 4.1.0, because the
  patched releases need Python 3.11. `filelock` is not a runtime dependency
  of `django_utils`.

### Changed

- Four `iscoroutinefunction` call sites in `auth`, `context` and
  `middleware` carry a `ty: ignore[deprecated]` comment. With Python 3.11
  as the lowest target ty reports asgiref's shim there, which Python 3.11
  still needs. Nothing changes at runtime.

## 4.1.3 (2026-10-28)

Maintenance release. The only edit under `django_utils` is an import alias
rename, nothing here alters runtime behaviour.

### Security

- The development lockfile pins `virtualenv` 21.14.13, `filelock` 4.2.4,
  `uv` 0.13.4 and `certifi` 2026.10.19, which close the October 2026
  advisories on those packages (the GHSA-394h-qwmc-48pf series and
  GHSA-cx6f-vjhg-g3cc for virtualenv, GHSA-v4x8-3wr5-3wq8 for filelock,
  GHSA-hq85-5cpj-mr62 for uv, PYSEC-2026-4320 for certifi). None of them is
  a runtime dependency of `django_utils`, so installs of the package were
  never exposed; only the test and tox environments were.
- `[tool.uv] exclude-newer-package` gives those four packages a shorter soak
  than the project-wide fourteen days. Dependabot's security job cannot
  lift the cutoff itself, which is why its last ten runs failed to open a
  fix.

### Changed

- The build backend requirement is now `uv_build>=0.11.0,<1` instead of
  `<0.12`. The upper bound only ever stopped other build frontends and
  distro packagers, who had to wait for a new release before they could
  build an sdist with the `uv` their platform ships (see portalocker
  PR #155). `uv` itself builds with its bundled backend regardless of the
  bound, and CI building with the current `uv` on every run is the guard.
- `import datetime` is spelled `import datetime as dt` in the debug template
  tag and the tests, the alias ruff 0.17 expects (ICN001), and ty 0.0.87 no
  longer reports the nested `class Meta` redeclarations in `base_models`,
  which pyright already ignored. Both tools resolve unpinned in CI, so the
  release workflow would have gone red on the lint and type-check jobs.

## 4.1.2 (2026-08-10)

Maintenance release. No library code changed; nothing here alters runtime
behaviour.

### Security

- The development lockfile pins `cryptography` 50.0.0, which fixes
  GHSA-g6cj-pr64-35w5 / CVE-2026-69247: PKCS#7 `EnvelopedData` decryption
  leaked a Bleichenbacher oracle through distinguishable errors and timing.
  `django_utils.crypto_fields` uses `Fernet`/`MultiFernet` only and never
  touches `pkcs7_decrypt_*`, so the vulnerable path was not reachable through
  this package. The published floor stays `cryptography>=42.0` -- installs of
  the `crypto` extra resolve to the newest release anyway, and pinning a
  ten-day-old version on every consumer buys them nothing here.
- `[tool.uv] exclude-newer-package` gives `cryptography` a seven-day soak
  instead of the project-wide fourteen, so a security release can enter the
  lockfile without waiting out the full quarantine.

### Changed

- Documentation, README and docstrings use plain ASCII punctuation throughout,
  with filler trimmed.

## 4.1.1 (2026-08-09)

### Added

- `JSONWidget` syntax-highlights as you type: keys, strings, numbers
  and `true`/`false`/`null` are colorized live via a dependency-free
  tokenizer in `json_widget.js`, painting a colored overlay on the still
  fully native `<textarea>`. Focus, caret, undo, paste and form
  submission stay unchanged, and it degrades to a plain textarea
  without JavaScript. Follows
  the admin's light, dark and auto themes.

### Fixed

- The `*Select2` admin filters (`AllValuesFieldListFilterSelect2`,
  `JSONFieldFilterSelect2`, ...) navigate again when an option is picked.
  select2 announces a selection through jQuery's event system only, and
  `dropdown_filter.js` wires navigation with a native `change` listener
  (it must also work without jQuery). In 4.1.0 picking an option
  updated the widget but silently never filtered. `select2_filter.js` now
  re-dispatches a native `change` on select2's selection event.

### Changed

- The dropdown filter docs demo got an admin-sidebar look (docs-only
  CSS) and a live select2 section: the docs build stages Django's own
  vendored jQuery + select2 so the autocomplete variant is exercised
  in-browser too.

## 4.1.0 (2026-08-06)

### Added

- `django_utils.crypto_fields`: `EncryptedCharField`, `EncryptedTextField`,
  `EncryptedJSONField`: Fernet-encrypted model fields storing a base64
  token in a plain `TEXT` column (behind the new `crypto` extra:
  `pip install "django-utils2[crypto]"`). Keys come from
  `settings.DJANGO_UTILS_FERNET_KEYS`. The first key encrypts, every key is
  tried on decrypt (`MultiFernet`), so rotation is prepend-a-key-and-save.
  Every lookup except `isnull` raises `NotImplementedError`, because Fernet salts
  every encryption, so equality can never match at the database level
  anyway. A token nothing in the keyring can decrypt raises
  `ValidationError` (never silently returned as ciphertext).
  `EncryptedCharField.max_length` validates the plaintext, not the
  (necessarily longer) stored column. Importing the module never requires
  `cryptography`. Instantiating a field without it does, with an
  `ImproperlyConfigured` pointing at the extra.
- `django_utils.admin.mixins.ReadOnlyModelAdminMixin`: turn any existing admin
  into a safe read-only view: add/change/delete denied for everyone
  (superusers included), all fields read-only, list configuration and search
  working untouched. Built on stable public `ModelAdmin` API.
- `django_utils.admin.mixins.CountColumnMixin`: sortable related-object count
  columns for `list_display` (`count_columns = ('review', 'topping')` adds
  `review_count`/`topping_count`), annotated via
  `django_utils.aggregates.SubqueryCount` so combining several relations
  never fans out through a JOIN. Columns already placed in `list_display`,
  or backed by a method you defined yourself, are left untouched.
- `django_utils.admin.export.ExportMixin`: `export_as_csv` / `export_as_json`
  changelist actions, streamed via `StreamingHttpResponse` and
  `queryset_iterator` so a million-row export never materialises in memory.
  Runs against the changelist's own (already filtered) queryset: filter
  first, select second, export third. CSV values are guarded against
  formula/CSV injection (OWASP mitigation: a leading `=`, `+`, `-` or `@` gets
  a single-quote prefix). `export_fields` restricts the exported columns.
  Unset, it defaults to every concrete field's attname. Dependency-free and
  scoped on purpose to CSV and JSON, export only. See
  [django-import-export](https://django-import-export.readthedocs.io/) for
  XLSX/import/resource classes.
- `django_utils.auth`: `superuser_required` / `staff_required` view decorators
  and `permission_string()`, the helpers behind django/new-features #47 and
  #137 (67 combined reactions) that every project hand-rolls. Both decorators
  work bare (`@superuser_required`) and parameterized
  (`@superuser_required(raise_exception=True)`), with redirect or 403 options,
  and work on both sync and async views.
  `permission_string()` builds the `'app_label.action_modelname'` string every
  `user.has_perm()` call needs from a model class.
- `django_utils.query_debug.query_budget`: production-safe query counting via
  `connection.execute_wrapper()`. Warn or raise on N+1 regressions in real code
  paths, where `assertNumQueries` (test-only) and profilers (dev-only) cannot
  live. The dominant N+1 package (nplusone) has been unmaintained since 2018.
- `django_utils.middleware.FetchMetadataMiddleware`: opt-in header-based CSRF
  hardening via `Sec-Fetch-Site`/`Origin` (django/new-features #98, 59
  reactions). Strict by default, fails closed on unknown header values,
  allows header-less clients (token CSRF stays the backstop), with
  `fetch_metadata_exempt` decorator for opt-outs. Defense-in-depth: run
  alongside `CsrfViewMiddleware`, never instead of it.
- `django_utils.aggregates`: `SubqueryCount`, `SubquerySum`, `SubqueryAvg`,
  `SubqueryMin`, `SubqueryMax`: aggregate annotations that run as independent
  subqueries, immune to the JOIN fan-out that makes
  `annotate(Count('a'), Count('b'))` silently multiply counts. All five also
  accept a relation name in place of a queryset (`SubqueryCount('review')`,
  `SubquerySum('topping', 'price')`) for reverse FK and (reverse or forward)
  many-to-many relations, resolved against the annotated model.
- `django_utils.bulk.bulk_update_or_create`: chunked upsert on Django's
  native `bulk_create(update_conflicts=True)`: one
  `INSERT ... ON CONFLICT DO UPDATE` per batch instead of 2N racy queries.
  Existing upsert packages predate the native API and reinvent raw SQL.
  All argument validation happens before any query runs. PostgreSQL and
  SQLite honour `unique_fields` as the conflict target, MySQL/MariaDB
  fire on any unique constraint (documented in the module).
- `django_utils.management.commands.base_command.ChunkedCommand`: management-command
  base that iterates any queryset through `queryset_iterator` with progress
  logging, `--resume-from` checkpointing for resumable runs, `--limit` for
  early stops, and transactional `--dry-run` (scoped to the queryset's
  database alias) that rolls back via exception unwinding (safe inside
  pytest-django's per-test transactions).
- `django_utils.context`: contextvars-native current request/user access
  (`RequestContextMiddleware`, `get_current_request()`, `get_current_user()`,
  `current_request()` context manager). Safe under ASGI where thread-local
  equivalents like django-crum leak state between interleaved requests.
- `Choice` accepts arbitrary keyword metadata, reachable as attributes:
  `Choice('a', 'Active', color='green')` gives `Status.choices['a'].color`.
  Django's `TextChoices` has no equivalent.
- `Choices.as_enum()` returns a real `enum.Enum` built from the choices, so
  application code can use runtime `isinstance` checks and `match` on real
  enum members while model fields keep taking the raw-value class.
- `ChoicesDict.by_key()` exposes the choices keyed by attribute name,
  returning a copy so callers can't mutate the original mapping.
- `ChoicesDict.grouped()` returns choices nested into Django's `<optgroup>`
  structure (`[(group_label, [(value, label), ...]), ...]`), verified
  against a real Django model field and form widget.
- `SlugMixin` now resolves slug collisions with a numeric suffix
  (`my-thing`, `my-thing-2`, ...) instead of silently producing duplicate
  slugs. Override `slugify_max_attempts` to change the retry ceiling.
- `queryset_iterator` gained three keyword-only options, all backwards
  compatible: `pk_field` iterates by any unique, indexed, ordered column
  instead of the primary key (useful when the pk is a random UUID but a
  monotonic `created_at`/`id` column exists). `start_after` resumes from a
  known cursor value so a batch job that died partway through can
  continue instead of restarting. `gc_collect` restores the optional
  per-chunk `gc.collect()` call (off by default, see below).
- `django_utils.admin.widgets.JSONWidget`: a `JSONField` admin textarea
  that pretty-prints and key-sorts a well-formed value (Django renders it
  on one line) and validates it inline as you type, via a small,
  CSP-safe vanilla-JS static asset (no inline handlers, no `eval`) that
  degrades to a plain `Textarea` without JavaScript. Django already
  preserves malformed input across the round-trip
  (`forms.JSONField.bound_data()` returns `InvalidJSONInput`). The widget
  does not change that.
- `django_utils.admin.widgets.JSONWidgetMixin`: opts a `ModelAdmin` into
  `JSONWidget` for its `JSONField`s via `formfield_overrides`. Nothing is
  patched globally: a project using only the filters below sees no
  change to its forms.
- `django_utils.admin.filters.LookupFilterMixin`: adds an operator
  selector to a list filter. The operator is read from
  `<parameter_name>__op` and validated at request time against the
  filter's own `operators` (default `('exact',)`) before use, raising
  `SuspiciousOperation` for anything not in that set. A custom filter
  that mixes this in must also point `template` at
  `django_utils/admin/lookup_filter.html` to render the operator
  `<select>` and value input. Without it the operator is still
  enforced, just with no UI to choose one.
- `JSONFieldFilter.create()` gained an `operators` keyword to enable the
  above on JSON sub-path filters, e.g.
  `create('data__price', operators=('gte',), cast=int)`. The keyword
  itself is validated against a fixed allowlist (`exact`, `contains`,
  `icontains`, `startswith`, `gt`, `gte`, `lt`, `lte`, `range`) at
  `create()` time. This is `JSONFieldFilter.create()`'s own check, not
  the request-time one described above. `contains` and `range` are
  further rejected at `create()` time for JSON sub-paths: `contains` on
  a `KeyTransform` resolves to PostgreSQL's `@>` containment lookup, not
  substring matching, and raises `NotSupportedError` on SQLite (use
  `icontains`). `range` expects a two-element sequence but a filter only
  ever supplies one scalar. Omitting `operators` keeps the default,
  `exact`-only matching behaviour, but the query string is not fully
  inert even then: `<parameter_name>__op` is now always claimed and
  validated, so e.g. `?data__price=10&data__price__op=gte` against a
  filter created without `operators` now raises `SuspiciousOperation`
  (HTTP 400) instead of the previous silent zero-row match.
- `django_utils.views.error_400`: completes the shipped error-handler set
  (403/404/500 already existed), so a project's `handler400` can point
  here too. Renders `django_utils/error_400.html`, which shipped in
  every release but had no view referencing it.
- Test infrastructure: template coverage. `django-coverage-plugin` now
  measures the shipped `.html` templates as part of the combined 100%
  coverage gate, so an unrendered template line fails CI instead of
  being invisible to coverage.py. Enabling it immediately surfaced `dropdown_filter.html` and
  `select2_filter.html`, which no test had ever rendered, and forced
  render tests for both.
- `django_utils.pg_enum.EnumField`: a `CharField` wired to a
  `django_utils.choices.Choices` class, with `choices`/`max_length` derived
  from it, and on PostgreSQL the column's real type is a native
  `CREATE TYPE ... AS ENUM` type (plain `VARCHAR` on every other
  backend, so models stay portable). Closes the README's oldest
  promise ("coming soon"). Ships with three explicit
  `migrations.Operation` subclasses (`CreateEnumType`, `DropEnumType`,
  `AddEnumValue`) added to a migration BY HAND (Django's autodetector
  has no concept of "create this standalone database object first").
  All three are DB-only and no-ops on non-PostgreSQL vendors.
  `AddEnumValue` is `atomic = False` (PostgreSQL cannot run
  `ALTER TYPE ... ADD VALUE` inside a transaction on versions before 12)
  and irreversible (PostgreSQL has no `DROP VALUE`, and the README documents
  the recreate-and-migrate escape hatch). Test infrastructure: the
  `postgres` pytest marker registered in Phase D (until now unused) gets
  its first real consumers here, verified both skipped (SQLite) and
  executed (`tox -e py313-django52-postgres`, live PostgreSQL 16).

### Fixed

- The `tests` extra pins `pytest-django>=4.8,<4.13`: pytest-django
  4.13.0 dropped Django 4.2 support without a version floor and crashes
  on it (`AttributeError: _pre_setup_ran_eagerly`). The cap lifts when
  Django 4.2 leaves the support matrix.
- `dropdown_filter.html` renders `{{ spec.Media }}` again: a
  master-only hotfix (a285130, shipped on top of 3.0.2) merged back
  into this branch at release time. Django's admin never consults a
  list filter's `Media`, so the template must emit it itself. That is
  what actually loads `Select2Mixin`'s select2/jQuery assets. `Media`
  renders `src`/`href`-only tags, so the CSP guarantees of the 4.1.0
  template rewrite are unaffected (render-test enforced).
- `to_json` serialises `datetime`, `date`, `Decimal` and `UUID` via
  `DjangoJSONEncoder` instead of raising `TypeError`.
- `dropdown_filter.html` and `select2_filter.html` (the templates behind
  `DropdownMixin`/`Select2Mixin` and their `JSONFieldFilter*` variants) no
  longer emit an inline `style=` attribute, an inline `onchange=`
  navigation handler, or an inline `<script>`. All three broke under a
  real Content-Security-Policy, and with JavaScript disabled the old
  `onchange`-driven `<select>` (shown once there are more than three
  choices) did nothing at all. The plain link list is now always
  rendered as a working no-JS fallback. When there are more than three
  choices a `<select>` is *also* rendered, `hidden` until external,
  CSP-safe `dropdown_filter.js` unhides it, hides the links, and wires
  navigation on `change`. `select2_filter.html` moves its activation
  into external `select2_filter.js`, guarded on
  `window.django && django.jQuery && django.jQuery.fn.select2`.
  Behavior added, not removed: JavaScript-enabled pages keep today's
  dropdown/select2 UX. JavaScript-disabled pages gain a working filter
  where before they had a dead `<select>`.

### Changed

- Test infrastructure: the full test suite now also runs against
  PostgreSQL 16 in CI (a new, parallel `postgres` job), not just
  SQLite. `tests/settings.py` gained an opt-in env-var switch
  (`DJANGO_UTILS_TEST_POSTGRES=1`, plus `POSTGRES_HOST`/`POSTGRES_PORT`/
  `POSTGRES_USER`/`POSTGRES_PASSWORD`, all with local-Postgres-friendly
  defaults) that flips both configured database aliases to PostgreSQL.
  Local `pytest`/`tox` runs are unaffected unless the var is set.
  Deliberate deviation from the originating spec's "a `postgres`
  marker; one tox env running the marked tests" text: running the
  *full* suite against PostgreSQL strictly exceeds that (every
  ORM-touching claim gets real cross-backend coverage, not a
  hand-picked subset picked by whoever adds the next test). The
  `postgres` pytest marker is still registered (`tests/conftest.py`,
  new) and auto-skips when the env var is not set. Kept for *future*
  PostgreSQL-only tests (e.g. an upcoming ENUM field with no SQLite
  equivalent), not as the current PostgreSQL-suite selector. See the
  `[testenv:py313-django52-postgres]` comment in `tox.ini` for the
  same note in context.
- A prior version of this changelog reported that `queryset_iterator`
  was benchmarked against `QuerySet.iterator(chunk_size=...)` and lost.
  That conclusion was wrong and has been corrected. The benchmark
  (`benchmarks/queryset_iterator.py`) ran on SQLite and measured
  `tracemalloc` peak, which tracks Python-level allocations only. It
  cannot see a database driver's C-level result buffer, which is exactly
  what `queryset_iterator` exists to bound. Django opens a server-side
  cursor for `QuerySet.iterator()` on PostgreSQL only. Off that path,
  `iterator()`'s peak memory is set by the driver, not by `chunk_size`,
  on backends whose driver buffers the whole result set client-side.
  Verified for MySQL with mysqlclient (its default cursor calls
  `store_result()`). Driver-dependent, and not established here, for
  Oracle and for PostgreSQL with `DISABLE_SERVER_SIDE_CURSORS = True`.
  `queryset_iterator` avoids that by issuing each chunk as its own
  bounded `LIMIT` query rather than one unbounded query (confirmed: 1
  query for `iterator()` vs. N for `queryset_iterator()` at any table
  size), so the driver never receives more than one chunk at a time.
  SQLite has no server-side cursor to bypass in the first place, but its
  stdlib driver steps rows lazily rather than buffering the whole result
  set, so it cannot demonstrate this effect either way. The benchmark
  was structurally incapable of observing the failure mode the function
  prevents. The wall-clock cost is real and unchanged from before:
  ~1.09x-1.14x on SQLite. (An earlier version called `gc.collect()`
  after every chunk, which raised that ratio to ~1.6x. That call is now
  opt-in via `gc_collect=True`, off by default.) No out-of-memory
  failure has been reproduced in this repository's benchmark. The
  claim is narrower: bounded driver-side memory by construction on
  backends that buffer, not a demonstrated fix for a specific crash.
  The docstring has been rewritten accordingly.
- `queryset_iterator`'s docstring now documents why the chunked query
  shape helps beyond client-side driver memory: bounded memory on the
  database server (each chunk is an indexed range scan the planner can
  satisfy incrementally, instead of one query that may force the
  server to materialise and sort the full result set) and
  distribution across read replicas (N independent statements can be
  load-balanced, one long-running query cannot). It also covers the
  operational blast radius of a single heavy query and how short,
  resumable chunks (`start_after`) avoid it. These three points follow
  from the query shape and were not independently benchmarked.
- Documentation moved to the Sphinx/Furo site at
  <https://django-utils-2.readthedocs.io/en/latest/>: a quickstart, a
  "why this over the alternatives" page, and one feature-area page per
  admin/models/querysets/commands/middleware topic, with runnable
  examples and (for the admin features) screenshots or a live
  in-browser demo. `README.md` is slimmed to the pitch, install,
  a single quickstart example, and a feature index linking out to each
  page. It is no longer where feature details live.

## 4.0.0 (never published separately, its changes first shipped in 4.1.0)

Modernization release. Runtime behavior of retained APIs is unchanged except for the documented fixes below. The removed modules were packaging/metadata only.

### Breaking

- Dropped support for Python < 3.10 and Django < 4.2.
  Supported: Python 3.10-3.14, Django 4.2 / 5.2 / 6.0.
- Removed `django_utils.__about__`. Package metadata now lives in
  `pyproject.toml` (use `importlib.metadata.version('django-utils2')`).
- Removed the empty `django_utils/models.py` module.
- Django is now an explicit install dependency (`django>=4.2`). 3.x
  releases only declared `python-utils`.
- A JSONP `callback` parameter must now be a valid Python identifier.
  Deployments relying on dotted or subscripted callback names such as
  `angular.callbacks._0`, `window.cb`, or `cb[0]` will now get a 400
  response instead.
- `RecursiveField` no longer inherits the parent's value when the
  child's own value is falsy (`0`, `''`, `False`). Previously such
  values were treated as unset. Code relying on the parent value
  being substituted for a falsy child will now see the child's value
  instead.

### Fixed

- `FilterBase.create(formatter=..., cast=...)`: user-supplied callables
  were bound as methods and crashed when invoked with the documented
  single argument. They are now wrapped in `staticmethod`.
- Filter lookup caching: `timeout=timedelta(0)` now disables caching
  instead of silently using the 10-minute default.
- `ChoicesMeta` no longer accumulates attributes from every
  `LiteralChoices` subclass defined in the process.
- Admin filters module is now fully covered by tests (it previously had
  none and was excluded from coverage).
- The `settings` management command no longer reports the deprecated
  `USE_L10N` setting on Django 4.2.
- The `?debug=1` view of an ajax response is now restricted to
  `settings.DEBUG` or clients in `settings.INTERNAL_IPS`, and its output is
  HTML-escaped. A JSONP `callback` parameter must now be a valid Python
  identifier.
- The `debug` template filter returns an empty string unless
  `settings.DEBUG` is enabled, matching Django's own `{% debug %}` tag, and
  no longer renders protected attributes.
- Admin filter lookups now honour the `ModelAdmin`'s per-request queryset
  instead of querying the model's default manager, and cached lookups are
  scoped per user. Override `get_lookups_cache_scope()` to share the cache
  between users.
- `queryset_iterator` no longer skips rows whose primary key is zero or
  negative. A queryset whose primary keys were all negative previously
  yielded nothing.
- `RecursiveField` no longer treats a falsy child value (`0`, `''`,
  `False`) as unset and inherits the parent's value in its place.
- `Choices` subclasses may declare `_ignore_` to keep constants from being
  collected as choices.

### Changed

- Packaging: `pyproject.toml` with the `uv_build` backend. Added a
  proper BSD-3-Clause `LICENSE` file and a `py.typed` marker (the whole
  package is strictly typed and checked by mypy, basedpyright, pyrefly
  and ty). Views decorated with `env` can now be typed against the new
  `django_utils.view_decorators.EnvRequest` request class.
- Linting/formatting: ruff (replaces flake8).
- CI: split into ci/codeql/publish workflows. Releases publish to PyPI
  via Trusted Publishing on `v*` tags.
- Docs: furo theme, README converted to Markdown.
- Filter lookup cache keys are now hashed (`django_utils.lookups.<sha256>`)
  so they are valid on every cache backend. Previously the raw request
  path and filter title were concatenated, producing keys with spaces
  that memcached rejects. Cached lookups are invalidated once on upgrade.

## 3.0.2 and earlier

See the git history.
