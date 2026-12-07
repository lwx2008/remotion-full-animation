# Remotion 全动画剪辑 Skill

给 Codex 一段口播，让它用 Remotion 做一条动画小样。这个 Skill 重点处理三件事：画面怎么解释当句口播，文字属于哪个物体，以及声音落在哪一帧。

## 先看一个镜头

推胸机调到第四格，插销卡住时响一声。“4 档”从器械旁移到训练记录的空栏，字牌落稳时才响落笔声。下面是同一条成片的三个时刻。

![从器械到训练记录的三帧对照](references/images/seat-record-approved.jpg)

## 安装与试用

1. 从 [v1.0.0 发布页](https://github.com/lwx2008/remotion-full-animation/releases/tag/v1.0.0) 下载 `remotion-full-animation-v1.0.0.zip` 并解压。
2. 把整个 `remotion-full-animation` 文件夹放进 Codex 项目的 `.agents/skills/`。入口应位于 `.agents/skills/remotion-full-animation/SKILL.md`，旁边保留 `references/` 和里面的图片。
3. 在该项目打开 Codex，给它录音和下面的请求。实际渲染需要可用的 Remotion 工程和相应素材。

> 用 $remotion-full-animation 按我的录音做一条横屏小样。口播是“上次这对哑铃举了十下，今天用同样的重量，又稳稳举了一下”。让次数贴在器械旁，最后一下完成时才更新数字。先给我能播放的小样。

## 按问题找参考

| 镜头里要解决的问题 | 打开看什么 |
| --- | --- |
| 字怎样从器械移进记录本？声音落在移动还是落稳？ | [座椅插销与「4 档」落笔，两组逐帧对照](references/seat-setting-approved.md) |
| 字怎样随物体转，终点怎样跟里程对应，两份数值怎样合计？ | [哑铃、跑道、酸奶，15 个关键帧和 6 个起音帧](references/motion-three-approved.md) |
| 侧身人物为什么看着别扭？ | [V1–V5 反例、具体改法及 V6 通过画面](references/character-examples.md) |
| 分镜时间怎样换算成帧号，怎样检查成片？ | [全片帧、镜头内帧与音效起音](references/shot-design-and-review.md) |
| 其他作品怎样在画面里放文字？ | [两条外部参考片的原作者链接和八处观察点](references/text-motion-sound.md) |

## 许可

仓库中的原创 Skill、说明与样片关键帧采用 [MIT 许可证](LICENSE)。再分发时请保留许可证和版权声明。两条外部参考作品的权利归原权利人。Remotion 运行环境由使用者另行安装，遵循 [Remotion 自身许可](https://www.remotion.dev/license)。
