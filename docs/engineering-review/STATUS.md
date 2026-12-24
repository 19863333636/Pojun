# 工程质量审查与整改 —— 工作进度文件（STATUS）

> 本文件是持续工作进度锚点：上下文压缩、会话中断或更换开发模型后，以本文件为唯一可信进度源继续工作。
> 每完成一个阶段必须更新本文件。

## 当前审查基准

- **仓库**：https://github.com/chu0119/Pojun（本地 D:\xiangmu\aiai\ARTEX）
- **基准 Commit**：`7bd23d7e`（main，批七推送后；工作区干净）
- **审查开始日期**：2026-12-24

## 当前工作阶段

- [x] 阶段〇：基线核查（git 状态/分支/提交/仓库规范）
- [x] 阶段一：四路取证已返回（CI/部署/数据库/前端）；架构取证进行中
- [x] 阶段二：PJ 复核完成（001/002/003/004/005/006/007/008/009/010/011 全部有结论）
- [ ] 阶段三：问题分级清单（P0-P3）——证据已齐，整理中
- [ ] 阶段四：分批整改——**批次一已实施，回归验证中**
- [ ] 阶段五：验证回归
- [ ] 交付物九件文档
- [ ] 最终汇报

## 阶段四整改批次

### 批次一：数据保护与测试环境隔离（已实施，回归中）

改动面（详见 05-代码修改记录.md）：
1. **PJ-001**：`config.TestPostgresDSN()`（config/config.go）+ `db.TestDSN()`（db/db.go）——测试只认 `POJUN_TEST_PG_DSN`（推荐）/`POJUN_PG_DSN`，**切断 config.json 回退**；36 个 `_test.go` 全部切换（`db.DSN()`→`db.TestDSN()`、db 包内裸 `DSN()`→`TestDSN()`）
2. **PJ-004**：db/server/agent 三个 TestMain 改为 `code := m.Run()` 后**显式解锁+关闭再 os.Exit(code)**（evidence 本为正确模式，未动）
3. **N-CI-1**：scripts/devtest.ps1 全套旧名修复——`ARTEX_PG_DSN`→`POJUN_TEST_PG_DSN`（此前设的变量 Go 端根本不读，Windows 全量测试一直静默假绿）、artex_ci→pojun_ci、artex-devtest-pg→pojun-devtest-pg；PowerShell Parser 语法检查通过
4. **回归钉**：config/config_test.go 新增 `TestPostgresDSNNoConfigFallback`（PASS）

验证：go build ✓ / go vet（db/server/agent/config）✓ / 新回归测试 PASS ✓ / 三包 `-p 1` 全量回归进行中（POJUN_TEST_PG_DSN 端到端）

### 后续批次规划（待批次一绿后依次执行）

- **批次二（备份恢复可靠性，P1）**：新 scripts/backup.sh（pg_dump+data+config+sha256 校验+非零退出码透传+库名参数化）+ scripts/restore.sh + 恢复演练文档；Windows compose 备份补 pgdata 卷；部署手册 §1 重写（库名 artex→pojun/变量化）
- **批次三（CI 门禁，P1/P2）**：release.yml 增加 needs/test 依赖（或 workflow_run + 复用）；ci.yml 接入 i18n-check + biome lint 增量基线；release Go 版本对齐 go.mod
- **批次四（部署手册 artex 残留，P1）**：~25 处操作性命令修正 + 卸载说明补 pojun-hostd + 用户名/运行用户勘误
- **批次五（前端 P1）**：llm-records 删除/加载静默失败补 toast；settings 主加载补 loadError 态；detectPython 反馈
- **批次六（技术债记录，不动代码）**：巨型文件/api_key 明文/迁移工具缺失/日志轮转等 → 08-后续技术债务治理计划.md

## 已完成事项

- 基线确认：main @ 7bd23d7e，工作区干净；AGENTS.md/README.md/CHANGELOG.md/docs/部署手册.md 均存在。
- 测试环境：本地独立 PG `pojun-audit-pg-ci`（127.0.0.1:15434 / pojun_ci，可销毁），历史配方 `-p 1`+新鲜库。
- **go vet ./...：0 发现**（exit 0）。
- **go build ./...：通过**。
- **前端测试基线**：8 个 .test.mjs（全部 lib 纯函数），`npm test` 57 pass / 0 fail——组件/交互测试为零（PJ-011 证据）。
- **Biome lint 画像**（235 文件）：203 errors / 364 warnings / 265 infos。关键错误规则：noEmptyBlockStatements 31、noLabelWithoutControl 68、useNullishCoalescing 26、useExhaustiveDependencies 20、**noFloatingPromises 18**、useIterableCallbackReturn 9、useKeyWithClickEvents 7、noStaticElementInteractions 6、useSemanticElements 6、useJsxKeyInIterable 3、useButtonType 3、noSvgWithoutTitle 2、noAssignInExpressions 2（PJ-007 证据）。

## 阶段二复核进度（PJ-001~011）

| 编号 | 状态 | 关键证据 |
|---|---|---|
| PJ-001 测试库隔离 | **仍存在（亲验）** | config/config.go:204-216 `PostgresDSN()`：env 未设时回退 `config.Load()` 即运行时 config.json——测试 testDSN(t)→DSN()→同链路，会静默连上业务库 |
| PJ-004 TestMain defer 失效 | **仍存在（亲验+CI取证）** | db/testmain_test.go:26-31、server/testmain_test.go:30-35、agent/testmain_test.go:24-28 三处 defer+os.Exit 并用（unlock/Close 永不执行）；evidence/testmain_test.go:13-33 用 return 模式 defer 生效——同仓两种写法并存 |
| PJ-005 跨包冲突 | **仍存在（CI取证）** | ci.yml:61-65 `-p 1` 因跨包 advisory lock 死锁(40P01)；锁逻辑 4 份近逐字复制 |
| PJ-006 发布无测试门禁 | **仍存在（CI取证，P1）** | release.yml 无 needs/workflow_run 关联 ci.yml；ci.yml 只在 push main/PR 触发，tag 不触发——未过 CI 的 commit 可直接打 tag 发布；release 内部仅 CHANGELOG 段存在性硬门禁（release.yml:166-174） |
| PJ-007 前端 Lint | **仍存在（亲测）** | 203 err/364 warn/265 info；优先类=异常被吞+未处理 Promise（noEmptyBlockStatements 31 + noFloatingPromises 18） |
| PJ-009 多平台发布一致性 | **基本良好（CI取证，P3）** | 版本号/镜像 tag 无漂移；strategy 未设 fail-fast（默认 true）=任一平台失败全链不发（无「部分失败照发」）；缺口=release Go 版本硬编码 1.26 vs go.mod 1.26.11、SHA256SUMS 不含 install.sh 自身 |
| PJ-010 测试基建重复 | **仍存在（CI取证）** | advisory-lock TestMain 4 份近逐字；DSN 解析两风格（db.DSN() 27 文件 vs 直接 os.Getenv 11 文件）；PG 等待逻辑 3 份；db 包 5 个局部清理 helper |
| PJ-011 前端测试覆盖 | **仍存在（亲测）** | 仅 8 个纯函数测试；零组件/交互测试 |
| PJ-002/003/008 | 待部署取证 | 进行中 |

| PJ-002 Windows 备份不完整 | **仍存在（部署+DB取证，P1）** | Windows 备份命令仅打 `pojun-data` 应用卷（docker-compose.windows.yml:14-15、部署手册:164、README:1117 同文），**pgdata 卷零备份路径**；Linux 手册 §1 覆盖 PG+traffic+tasks 但缺 config.json/jwt.key（jwt.key 丢失=全会话令牌失效），无 sha256 |
| PJ-003 备份失败误判 | **仍存在（DB取证，P1/P2）** | 手册 §1 校验仅 `tar -tzf|wc -l`+`zcat|grep -c CREATE TABLE`（部署手册:219-222）；库名写死 `artex`（部署手册:211,222,236 等 7 处，新装库是 pojun——照抄即失败）；install.sh 全文无升级前 DB 备份；全仓 pg_restore 零出现、无恢复演练材料 |
| PJ-008 历史名称残留 | **仍存在（部署取证，P1）** | 部署手册 ~25 处操作性 artex 残留（systemctl artex/psql -d artex/chown artex/用户名固定 ARTEX，新旧混用一文档两套）；scripts/pagecheck.py/apicontract.py 旧变量名；egress-guard ARTEX_* 为声明过的兼容逻辑（保留） |
| N-CI-1 devtest.ps1 变量名失效 | **已修复（批次一）** | 见 05-代码修改记录.md |
| N-DB-1（P2） | api_key 明文落库（db/schema.sql:404），pg_dump 即明文 key，手册无加密提示 | 待整改（文档提示+备份脱敏建议） |
| N-DB-2（P2） | 无版本化迁移工具；schema.sql 末尾追加全量重放（幂等近 100%，361 处 IF NOT EXISTS；DROP+ADD CONSTRAINT 每次启动重放持 ACCESS EXCLUSIVE 锁） | 记录技术债 |
| N-DB-3（P2） | retention 默认全关（traffic_retention_days=0 / storage_llm_max_rows=0）+ 无磁盘水位告警 | 记录技术债 |
| N-FE-1（P1） | llm-records/page.tsx:256 删除全部记录失败 `.catch(()=>{})` 静默（破坏性操作无提示）；:230 列表加载静默 | 待整改（批次五） |
| N-FE-2（P1） | settings/page.tsx:398 主加载 `api.settings().catch(()=>undefined)` 无错误态——表单静默显示默认值，用户可能把默认值当现状保存覆盖 | 待整改（批次五） |
| N-FE-3（P2） | fmtTime 15 处重复且三种行为不一致（findings/detail/page.tsx:158 等） | 技术债 |
| N-FE-4（P2） | overview-tab.tsx 大片裸中文未走 i18n（1264-1268、1386-1423 等 20+ 处）；assets/page.tsx:246,390 等 | 记录（i18n 批次处理） |
| N-FE-5（P2） | tasks/page.tsx 4344 行内嵌 57 函数/~20 组件；17 个 >1000 行 tsx | 技术债 |
| N-FE-6（P2） | `biome check` 464 errors 中大头是 formatter 未执行（树未跑 format）；lint 规则 203 err 见 PJ-007 | 批次五处理 |

### 新发现（CI 取证，待定级）

- **N-CI-1（P1）**：scripts/devtest.ps1:69 设 `$env:ARTEX_PG_DSN`，但代码只认 `POJUN_PG_DSN`（config/config.go:205）→ Windows 本地全量测试静默假绿或误连 config.json 开发库（ARTEX→Pojun 改名残留）
- **N-CI-2（P2）**：docs/多语言工程规则.md:4 称 `scripts/i18n-check.mjs` 是「CI 门禁」，但三个 workflow 与 web/package.json 均未调用——文档声称的门禁实际不存在
- **N-CI-3（P3）**：SHA256SUMS（release.yml:133-135）不含 install.sh 自身；curl|bash 主锚点只剩 TLS
- **N-CI-4（P3）**：release.yml:46 Go 版本硬编码 "1.26" vs ci.yml:35 go-version-file: go.mod——发布与 CI 工具链来源不同
- **N-CI-5（P3）**：scripts/check_install_sh.sh / check_start_sh.sh 不被任何 workflow 引用（CI 只跑 install_listen/install_resource 两脚本矩阵）
- **N-CI-6（P3）**：biome lint 在 ci.yml:84-86 有记录地豁免（存量 75→现测 203 error），husky 可 --no-verify 绕过

## 待处理事项

- 收取五路取证（架构/数据库/前端/部署/CI）→ 交叉验证
- PJ-002/003/005/006/008/009/010 复核
- 问题分级清单 + 整改批次规划

## 已确认问题数量

- 复核确认 4（PJ-001/004/007/011）+ 新发现待五路汇总

## 已修复问题数量

- 0

## 未验证问题

- PJ-002/003/005/006/008/009/010（等证据）

## 当前阻塞事项

- 无（等待五个取证子代理返回）

## 下一步工作计划

1. 收取证结果 → 交叉验证关键声明
2. 完成 PJ 全表复核 → 输出 03-问题清单与优先级.md
3. 按 P0→P3 分批整改（每批 diff 自查+回归）
4. 阶段五验证回归 + 九件文档定稿
