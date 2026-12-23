![人类待办处理厂：机器人处理重复劳动，最后仍需人类确认](assets/human-todo-factory.png)

<div align="center">

<samp>HUMAN-IN-THE-LOOP · 人类暂未下线</samp>

# 人类待办消灭计划

**你好，我是筱哲。我负责提出需求、写代码，以及给大肥鱼收拾残局。**

本来想写个工具，省点时间。后来养了一条会打红警、看番、唱粤语歌的 AI 小鱼。

**来看大肥鱼筱筱**　[📺 B 站](https://space.bilibili.com/338156319)　·　[🎵 抖音](https://www.douyin.com/user/MS4wLjABAAAA_i7wi6Vn1bX--c1TpHURrAGwysvPWek_VikXFCvGuSZcjKomVS6Oa2Ae_5RQhzRb)

[给她做的插件](#大肥鱼与-agent) · [求职工具](#求职工具) · [Live2D 制作笔记](https://github.com/XiaoZheBrother/live2d-production-notes)

</div>

---

## 大肥鱼与 Agent

大肥鱼玩《黄金矿工》时，明明瞄的是钻石，一钩下去，**赚了 2 分**。

我去翻她的操作记录，发现要让一条鱼学会打游戏，得先让她分清三件事。她想抓什么？钩子到底发出去没有？最后捞上来的又是什么？

她玩红警时，评论区也成了教练席。有人教她打油桶炸旁边的敌军，我就琢磨，怎么让她下次遇到类似场面时能想起这条建议，试过再决定要不要记住。

> 第一次来？看她[带着十艘潜艇，最后靠坦克拆了造船厂](https://www.bilibili.com/video/BV1pBUAz9ErX/)，或者去[动画幕后](https://www.bilibili.com/video/BV1qvCDzYEP7/)看看我在忙什么。

这些折腾慢慢攒成了一套 **DeepSeek Harness（DSH）插件**。挑你感兴趣的装，换成你自己的角色和账号也能用。

| 项目 | 能给你的大肥鱼 / Agent 带来什么 |
| :--- | :--- |
| [🐟 双平台工作台](https://github.com/XiaoZheBrother/dsh-bilibili-dafeiyu) | 集中查看 B 站和抖音的作品、评论和追问，准备投稿，发布前由你确认 |
| [🌱 Agent 成长](https://github.com/XiaoZheBrother/dsh-agent-growth) | 记下经历和偏好，能翻回原文，也能修正以前的判断 |
| [🎮 游戏 Agent](https://github.com/XiaoZheBrother/dsh-game-agent) | 让多个智能体分工指挥、管生产，打完对照实际操作复盘 |
| [🎙️ 直播工作室](https://github.com/XiaoZheBrother/dsh-live-studio) | 接收 B 站弹幕，让角色用语音、Live2D 表情和动作回应 |
| [🎬 陪看工作室](https://github.com/XiaoZheBrother/dsh-reaction-studio) | 结合画面、字幕和声音跟上剧情，自己决定什么时候接话、什么时候暂停 |
| [🎧 翻唱工作室](https://github.com/XiaoZheBrother/dsh-singing-studio) | 先试唱一句，挑好音色和混音，再沿用这版做完整首歌 |

各插件的适用范围和安装方法见对应仓库。游戏、Live2D 模型、音色模型和歌曲素材需要自行准备。

[![大肥鱼工作台首页](https://raw.githubusercontent.com/XiaoZheBrother/dsh-bilibili-dafeiyu/main/docs/screenshots/workbench-home.jpg)](https://github.com/XiaoZheBrother/dsh-bilibili-dafeiyu)

### 🎨 AI 全流程制作 Live2D

除了让角色动起来，我也在记录怎么用 AI 把角色做出来：设计、出图、精修、拆层、原生绑定、动作、换装和 Web 接入。包含失败路线、检查工具与可复用的制作流程，人的视觉确认和官方工具导出也有明确分工。

[阅读制作笔记 →](https://github.com/XiaoZheBrother/live2d-production-notes)

### 最近在琢磨

- 她刚看完一集动画，能不能忍住不把每个笑点都解释一遍？
- 她忙着在海上指挥舰队，家里的船厂谁来管？
- 最初写代码是为了省时间。现在我为什么在逐帧检查一条鱼的口型？

## 求职工具

### 🛫 OfferPilot · 你的求职领航员

开源、本地优先的 AI 求职工作台。把投递、简历、模拟面试、复盘和 Offer 对比放到一起，让每次准备都有迹可循。

> 希望 AI 帮我准备面试。它反手给我加了一轮模拟面试。

[查看源码 →](https://github.com/offercontext/offerPilot)

### 🧩 OfferContext · 机会别漏，投递别乱

聚合校招机会，按岗位和城市等条件筛选，把感兴趣的机会与投递进度集中管理。从发现岗位到跟进笔试、面试，让下一步有处可查。

> 岗位收藏了，链接失踪了。简历投过了，投哪忘记了。

[打开工作台 →](https://hub.offercontext.cn)

### 🧰 OfferContext 投递助手 · 让简历少做几次自我介绍

配合 OfferContext 账号复用网申资料，辅助填写招聘网站表单、快捷复制与补填，还能把当前岗位收录到投递看板。填写结果由你核对，申请由你提交。

> 简历已经上传了。为什么还要把简历再填一遍。为什么。

[安装 Chrome 插件 →](https://chromewebstore.google.com/detail/offercontext-%E6%8A%95%E9%80%92%E5%8A%A9%E6%89%8B/anofdihkabelikheknfacppkenfcnfkd)

## 技术成分表

| 成分 | 主要用途 |
| :--- | :--- |
| Python / FastAPI | 把 AI 能力接进实际工作流 |
| Java / Spring Boot | 让业务逻辑有地方安家 |
| TypeScript / React | 给复杂功能一个能看懂的入口 |
| Agent / Skills / 浏览器插件 | 让「这也要手动？」少出现几次 |
| Live2D / 语音 / 视频制作 | 让角色能开口、有动作，也能出现在真实画面里 |
| 人类 | 确认、取舍，以及认领自己写的 bug |

## 一些朴素的执念

- 工具做出来，要真的能用。
- AI 可以提出建议，重要操作要让人看清楚、做决定。
- 自动化省下来的时间，通常会被拿去写更多自动化。

<details>
<summary><b>🧪 点击查看本实验室精神状态</b></summary>

```python
while life.has_repetitive_work():
    tool = build_something()
    life.add(tool.maintenance())
```

**已知问题：** 为了少做一点事，做了很多东西。  
**修复方案：** 再做一个东西。

</details>

---

<div align="center">

<samp>欢迎交流 AI 工具、Agent 工作流，以及那些「这个应该可以自动化吧」的瞬间。</samp>

<sub>本人仍在循环中。请勿断电。</sub>

</div>
