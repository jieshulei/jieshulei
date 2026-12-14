# AI 应用与全栈开发

我在深圳技术大学读计算机科学与技术，关注 AI 给出建议后，用户怎样找到依据、纠正错误，并在任务中断后继续工作。

**可以先试试 [相机海报审核](https://jieshulei.github.io/evidence-desk-public/#camera)**。同样写着 8K，相机拍摄和手机 App 导出需要分别查证。点开海报上的参数，就能对照手册原文。

| 项目与源码 | 值得看的一处设计 | 体验入口 |
| --- | --- | --- |
| [SpecGuard](https://github.com/jieshulei/evidence-desk-public) | 在 12 条有依据的开发样例中，前五段找齐证据的文案由 10 条增至 12 条。另提供只读 MCP 工具。 | [海报审核](https://jieshulei.github.io/evidence-desk-public/#camera) |
| [飞书设计需求预审](https://github.com/jieshulei/feishu-design-brief-review) | 两轮模型输出中，20 条模拟需求有 8 条字段不同。逐项核对后，只有确认过的修改才进入导出结果。 | [复核台](https://jieshulei.github.io/feishu-design-brief-review/) |
| [Novel Studio](https://github.com/jieshulei/novel-studio-portfolio) | 在 10 条留出提纲上，规则和模型各判对 8 条，错例不同。作者可以回到原文判断是否采纳建议。 | [离线工作台说明](https://github.com/jieshulei/novel-studio-portfolio#readme) |
| [Sentinel Flow](https://github.com/jieshulei/sentinel-flow) | 模拟告警送达后进程退出。375 条模拟收件各入账一次，其中 125 条在发送端仍需核对。 | [故障回放](https://jieshulei.github.io/sentinel-flow/) |
| [牌桌手记](https://github.com/jieshulei/poker-training-showcase) | 在浏览器里运行 Python 引擎，逐步复盘操作。前端验收记录包含 121 项测试。 | [在线试玩](https://graceful-gumdrop-3919c2.netlify.app/) |

我主要负责需求拆解、方案取舍和体验反馈，借助 AI 编程工具生成主要代码与测试脚本。表中数字来自各项目的样例实验和测试记录。
