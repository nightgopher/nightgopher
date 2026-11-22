# Hwj

把开发中的问题，做成可复用的工具。

围绕个人 Agent 基础设施持续构建：完成不以文档勾选为准，而以合并、部署与生产环境复测为准。Evidence before status.

## 核心项目（可安装，值守运行中）

| 项目 | 定位 |
| --- | --- |
| [EasyAgent](https://github.com/nightgopher/easyagent) | Go 实现的个人 Agent 运行时：会话压缩、工具与技能体系，CLI / 桌面 / 移动端三端入口，SDK 与应用分层，自动更新器保持最新 |
| [EasyGateway](https://github.com/nightgopher/easygateway) | 统一 OpenAI 兼容 LLM 网关：多模型路由与 fallback、请求归档与可观测；迷你主机 systemd 常驻，健康才切换、失败自动回滚 |

一条链路：多端入口 → Agent 运行时 → 统一网关 → 运行值守 → 经验沉淀。

## 其他入口

- [技能广场](https://nightgopher.github.io/easy-suite/skills/) — 自研 Agent 技能的发布与安装
- [Easy Suite 产品官网](https://nightgopher.github.io/easy-suite/) — EasyAgent × EasyGateway 官网与博客
- [go-learning-for-java-dev](https://nightgopher.github.io/go-learning-for-java-dev/) — 面向 Java 开发者的 Go 交互教学
- [个人站](https://nightgopher.github.io/)
