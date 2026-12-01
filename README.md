# PHM 毕设 Demo

10 条工业设备 PHM 合成样本，用于第 15 题的自动节点证据需求推导、多智能体任务图规划和离线演示。数据采用 UTF-8 JSON Lines（JSONL），每行一条记录。场景编号为 `PHM-001` 至 `PHM-010`。

[系统设计文档](system-design.md)覆盖工作流上下文问答、AgentSpec 智能体创建、工具方法选择、行动组合复用及 BPMN 创建和导入。

[lc-phm 仓库使用与毕设适配分析](lc-phm-integration-analysis.md)梳理实际代码入口、离线回放方法、平台现有能力和母线案例联调顺序。

## 直流母线漏电完整案例

按《PHM智能体三个研究课题示例案例》单独建模的母线漏电预案。包含变更清单确认、按支路取证、范围扩查、处置审批和复测收尾。回放使用文字阈值 0.5 MΩ，知识文件同时保留图示阈值 1 MΩ、来源和待审状态。

- [BPMN 工作流](cases/dc_bus_leakage/workflow.bpmn)
- [行动定义、组合和 S1–S6 任务图](cases/dc_bus_leakage/actions.json)
- [知识规则、D 矩阵、冲突和回放数据](cases/dc_bus_leakage/knowledge.json)
- [现场问答原型](cases/dc_bus_leakage/workflow-qa.html)与[系统接入设计](cases/dc_bus_leakage/qa-design.md)

## 数据文件

- `data/requests.jsonl` 为规划输入。每条包含模拟已发布预案、当前自动节点、故障快照、前序人工结果、时间窗、设备与测点关系、规则知识、角色权限、动作组合和节点交付 Schema。
- `data/evaluation.jsonl` 为离线评估数据。用 `id` 和 `version` 对齐输入。每条包含参考证据需求、一个可接受的参考 DAG、权限缺项、模拟工具输出、期望节点结果及预案分支。生成规划时只读取 `requests.jsonl`。

`workflow` 描述预案流转，`reference_plan` 展开当前自动节点 `N3`。`action_library.combinations` 提供候选动作及适用条件。任务之间的先后关系由 `input_bindings` 和 `edges` 表达。`request_pointer` 使用 JSON Pointer 指向当前输入记录，`node_id` 和 `port` 指向上游任务的输出。同一动作可绑定不同测点或时间窗。

## 场景索引

编号链接打开各场景的 BPMN 2.0 XML 源文件。图形布局内嵌在文件中，可导入 BPMN 建模器查看。模型展开了参考任务图，使用并行网关表示同时取证，用排他网关决定直接记录或转人工。PHM-007 的规划被权限阻断，子流程只建模权限检查与阻断记录。模型用于演示，运行服务任务需要单独绑定流程引擎。

1. [PHM-001 直流母线绝缘下降](workflows/PHM-001.bpmn)。覆盖全部变更馈线，统一单位后比较最低值。
2. [PHM-002 循环泵疑似汽蚀](workflows/PHM-002.bpmn)。按时刻和转速对齐入口绝压、水温与振动。
3. [PHM-003 引风机轴承温升](workflows/PHM-003.bpmn)。在线值过期时，按条件采用签名巡检。
4. [PHM-004 减速箱啮合异常](workflows/PHM-004.bpmn)。先由实测转速生成频谱检索范围，再复核啮合峰。
5. [PHM-005 空压机滤芯压降](workflows/PHM-005.bpmn)。保留差压变送器和上下游压力差算之间的冲突。
6. [PHM-006 变压器油中氢气升高](workflows/PHM-006.bpmn)。在线趋势可查，本设备实验室记录缺少访问权限。
7. [PHM-007 液压执行器保压异常](workflows/PHM-007.bpmn)。唯一可接受的保压曲线缺少对象权限，规划阻断。
8. [PHM-008 数控主轴检修复测](workflows/PHM-008.bpmn)。匹配试验程序和转速后比较检修前后的振动与壳温。
9. [PHM-009 板式换热器端温差升高](workflows/PHM-009.bpmn)。流量查询有权限，回放时返回空数据，需保留缺项。
10. [PHM-010 输送机轴承劣化](workflows/PHM-010.bpmn)。报告三日振动趋势，记录剩余寿命的估计条件。

`complete` 表示规划找到了所有必需证据的获取路径，`partial` 表示只能规划部分取证，`blocked` 表示没有可用的取证子图。规划状态和执行结论是两个字段。例如 `PHM-009` 的规划状态是 `complete`，回放节点结果是 `insufficient_evidence`。

## 读取示例

在本目录下运行 Python 3 即可读取所有规划输入。

```python
import json
from pathlib import Path

with Path('data/requests.jsonl').open(encoding='utf-8') as stream:
    requests = [json.loads(line) for line in stream]

print(requests[0]['id'], requests[0]['goal']['task_text'])
```

直流母线样本参考工作区的《PHM 智能体三个研究课题示例案例》，并为演示改写了规则和数值。其余样本按工作区研究背景中的规划接口新构造。设备、规程、阈值、记录和参考结果均属模拟，专业规则尚未经过现场专家审核。查询工具以离线回放记录表示。
