![AI产品开发工具包 · 张先千](assets/cover.svg)

<div align="center">

[下载工具包](https://github.com/zhangxianqian0-crypto/AI-Product-Development-Kit/archive/refs/heads/main.zip)　·　[使用手册](./开始看这里.md)　·　[需求模板](./docs/PRD模板.md)　·　[技术插件](./plugins/ai-product-kit/)　·　[反馈问题](https://github.com/zhangxianqian0-crypto/AI-Product-Development-Kit/issues)

</div>

# AI产品开发工具包

如果你有一个产品想法，可以从一句话开始。工具包会引导编码 AI 先问清需求，再写代码、制作界面和运行测试。每个阶段结束时，你都能看到可以亲手检查的结果，再决定是否继续。

适合在 **Mac** 上做第一版 AI 网页产品，例如文档问答、内容生成或数据分析工具。支持 Codex、Claude Code 和 Pi。你可以只做本机演示，也可以部署到腾讯云开发，邀请少量用户试用。

## 第一次使用

1. [下载 ZIP](https://github.com/zhangxianqian0-crypto/AI-Product-Development-Kit/archive/refs/heads/main.zip) 并解压。双击 `index.html`，在浏览器里查看开发步骤。
2. 有需求文档时，放进 [PRD 文件夹](./projects/我的第一个产品/docs/PRD/)。有设计稿或参考截图时，放进 [设计参考](./projects/我的第一个产品/docs/设计参考/)。只有想法也可以直接开始。
3. 用编码 AI 打开解压后的整个文件夹，在对话框里发送下面这句话。

```text
请读取项目根目录的 AGENTS.md，按其中“启动流程”开始。
```

例如，你可以接着说“我想做一个访谈整理工具。用户粘贴访谈记录，能看到三个主要问题和每个问题对应的原话。”AI 会先与你确认输入、输出和验收标准。

也可以双击 `开工.command`，按提示选择编码工具。下次继续时，打开同一个文件夹，发送相同的开工指令。

## 六个阶段怎么验收

| 阶段 | 你能看到什么 | 需要你确认什么 |
| --- | --- | --- |
| 0　需求梳理 | 需求文档和待确认清单 | 谁会使用，哪件事必须做成 |
| 1　技术方案 | 技术选型、开发顺序、费用项 | 哪些功能先做，哪些暂缓 |
| 2　后端开发 | 核心功能、测试结果和真实模型输出 | 用自己的样例试一次，结果能不能用 |
| 3　前端设计 | 代表页面、完整操作流程和移动端布局 | 在电脑和手机上各走一遍 |
| 4　上线试用 | 试用地址和线上验收清单 | 确认费用、授权和用户数据隔离 |
| 5　交付收尾 | 使用说明、项目状态和交接记录 | 复现启动流程，核对云端与本机配置 |

只需要本机版本时，阶段 3 验收后就可以请 AI 整理交付材料。需要上线时，先核对平台的实际费用，再决定是否开通资源。

## 自己检查结果

每一轮的截图、操作清单和自检输出都在产品文件夹的 [docs/evidence](./projects/我的第一个产品/docs/evidence/) 下。打开终端，进入工具包根目录，查看当前产品进度。

```bash
bash kit.sh 状态
```

例如，后端第一轮开发完成后，可以运行下面的检查。多个产品共用工具包时，把示例名称替换成自己的产品名。

```bash
bash verify.sh "我的第一个产品" 阶段2-1
```

脚本会按阶段检查测试、模型调用记录、密钥排除、重启恢复、前端构建和交付文件。遇到未通过项，先让 AI 补齐，再决定是否验收。**请把模型密钥留在本机的环境配置里，避免贴进对话或提交到仓库。**

## 按需查阅

| 入口 | 用途 |
| --- | --- |
| [操作手册](./开始看这里.md) | 配置环境、开始对话、暂停与继续、常见问题 |
| [需求模板](./docs/PRD模板.md) | 整理产品目标、用户流程和验收标准 |
| [开发规则](./AGENTS.md) | 查看 AI 每一步要读什么、交什么、什么时候停下来 |
| [技术手册](./docs/手册/) | 查阅后端、前端与云端部署说明 |
| [Claude Code 插件](./plugins/ai-product-kit/) | 在其他产品里复用前后端开发规范 |

<details>
<summary>在 Claude Code 中安装可选插件</summary>

在 Claude Code 中依次输入两行命令。直接使用本工具包时可以跳过。

```text
/plugin marketplace add zhangxianqian0-crypto/AI-Product-Development-Kit
/plugin install ai-product-kit@zxq-product-tools
```

插件包含后端技能 `agent-tech-stack` 和前端技能 `agent-frontend-stack`。适用范围和使用说明见[插件手册](./plugins/ai-product-kit/README.md)。

</details>

---

[张先千](https://github.com/zhangxianqian0-crypto) · 本版产品设计与开发　·　[灵感档案室](https://zhangxianqian0-crypto.github.io/zhangxianqian0-crypto/)　·　[MIT 许可证](./LICENSE)
