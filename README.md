# 受控 AI Agent 与小 B 生产落地工程作品集

面向 **中小 B 业务交付与创业场景** 的受控 AI 系统工程作品集（FDE / AI Solutions Delivery）。

所有项目均来自真实业务痛点与生产运维需求，经严格脱敏与合成数据重构，遵循同一套交付原则：
**有边界的自主性（Bounded Autonomy） · 确定性护栏优先于模型自由发挥 · 成本可控、零重型云依赖、关键路径可验证。**

公开仓提供可本地复跑的离线样例与测试，真实运行数据另列历史验收摘要。

---

## 核心作品总览（3 主仓铁三角 + 2 份工程案例笔记）

| 作品 | 定位 | 解决的小 B 核心生产问题 | 关键指标与验证范围 | CI |
|---|---|---|---|---|
| **[`session-rule-assistant`](https://github.com/fitzzzz-z/session-rule-assistant)** | **规则裁决台 + Evals + Docker / MCP** | 防止大模型在低容错业务规则（课消／计费／条款）中编造条款、越权算账或静默误判 | • **公开离线复跑**：强制 `refuse → retrieve → calculate` 工具顺序与依据链 Trace；内置 `Dockerfile`/`docker-compose` + `/healthz` + 零依赖只读 **MCP Server**（SQLite FTS5 条款检索）；单测 **92/92**、冻结基线 **18/18** 零回退、`keyword` **17/29**<br>• **活模型历史测试**：29 题同批口语化改写演进（非留出集）：活模型 v1 **19/29** → v2 **29/29（100%，回退率 0%，单次 \$0.00013）** | [![Tests](https://github.com/fitzzzz-z/session-rule-assistant/actions/workflows/tests.yml/badge.svg)](https://github.com/fitzzzz-z/session-rule-assistant/actions/workflows/tests.yml) |
| **[`shadow-guardrail-runtime`](https://github.com/fitzzzz-z/shadow-guardrail-runtime)** | **影子模式 AI 决策与硬风控运行时** | 解决概率性模型输出直接触达执行层带来的资损、状态漂移与不可观测风险 | • **公开离线复跑**：零第三方依赖（Python 标准库 + SQLite WAL + 100 位 `Decimal` 账本）；固定种子合成回放复现（768 条账本 / 89 次风控拦截 / 16 次降级）；空目录单测 **34/34**<br>• **私有母工程历史观测**：母工程 **95/95** 测试 + **51.27h** 单进程零重启真实 Shadow 实测（952 次调用 / 33 次安全降级 / 6 次拦截；最长零降级窗口 **9.24h**，未宣称 72h 零降级） | [![Tests](https://github.com/fitzzzz-z/shadow-guardrail-runtime/actions/workflows/tests.yml/badge.svg)](https://github.com/fitzzzz-z/shadow-guardrail-runtime/actions/workflows/tests.yml) |
| **[`hermes-router`](https://github.com/fitzzzz-z/hermes-router)** | **多模型成本路由 + DAG 调度器 + 原生插件** | 解决中小团队接多模型 API 时的预算失控、廉价模型返工隐性开销与多任务写冲突 | • 零第三方依赖（Python 3.11+ 标准库 + SQLite WAL/FTS5），配置驱动零硬编码价格<br>• Git Worktree 隔离并发 + **3-Gate 混合验收**（写范围／脱敏扫描 → 单测 → 独立异构模型评审）<br>• **公开离线复跑**：双层记忆（Prompt Cache 冻结热层 + FTS5 冷层实绩账本）+ Hermes v2 原生插件；公开离线测试套件 **31/31** | [![Tests](https://github.com/fitzzzz-z/hermes-router/actions/workflows/tests.yml/badge.svg)](https://github.com/fitzzzz-z/hermes-router/actions/workflows/tests.yml) |
| **案例笔记 1：`多模型影子评测与回执审计架构`** | **多模型评测 Harness 设计** | 解决多模型横向对比中“结果出处不可证、型号静默漂移、凭据残留”问题 | • **脱敏案例／历史观测**：Adapter / Transport 解耦 + 运行时关停 20 项冗余插件；幂等账本 + 型号漂移熔断 + `attempts / sends / effective_intents` 三计数分离<br>• 7 类本地桩故障演练全通过（`attempts=9 / sends=5 / effective_intents=3`） | — |
| **案例笔记 2：`跨端最小权限与可验证灾备治理`** | **企业级上下文与自动化治理** | 解决多 Agent 并发写冲突、自动清理误删与“日志绿但恢复失败”假安全 | • **脱敏案例／历史观测**：外置卷 UUID 强校验 + 6 步双哈希写入协议；受控清理器 Broker 策略与 7 天租约账本单测 **105/105**<br>• 异地加密快照独立目录逐文件哈希恢复演练 **35 → 35（0 缺失 / 0 差异）** | — |

---

## 为什么这套三主仓组合适配中小 B 交付

中小 B 客户买单的不是“炫技 Demo”，而是**可控、算得清账、出事能兜底、小团队养得起**的生产系统：

1. **业务规则不编造（`session-rule-assistant`）**：模型只做可替换的意图路由，拒答、条款检索与数值计算全部由确定性代码执行，并用自动化 Evals 把每次 Prompt 迭代量化成通过率与单次成本。
2. **高风险执行有硬护栏（`shadow-guardrail-runtime`）**：离线回放与实时常驻共用同一套硬风控闸门与精确账本，模型超时或异常自动降级 `HOLD`，本地看板支持单策略启停与全局急停（Kill Switch）。
3. **多模型成本与质量可控（`hermes-router`）**：贵模型买判断力、便宜模型买吞吐量，通过 `Decimal` 预算锁、失败自动升档与异构模型复审，把“用便宜模型反而返工更贵”的隐性成本显性化并自动反馈给路由层。
4. **最小权限与可验证恢复（`case-notes/`）**：把“默认保留、例外才动”“凭据用完即毁”“恢复演练逐文件验哈希”落为自动化测试与可审计回执。

---

## 快速本地复现指南

### 1. 复现 `session-rule-assistant`
```bash
git clone https://github.com/fitzzzz-z/session-rule-assistant.git
cd session-rule-assistant
# 方式 A：Docker 一键启动（内置 /healthz 与结构化 JSON 日志）
docker compose up -d --build && curl -fsS http://127.0.0.1:8765/healthz
# 方式 B：作为零依赖只读 MCP Server 接入（Claude Desktop / Cursor / Antigravity / Hermes）
python3 -m api.mcp_server
# 方式 C：纯 Python 标准库本地跑全量单测与评测
python3 -m unittest discover -s tests -v
python3 eval/baseline/check_baseline.py
python3 eval/baseline/score_e2e.py
python3 eval/candidate/score_intent.py --mode mock-llm  # 仅验证接线与流程，不能复现活模型价格和成绩
```
> 注：`mock-llm` 仅用于验证本地接线与流程，不能复现活模型价格和评测成绩。

### 2. 复现 `shadow-guardrail-runtime`（空目录零依赖）
```bash
git clone https://github.com/fitzzzz-z/shadow-guardrail-runtime.git
cd shadow-guardrail-runtime
shasum -a 256 -c SHA256SUMS
./install.sh --verify-only
.venv/bin/python -B -m unittest discover -s tests -v
./install.sh   # 启动本地离线看板（默认 http://127.0.0.1:8876）
```
> 注：上述命令仅复现公开仓的合成回放与空目录 34 项单测；私有母工程历史观测（95 项测试、51.27 小时单进程零重启实测、最长零降级窗口 9.24 小时，未宣称 72 小时零降级）为独立历史记录。

### 3. 复现 `hermes-router`（Python 3.11+ 零依赖）
```bash
git clone https://github.com/fitzzzz-z/hermes-router.git
cd hermes-router
PYTHONDONTWRITEBYTECODE=1 python3.12 -m unittest discover -s tests -v
```

---

## 数据与安全边界声明
- 本作品集所有公开仓库与案例笔记均**不含真实客户、学员、订单、财务流水、内网 IP、本机绝对路径或任何 API 凭据**。
- 业务规则与风控逻辑均基于真实场景抽象，评测与演示全部运行于合成数据或固定种子回放集上。
