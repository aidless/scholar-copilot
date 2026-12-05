# 五问：scholar-copilot（2026-12-04，full）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体，本文件不复述）。本轮**只审不改**：未改任何源码/数据/配置，未 commit、未 push。
底物：`git -C scholar-copilot rev-parse HEAD` → `b39bc3177417a42d27b91321143eddbae569db13`（`git -C scholar-copilot log -1 --oneline` → `b39bc31 chore(lint,hygiene): ...`，2026-11-14）；`git -C scholar-copilot status --porcelain` 无输出（起点干净、收尾仍干净）。

口径（大仓库采样声明）：源码规模用 `find . -name '*.py' | xargs wc -l`；行为证据用**实跑子集** `make eval`（8 个测试文件，非全量 324）；漏洞复现一律 `TestClient(create_app())` + `with` 上下文（不带 `with` 时 lifespan 不跑，会得到 `no such table: users`）。全量测试数据取 `Makefile` 注释里已登记的实测（`301 passed, 1 skipped in 4m26s`），本轮未重跑全量（时间纪律）。

## verifier（本轮实跑，命令原文 + 关键输出原文）

- `python3 scripts/resource-guard.py --check` → `GUARD_EXIT=0`；`python3 scripts/resource-guard.py --once --json` → `"level":"ok"`、`"mem_avail_gb":3.88`（25.92%）、`"cpu_temp":79.5`、`"gpu_mem_free_pct":99.76`、`"fan_rpms":[3409,4054]`、根盘 `"avail_gb":20.84` `"used_pct":95.57`（`scripts/resource-guard.py` 输出）。据此重活一律 `nice -n 10` + `timeout` ≤120s。
- `cd scholar-copilot && make eval` → `60 passed, 1 deselected in 74.64s (0:01:14)`，exit 0（命令输出；`Makefile` 该目标 deselect `tests/test_latex_compile.py::test_tex_real_compile`，因本机无 TeX 时 skipif 偶发失效）。
- `cd scholar-copilot/backend && python3 -m pytest --collect-only -q` → `324 tests collected in 3.66s`（命令输出）。
- `cd scholar-copilot && python3 -m scripts.export_openapi --check`（带 `SC_*` 环境）→ stdout `openapi.yaml 与代码不一致，请重新导出`，`CHECK_EXIT=1`；`cd backend && python3 -m pytest tests/test_openapi_sync.py -q` → `1 failed, 4 passed in 20.78s`，失败项 `tests/test_openapi_sync.py::test_export_script_regenerates_same_content`（命令输出）。
- 规模：`find . -name '*.py' | xargs wc -l` → `15395 total`；`find backend/tests -name '*.py' | xargs wc -l` → `5348 total`；最大文件 `backend/app/routers/writing.py` 682 行（`wc -l` 输出）。
- 重复度：`backend/app` 73 个 `.py` 中非空且 ≥12 字符代码行 6238 行、重复出现 1564 次 → `DUP_RATIO=25.1%`；app 总行 8822、docstring 733 + 注释 225 → `10.9%`（本轮 `/tmp/sc_dup.py` 统计脚本输出，非项目文件）。
- 依赖：`python3 -c "import fastapi, pydantic, pytest; print(fastapi.__version__, pydantic.VERSION, pytest.__version__)"` → `0.162.5 2.14.2 7.4.4`；`backend/pyproject.toml:9` 钉 `"fastapi==0.115.6"`、`:29` dev 钉 `"pytest>=8"`（命令 + 文件）。无 `requirements.txt`/`uv.lock`/`poetry.lock`（`ls` 无输出）。
- 死符号：本轮 AST 扫描（语料 = `backend/app` 73 源文件 + `backend/tests` 42 文件）→ `DEFS= 442`、`ZERO_USE_UNDECORATED_INCL_TESTS= 8`、`TOTAL_LINES= 83`（`/tmp/sc_dead_scan.py` 输出，临时脚本）。
- 探针事故（已恢复，如实记录）：误执行 `python3 -m scripts.export_openapi`（无 `--out`，默认写 `../openapi.yaml`）覆盖了项目文件 `openapi.yaml`；立即 `git cat-file blob HEAD:openapi.yaml > openapi.yaml` 恢复，复验 `git hash-object openapi.yaml` = `52506704227816654c30001baa28481d6aaee114` = `git rev-parse HEAD:openapi.yaml`，`git status --porcelain` 恢复为空。恢复后重跑 `--check` 仍 exit 1 → drift 是既有状态，非本探针造成。

---

## 1. 把这段代码的性能提升 100 倍

**裁决：不采纳（未实施任何优化，实测倍数 0；100 倍只在被优化单函数上可达，端到端止于 2.2 倍）。** 理由见下：瓶颈不在 `match_fragments`，在 `cosine_similarity` 的 tokenize。

- 现状基线（`backend/app/similarity.py:67-118` `match_fragments`）：对 text 每个 `step=max(min_len//2,1)` 窗口调 `ref_compact.find(window)`（`backend/app/similarity.py:84`），无重叠时 n=20000 → `0.010 s`、n=100000 → `0.197 s`、n=400000 → `3.365 s`；50% 抄袭时 n=20000 → `1.993~2.97 s`、n=50000 → `14.9~17.2 s`（本轮 `/tmp/sc_perf.py` 计时输出）。cProfile：`{method 'find'}` 占 `0.884 s`/`1.004 s` 总时长。
- 真实可达倍数（同一函数、19 个等价用例逐字段相同 `EQUIVALENT_ON 19 CASES: True`，含 `ref=text`、`ref=""`、`a*400` 全同字符）：索引化 20-gram 精确匹配后 n=20000 → `0.021 s`（**143.1×**）、n=50000 → `0.049 s`（**353.3×**）（`/tmp/sc_perf.py` 输出）。
- 端到端（`selfcheck(200k text, 3×200k refs)`）：原 `3.59 s` → 优化后 `1.64 s`（**2.2×**，`identical_overlap=True`、verdict 一致）（`/tmp/sc_perf.py` 输出）。cProfile 单 ref `4.058 s` 中 `cosine_similarity` `3.016 s`（`tokenize` `1.495 s`、`sum` `1.284 s`），`match_fragments` 只 `1.026 s`（`python -m cProfile` 输出）。100 refs 投影：原 ≈`120 s` → 优化 ≈`54.5 s`。
- 结论口径（不许靠换弱基线凑数）：100 倍目标只在「有重叠的 `match_fragments`」上成立（143×/353×），**整条 `/tools/selfcheck` 路径做不到 100 倍**——上限由 `cosine_similarity` 的 tokenize/Counter 路径决定，需另行改造（未实施、未测量）。另注：`backend/app/routers/tools.py:263-268` 在 async 端点里**直接同步调用** CPU 密集函数，无 `run_in_threadpool`，单请求即阻塞整个事件循环（见 §3.4）。

## 2. 删掉一半代码，同时保留所有功能

**裁决：不采纳（可证安全删除量 = 83 行 / 15395 行 = 0.54%，距 50% 差两个数量级；能删的一半都承担功能或证据）。** 功能保全判据：`make eval` → `60 passed, 1 deselected`（命令输出），未删测试、未改断言（`git status --porcelain` 无输出）。

- 规模：源码 `15395 total`、测试 `5348 total`（`wc -l` 输出）；`backend/app` 重复行占 `25.1%`（`/tmp/sc_dup.py`）。
- 死符号：`ZERO_USE_UNDECORATED_INCL_TESTS= 8`，合计 `TOTAL_LINES= 83` 行（`/tmp/sc_dead_scan.py` 输出）：`backend/app/security.py:44 sms_signature`(5)、`backend/app/security.py:51 verify_sms_code`(15)、`backend/app/observability.py:40 set_job_status`(3)、`backend/app/similarity.py:61 _segments`(4)、`backend/app/prompts/chapter_prompts.py:116 build_prev_chapters_summary`(24)、`backend/app/writing/service.py:55 allocate_words`(18)、`backend/app/writing/outline_parser.py:82 flat_list`(12)、`backend/app/tasks/worker.py:10 ctx_info`(2)。其中 `docs/THREAT-MODEL.md:12` 仍把 `sms_signature` 当现状写（文档过期），删它要先改文档。
- 删除类别盘点（每类给出「为什么删不掉」的判据，而不是「看起来有用」）：
  - 测试（`5348 total`，占 25.8%）：题面明确禁止（删测试凑数=作废）；行数与占比取自 `wc -l` 与 `/tmp/sc_dup.py` 输出。
  - 双任务执行路径 `backend/app/tasks/local.py`(302 行) 与 `backend/app/tasks/worker.py`(60 行)：本轮比对实质代码行交集 = `IDENTICAL_SUBSTANTIVE_LINES= 0`（`/tmp/sc_dup.py` 输出）→ 不是复制品，是两套实现（local 与 arq），删一套等于砍部署选项，不属「保留所有功能」。
  - 提示词模板 `backend/app/prompts/*`：是产品内容不是代码冗余（`backend/app/prompts/chapter_prompts.py:116` 唯一「死」的 `build_prev_chapters_summary` 24 行也仍被文档描述覆盖）。
  - 重复行占 `25.1%`（`/tmp/sc_dup.py` 输出）：主要是 Pydantic schema / 路由样板 / i18n 文案，合并需改 API 形状（迁移成本见 §4）。
- 结论：**没有 50% 可删空间**；可证安全的删除上限是 83 行（0.54%），且其中 20 行（`sms_signature`/`verify_sms_code`）要先改 `docs/THREAT-MODEL.md:12` 才安全。

## 3. 找出所有潜在的边界条件和逻辑漏洞

**裁决：采纳（六类枚举完毕，**5 条真漏洞已复现**，本轮不修，进待办）。** 复现脚本均为 `/tmp/sc_*.py`（临时、未入库）；每条给 `path:line` + 命令 + 输出原文。

**3.1 默认 JWT 密钥被自检漏检 → 任意伪造 token（权限/默认配置）— 真漏洞**
- `backend/app/config.py:11` `jwt_secret: str = "change-me-in-production"`；`backend/app/diagnostics.py:51` 哨兵集合 `("", "change-me", "dev-secret", "test-secret")` **不含该值**。
- 复现：`cd scholar-copilot/backend && python3 - <<'PY'`（`Settings()` + `startup_warnings(s)`）→ 返回 5 条警告，`JWT_WARNED= False`（同次输出显示 `sms_dev_mode=True`、`payment_mode=mock` 等）。后果：默认配置下任何人都可用公开字符串签 token，且启动自检不报警。
- 关联：`backend/app/config.py:17` `sms_dev_mode: bool = True`（dev 万能码 `000000` + `/auth/wechat/mock-approve` 任意建号）；`.env.example:6,9` 要求生产改但默认值与 example 相反。

**3.2 JWT 伪造 → 存储键越出 root 的同前缀兄弟目录（真利用链，端到端跑通）— 真漏洞**
- 根因 `backend/app/storage.py:30-34`：`if not str(p).startswith(str(self.root.resolve()))` —— 前缀字符串比较而非路径包含判定；`backend/app/storage.py:111-113` `make_key(tenant_id, ext)` = `f"{tenant_id}/{uuid.uuid4().hex}{ext}"`，`tenant_id` 直接来自 token 的 `tid`。
- 复现输出（`/tmp/sc_chain.py`）：用 `change-me-in-production` 签 `{"sub":"u1","tid":"../uploads.bak","exp":...}` → `parse_token` 接受（`FORGED_ACCEPTED= True tid= ../uploads.bak`）→ `make_key` 得 `KEY= ../uploads.bak/<hex>.docx` → `LocalStorage.save` 写到 root 之外：`ESCAPED_FILE= /data2/tmp/tmpXXXX/uploads.bak/<hex>.docx`。
- 独立复现前缀绕过：root=`.../uploads`、同级目录 `.../uploads.bak` → `s.save("../uploads.bak/y.txt")` 成功（`WRITE_OUTSIDE_ROOT= True`）；`../../escape.txt` 被挡（`StorageError 非法存储键（越界）`）。即只挡 `../..`，挡不住同前缀兄弟目录。
- 修法（未实施）：`p.is_relative_to(self.root.resolve())`（Python 3.9+），或 `os.path.commonpath` 比较；`make_key` 对 tenant_id 做 `[a-z0-9-]` 白名单。验证：`save("../uploads.bak/y.txt")` 必须抛 `StorageError`。

**3.3 签名 URL 指向不存在的路由（功能断链）— 真漏洞**
- `backend/app/storage.py:52` `return f"/files/download?key={key}"`；`backend/app/routers/files.py` 只有 `/files`、`/files/{file_id}`、`/files/{file_id}/download`、`/files/{file_id}/signed-url`、DELETE —— `create_app().openapi()["paths"]` 共 98 条，`HAS_/files/download: False`（探针输出）。同一模式也用在 `backend/app/routers/writing.py:661` 的导出签名 URL。
- 复现（`TestClient(create_app())` + `with`）：`UPLOAD= 201`、`SIGNED_URL= /files/download?key=<tenant>/<hex>.docx`、`GET_SIGNED_URL_STATUS= 404`、`BODY= {"detail":"文件不存在"}`（`/tmp/sc_url.py` 输出）。
- 为什么测试没抓住：`backend/tests/test_files.py:130` 只断言 `startswith("/files/download?key=")`，从不请求该 URL。

**3.4 `/tools/selfcheck` 无鉴权 + 无 LLM 限流 + 同步阻塞事件循环（并发/资源上限）— 真漏洞**
- `backend/app/routers/tools.py:262-268`：`@router.post("/selfcheck")` 无 `Depends(current_user)`、无 `Depends(rate_limit_llm)`（同文件其余 LLM 端点均有）；`:268` 直接 `return selfcheck(...)`（同步 CPU 密集，`backend/app/similarity.py:121`），无 `run_in_threadpool`。输入上限 `SelfCheckIn`：text ≤200_000、refs ≤100 × 每条 200_000（`backend/app/routers/tools.py:257-260`）。
- 复现（`/tmp/sc_selfcheck.py`，不带任何 auth 头）：text=200k + 1 ref=200k → `STATUS= 200`、`wall= 1.33 s`；20 refs → `wall= 25.56 s`（线性外推 100 refs ≈ `128 s`），期间阻塞所有协程（async 端点内同步 CPU 调用）。

**3.5 `_HOST_CACHE` 无界增长（资源上限/内存）— 真漏洞**
- `backend/app/tenancy.py:45-46` `_HOST_CACHE: dict[str, tuple[float, str]] = {}` / `_HOST_TTL = 60.0`；`:55-56` 只判 TTL 命中，`:69` 每次未命中都 `_HOST_CACHE[key] = (time.time(), tenant_id)`，**无容量上限、无过期清理**。入口 `backend/app/routers/tenant.py:19`（`/tenant/branding` 按 Host 解析，公开端点）。
- 复现（注入永不命中的假 db，逐个不同 Host 调用 `resolve_tenant`）：`HOST_CACHE entries after 50000 unique Hosts = 50000`（`/tmp/sc_host.py` 输出）→ 攻击者 5 万次不同 Host 请求即可常驻 5 万条，且只增不减。

**已查无命中的类（给判据，不是「无需修改」）：**
- 输入域（除上述）：`backend/app/routers/tools.py` 的 Pydantic 上限生效（text 201k 请求 → `422`，探针输出）；`match_fragments` 在 `ref=""`、`a*400`、`ref=text` 上无不收敛（19 用例等价断言，`/tmp/sc_perf.py`）。
- 并发：`backend/app/tasks/worker.py:56-60` `class WorkerSettings` `max_jobs = 4`；未发现共享可变全局表（除 3.5 的 `_HOST_CACHE`）；本轮 `make eval` `60 passed`。
- 失败注入：`backend/app/export/templates.py` 严格 spec 校验失败不静默补默认（`README.md:143` 第④项描述 + `make eval` 覆盖 `tests/test_hardening.py`）。
- 时序：JWT `exp` + `parse_token` 校验签名与过期（`backend/app/security.py:38-42`），未发现 TOCTOU 复现点；`/jobs/{id}/ws` 用 query `token`（`backend/app/routers/jobs.py:46-59`）是浏览器 WS 的既有限制，记录不算漏洞。
- 权限（除 3.1/3.4）：`backend/app/tenancy.py:24-33` `current_user` 只校验签名不校验 role 白名单（role 缺省 `user`），admin 依赖另判 —— 未复现越权（本轮未构造 admin 路由测试）。
- 做不到：六类「所有」的穷尽性证明做不到；Postgres 专属路径（`SC_DB_AUTO_CREATE` + alembic 双真相源）本轮未起 Postgres，未复现。

## 4. 假设你有无限时间，重新审视整个技术方案

**裁决：采纳 2 条真该改的方向（存储键判据 + 同步 CPU 出事件循环），不采纳「重写为多租户 SaaS 骨架」。**

- 最贵的决定（当前方案里代价最大、最难回退的一条）：**把 `tenant_id` 作为存储键前缀直接拼进路径，同时把租户身份只放在一个可伪造的 JWT 字段里**（`backend/app/storage.py:111-113` + `backend/app/routers/auth.py:56,173,280` 全写 `"primary"`）。它一次性把「多租户向量」和「文件系统边界」绑死：换 S3 后端时前缀语义要重定义，而判据错误（3.2 前缀比较）直接变成越界写。
- 真该改 vs 只是优雅：
  - 真该改 ①：`_path()` 换 `is_relative_to` + `make_key` 白名单（3.2）—— 一行级改动，风险低，收益是关掉一条端到端利用链。
  - 真该改 ②：`/tools/selfcheck` 加鉴权/限流 + `run_in_threadpool`（3.4）—— 不改算法，只改调用方式，立刻消掉「一个匿名请求卡死全站 128 s」。
  - 只是优雅 ③：把 `tasks/local.py`(302) 与 `tasks/worker.py`(60) 合成一套 —— 交集 `0` 行（不是复制品），合并等于砍部署选项，不采纳。
  - 只是优雅 ④：把 25.1% 的重复行（Pydantic schema/路由样板/i18n 文案）合并 —— 会改 API 形状，无功能收益。
- 迁移成本与回滚点：
  - 3.2/3.4：影响面 `backend/app/storage.py`（`_path`/`make_key` 两个函数）+ `backend/app/routers/tools.py:262-268`；测试面 `backend/tests/test_files.py:130` 要补真实 GET 断言；回滚 = 单 commit `git revert`（底物 `b39bc3177417a42d27b91321143eddbae569db13`，`git rev-parse HEAD` 输出），工作树干净（`git status --porcelain` 无输出）。
  - 若走「存储改对象存储 + 租户改独立表」：影响 `backend/app/storage.py` 全部（约 120 行）+ `make_key` 的 3 处调用 + `backend/app/routers/files.py` 5 个路由 + 全部 `*.docx` 既有 key 需迁移。**人力与墙钟未测量**，不写估算数字。
- 交叉检查：§1 的 2.2× 只改 `match_fragments`，不触及上面两条真该改；§2 的 0.54% 可删量与 §4 的「不合并双任务路径」一致（都不靠删功能达标）。

## 5. 以顶级工程师的标准重新打磨

**裁决：采纳（列出 4 项有判据的差距；本轮只审不改）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `backend/pyproject.toml:9` 钉 `fastapi==0.115.6`，本机实装 `fastapi 0.162.5`（`python3 -c` 输出）；`--check` 因此 `exit 1` 且只差 2 个键（`Body_upload_file_files_post/properties/upload` 的 `format:binary` ↔ `contentMediaType`，探针 `DIFF_COUNT=2`） | 无锁文件（`ls requirements*.txt uv.lock poetry.lock` 无输出）→ 「钉版」只是上限，环境漂移会把 CI 绿的活变成本地红 | 加 `uv.lock`/`pip-compile` 产物并在 CI 用 `--frozen` | 干净 venv 装锁文件后 `python3 -m scripts.export_openapi --check` → `exit 0`；CI（`.github/workflows/ci.yml:42` `python -m pytest tests/ -q`）保持绿 |
| 5.2 | `make eval` `60 passed, 1 deselected`（命令输出）但 deselect 理由写在 `Makefile` 注释（本机无 TeX 时 `tests/test_latex_compile.py::test_tex_real_compile` 的 skipif 偶发失效） | 跳过是真跳过，不是环境自适应；无 TeX 的机器上「全绿」口径不可信 | 把 TeX 探测改为模块级 `pytest.importorskip`/显式 `skip` 并让 CI 跑带 TeX 的镜像 | 无 TeX 机器跑全量：`1 skipped` 而非 `1 deselected`；有 TeX 时该测试真跑 |
| 5.3 | `README.md:5` 徽章 `tests-306%20tests`、`README.md:143` 写「全套 306 项测试通过」，而 `pytest --collect-only -q` → `324 tests collected`（命令输出）；`grep -c "def test_"` 合计 297 | 徽章数字是旧口径，读者无法用一条命令复现 | 徽章与 README 改成「由 CI 从 `--collect-only` 生成的数字」，或删掉具体数只留 badge 状态 | 徽章数字 == `pytest --collect-only -q` 的收集数；CI 加一步断言相等 |
| 5.4 | `backend/pyproject.toml:29` dev 钉 `pytest>=8`，本机 `pytest 7.4.4`（`python3 -c` 输出）；`make eval` 仍 `60 passed`（命令输出） | 版本不一致但测试全绿 → 说明钉版没被执行，同类漂移会在别处静默 | dev 依赖加锁 + CI 断言 `pytest --version` 落在区间内 | `pytest --version` 在 CI 与本地一致；不一致时 CI 红 |

不属于本轮：`tests/test_openapi_sync.py::test_export_script_regenerates_same_content` 是**既有真失败**（非本轮探针造成，见 verifier 的恢复复验），本轮只记录不修。

---

## 待办 / 未做

- **真漏洞（5 条，全部已复现，未修）**：3.1 默认 JWT 密钥漏检（`backend/app/diagnostics.py:51`）、3.2 存储键前缀越界（`backend/app/storage.py:30-34` + `:111-113`）、3.3 签名 URL 404（`backend/app/storage.py:52`）、3.4 `/tools/selfcheck` 匿名 + 阻塞（`backend/app/routers/tools.py:262-268`）、3.5 `_HOST_CACHE` 无界（`backend/app/tenancy.py:45-46,69`）。建议顺序：3.2（一行判据，风险最高）→ 3.1（哨兵加一个值）→ 3.4 → 3.3（先补 `test_files.py:130` 的真实 GET 断言）→ 3.5（LRU + 上限）。
- **未做（本轮只审不改）**：§1 的 `cosine_similarity`/tokenize 改造（100 倍上限所在，未实施、未测量）；§2 的 83 行死符号清理（含先改 `docs/THREAT-MODEL.md:12`）；§4 的存储/租户重构（人力未测量）；§5.1–5.4 的锁文件与文档数字。
- **做不到**：整条 `/tools/selfcheck` 的 100 倍（实测端到端仅 2.2×，瓶颈在 `tokenize` `1.495 s`/`sum` `1.284 s`，cProfile 输出）；删一半代码（可证安全删除 83 行 = 0.54%）；六类「所有边界」的穷尽性证明；Postgres 双真相源路径（本轮未起 Postgres）。
- **一句话总结**：先修 3.2 的 `startswith` 前缀判定，因为它把「伪造 JWT 的 tid」变成「往 root 外的兄弟目录写文件」，而 §1 的 100 倍只能落在单函数上（`match_fragments` 143×/353×），端到端 2.2×（`/tmp/sc_perf.py` 输出）。
