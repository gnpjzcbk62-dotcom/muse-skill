# muse-skill

收集 Muse 用得上的 GitHub 开源项目。

这里收录能帮助 Muse 这类个人 Agent 扩展能力的开源项目：Agent Skills、MCP 服务、浏览器自动化，以及值得参考的 Agent 应用与清单。Star 数为 2026-12-24 收录时的数据，仅供参考。

## Agent Skills

可复用的技能包与技能工具，是给 Agent 增加新本事最直接的方式。

| 项目 | Star | 用途 |
| --- | ---: | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | 211k | Agent Skills 官方公开仓库，技能格式与示例的参考来源 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 356k | 面向真实工程场景的技能集，来自作者自己的 .agents 目录 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 126k | 生产级工程技能，面向 AI 编程 Agent |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | 45k | 开放的 Agent Skills 工具，可用 `npx skills` 管理技能 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55k | 大型可复用技能库，支持多种 Agent 工具 |

## MCP 服务

MCP（Model Context Protocol）让 Agent 能以统一方式连接外部工具和数据源。

| 项目 | Star | 用途 |
| --- | ---: | --- |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 93k | MCP 官方参考服务实现 |
| [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | 100k | MCP 服务大清单，找现成连接器先看这里 |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | 36k | GitHub 官方 MCP 服务，操作仓库、Issue 和 PR |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | 41k | Playwright MCP 服务，让 Agent 操作浏览器 |
| [awslabs/mcp](https://github.com/awslabs/mcp) | 10k | AWS 官方开源 MCP 服务集 |

## 浏览器自动化

让 Agent 能打开网页、填表单、完成多步骤的线上任务。

| 项目 | Star | 用途 |
| --- | ---: | --- |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 124k | 面向 AI Agent 的浏览器基础设施 |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | 57k | 面向 AI Agent 的浏览器自动化命令行工具 |
| [browseros-ai/BrowserOS](https://github.com/browseros-ai/BrowserOS) | 15k | 为 Agent 打造的浏览器 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11k | 让 Agent 使用真实的已登录浏览器，不打扰日常工作 |

## Agent 应用与清单

找灵感、看别人怎么把 Agent 做成实际应用。

| 项目 | Star | 用途 |
| --- | ---: | --- |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 149k | 100+ AI Agent、Agent Skills 与 RAG 应用合集 |
| [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) | 31k | AI 自主 Agent 清单 |

## Muse 专用工具

专为 Muse 生态做的开源工具：一半帮 Muse 获取信息、干活，一半让它自己发现技能、体检和管理自己。本节 Star 数为 2026-12-27 收录时的数据，仅供参考。

| 项目 | Star | 用途 |
| --- | ---: | --- |
| [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) | 756 | 免登录读 X 推文、评论与主页，多语言搜索 X、追踪趋势，无需 API Key |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 126k | 一个 CLI 读 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书，零 API 费用 |
| [shuo4476-ship-it/muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning) | 731 | 主动学习技能：Muse 遇到不会的先去 GitHub 学习，经用户确认后使用，并沉淀为记忆和技能 |
| [HUANG-J-J/muse-skill-scout](https://github.com/HUANG-J-J/muse-skill-scout) | 69 | 上 X 找被真人点赞收藏的技能仓库，回 GitHub 核实，并给有风险的 SKILL.md 标红旗 |
| [museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) | 2.1k | Muse 图片与视频提示词精选集，带效果预览、来源和结构化数据集 |
| [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) | 1.1k | Muse Video 提示词工作流：六段模板 → 生成 → 拼接 → 抽帧核验 |
| [zhenbai123/muse-skill-manager](https://github.com/zhenbai123/muse-skill-manager) | 104 | 技能管理中心：只读盘点已安装技能、健康体检，生成可视化管理面板 |
| [rinke-zk/muse-doctor](https://github.com/rinke-zk/muse-doctor) | 21 | 给 Muse 工作区做体检：查密钥泄露、危险指令、失效技能与过长上下文 |

## 前端设计（技能与库）

yang 指定的前端设计标准来源：做网页时按这六个项目处理配色、排版、动态材质与物理微交互，细则已提炼为本地技能 frontend-design-standard。本节 Star 数为 2026-12-31 收录时的数据，仅供参考。

| 项目 | Star | 用途 |
| --- | ---: | --- |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 135k | 给编程 Agent「品味」的技能包：艺术指导与去模板感的排版规则，替代模板感的 AI 页面 |
| [gka/chroma.js](https://github.com/gka/chroma.js) | 10.7k | 颜色转换与色阶生成库，由一个主色推导整套协调色板 |
| [paper-design/shaders](https://github.com/paper-design/shaders) | 4.3k | 零依赖 WebGL 着色器库：液态金属、流动渐变等动态材质 |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 69.4k | 设计工程技能集：微交互打磨的时长、曲线与弹簧经验规则（已安装） |
| [motiondivision/motion](https://github.com/motiondivision/motion) | 37.9k | 现代动画库（Framer Motion 继任者），弹簧物理与手势动画 |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | 20.7k | GSAP 官方 AI 技能：核心动画、ScrollTrigger 滚动编排与性能实践（已安装） |

## 收录原则

- 只收录真实存在、仍在维护的开源项目，收录前核实仓库与简介。
- 优先能直接增强 Muse 能力的项目：技能、连接器、浏览器与自动化。
- 每条注明用途，方便日后按需取用，而不是只堆链接。
