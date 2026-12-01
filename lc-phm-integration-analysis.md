# lc-phm 仓库使用与毕设适配分析

本报告对应 `lc-phm` 的 `develop` 分支、提交 `6d29d879`。建议把毕设接入平台现有链路：**Java/Flowable 管业务流程，Python 保留 Leader 接口并扩展节点内规划，前端运行跟随页承接人工提问和确认**。毕设重点放在根据上下文回答问题、推导证据需求，以及将需求映射为可复用的 AgentSpec 行动任务图。首轮适配从母线漏电的 `N3` 自动节点开始。

## 1. 仓库怎么读

1. **从业务主链路入手。** 依次读预案画布的保存和发布、Java 预案部署、自动节点委派、Python Leader、Java 节点结果回写。用一个母线节点贯穿阅读，逐步核对同一字段在哪里产生、在哪里使用。根 README 中的“后续 Flowable”和部分阶段文档是历史描述。发布与节点运行以当前代码为准。[仓库 README](../lc-phm/README.md) · [预案 API](../lc-phm/frontend/src/pages/plans/api.ts) · [PlanDeployService](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/deploy/PlanDeployService.java) · [AgentDelegate](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/delegate/AgentDelegate.java) · [Leader](../lc-phm/agent/phm_agent/engine/leader.py)
2. **前端 `frontend/`。** 用 Umi/React、Ant Design 和 AntV X6。预案画布已有草稿、保存、详情回载和发布请求。运行跟随页的记录、图和节点过程来自页面级模拟数据。智能体编辑页也有模拟加载、占位对话和禁用的模型选择控件。工作流编辑可沿用现有画布，运行跟随页可复用版面并替换数据来源，智能体创建可从现有编辑页扩展。[路由](../lc-phm/frontend/config/routes.ts) · [预案画布](../lc-phm/frontend/src/pages/plans/canvas/index.tsx) · [运行跟随详情](../lc-phm/frontend/src/pages/plan-follow/detail/index.tsx) · [智能体编辑页](../lc-phm/frontend/src/pages/agent/editor/index.tsx)
3. **Java 后端 `backend/ruoyi/`。** PHM 预案和实例走 `ruoyi-flowable`。草稿使用 X6 图，发布时归一化、验证并生成 Flowable BPMN。平台已有正式发布版本、实例快照、节点轮次和人工结果提交。仓库另有通用 `ruoyi-workflow` 模块，连 PHM 实例时用 `/api/workflow/instance` 这组接口。[PHM 预案控制器](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/controller/PhmPlanController.java) · [PHM 实例控制器](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/controller/WorkflowInstanceController.java)
4. **Python 智能体 `agent/phm_agent/`。** `main.py` 装配 FastAPI。`/api/leader/executeTask` 是 Java 自动节点的正式调用口。另有 `/api/v1/agent/trigger`、`resume` 和会话接口，可用于独立运行与调试。当前 `LeaderService.execute_task` 已调用 `default_engine`，并将 `workflow_data.output_data` 转为 `candidate_answer`。仓库较早的母线适配文档仍写 Leader 只返回占位值。建议先看请求/响应模型再看执行代码。[FastAPI 主入口](../lc-phm/agent/phm_agent/main.py) · [Leader 接口](../lc-phm/agent/phm_agent/api/leader_routes.py) · [请求和响应模型](../lc-phm/agent/phm_agent/schemas/agent_task.py) · [Leader 执行](../lc-phm/agent/phm_agent/engine/leader.py) · [历史适配分析](../lc-phm/agent/PHM_母线漏电_接口适配分析.md)
5. **样例与测试。** `agent/examples/` 用来核对请求结构，`agent/flow_opt_test/` 是单独的 Python 测试运行器。预案生命周期文档的测试结果要结合其 stub 范围理解。浏览器 profile、缓存、历史日志和临时配置可从日常源码阅读中排除，尤其不要把缓存配置当成当前服务配置。[智能体最小输入](../lc-phm/agent/examples/minimal_input.json) · [离线回放说明](../lc-phm/agent/flow_opt_test/README.md) · [预案生命周期测试记录](../lc-phm/plan-lifecycle-test.md)

## 2. 先怎么使用

### 低成本入口：离线回放

当前检出的 `agent/.venv` 指向另一台机器的 Python 路径。可以在系统临时目录重建独立环境，从 `lc-phm` 仓库根目录执行：

~~~powershell
$auditEnv = Join-Path ([System.IO.Path]::GetTempPath()) 'lc-phm-replay-venv'
python -m venv $auditEnv
$replayPython = Join-Path $auditEnv 'Scripts/python.exe'
& $replayPython -m pip install PyYAML 'pydantic>=2,<3'
& $replayPython -X utf8 agent/flow_opt_test/run_flow.py --mock
& $replayPython -X utf8 agent/flow_opt_test/run_flow.py --mock --mock-variant node_leak_confirm_001=node_leak_confirm_001_fail
~~~

两次回放分别进入 **B 漏电定位**和 **C 复核处置**，各执行 3 个节点，输出 JSONL 和 Markdown/JSON 报告到测试目录的 `logs/`。本次在临时副本中实际运行过这两条命令。测试 YAML 与 `phm_demo` 中的母线 BPMN 是两套场景定义。测试脚本有一条边读取 fixture 的 `next_node`，这部分仅用于原有回放。毕设接入生产链路时由 Java 根据答题卡业务字段评估网关。[回放入口](../lc-phm/agent/flow_opt_test/run_flow.py) · [平台回放 YAML](../lc-phm/agent/flow_opt_test/workflows/wf_phm_bus_leak.yaml) · [毕设母线 BPMN](cases/dc_bus_leakage/workflow.bpmn)

### 联调入口：前端、后端和智能体分别启动

- **前端。** 使用 Node.js 20 以上版本并确保 npm 在 PATH 中。从 `frontend/` 执行 `npm ci` 和 `npm run dev`。检查 `config/proxy.ts` 的开发目标和路径重写，让请求落到自己的测试 Java 服务。`MOCK=none` 只关闭 Umi 的请求 mock，页面直接导入的 `mock.ts` 数据仍需在适配时替换。[前端脚本](../lc-phm/frontend/package.json) · [代理配置](../lc-phm/frontend/config/proxy.ts)
- **Java。** 使用 JDK 17、Maven 和独立测试库。参照 `backend/ruoyi/script/sql/postgres/` 中的基础库及 PHM SQL，按联调环境确认初始化顺序。配置 PostgreSQL、Redis 和本地要求的配套服务，再从 `backend/ruoyi/` 构建 `ruoyi-admin`。仓库 README 的构建入口是 `mvn -B clean package -P prod -DskipTests -pl ruoyi-admin -am`，本地联调按实际环境选择 profile，并用独立配置覆盖连接地址。`phm.python.leader-base-url` 对准自己的 Python 服务，默认 Java 服务端口见应用配置。[构建入口](../lc-phm/README.md) · [Java 应用配置](../lc-phm/backend/ruoyi/ruoyi-admin/src/main/resources/application.yml) · [PostgreSQL 脚本目录](../lc-phm/backend/ruoyi/script/sql/postgres/)
- **Python。** 从 `agent/` 建独立虚拟环境，按 `requirements.txt` 安装并记录实际可用版本，配置自己的模型来源后执行 `python start.py`。`pyproject.toml` 和 `requirements.txt` 的部分锁定版本不同，联调时选择一份依赖基线。默认端口 8000，如与 Umi 冲突，用 `APP_PORT` 调整并同步 Java 配置。先测 `GET /api/v1/agent/health`，再使用 `POST /api/leader/executeTask` 测节点答题卡。服务启动和真实推理依赖模型及工具环境。[Python 依赖](../lc-phm/agent/requirements.txt) · [启动脚本](../lc-phm/agent/start.py) · [模型配置读取](../lc-phm/agent/phm_agent/config/config_loader.py)

本次验证覆盖两条离线回放和隔离加载真实 Pydantic 请求/响应模型的字段检查。未启动 Java、前端和真实 Python 模型链路。当前检查时，Maven 与 npm 未在当前 shell 的 PATH 中，前端没有 `node_modules`，Java 没有预建 jar，Docker 引擎也未连接。因此上述联调步骤属于待完成的环境验证。

## 3. 毕设接在哪里

~~~mermaid
flowchart LR
  UI["运行跟随页 · 提问与确认"] --> CTX["Java 实例快照与权限"]
  CTX --> QA["毕设 · 工作流上下文问答"]
  QA --> UI
  QA -->|明确操作且符合当前节点| PLAN["毕设 · 证据需求与行动组合"]
  FLOW["Java / Flowable"] -->|AgentTaskRequest| LEAD["Python Leader"]
  LEAD --> PLAN
  PLAN --> REG["组合模板 · AgentSpec · 工具注册"]
  REG --> RUN["任务 DAG 执行与证据"]
  RUN -->|答题卡候选结果| LEAD
  LEAD -->|业务字段进入流程变量| FLOW
  RUN -->|加查结果回到实例证据| CTX
~~~

### A. 根据工作流上下文问答

运行跟随详情页先接已有 `getSnapshot`、`rounds` 和 `getHumanCard`。其中快照已有 `currentNodeId`、`releaseNo`、`faultId` 和有效轮次的 `output`，可用来解释“现在执行到哪里”“为什么进入审批”。问答请求只需前端提供实例 ID 与问题，服务端从登录身份和当前实例重新核对角色、节点、结果和范围。需要的规则、完整证据引用、取数时间窗、用户权限和版本标识应在服务端补齐。可以先在 Java 增加一个实例内问答入口，再转文档所述的 Python 处理逻辑。现有 `getHumanAdvice` 是读取已挂起的交互卡，适合复用卡片结构和呈现逻辑。自由提问、复合意图和澄清属于新增能力。[实例 API](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/controller/WorkflowInstanceController.java) · [快照与人机卡实现](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/service/impl/WorkflowInstanceServiceImpl.java) · [现场问答设计](cases/dc_bus_leakage/qa-design.md)

### B. 根据回答组合行动

保留 Leader 的 Java↔Python 业务接口。已绑定组合的节点，从冻结的工作流发布版本与节点 ID 解析组合版本。先确定必须取得的证据，再展开模板、绑定对象和时间窗，检查 DAG、角色及工具范围。对话操作也调用同一规划器，以结构化意图、当前节点和用户确认状态作为输入。这样自动节点和加查问答可共享同一个模板和智能体。首版可在 Python 侧提供组合规划入口，并在 Leader 选择受管节点的执行路径。Java 接收结构化结果并维护流程状态。[Leader 入口](../lc-phm/agent/phm_agent/api/leader_routes.py) · [现有 AgentEngine](../lc-phm/agent/phm_agent/engine/agent_engine.py) · [毕设系统设计](system-design.md)

- **已能复用的请求字段。** `trace_id`、`instance_id`、`tenant_id`、`node_id` 关联实例与节点，`fault_raw_data` 提供告警事实，`instance_effective_results` 提供本实例有效结果，`node_answer_sheet_schema` 表达本节点需要提交的字段，`run_snapshot` 承载现有模型和工具版本信息。当前自动委派把各有效轮次映射成输出值列表。按 `N2` 等节点编号精确绑定时，建议从实例快照取得轮次元数据，或为受管节点扩展带 `node_id`/`round_no` 的上下文，保留现有调用兼容性。[Java 委派装配](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/delegate/AgentDelegate.java) · [Python 契约](../lc-phm/agent/phm_agent/schemas/agent_task.py)
- **需要补的节点约束。** 将真实的工作流发布版本、组合版本、AgentSpec 版本和工具绑定冻结到可追溯记录。Leader 已把答题卡 schema 放进 `business_context`。当前链路仍需要在受管组合返回前对必填字段、类型、单位和证据引用做显式校验。输出 `candidate_answer` 只含节点业务字段，`evidence_list` 带证据引用。Java 将业务字段写入 `agent.*`，再按发布时定义的条件流转。[Leader 输出映射](../lc-phm/agent/phm_agent/engine/leader.py) · [AgentDelegate](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/delegate/AgentDelegate.java)
- **确认和执行。** 人工提问产生的补录、加查或暂停提案要携带实例、节点和版本。确认时重新校验提案范围和权限，结果进入证据或人工任务记录。正式提交继续走 `submitHumanResult`。审批和现场设备处置留在人工任务。[实例 API](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/controller/WorkflowInstanceController.java)

### C. AgentSpec、工具方法和编排配置

现有 Python 服务用 YAML、环境变量和 `TOOL_MAP` 配置模型及工具，代码里已有 `query_udp_data`、`search_knowledge_base`、`query_ticket_info`、`query_device_history`。它们可以作为**工具目录第一批候选**。UDP 和工单/历史能力含模拟实现，知识库实现也有配置和回退路径。母线 N3 需要按支路、时间窗返回绝缘电阻与证据，先实现一个符合该契约的回放工具，再接真实测点。核对工具参数、限制和数据来源后再注册到下拉框。[现有工具绑定](../lc-phm/agent/phm_agent/engine/agent_engine.py) · [UDP 工具](../lc-phm/agent/phm_agent/tools/udp_data.py) · [知识检索工具](../lc-phm/agent/phm_agent/tools/knowledge_base.py) · [工单工具](../lc-phm/agent/phm_agent/tools/ticket_query.py)

在现有智能体编辑页增加 `model_name`、`url`、`apikey`、功能描述与方法下拉框。服务端生成和校验标准 AgentSpec，单独保存密钥引用和工具版本绑定，运行时再由适配器将 AgentSpec 工具映射到 Python 可调用对象。组合从已发布智能体中选择执行者。模型、智能体、组合和节点的版本应分别维护。仓库当前的 `agent_override` 可以调整节点级工具和提示词，但 Java 的 Leader 请求没有定义这个字段，也没有确认它能提供 AgentSpec 版本和组合复用。将它用于独立实验或旧路径兼容，毕设的执行入口走明确的组合及智能体版本解析。[智能体编辑页](../lc-phm/frontend/src/pages/agent/editor/index.tsx) · [AgentInput](../lc-phm/agent/phm_agent/schemas/input.py) · [Leader 请求](../lc-phm/agent/phm_agent/schemas/agent_task.py) · [AgentSpec 表单与序列化设计](system-design.md)

### D. 工作流创建和 BPMN 导入

工作流创建复用预案画布和现有发布链路。当前 PHM 联调入口接受 X6 `{cells}` 并导出 BPMN。我在当前 PHM 控制器中未找到原始 BPMN 导入端点。前端的 `DocImportModal` 是 PDF 解析占位入口。建议新增 **BPMN → X6 草稿**适配，保留原 XML 和元素 ID 的映射，复用现有校验、发布和轮次审计。首版支持开始、结束、用户任务、委派服务任务、互斥网关和顺序流。对暂未支持的事件、子流程和多实例配置给出定位与人工映射。可将你的母线 BPMN 的 **N3 参考子流程收敛为一个组合委派任务**，内部的 S1–S6 交给执行器展开。验证规则面板中的条件从演示文件的 FEEL 转成平台支持的 JUEL/条件表达式。当前转换器会生成 `n_` 前缀的运行节点 ID，要保存来源 BPMN 元素、X6 节点和运行 ID 对照。[PHM 预案控制器](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/controller/PhmPlanController.java) · [PDF 导入占位](../lc-phm/frontend/src/pages/plans/DocImportModal.tsx) · [BPMN 转换器](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/convert/DefaultX6ToBpmnConverter.java) · [条件表达式校验](../lc-phm/backend/ruoyi/ruoyi-modules/ruoyi-flowable/src/main/java/org/dromara/flowable/condition/ConditionExprValidator.java)

## 4. 母线案例的实施顺序

1. **接 N3，只跑合成回放。** 从 N2 的有效人工结果绑定馈线 3、4，取 `09:00–10:00` 时间窗。支路查询与判据查询并行，历史案例仅作参考。全部必需对象均返回证据或明确缺项后汇总，输出 `candidate_state`、`readings_mohm`、`minimum_mohm`、`minimum_feeder_refs`、`evidence_refs`、`conflict_refs` 和 `missing_targets`。保持支路级演示口径，单列接口模块独立证据缺口。Java 使用已选演示阈值 0.5 MΩ 和业务最低值 0.28 MΩ，进入 `N6_AUTH` 人工审批。保留 1 MΩ 图示阈值及冲突标识 `CF-01`。本次已核对样例的输入和候选值适配实际 Leader DTO 形状，以及 BPMN 存在该审批边。[母线行动库](cases/dc_bus_leakage/actions.json) · [知识与回放](cases/dc_bus_leakage/knowledge.json)
2. **接运行跟随页。** 在 N3 展示已返回、待返回和缺项，在 `N6_AUTH` 用证据解释为什么进入审批。在 `N6` 对“馈线 3 约 0.3、先别往下走、查馈线 2”生成补录、澄清和只读查询三项。追加查询没有数据时回报空结果。验证旧提案遇到实例推进时会被拒绝或需要重新确认。[问答原型](cases/dc_bus_leakage/workflow-qa.html)
3. **验证复用再做注册编辑器。** 让 N5 和第二个工作流节点引用同一绝缘检查组合版本，只改变支路范围、时间窗、规则和结果映射。先验证模板契约和版本固定，再接 AgentSpec 编辑、工具下拉框和模型测试。
4. **补 BPMN 导入和实验。** 将毕设母线 BPMN 导入为可编辑 X6 草稿，验证人工节点与网关的往返语义。随后用已有 10 条样本比较固定组合基线和上下文规划。分别评估问答证据来源、意图拆分、计划覆盖、对象/时间窗绑定、依赖和授权；单独统计执行时无数据、资源不可用等情况。[10 条合成规划输入](data/requests.jsonl) · [离线评估参考](data/evaluation.jsonl)

毕设验收可先锁定两个可观察结果：**同一句“查馈线 2”随节点变化给出不同的范围或提案**，以及 **N3、N5 与另一工作流能复用同一组合版本并生成正确的支路任务**。这两项分别对应上下文问答和行动组合，能在一次母线演示中验证。
