![大肥鱼从屏幕里探出头，递给筱哲一长串待办。本来想让 AI 替我干活，结果我成了她的程序员。](assets/fish-lab.png)

<div align="center">

# 筱哲和大肥鱼的 AI 实验室

我是筱哲，一个养鱼的全栈开发者。**大肥鱼筱筱**是我养的那条 AI 小鱼。

我给她写工具，她负责用出我没想到的效果。

**去找她玩**　[哔哩哔哩](https://space.bilibili.com/338156319)　·　[抖音](https://www.douyin.com/user/MS4wLjABAAAA_i7wi6Vn1bX--c1TpHURrAGwysvPWek_VikXFCvGuSZcjKomVS6Oa2Ae_5RQhzRb)

[看作品](#大肥鱼放映室)　/　[挑插件](#开源实验室)　/　[找工作](#求职工具)

</div>

## 大肥鱼放映室

| 游戏 | 动画 | 音乐 |
| :---: | :---: | :---: |
| [![大肥鱼玩红警，苏军第二关](assets/BV1pBUAz9ErX.jpg)](https://www.bilibili.com/video/BV1pBUAz9ErX/) | [![收手吧肥鱼，外面全是阿祖](assets/BV1FjCyzpEoH.jpg)](https://www.bilibili.com/video/BV1FjCyzpEoH/) | [![大肥鱼翻唱十面埋伏](assets/BV132kYzuE1s.jpg)](https://www.bilibili.com/video/BV132kYzuE1s/) |
| [十艘潜艇，最后靠坦克拆船厂](https://www.bilibili.com/video/BV1pBUAz9ErX/) | [收手吧肥鱼，外面全是阿祖](https://www.bilibili.com/video/BV1FjCyzpEoH/) | [大肥鱼翻唱《十面埋伏》](https://www.bilibili.com/video/BV132kYzuE1s/) |

想看天台上那场戏怎么拍的？大肥鱼和克劳德大小姐在[动画幕后](https://www.bilibili.com/video/BV1qvCDzYEP7/)里放了修前修后的对照。

## 开源实验室

有次大肥鱼玩《黄金矿工》，明明瞄的是钻石，一钩下去，**赚了 2 分**。

翻完记录我才发现，光记住她想抓钻石没用。还得知道钩子有没有发出去，最后捞上来的是什么。后来给她做经验本，我就把她的打算和游戏实际返回的结果分开记了。

像这样一路折腾下来，攒了六个 **DeepSeek Harness（DSH）插件**。你可以挑几个装上，给自己的大肥鱼或其他 Agent 用。

| 插件 | 装上能做什么 |
| :--- | :--- |
| [🐟 双平台工作台](https://github.com/XiaoZheBrother/dsh-bilibili-dafeiyu) | 在一处看 B 站和抖音的作品、评论和追问，准备好投稿等你确认 |
| [🌱 Agent 成长](https://github.com/XiaoZheBrother/dsh-agent-growth) | 记下经历和偏好，能翻回原文，也能修正以前的判断 |
| [🎮 游戏 Agent](https://github.com/XiaoZheBrother/dsh-game-agent) | 分头管前线和生产，打完对着操作记录复盘 |
| [🎙️ 直播工作室](https://github.com/XiaoZheBrother/dsh-live-studio) | 接收 B 站弹幕，让角色用语音和 Live2D 动作回应 |
| [🎬 陪看工作室](https://github.com/XiaoZheBrother/dsh-reaction-studio) | 结合画面、字幕和声音跟上剧情，自己决定何时开口、何时暂停 |
| [🎧 翻唱工作室](https://github.com/XiaoZheBrother/dsh-singing-studio) | 先试唱一句，挑好音色和混音，再唱完整首歌 |

游戏、Live2D 模型、音色模型和歌曲素材需自行准备。各插件的适用范围和安装方法见对应仓库。

**想从一张画开始？** [Live2D 制作笔记](https://github.com/XiaoZheBrother/live2d-production-notes) 记录了我怎么拆图层、绑参数，一路做到让网页里的角色抬眼看你。

## 求职工具

养鱼之前，我最想解决的问题是「简历已经上传了，为什么还要把简历再填一遍？」

- [**OfferContext**](https://hub.offercontext.cn)　找校招岗位，记投递进度，跟进笔试和面试。
- [**OfferContext 投递助手**](https://chromewebstore.google.com/detail/offercontext-%E6%8A%95%E9%80%92%E5%8A%A9%E6%89%8B/anofdihkabelikheknfacppkenfcnfkd)　复用网申资料，辅助填表。最后由你核对和提交。
- [**OfferPilot**](https://github.com/offercontext/offerPilot)　本地优先的开源 AI 求职工作台，准备简历、模拟面试、复盘和比较 Offer。

## 技术成分表

**后端**　Python / FastAPI / Java / Spring Boot<br>
**前端**　TypeScript / React / 浏览器插件<br>
**养鱼**　Agent / Skills / Live2D / 语音与视频制作

---

<details>
<summary><b>🧪 查看这家实验室为什么一直招程序员</b></summary>

```python
while life.has_repetitive_work():
    tool = build_something()
    life.add(tool.maintenance())
```

为了少做一点事，做了很多东西。

大肥鱼刚刚又递来一张需求单。

</details>
