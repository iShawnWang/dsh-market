# dsh-market

自建私有 [DeepSeek Harness](https://github.com/deepseek-ai) 插件市场

## 在 DSH 中添加本市场插件源

| 所在地区 | 索引地址 |
| --- | --- |
| 任意地区 | `https://raw.githubusercontent.com/iShawnWang/dsh-market/main/market/index.json` |
| 中国大陆 | `https://gcore.jsdelivr.net/gh/iShawnWang/dsh-market@main/market/index.json` |
| 中国大陆（备选） | `https://gh-proxy.com/https://raw.githubusercontent.com/iShawnWang/dsh-market/main/market/index.json` |
| 中国大陆（备选） | `https://ghfast.top/https://raw.githubusercontent.com/iShawnWang/dsh-market/main/market/index.json` |

1. 插件 → 实验性插件 → 开启 **自定义插件索引**。
2. 插件 → 发现 → 管理索引源… → 粘贴地址。索引源只能由用户添加。

## 插件列表

| 插件 | 介绍 | 分类 | 标签 | 版本 |
| --- | --- | --- | --- | --- |
| [dsh-plugin-hello](plugins/dsh-plugin-hello/README.md) | 示例插件：左侧边栏新增一个标签，点击后主区域居中显示 `Hello dsh-plugin` | 平台 | 示例 | 0.2.0 |
| [dsh-plugin-yq-release](plugins/dsh-plugin-yq-release/README.md) | 一句话把分支发到测试环境：自动合并到 GitLab 目标分支，发布 Spug 前端或触发小程序构建，最后给出发布结果卡片；合并冲突一律停下 | 发布部署 | 发版、内网 | 0.3.4 |
| [dsh-auto-proxy](plugins/dsh-auto-proxy/README.md) | 网络请求失败时提醒 agent「本机可能开着代理」，默认仍直连；试通过的代理地址会被记住，下一个会话可以直接用 | 工具 | 实验 | 0.3.0 |
| [dsh-plugin-zentao](plugins/dsh-plugin-zentao/README.md) | 侧边栏「禅道」：列出指派给我的 Bug，点开在面板内读详情（重现步骤、动态、属性、截图），只读不写 | 工具 | 内网 | 0.1.1 |
| [dsh-plugin-fe-homepage](plugins/dsh-plugin-fe-homepage/README.md) | 侧边栏「前端主页」：一个标签看全每个项目的开发、测试、预生产、生产地址，另有常用入口、接口环境和小程序发版步骤 | 工具 | 内网 | 0.1.5 |
| [dsh-plugin-kanban](plugins/dsh-plugin-kanban/README.md) | 侧边栏「看板」：拖动卡片在待规划、待办、进行中、待验收、已完成之间流转，可以在对话里让智能体建卡，点「开始执行」为这张卡新开一个会话 | 工具 | — | 0.2.1 |

## 新增修改插件

新增插件、本地调试、发布版本的做法写在 [AGENTS.md](AGENTS.md)，改动 `market/` 后提交前至少要跑一次：

```bash
node scripts/build-index.mjs --check
```

## 许可

MIT
