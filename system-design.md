# PHM 工作流问答与智能体行动组合系统设计

本文设计一个面向工业设备排查的系统。现场人员在当前工作流任务中提问，系统根据可见证据回答。问题包含明确的操作目标时，系统从组合库选择适用组合，以标准 AgentSpec 定义的智能体为行动单元，生成并执行本次任务图。管理员可通过表单创建工具行动智能体，也可以新建工作流或导入已有的 BPMN 文件。

## 1. 系统结构

~~~mermaid
flowchart LR
    U[现场人员] --> Q[工作流上下文问答]
    W[BPMN 引擎] --> C[实例上下文]
    K[规则和证据] --> C
    C --> Q
    Q --> R[带依据的答复或澄清]
    Q -->|明确的操作意图| P[行动组合规划]
    W -->|自动节点触发| P
    C --> P
    L[可复用组合库] --> P
    A[AgentSpec 智能体库] --> P
    P --> G[任务图校验和确认]
    G --> E[智能体执行器]
    A --> E
    E --> T[工具方法注册表]
    E --> O[证据和结构化结果]
    O --> K
    O -->|节点约定的输出| W
~~~

- **BPMN 引擎**维护实例的当前节点、任务状态和分支条件。工作流节点可以触发行动组合。排查人员也能在当前节点提出追加操作。
- **工作流上下文问答**读取实例、设备、可见证据、规则和权限。答复包含文字、出处和结构化意图。事实类问题可以直接答复，操作意图不清楚时先澄清。
- **行动组合规划**接收结构化意图或自动节点请求，在已绑定或允许的模板中选择组合，绑定参数，生成任务图并校验执行条件。
- **智能体执行器**按任务依赖调用已发布的 AgentSpec 智能体，将任务输入、工具证据和结构化结果关联到实例。BPMN 引擎依据节点契约接收结果并计算下一节点。

一次操作可追溯到工作流版本、BPMN 节点、组合版本、智能体版本、工具版本及证据来源。现场人员在同一个对话中能看到答复、等待确认的提案，以及执行后真正取得的结果。

## 2. 工具行动智能体的创建

管理员在「智能体库 → 新建工具行动智能体」中填写以下信息。

- **名称和功能描述**。名称用于在组合编辑器中查找。功能描述说明适用对象、要完成的任务和预期结果，映射到 AgentSpec 的名称、描述及任务指令。管理员可以预览系统提示和输入输出契约。
- **模型名称 `model_name`**。例如 `demo-model`。首版的 OpenAI 兼容连接配置将它映射到 AgentSpec 的 `OpenAiCompatibleConfig.model_id`。
- **模型服务地址 `url`**。指定推理服务基础地址，映射到 `OpenAiCompatibleConfig.url`。界面根据连接类型说明地址格式。服务端验证目标地址属于允许的模型服务，并用指定模型进行连通测试。
- **API Key `apikey`**。创建时以密码输入框提交，也可选择已保存的模型凭据。保存后仅显示凭据名称和掩码。运行时由模型连接适配器根据 `credential_ref` 取得密钥。导出的 AgentSpec、组合、BPMN、模型提示和日志均不包含密钥明文。
- **工具方法**。用可搜索的下拉框多选，至少选择一个方法。选项来自工具注册表，显示方法名、版本、功能、读写类型及参数。只列出有管理或使用权限且允许该智能体角色绑定的已启用方法。选择后展示输入字段、输出结构和权限要求，便于发现选错方法。
- **输入输出与运行约束**。保存智能体的任务输入、结构化输出、允许角色和超时。智能体能调用的方法以已选列表为边界。执行时进一步按当前节点和任务对象缩小范围。

创建过程为**保存草稿 → 测试模型连接 → 用合成输入测试智能体 → 校验并发布**。模型连接测试只验证凭据、地址和模型的可用性。智能体测试还要校验工具签名和输出结构。下拉选项的具体运行入口由平台维护，创建表单保存方法引用和版本。改变方法输入输出或智能体行为时发布新版本，旧组合保留其已绑定版本。

### AgentSpec 与平台字段

首版选用 **Oracle Open Agent Spec**，以 `pyagentspec 26.3.1` 为文档中的验证基准。平台从表单生成标准 `Agent`、`OpenAiCompatibleConfig` 和 `ServerTool` 等组件，使用 SDK 序列化并回读校验。运行器加载标准定义，通过工具名与平台注册表的版本化绑定调用实际方法。凭据引用、角色权限、启停状态、审批策略和绑定信息保存在平台记录中。SDK 的标准定义和可连接真实工具的运行环境是两项发布检查。模型兼容性、凭据注入及方法分派由平台运行适配器负责。[Open Agent Spec](https://github.com/oracle/agent-spec) · [PyAgentSpec 26.3.1](https://pypi.org/project/pyagentspec/26.3.1/)

下面是支路查询智能体的 AgentSpec 生成示例。`tool.name` 是运行时查找方法绑定的名称。示例 URL 和模型名是占位数据。

~~~python
from pyagentspec.agent import Agent
from pyagentspec.llms import OpenAiCompatibleConfig
from pyagentspec.property import StringProperty
from pyagentspec.serialization import AgentSpecDeserializer, AgentSpecSerializer
from pyagentspec.tools import ServerTool
from pyagentspec.versioning import AgentSpecVersionEnum

tool = ServerTool(
    name="query_feeder_insulation",
    description="查询指定馈线在给定时间窗内的绝缘记录或缺项。",
    inputs=[
        StringProperty(title="feeder_id"),
        StringProperty(title="window_start"),
        StringProperty(title="window_end"),
    ],
    outputs=[StringProperty(title="evidence_json")],
)
agent = Agent(
    name="feeder_insulation_reader",
    description="为排查任务提供指定馈线的只读绝缘证据。",
    llm_config=OpenAiCompatibleConfig(
        name="demo_model_connection",
        model_id="demo-model",
        url="https://model.example.invalid/v1",
    ),
    system_prompt="按任务指定的馈线和时间窗查询。保留读数来源，缺证据时说明缺项。",
    tools=[tool],
)
spec_json = AgentSpecSerializer().to_json(
    agent, agentspec_version=AgentSpecVersionEnum.v26_3_1
)
AgentSpecDeserializer().from_json(spec_json)
~~~

示例方法返回 JSON 字符串作为传输值。平台执行时将其解析为证据对象，按工具注册的输出结构校验设备、馈线、取数窗口、读数、单位、证据来源和缺项。方法在注册表中使用独立的稳定 ID，例如 `tool.insulation.query@1`。同一个已登记方法可绑定给多个智能体，运行时只授权本次任务所需的工具和对象。

## 3. 行动组合如何跨工作流复用

系统将**工具方法、智能体、行动组合、工作流节点绑定**分为四类配置。工具方法是智能体可调用的能力。自动行动由一个智能体版本执行，同一个智能体可以在组合中出现多次，每次绑定不同的参数。人工确认和现场处置仍由对应 BPMN 人工任务承接，智能体提供证据和提案。

- **工具方法**保存方法 ID、版本、参数结构、输出结构、适用对象、权限、读写类型和执行入口。
- **智能体版本**保存 AgentSpec、模型凭据引用、工具方法绑定、角色及运行参数。组合引用固定版本。
- **组合模板**保存输入、输出、适用条件和可执行任务 DAG。每个任务注明智能体版本、输入来源、输出端口和依赖。模板可声明对输入集合并行展开、必要取证和可选取证。对象、时间窗和规则版本作为参数传入。
- **工作流节点绑定**保存工作流版本、BPMN 元素 ID、允许调用的组合版本、触发方式、参数映射和结果映射。绑定可以指向固定组合，也可以从为该节点配置的候选组合中按适用条件选择。

组合编辑器支持从下拉框选择已发布的智能体版本、绑定参数源、连接前后依赖并预览任务图。发布时检查参数缺失、输入输出结构不匹配、循环依赖、不可访问的工具和空的必需边界输出。运行时再次用实例数据检查节点权限、对象范围和前置条件。必要证据缺失时，可返回可执行部分及缺项。任务失败或返回空数据时，执行器记录状态和证据缺口。

以 `combo.check-insulation@1` 为例，定义三个主要输入 `feeder_ids`、`window`、`rule_ref`。运行时为每条馈线实例化一个「支路绝缘查询智能体」，可与「阈值知识智能体」和可选的「历史案例智能体」并行。汇总智能体等待每项返回证据或明确缺项后，核验覆盖并生成摘要，审核智能体提交候选结果。以下节点可以共用这套定义：

- **母线漏电 N3**。`feeder_ids` 取责任人确认的变更馈线清单，本次为馈线 3、4。输出映射到变更支路读数、最低值和证据引用。
- **母线漏电 N5**。`feeder_ids` 取尚未检查的馈线，前序有效证据作为可选输入。输出合并为扩大排查后的候选结果。
- **其他直流配电柜的绝缘复核流程**。只要设备范围、测点和规则符合模板适用条件，就可以绑定同一版本，并提供本柜的对象和时间窗。

已运行实例固定工作流、组合、智能体和工具的版本。模板升级后，由工作流维护者审查参数兼容性，再更新节点绑定并发布新工作流版本。

以下是 N3 的平台绑定示例。`context` 访问当前实例快照，`node_output_map` 左侧为节点产出字段，右侧为组合输出字段。N5 可沿用该组合版本，只需调整输入和输出映射。

~~~json
{
  "workflow_ref": "dc-bus-leakage@1",
  "bpmn_node_id": "N3",
  "trigger": "automatic_node",
  "combination_ref": "combo.check-insulation@1",
  "input_bindings": {
    "feeder_ids": "context.previous_results.N2.changed_feeder_ids",
    "window": "context.windows.current",
    "rule_ref": "context.rules.branch_insulation"
  },
  "node_output_map": {
    "candidate_state": "result.candidate_state",
    "branch_readings_mohm": "result.readings_mohm",
    "minimum_mohm": "result.minimum_mohm",
    "minimum_feeder_refs": "result.minimum_feeder_refs",
    "evidence_refs": "result.evidence_refs",
    "conflict_refs": "result.conflict_refs",
    "missing_targets": "result.missing_targets"
  }
}
~~~

## 4. 工作流创建和 BPMN 导入

工作流管理页提供**新建工作流**和**导入 BPMN**两个入口，两者都进入草稿编辑器。

1. **新建**。输入工作流名称和适用设备。在编辑器中添加开始、人工任务、自动任务、网关和结束节点，配置连线、人工提交项和分支条件。保存为 BPMN 2.0 XML 和对应节点绑定。
2. **导入**。上传 `.bpmn` 文件，解析 BPMN 2.0 XML，禁用外部实体解析。预览识别到的流程、节点、连线、条件和图形布局。检测悬空引用、重复 ID、不支持的元素或条件语言。保留原始文件供核对。缺少图形布局时允许补排版。
3. **配置节点**。自动任务的「行动组合」下拉框按节点契约显示可选版本，编辑人员配置触发方式、输入来源、输出映射、执行失败去向。人工任务配置责任角色、可提交字段及可由问答发起的操作。一个组合可以绑定到多个节点，不复制组合内容。
4. **校验和发布**。同时检查 BPMN、节点绑定和运行器支持范围。试跑可用合成输入验证条件和映射。只有校验通过的草稿才能发布。已有排查实例继续使用启动时版本。导入的定义保留其流程结构，含不受支持的执行语义时在编辑器中给出具体位置。平台独立保存节点绑定，因此可以先导入标准 BPMN，再配置组合。迁移到另一套本系统时，可另行导入绑定配置并校验引用版本。

在当前母线案例中，`N3` 已展开了参考任务图，适合查看 S1–S6 的设计。实际接入时，把「检查变更支路」部署为由组合执行器接管的自动任务，工作流对该节点只接收一次组合结果。参考子图用于展示，避免流程引擎和组合执行器重复调度同一批智能体。[母线漏电 BPMN 示例](cases/dc_bus_leakage/workflow.bpmn)

## 5. 问答触发、执行和回写

现场人员提问时，服务端构造一个工作流上下文快照，至少包括 `instance_id`、`instance_revision`、工作流版本、当前节点、用户身份和权限、本次可见证据、规则引用及允许的操作。问答结果同时携带自然语言答复和结构化意图。规划器读取意图类别、操作目标、对象、时间窗、证据引用及待澄清字段。它选择候选组合，并返回完整、部分可执行或阻断的计划状态及原因。

一次对话可拆成多项操作。以复测节点的原例为例，「馈线 3 约 0.3 MΩ」生成补录提案，「查馈线 2」生成只读查询提案，「先别往下走」进入澄清。系统在返回提案时显示会调用的组合、目标和效果。确认时重新校验当前节点、实例版本、人员权限和工具授权，以提案编号或节点执行编号去重。执行结果包含任务状态、读数或缺项以及证据来源。只有满足节点约定的输出才提交流程引擎。现场读数与已有系统读数保留各自的出处。[现场问答设计](cases/dc_bus_leakage/qa-design.md) · [母线规则及回放数据](cases/dc_bus_leakage/knowledge.json)

## 6. 首版实现与验收

1. **配置管理**。注册母线场景的只读查询、规程检索及案例检索方法。用创建表单配置模型和凭据，通过下拉框选择工具，生成并校验标准 AgentSpec。验证密钥掩码、校验失败提示及导出内容。
2. **组合复用**。建立一套绝缘排查组合，导入母线 BPMN，绑定 N3 与 N5。再从编辑器新建一个排查流程并复用同一组合版本。用不同馈线清单分别试跑，核对任务展开和结果映射。
3. **问答闭环**。跑通解释 N6_AUTH 的审批原因，以及 N6 复测阶段的追加只读查询和补录提案。验证同一句加查请求在不同节点的返回不同。验证缺权限、时间窗未定、无数据和实例已推进时的处理。
4. **分开评估**。问答侧检查节点识别、证据引用、缺项表达和意图拆分。组合侧检查模板选择、对象和时间窗绑定、DAG 依赖、运行权限及结果字段。合成回放覆盖完整计划、部分计划、权限阻断和工具返回空数据。
