# planets-lab — самостоятельное продолжение после PR #328

## Стратегический приоритет владельца (2026-12-06)

**Lab-first.** Цель — собственный совместимый Host/backend в planets-lab и planets-intel как frontend/аналитический клиент. До готовности Lab самостоятельный backend IntelBoard и временное дублирование правил допустимы. Сначала исследование механик и host order Lab, затем его стабилизация, очистка и интеграция, затем масштабный frontend-refactoring. Не прекращать диагностические эксперименты ради косметической очистки. IntelBoard сейчас — только точечные исправления критической корректности, безопасности и блокеров. Полный реестр R-001–R-017 и критерии этапов: [LAB_FIRST_AUDIT_ROADMAP.md](LAB_FIRST_AUDIT_ROADMAP.md). Приоритет риска не равен очередности разработки. Не менять существующие ограничения доступа, frozen corpus/heldout и требования Host evidence.

### Проверенный baseline и следующие действия

На 2026-12-06 до этого docs-only PR main=2da6fa93553bc7d8eaf1011e805224637afd15fd (push CI #1903 success). PR #328 меняет только документацию, его CI/merge проверять live. Сначала прочитать новый реестр и AGENTS. Продолжить текущий исследовательский roadmap от последнего подтвержденного evidence, не начинать массовый refactor. Ниже сохранен полный предыдущий технический handoff как исторический checkpoint; его SHA, команды и статусы перепроверять. При конфликте очередности действует Lab-first.

## Исторический технический контекст


**Source of truth = LIVE GitHub main:** https://github.com/Numillyash/planets-lab. Самостоятельный новый-chat handoff подготовлен 2026-10-27 UTC. Исторический PRE-PR #327 `main=5836580b82529150c92b5f323758d91f47206b0c`. PR #326 реально merged с финальным PR CI #1891 `completed/success` и postmerge push-main CI #1892 `completed/success`. Исторический SHA НЕ будущий HEAD: проверь live. Текущий PR #327 https://github.com/Numillyash/planets-lab/pull/327 ветка `research/vcr-real-missingness-v2-offline-scorecard`, **его собственный CI/merge не предполагать до live проверки**.

Порядок чтения: ПОЛНОСТЬЮ `docs/CONTINUE_HERE.md`, затем `AGENTS.md`, `docs/WORKFLOW.md`, `docs/ROADMAP.md`, `docs/PR_CHANGELOG.md`, `docs/COMPILED_CORPUS.md`, `docs/PROJECT_PROGRESS_MAP.md`, актуальные `docs/handoff/*.md`, особенно `docs/handoff/2026-10-27-real-vcr-missingness-joint-v2-source-scorecard.md`, `docs/handoff/2026-10-26-vcr-same-turn-missingness-joint-source-v2.md`. Далее в GitHub проверить live main SHA, PR и Actions.

## Context

Ты senior инженер Python NuHost/Planets.nu simulator, public corpora и Host evidence fidelity. Пользователь ожидает существенное АВТОНОМНОЕ продолжение, полный PR/документацию/CI/merge, минимум вопросов и переписки. **Весь пользовательский чат НА РУССКОМ** включая status/final; paths/SHA/code unchanged. Раздельно `DOCUMENTED` (документированное), `TESTED` (локальные/синтетические и CI), `CORPUS_OBSERVED` (описательные наблюдения повторяющихся архивных перспектив), `DIFF_VERIFIED` (независимо принятые Host orders и фазовые Host receipts), `INFERRED`. Нельзя приписывать accepted orders/фазы из T−1/T archive net changes, client save или совпадения сигнатур. Нет выдуманного общего процента завершённости проекта.

**ОБЯЗАТЕЛЬНО каждый PR:** открыть рано, узнать настоящий OWN номер; до merge в ЭТОМ PR **полностью переписать `docs/CONTINUE_HERE.md`** с буквальными `## Context`, `## Verified state`, `## Next actions`, `## Boundaries`; добавить numbered `docs/PR_CHANGELOG.md`, topic handoff, `docs/ROADMAP.md`/`docs/PROJECT_PROGRESS_MAP.md`; не ослаблять `tools/check_pr_handoff.py`. Проверять точный ФИНАЛЬНЫЙ PR HEAD SHA Actions `completed/success` incl Docker parity, squash merge только с `expected_head_sha`, затем actual live merged `main` SHA и завершённый postmerge push-main Actions SUCCESS. Ничего не объявлять зелёным заранее.

**КАЖДЫЙ НОВЫЙ real Host/on-host/corpus эксперимент:** отдельный tracked `bash tools/run-*-with-evidence.sh`, использующий EXACT `tools/run-with-runtime-evidence.sh`, публикующий только predeclared sanitized count-only JSON/status/outer log/exit/source SHA на orphan branch `runtime-logs` **EVEN ABSTAIN**. Не публиковать raw .trn/HAR/orders, game/member/player/VCR IDs, signature hashes, токены, приватные build logs. Assistant читает GitHub evidence сам. Повторная offline обработка существующего safe aggregate НЕ требует on-host runner.

## Verified state

### Roadmap architecture and state boundary

- M0 deterministic core, M1 local sandbox, M2 conditional 14-phase economy/minerals Classic/PBP/PQ/PPQ shipyard/warehouse/BOM, M3 selected movement/fuel/Tow partly bounded case-specific `DIFF_VERIFIED` and selected ordinary next-VCR 22/22 heldout, НЕТ полного интегрированного Host battle turn queue `DIFF_VERIFIED`. M4 races/Campaign partial, C5/Horwasp PAUSED; M5 public DuckDB corpus/index/source evidence and CI, M6 future AI/self-play.
- Isolated #290–308 normal/web mine placement/decay/torp conversion/beam/fighter/starbase/MSC sweeps conditional `DOCUMENTED+TESTED`, NO phase-specific Host causal attribution. Issue #247 independently authenticated accepted Host orders/phase receipts **OPEN/PARKED**. Frozen PPQ #289 6 public games/48 windows/22 newly observed own ship IDs/17 prior-base match/five ambiguous, NOT confirmed accepted Host ship builds. Production IntelBoard in separate repo untouched.

### Immutable public100 and baseline68 scope

- `CURRENT` immutable **public68** `generations/corpus-v2compact-public68-20261004T095236Z-09f71721b77c.duckdb` SHA `5ae0d6fe1190d5f7cd4a90895f3c5ebf995280ad0b716e0960273a8a55e8f43a`, 68 games/169569 source members.
- Explicit immutable **public100** `generations/corpus-v2compact-public100-20261005T181128Z-7578e4b559b4.duckdb` SHA `3c9604f0691e3fa0d13c1c7d789a855f390f4c9e1df0d8ff97900cedbd064f0c`, 100 metadata games/224014 member perspectives, ~26.65GiB. All 100 **ONLY METADATA**; entity reconstruction ONLY exact baseline68 game ID set independently pinned by public68, additional **32 SEALED**. Actual server-local baseline manifest SHA `942eb61741664835cc600bb1e2148daaa1c009462827b238f13227c5937899d9`.
- Frozen exact **8550** adjacent same-observer T−1/T archive pairs, max 128 PAIRS per GAME/budget 8704 across baseline **68 games**, SHA `4432542b37c51f1bd94f27f9c061a8e27a850ecb08714ff55662928cb54ea659`, selection BEFORE entity reconstruction. Not random exhaustive Host battles. NEVER rebuild/write databases, switch CURRENT or decode heldout32.

### Previous real evidence

- v5 `runtime-logs/public100-baseline68-identity-v5/20261024T215211Z_0c527a79cc53`, 32m22s, 3707 pytest/0 failed/errors/26 skipped: mine same-ID occurrence 887224, current-own both 138864, separate marginal stable owner/centre changed 536703; 6891 ships owner changed NOT proven captures; starbase generic owner untyped 346222 NOT ownerless; VCR generic ID cross-turn 0 NOT absent combats.
- v6 `runtime-logs/public100-baseline68-mine-joint-v6/20261025T002616Z_cd6140b03aa5`, 35m08s, 3746 tests zero failed/errors/26 skipped: joint same-row fresh-own/stable-centre numeric units 138833, ↓134693, ↑3746, unchanged394, changed138439 **NOT Host sweep or decay attribution**; PR #318 final CI #1789/postmerge #1790 SUCCESS.
- Starbase `runtime-logs/public100-baseline68-starbase-link-v1/20261025T110236Z_7fd6ded29b14`, 27m38s, 3789 tests/0 failed/errors/26 skipped: 346222 repeated same-ID, 138711 own-current planet-linked both T−1/T, 138708 also fresh infoturn both, 3 stale; 207511 not qualified own-current, NOT necessarily foreign. #319/#320 merged, #320 CI #1811/#1812.
- VCR temporal `runtime-logs/public100-baseline68-vcr-temporal-v1/20261026T173212Z_67a21319e287`, 42m32s exit0, 3845 full pytest/0 failed/errors/26 skipped: before 21918 + after 22414 = **44332 repeated source VCR rows**; all exact raw `vcr.turn=archive turn` and both typed participant object IDs; 44331 both owner IDs, one incomplete; 3748 sampled archive pairs lists VCR empty both; generic cross-turn VCR id same-ID zero. #323 merged PR CI #1849/postmerge #1850. NOT unique Host battles.
- Same-turn VCR `runtime-logs/public100-baseline68-vcr-same-turn-v1/20261026T202552Z_96f6f595a25c`, 34m27s exit0, 3884 pytest/0 fail/error/26 skips. Exactly 17100 deduped archive members, **44332** VCR source rows; `(game,turn,vcr.id)` ephemeral only within SAME turn gives **38226** source groups: **32120 single observer**, **6106 exactly two different observers**, 0 three+. **6106/6106** agree VCR payload, minimized weapon catalog, RNG settings signature, full replay adapter signature; differences 0. **6047** strict complete, **59** incomplete even with matching hashes. Separate source row margins **323** without explicit combat RNG, **1** untyped owner pair, 0 missing typed catalog. #324 merged PR CI #1865/main #1866; #325 exact previous common v5/v6 source replay offline `validation/research/public100-baseline68-vcr-same-turn-v1-source-scorecard.json`, #325 final PR CI #1876/postmerge #1877 SUCCESS.

### LATEST actual VCR missingness v2 joint successful RUN

**REAL** `runtime-logs/public100-baseline68-vcr-missingness-joint-v2/20261027T022626Z_5836580b8252`, source main SHA `5836580b82529150c92b5f323758d91f47206b0c`, UTC 2026-10-27 **02:26:26–03:02:45 =36m19s**. `exit_code=0`, source_dirty=false, `PASS_NONCAUSAL_READONLY`/`PASS_VALIDATED_AGGREGATE`, cohort identity, preflight, Docker build, host validator selftest PASS, **3920 full pytest cases/0 fail/0 errors/26 skipped**, pinned read-only public100 and exact 68 baseline-game ID subset, unchanged CURRENT, heldout32 untouched. Same old frozen SHA/8550 pair selection. Optional build failure diagnostic absent is normal on successful build.

**TRUE exact NEW JOINT source findings**:
- All **59** SAME-TURN two-observer incompletes are **RNG-only missing**, in BOTH perspectives: `multi_rng_only_groups=59`, `multi_missing_rng_rows=118`, NO typed owner/catalog missing or overlapping categorical joint flags among paired groups. Incomplete paired signatures themselves match, but absent source information does NOT qualify strict full replay.
- SINGLETON source groups: **31914** complete, **205** RNG-only missing, **1** owner-only untyped, no overlaps, total 32120. Singleton `single_missing_rng_rows=205`, owner `single_missing_owner_rows=1`, catalog0.
- Exact margins: RNG **205+118=323** source rows, owner **1+0=1**, catalog 0; two-observer **6047 full+59 rng-only=6106**; group total **32120+6106=38226**. This is `CORPUS_OBSERVED` repeated selected archival source, NOT uniquely independent Host battles or Host failures.
- Existing replay adapter `src/planets_lab/corpus/combat_vcr_runtime.py::_minimal_settings` casefold accepts BOTH `combatrng` and `combat_rng` aliases, so missing label means no recognized source key; **NOT** verified default-zero or assumed Host combat RNG behavior. Nonmissing RNG field value is not semantically independently validated by presence alone. DO NOT impute missing values, DO NOT upgrade 59 to fully replay-ready, NO Host battle execution/phase attribution.

### CURRENT PR #327

[PR #327](https://github.com/Numillyash/planets-lab/pull/327), branch `research/vcr-real-missingness-v2-offline-scorecard`, historical pre-PR SHA above. **OFFLINE ONLY existing published sanitized data**, no new corpus/Host experiment or server command.

- `tests/fixtures/public100_baseline68_vcr_missingness_joint_v2_real_safe_projection.json`: only complete exact OLD **common frozen VCR V1** safe projection (which itself is strict v5/v6) + allowed 32 new joint counters and verified source runtime SHA/status/3920 pytest/exit0/time/read-only/heldout32 false. Independent real report vs old safe source fully projected field-by-field IDENTICAL, no raw group/member/ship IDs or replay signatures.
- `src/planets_lab/corpus/vcr_missingness_joint_v2_real_readout.py` uses stdlib-only importlib of existing strict v5/v6/v1 gates and fixed allowed v2 joint validator; validates exact new real runtime & pinned old safe projection equality plus true 59/118/205/1 and all exclusive zero groups. Output `validation/research/public100-baseline68-vcr-missingness-joint-v2-real-source-scorecard.json` explicit false Host causal/default RNG/imputation flags.
- `tools/diagnostics/review_vcr_missingness_joint_v2_real.py`: `python3 -I -S` host stdlib CLI with four safe count-only fixtures, output overwrite refusal and no untrusted echo/DuckDB; `tests/test_vcr_missingness_joint_v2_real_readout.py` exact real replay + adversarial prior old source/new 32 count/key/runtime/privacy tests.
- Topic handoff `docs/handoff/2026-10-27-real-vcr-missingness-joint-v2-source-scorecard.md`, numbered changelog/map/roadmap/CONTINUE_HERE in same PR. **Do not assume PR #327 CI/merge status without querying LIVE Actions.** Code `TESTED` when green, real source counts already `CORPUS_OBSERVED`, no new `DIFF_VERIFIED`.

## Next actions

1. Finish own #327 PR docs (fully new self-contained CONTINUE_HERE, numbered PR_CHANGELOG, topic handoff, ROADMAP/PROJECT_PROGRESS_MAP), verify exact FINAL PR-head SHA and `completed/success` Actions including Docker; squash merge with `expected_head_sha`; confirm ACTUAL live merged main SHA and completed postmerge push-main Actions success. Never claim CI before it finishes.
2. **Do not rerun 36-minute VCR corpus scan for this PR.** Next source question: check versioned source schema and semantics of `combatrng`/`combat_rng` (existing adapter recognizes both) without inferring a default or manufacturing RNG, and consider whether explicit presence criterion is adequate. If a new experiment is justified, predeclare safe joint schema and dedicate another short tracked `with-evidence` runner as above, without changing existing frozen source population.
3. Broader simulation M3 real combat Host execution correctness still requires independently accepted orders and phase receipts issue #247 **OPEN/PARKED**. Do not get stuck indefinitely re-counting the same 8550 observer pairs if no new causal question; other independent subsystem work allowed. C5/Horwasp and IntelBoard production remain untouched, frozen PPQ #289 sealed.

## Boundaries

All100 metadata ≠ all100 entity reconstruction; baseline68 only and other32 SEALED. `CURRENT public68` immutable SHA `5ae0d6fe1190d5f7cd4a90895f3c5ebf995280ad0b716e0960273a8a55e8f43a`; explicit public100 SHA above; no DB writes/rebuild/selection change, no sampling sealed32 or frozen PPQ #289. No private HAR/.trn/accepted orders/VCR/member/game identities, secrets or raw Docker logs. Archive rows and `(game,turn,vcr)` grouping are not independent proved Host battles. Never claim RNG absence means zero nor 59 actual defective combats. Keep `DOCUMENTED`, `TESTED`, `CORPUS_OBSERVED`, `DIFF_VERIFIED` separated and no invented global completion percentage.
