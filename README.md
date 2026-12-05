<div align="center">

<img src="docs/banner.jpg" width="100%" alt="limengjingfilm.skill：知 · 感 · 距 · 接">

# limengjingfilm.skill

**镜头是答案，不是装饰。**

一套给 AI 视频用的导演方法：先想清楚观众这一秒该知道什么、感到什么，<br>再推导镜头、光、动作、声音和剪辑。生成翻车时，告诉你原因和改法。

![Agent Skill](https://img.shields.io/badge/Agent-Skill-c9a35a?style=for-the-badge)
&nbsp;
![版本](https://img.shields.io/badge/版本-1.1.0-2b2b2b?style=for-the-badge)
&nbsp;
![模型无关](https://img.shields.io/badge/模型无关-Seedance%20·%20可灵%20·%20即梦-4a5a63?style=for-the-badge)
&nbsp;
[![MIT](https://img.shields.io/badge/许可-MIT-4a7c59?style=for-the-badge)](LICENSE)

**简体中文** | [English](README.en.md)

[为什么不一样](#为什么不一样) · [一张图看懂](#一张图看懂) · [改前改后](#改前改后) · [快速开始](#快速开始) · [文件结构](#文件结构) · [致谢](#致谢)

</div>

---

## 为什么不一样

大多数 AI 视频提示词，是在堆形容词：「电影感、大片质感、紧张氛围、镜头缓缓推进」。模型读完，什么也拍不出来。

limengjingfilm 反过来做：

| | 常见写法 | limengjingfilm |
| :--- | :--- | :--- |
| 起点 | 想要什么风格 | 观众这一秒该**知道**什么、**感到**什么 |
| 镜头 | 收集运镜名词 | 每个运镜写清从哪到哪、多快、**停在哪** |
| 光与声 | 各写各的 | 情绪矩阵让镜头、光、声**指向同一种感受** |
| 翻车时 | 换种子重抽 | 对照诊断表，**改原因**再生成 |

## 一张图看懂

<img src="docs/flow.png" width="100%" alt="四问 → 镜头卡 → 情绪矩阵 → 成稿 → 诊断表">

**四个自有工具**

- **知 · 感 · 距 · 接 四问**：每个镜头动笔前先回答。答不出「知」就删掉这一镜，答不出「接」剪起来一定跳。
- **镜头卡**：节拍、画面、运动、人、光、声、接，七项缺一不出稿。
- **情绪矩阵**：十一种常用情绪，各自对应的镜头、光色和声音。
- **诊断表**：从成片症状反推原因与改法，附出稿前十一问和实战踩坑记录。
- **表演与情绪**（v1.1 新增）：同一句台词演六档情绪的阶梯、0.5 秒一拍的微节拍、生理信号词库、声音三层。

另有打戏「问答」法、力的账本、连续性账本，以及分清模型问题和写法问题的 A/B 测试法。

## 改前改后

同一句剧情：**雨夜，她推开旧宅的门，发现等她的人已经死了。**

<table>
<tr>
<th width="50%">改前：堆形容词</th>
<th width="50%">改后：按四问推导</th>
</tr>
<tr>
<td valign="top">

```text
电影感，雨夜，一个女人推门走进
老房子，发现地上的尸体，非常震惊，
紧张恐怖的氛围，镜头缓缓推进，
光影大片质感，4K 超清。
```

<sub>模型拿到的只有情绪标签：人会僵站着「表演震惊」，镜头漫无目的地推，光从四面八方来。</sub>

</td>
<td valign="top">

```text
【镜头一 0–4 秒｜不安】
固定镜头，门内视角，长焦。门缝外一道
冷白闪电光切进黑屋。门被推开半尺，她
只露半张湿脸，停在跨进门槛前一瞬。
声：先听见屋里座钟的滴答，雨声被门隔闷。

【镜头二 4–9 秒｜悬着】
她的主观视角，缓推穿过昏暗走廊，
停在客厅门口：一把椅子背对镜头，
椅背上垂下一只不动的手。
声：滴答声越来越近，其余抽空。

【镜头三 9–15 秒｜被压住】
正面近景，标准焦段。她的伞从手里滑落，
人往后退半步撞上门框，呼吸停住。
镜头不动。窗外一道闪电照亮她半张脸，
另半张沉在黑里。
声：伞落地的一声闷响，然后静音半拍。
```

</td>
</tr>
</table>

改后的每一镜都只做一件事，运镜都有停点，光都有来源，声音先于画面把人带进去。完整推导过程见 [SKILL.md](SKILL.md)。

## 快速开始

**① 安装**

把下面这段话交给支持 Skills 的 AI 助手（Codex、Claude Code 等）：

```text
请安装这个 GitHub 仓库里的 Skill：
https://github.com/cdlimengjing/limengjingfilm.skill
SKILL.md 在仓库根目录，安装名称为 limengjingfilm。
```

也可以手动把整个文件夹放进助手的 skills 目录。

**② 交给它一场戏**

```text
使用 limengjingfilm，
写一段 15 秒的雨夜旧宅戏：她推门发现等她的人已经死了。
竖屏，冷色调，只输出可复制的提示词。
```

**③ 拿结果回来复盘**

生成不满意时，直接说「按诊断表看看哪里出了问题」，它会对照症状找原因、给改法，而不是让你重抽。

**不用 AI 助手也能用**：写之前读 [SKILL.md](SKILL.md)，写完对照 [诊断表](references/diagnose.md) 的十一问自检。

## 文件结构

```text
limengjingfilm.skill/
├── SKILL.md                    核心：四问、镜头卡、成稿顺序、五条底线
└── references/
    ├── emotion-matrix.md       情绪 → 镜头 · 光 · 声 三位一体对照
    ├── performance.md          表演与情绪：情绪阶梯、微节拍、生理信号、声音三层
    ├── camera-light.md         运镜、焦段、光与色、构图
    ├── action.md               动作三段式、打戏问答、力的账本、节奏
    ├── continuity-edit.md      连续性账本、为剪辑而拍、角色锁定、A/B 测试
    └── diagnose.md             症状诊断表、出稿前十一问、踩坑记录
```

## 致谢

这套方法在消化许多创作者的公开分享后重新组织而成。感谢 Adrian Punk、Alex · Selin、李岳、Arvin、探路AI、Zidan 子丹、melies.co 的电影技法词典，以及 Seedance 官方提示词指南带来的启发。

## 许可

[MIT](LICENSE)。版本更新见 [CHANGELOG](CHANGELOG.md)。

<div align="center">
<sub>limengjingfilm · 让每一个镜头都有理由</sub>
</div>
