# 时间 · 剪辑转场 · 镜内与光学特效词典（101 条）

> 来源：melies.co「Cinematic Techniques」词典（逐条消化为中文），结合 AI 视频生成实践补注。标「推断」的是补注，非原文。


格式：每条＝定义｜何时用｜不该用｜易混｜AI 提示词（中文可拍描述 + 原文核心句）｜翻车与修法。
条目按原文顺序。

---

## 一、剪辑与转场（editing）

### 1. 轴线跳切（Axial Cut）
- 定义：沿同一镜头轴线跳近/跳远，景别变、角度不变，是"剪"不是"推"。
- 何时用：细节要像一拳砸下来——日期、伤口、空眼眶、桌上的枪。分步强调，远→中→特。
- 不该用：要连续靠近（那是推轨/急推变焦）；长镜头里该有动机的推进。
- 易混：急推变焦＝连续光学运动；跳切＝同景别跳时间；动作匹配需要桥接动作，轴线跳切可以切静止人物；推轨有视差，裁切放大没有。
- 提示词：同一机位、同一角度，先远景再近景硬切，姿态不变，不要变焦过程。原文：*axial cut jumping toward or away from [Subject] along the lens axis, punch-in without a zoom, a snap of scale.* 视频里别让模型 zoom，要它在同轴远近之间"切"。
- 翻车：镜头呼吸变焦、角度偏轴、主体自己变大变形。修：2–3 张同轴静态匹配构图，硬切，锁姿势。

### 2. 撞切（Crash Cut）
- 定义：两画面无过渡硬撞，接缝本身刺痛；常直接从事件中间开场。
- 何时用：开场先给后果（后备箱里的人）、打在鼓点上、拒绝礼貌的建立镜头。
- 不该用：刚铺好安静要被打破（那是 Smash Cut）；只是同机位跳时间（Jump Cut）；B 只有几帧（Flash Cut）；开在故事无法因果兑现的刺激上。
- 易混：Smash 打破"挣来的状态"；Crash 在状态出现前就是一拳；Quick Cuts 是一串短镜，Crash 是一刀。
- 提示词：A、B 两个画面景别/亮度/暴力程度反差最大，不叠化、不淡、不做形状匹配，B 已在动作中。原文：*crash cut on [Subject], two images colliding with no polite blend, a hard join that should sting.* 之后的时间回拨要明确标记（字幕、发型变年轻）。
- 翻车：前面有长安静铺垫（变成 smash）；B 太短消失（变成 flash）。修：两个都"立得住"的画面硬撞。

### 3. 交叉剪辑（Cross-Cutting）
- 定义：两条以上不同地点的动作线交替，暗示同时发生——"与此同时"，两只钟赛跑。
- 何时用：突袭 vs 门铃、仪式 vs 罪行、梦境多层同时计时；也可做"错门"误导悬念。
- 不该用：要用不同画面拼出一个观点（Montage）；两屋要同时可见（Split Screen）；没有第二只钟，就只是在剪。别拿来倾倒一场戏的多余素材。
- 易混：Montage 撞出观点/压缩数月；Split Screen 同屏；L-cut 是声音越界不换画面地点。
- 提示词：两个明确不同的空间，各有可读时间（钟、天色），交替镜头且越剪越短，可用钟声/誓词声桥接。原文：*cross-cutting between [Subject] and a simultaneous other line, suspense by alternation, two clocks racing.* 写清观众被引导去假设什么、假设是否成立。别让一个房间变形成另一个。
- 翻车：第二条线没时钟；两条线明显是同一条走廊。修：两地理＋暗示同时＋（若撒谎）揭示。误导要公平：别给相同门牌后说不是一扇门。

### 4. 叠化（Dissolve）
- 定义：A 透明度降、B 升，中点两个"鬼影"同框；也含声音叠化（尖叫→火车汽笛）。
- 何时用：时间流逝、回忆、场景"死去"而不是"停止"。
- 不该用：下一画面该刺痛（Smash）；对应关系该"啪"一下（Match/Graphic）；掩盖动作接不上。两帧叠化只是软切。叠化不自动代表过了多年。
- 易混：淡入淡出中间有空场；双重曝光是叠在一起表意不交接；Morph 改轮廓，叠化只改透明度；Wipe 是移动边界。
- 提示词：两个完整镜头＋透明度交叉，给共享钩子（形状、运动、声音）和时长（十几帧到几秒）。原文：*dissolve from [Subject] into another time or place, overlapping ghosts, longer than a cut admits.* 不要变形身体、融化布景。
- 翻车：中间变黑（成了 fade）或 A 扭成 B（morph）。修：两图保持完整，只变透明度，中点两图都可读。

### 5. 淡入/淡出（Fade In / Fade Out）
- 定义：画面到/从纯色场（黑或彩色），中间有"空"——标点，不是混合。
- 何时用：开片、收幕、昏迷/睡去/死亡、章节停顿。
- 不该用：两个画面都该在场（Dissolve）；只想圈住脸（Iris）；当代对白戏每场都淡会有年代腔。不自动代表长时间。
- 易混：叠化不空场；Iris 是移动遮罩；Wipe 两画面都活着；暗角是活画面上的光学衰减。
- 提示词：到黑（或指定颜色，如深红、白）停住，再从场中长出下一场；写清声音是随画面死去还是悬在黑场上（悬着＝一秒失去意识；一起死＝结束）。原文：*fade to or from black around [Subject], chapter punctuation, sleep, death, or the start of a world.* 别写"烟雾充满房间"。
- 翻车：做成叠化，或用雾假装淡出。修：到纯色场，停，再浮现。无重叠、无天气。

### 6. 闪切（Flash Cut）
- 定义：当前画面里插 1–8 帧另一画面，来不及看清就回来。
- 何时用：意识泄漏另一时间、创伤闪回、预言伪装成回忆、潜意识威胁。
- 不该用：插入画面要成为新场景（Crash/Smash）；纯白帧只是 Light Flash；当预告片装饰；观众必须读清插入内容时（给完整镜头）。神秘≠没线索，后面要有锚点。
- 易混：Crash 留在新画面；Light Flash 是光不是第二个世界；Jump Cut 不插外来画面。
- 提示词：写当前场景、插入画面（标帧数）、返回；不叠化、插入不停留；插入常高反差、更近、另一时间；可带一声"嗒"。原文：*flash cut through [Subject], a few frames of another image interrupting, lightning in the edit.*
- 翻车：变成白闪，或新场景不回来。修：可数的几帧不同画面，再回原场景，硬切。
- 备注：AI 生成基本做不出精确帧数，应后期插。

### 7. 碎片剪辑（Fragments）
- 定义：用局部视角拼一个事件，观众在缝隙里补全"完整动作"。
- 何时用：浴室刺杀、阶梯屠杀、慌乱、记忆；要冲击强但不直接展示。
- 不该用：观众必须看清连续合法动作；碎片无法排出因果（那是 Collage）。快≠碎片：Quick Cuts 可以快速展示完整动作。
- 易混：Quick Cuts 是速率；Montage 撞完整画面；Collage 是平面拼贴；Jump Cut 是在一个机位里挖洞。
- 提示词：按因果顺序列碎片（逼近的物体、身体局部、反应、余波），点名"缺失的主镜头"，用一个声音把碎片绑起来，保持银幕方向。原文：*fragments of [Subject], shattered coverage, pieces of a moment, the scene as shards.* 不要一个把事件补全的大全景，别让物体重复出现。
- 翻车：有主镜头已展示全貌；碎片无方向。修：扣住接触瞬间，保持因果线，让声音和顺序在观众脑中完成那一击。

### 8. 图形匹配剪辑（Graphic Match）
- 定义：两画面共享主导形状/线条/颜色/位置/运动样式，形状把你带过时空。下水道圆口→眼睛。
- 何时用：轮廓要跨越时间存活——表盘→穹顶、尖叫的嘴→隧道。
- 不该用：两帧没有能指出来的共同轮廓；当无关全景之间的墙纸。同一演员/同一服装不算图形匹配。
- 易混：Match Cut 还要承载观点，图形匹配可纯形式；Match on Action 是一个动作两个视角；Dissolve 是时间重叠；Morph 是插值，图形匹配不插值。
- 提示词：A、B 分别生成，主形状大小和画面位置一致，然后硬切；两个物体保持不同。原文：*graphic match on the silhouette of [Subject], shape echoing shape, circle to circle, a visual rhyme.* 不要 morph，除非想要软韵脚否则不叠化（短叠化会掩盖匹配的精确）。
- 翻车：模型把 A 融成 B；第二帧不在同一轮廓位置。修：锁一个形状、一个位置，两个不同物体，硬切。

### 9. 隐形剪辑（Invisible Cut）
- 定义：借运动、黑暗、遮挡、模糊、几何匹配或数字缝合把剪辑藏起来，假装一镜到底；也含停机替换（消失戏法）。
- 何时用：延长一镜穿过剧院/战壕/街道；让人从椅子上消失；在"连续行走"里偷换时间。
- 不该用：剪辑本该是一句话（Match/Smash/Wipe）；用来逃避写换场；场景当面变形（那是 Set Transition）。
- 易混：Oner 是被伪造的长镜头；Whip Pan 是遮缝的绷带；Match on Action 借可读动作、故意换视角；Morph 是可见插值，恰好相反。
- 提示词：写清"藏身动作"（甩镜、黑墙、路人身体占满画面）、前一块画面、后一块画面，机位路径看起来连续，灯光锁死。原文：*invisible cut hidden in [Subject]'s whip, a dark wall, or a passing body, the oner illusion.* 不要液态变形。
- 翻车：颗粒突跳、人群跳变、墙在变形；甩镜没真的藏住接缝。修：真正占满画面的遮挡物或模糊，灯光匹配，在遮挡内部硬接，两侧运动连续、运动模糊和颗粒一致。
- AI 实操：两段生成，A 结尾推向深色物体/人背占满，B 从同一物体离开开场。

### 10. 圈入/圈出（Iris）
- 定义：圆形（或异形）移动遮罩揭示/隐藏画面，圆心就是指针。
- 何时用：默片式点出喜剧细节（满足的脸→打哈欠的猫）、模仿望远镜/锁孔、戏剧化收场、复古时代语法。
- 不该用：画面整体均匀消失（Fade）；替代推镜；每个特写都加滤镜式复古。
- 易混：Fade 全场均匀；Wipe 是直线/钟表边；Vignette 只是暗角非转场；Zoom 改焦距，Iris 不改。
- 提示词：先生成干净画面，后期做圆形遮罩，定圆心（眼睛、戒指、猫）、是否跟随、开还是合。原文：*iris in or out on [Subject], a circular mask closing on a face or detail, silent-era pointing, or a wink.* 别"推进黑暗隧道"冒充。
- 翻车：机位推进、整体变暗、只是暗角。修：机位不动，后期圆罩，遮罩外未遮部分保持正常曝光。

### 11. 跳切（Jump Cut）
- 定义：同一机位/相近构图里删掉时间，断裂明显可见。
- 何时用：等待、啰嗦的谈话、情绪下坠、又长又短的车程；不耐烦、不稳定、喜剧省略、作者式叙述。
- 不该用：要隐形连贯（用 Match on Action/Invisible Cut）；两帧景别角度差太大（那是普通覆盖）；代替没拍的覆盖。不是"任何快切"。
- 易混：Smash 撞向完全不同画面；Montage 多镜压缩/论证；Axial 是同轴跳距离做强调非缺时间；Quick Cuts 换机位求节奏。
- 提示词：锁定或近锁定机位，写清变的是什么（姿势、钟、人群），几次跳，机位不变形。原文：*jump cut on [Subject], time skipped inside a similar framing, interruption, anxiety or comedy of missing frames.* 声音可连续抚平，也可硬进硬出强调。
- 翻车：每镜换角度，没东西在跳；模型让人从姿势 A 变形到姿势 B。修：构图几乎不变，删时间，让断裂露出来。
- AI 实操：一个长镜头生成后在后期删段最稳；不要让模型在单段内"跳"。

### 12. J 切 / L 切（视觉设置）（J-Cut / L-Cut）
- 定义：画面设计成能承受声音提前（J：下一场声音先进）或滞后（L：上一场声音延续到新画面）。脸是桥。
- 何时用：先听到房间再看到；忏悔后留在听者脸上；歌曲延续到不属于它的打包场景；声音作为威胁先到。
- 不该用：需要两屋同时可见（Split Screen）；只是无声反应插入；两张脸共享同一句同期台词时别默认用。随便错配音乐不等于对位，要定义滞后揭示了什么（恐惧、反讽）。
- 易混：Reaction Shot 是画面本身，J/L 是画面与声音怎么相遇；Cross-Cutting 交替整条线；画面切点上的声音猛撞更接近 Smash。
- 提示词：静帧写"一张倾听的脸/能承载画外音的门口"；视频写清 B 的声音在 A 下开始（J）还是 A 的声音在 B 下继续（L），并命名两个空间。原文：*a frame of [Subject] designed as the picture half of an L-cut or J-cut, reaction holding while another space is already speaking.*
- 翻车：画面切点时新房间嘴已在同步说话，没有前置声。修：保持第一画面让第二条声轨先起，或画面已走、第一条声轨继续。
- AI 实操：J/L 一律后期做（声轨独立成轨，正合我们铁律）；生成时只需留足"能撑住"的听者/走廊镜头。

### 13. 动作匹配剪辑（Match on Action）
- 定义：在一个连续动作中途切，A 起手、B 完成，动作本身桥接两个机位。
- 何时用：门、拳、坐下、倒水——换景别或角度而不打断。
- 不该用：动作不连续；想让跳跃被看见（Jump Cut）；跳到另一天/另一屋；世界变了但向量延续（那是 Match Motion）。
- 易混：Match Cut 押韵两个不同画面；Axial 无需桥接动作；Invisible Cut 藏在遮挡/模糊里而非可读动作。
- 提示词：A、B 生成同一个伸手/迈步，写明远景与近景、哪只手、什么物体、运动方向，切点在动作中间（加速段或中点，不是落地后）。原文：*match on action through [Subject]'s gesture, the motion started in one shot and finished in the next.* 别反手、别反走向。
- 翻车：近景换了手、走向翻转、动作完成两次（重复过多）。修：匹配手、速度、物体、朝向；动作中切，不是动作后切。

### 14. 匹配剪辑（Match Cut）
- 定义：通过可读的视觉/空间/声音/概念对应连接两镜，剪辑本身"论证一种关系"。骨头→飞船、吹灭火柴→太阳。也包含"埋设与回收（契诃夫之枪）"。
- 何时用：跨越的那一刻——工具到工具、火焰到太阳、埋下的物件带着新意义回归。
- 不该用：只是同一动作换机位（Match on Action）；当作离开房间的漂亮方式；第二画面没改变第一画面的意义。
- 易混：Graphic Match 只押形；Match Motion 骑向量换地方；Morph 插值像素。
- 提示词：两侧都写——出画物体、入画物体、共享几何或运动、变化了什么（地点、时代、尺度），硬切，禁 morph 禁叠化；A、B 分别生成、画面位置匹配、后期切，别让模型融合。原文：*match cut from [Subject] to a rhyming shape or motion in another time, graphic continuity across a hard cut, bone to station.* 埋设要诚实：第一镜卡住的门，后面卡住的原因要一样。
- 翻车：融化过渡；同一人物身份但无共享几何。修：锁共享轮廓/位置/运动，两物分明，硬切。

### 15. 运动匹配剪辑（Match Motion）
- 定义：方向与速度跨越剪辑点延续，地点/时间/现实可以变，向量不能变。泳池跳入→扑上床。
- 何时用：离开梦境、把追逐缝合跨城、舞蹈延续到另一个年代——身体是连续性，房间可以撒谎。
- 不该用：同一房间同一动作换机位（Match on Action）；只有轮廓相同、身体静止（Graphic Match/Match Cut）；只匹配脸没有共同运动相位。
- 易混：Whip Pan 把剪辑藏在机位模糊里，运动匹配藏在主体运动里，二者可合用；Invisible Cut 靠遮挡，运动匹配是可读的延续。
- 提示词：写出画路径、入画路径、匹配的姿势和速度、哪个世界变了；两镜运动相位对齐，硬切，身体不溶解。原文：*match-motion cut on [Subject], direction and speed continuing across the join so the cut rides the movement.* 切在半落、半转、半步。
- 翻车：步伐重置、速度变了、两侧主体都静止。修：匹配相位、方向、速度；让地理跳；动作中切。
- AI 价值：这是 AI 短片段落间最实用的转场——A 段结尾人物向右扑出，B 段开头同方向同速度落地。

### 16. 匹配分屏（Match Split）
- 定义：分屏的分界线两侧延续同一条线条/动作，一条轮廓属于两个世界。
- 何时用：双胞胎、双重生活、期待 vs 现实、同一条路的两个时辰。
- 不该用：两格没有共享轮廓只是同时（普通 Split Screen）；整帧换整帧（Match Cut）。分界不是划痕，是可追随的设计缝。
- 易混：Split Screen 只并置；Frame within Frame 是布景里的窗；Graphic Match 跨时间硬切，非同时缝。
- 提示词：写共享轮廓（地平线、桌沿、视线）、每半边内容、两半同时；两块画面、一条延续线、稳定边界，缝上不变形。同一人两版本同框要匹配头部大小。原文：*match split of [Subject], a graphic divide that continues a line or motion into another space.*
- 翻车：普通分屏视线不匹配；或做成顺序剪。修：设计分界，延续一条轮廓，同时容纳两个世界。

### 17. 蒙太奇（Montage）
- 定义：有序并置镜头，制造意义（工人→屠宰场）或压缩时间（几个月训练变一分钟）。
- 何时用：训练、婚姻在早餐中死去、城市到来、影像随笔、一生二十个镜头。
- 不该用：两条进行中的动作要同时活着（Cross-Cutting）；只跳几秒（Jump Cut）；遮盖本可连贯演出的戏；观众要逐拳看打斗。类比不是事实证明，别暗示无依据的因果。
- 易混：Cross-Cutting 平行延续；Fragments 扣住完整视角，蒙太奇可给完整画面靠碰撞成事件；Quick Cuts 只是时长模式，顺序构成主张时才成蒙太奇。
- 提示词：先写想要的推论或时间曲线，列有序画面、碰撞主张什么、驱动是时间还是观点；许多不同镜头、镜间不变形、有时长曲线（越来越短冲向高峰，或以停顿作回报）。原文：*montage sequence built around [Subject], time collapsed by images, training, travel, or a life in twenty shots.* 别要"一个跟拍长镜头叫蒙太奇"。
- 翻车：同五秒的二十个角度；变形拼贴。修：选推论或时间跨度，选不同画面，按顺序切。

### 18. 快切（Quick Cuts）
- 定义：一串短于一次呼吸的镜头，时长本身成为节奏、压力、音乐；每刀都是新机位。
- 何时用：决斗收紧（身体→眼睛）、突袭、演奏、练习变惩罚。
- 不该用：需要呼吸的对话；同构图丢时间（Jump Cut）；扣住完整事件（Fragments）。快不总等于紧张；模式从不休息，最后一击无处落地。
- 易混：Jump 是一个机位里的洞；Crash 是一刀；Montage 撞意义。
- 提示词：列景别递进（全景→眼睛，手→鼓），列时长曲线；许多不同角度、短停留、不变形、计划一个停顿作落点。不必每刀都踩拍。原文：*quick cuts around [Subject], shots shorter than a breath, rhythm as violence or music.*
- 翻车：每镜同长同景别；机位从不换轴。修：新视角、逐渐缩短（或设计断点）、最后一个能解决脉冲的画面。

### 19. 布景转场（Set Transition）
- 定义：地点在镜头内改变——墙走开、建筑改写，没有硬切；布景本身是剪辑师。
- 何时用：排练走进演出、记忆走上街、楼走进另一楼；空间是"多孔的"（后台即内心、城市即舞台）。
- 不该用：只是藏接缝（Invisible Cut）；A 作为画面融成 B（Morphing）；穿墙进另一空间（Pass Through）；硬切/划变更快说实话时；第二空间没新东西的炫技。
- 易混：Invisible Cut 布景可不变；Morph 插值图像；Match Motion 靠身体向量换世界，墙不动。
- 提示词：写起始建筑、结束建筑、机位不硬切；人脸不变形，变的是房间；光随空间保持有动机，或光变本身是戏法。原文：*the set around [Subject] transforms into a new location without a hard cut. No morphing faces; the room is what changes.*
- 翻车：演员融化；门槛处"啪"一下。修：身体连续，墙/延伸布景改写，藏或省接缝，光匹配。
- AI 备注：这是 AI 视频模型天然擅长、但最易把人也一起变形的手法；提示里必须写"人物外观完全不变"。

### 20. 猛切/冲击剪（Smash Cut）
- 定义：先挣来一种状态（安静、祈祷、圆满），再以高反差硬切推翻。
- 何时用：假结局、黑暗中突然冲出的公交车、吻→警笛、墓前安宁→手破土而出。
- 不该用：两侧相似；观众仍需在一个连续动作里；每次换场都用。A 里没有安静/神圣/圆满，B 就无物可砸，只是吵。
- 易混：Jump 同构图跳时间；Crash 是打击乐或从事件中开场，Smash 是状态挣来后的反差；Match 押韵，Smash 拒绝押韵。
- 提示词：写出画状态（安静、暗、小、圆满）和入画反面（响、亮、巨大、破裂），A 停足，硬切 B，写声音同撞或延迟爆响（先看见爆炸再听见）。原文：*smash cut from [Subject] to a violently different image, silence to noise, prayer to explosion, no polite dissolve.*
- 翻车：A、B 亮度/尺度/调子相近，砸不起来。修：A 挣到状态，B 至少换两个轴（声音+尺度，或调子+时间），硬切。

### 21. 分屏（Split Screen）
- 定义：同一画面同时显示两个以上图像区，不同空间共享一刻。
- 何时用：电话两头、双胞胎、期待 vs 现实、一小时的四个象限、多证言（罗生门式重放）。
- 不该用：要观众先假设接触再落空（Cross-Cutting 更好）；布景里的窗/门/镜（Frame within Frame）；一段普通对话当墙纸。换角度重放不自动等于叙述不可靠。
- 易混：Cross-Cutting 交替；Match Split 分界线延续；Montage 按序，分屏是现在叠放。
- 提示词：写边界（硬竖线、建筑线、撕裂）、视线是否匹配、每格内容；两段完整镜头合成，不要一张图中间一道划痕。原文：*split screen with [Subject] in one pane and another life in the other, simultaneous spaces.*
- 翻车：模型给一个大全景中间划一刀；或布景门框。修：两个完整导演过的空间＋图形分界＋同时。
- AI 实操：分屏一律后期合成（两段独立生成），模型直接生分屏多半两格互相污染。

### 22. 设计型转场（Transitions，总论）
- 定义：把接缝当作可见手势来设计的接法；是划变、匹配、叠化、闪光、甩镜等的"父类"，不是替代选择。
- 何时用：幕间、世界跳跃、关于电影本身的笑点；隐形连贯会说谎时；"怎么离开"本身重要时。
- 不该用：场景该像被发现、未剪辑；正反打对话里每刀都用。除了机位什么都没变 → 直切就是设计。
- 易混：Invisible Cut 是对立学说。
- 提示词：先选物种——押韵（Match）、混合（Dissolve）、清空（Fade）、移动边（Wipe）、指向（Iris）、模糊（Whip）、改写空间（Set Transition）；A、B 作为完整镜头生成，再指定手势。原文：*a designed transition around [Subject], the join as a gesture: wipe, morph, match, or light. Name both sides and the species of join.* 想让接缝被看见，别写"cool transition""seamless"。
- 翻车：没选物种于是用 morph，滤镜把 A、B 搅成泥。修：选一个物种，两侧各有任务，只执行那一种物理。
- 对我们：提示词里禁止出现"酷炫转场/丝滑转场"之类空词。

### 23. 划变（Wipe）
- 定义：一条移动边界扫过画面，用 B 替换 A，边界就是剪辑且故意可见（横/竖/斜/钟表/径向/对开门/形状）。
- 何时用：星球到星球、村庄到山路、章节翻页的连载感；轻快、童书、公开建构感。
- 不该用：观众不该察觉剪辑；掩盖连续性错误；路人从镜头前走过（那是遮挡隐形剪）。
- 易混：Iris 从中心径向；Match Cut 无边界；Dissolve 混透明度；Invisible Cut 用真实物体遮。
- 提示词：A、B 完整画面后期合成移动遮罩，写方向、边缘软硬、两场景；方向速度要和下一段行进方向一致（逆着行人方向的划变打架）。原文：*wipe replacing [Subject] with the next image, a line traveling across the frame, Star Wars grammar or a clock hand.* 不融合景物、不 morph。
- 翻车：边缘黏糊；拿路过群演冒充划变。修：干净移动遮罩，两图完整，方向匹配故事行进。

---

## 二、摄影机内与光学特效（effects）

### 24. 意识异变（Altered State）
- 定义：让"心智"成为场景——拖影、残像、错色、不稳的时间；是一组由意识驱动的手法，不是一个滤镜。
- 何时用：药物、眩晕、濒死、顿悟——感知就是情节。挑 2–3 个物理征候反复用，让状态有规则。
- 不该用：单一干净光学（一个鱼眼、一个光晕）；需要交代街道地理的大全景；编码崩坏（Datamosh）；两时间叠成密度（Double Exposure）。
- 易混：Dreamcore 是阈限空间类型风格；Distortions 是镜片几何谎言。
- 提示词：中文：近景室内，角色失神，画面边缘拖尾，色彩与房间脱钩，时间黏滞，主体仍可辨认。原文：*The frame around [Subject] warps as if consciousness is slipping, edges trailing, color unhooked from the room.*（静帧：*smear, afterimage, wrong color, time that will not sit still*）。手段清单：长快门拖影、抽帧印片、错白平衡、残像、屈光镜/畸变镜、偶尔叠印。
- 翻车：干净房间贴一个特效贴纸，或完全看不清。修：2–3 个反复征候，主体可定位，"房间还是房间，只是在失效"。

### 25. 变形宽银幕光晕（Anamorphic Flare）
- 定义：强点光源打在变形镜头柱面元件上产生的水平光条，常伴椭圆焦外。
- 何时用：夜晚湿街、霓虹、迎面车灯——让夜写在镜头上。
- 不该用：球面镜头画面；想要圆形光圈鬼影。圆焦外＋随机彩虹条＝混了两个镜头家族。
- 易混：Lens Flare 包括鬼影/雾化；Anamorphic 是格式本身；Halation 是胶片高光溢出。
- 提示词：中文：雨夜高架桥，车灯迎面，青色水平光条横穿雨衣人物，背景椭圆光斑。原文：*Horizontal anamorphic flares streaking through [Subject], cyan or magenta bars from headlights or neon, oval bokeh, 2x squeeze, not round spherical ghosts.*
- 翻车：圆焦外＋贴上去的横条，不跟光源位置。修：椭圆高光匹配，横条保持水平，锁在画面中的点光源上。

### 26. 拟人化摄影（Anthropo）
- 定义：把物件或动物当演员拍——给人类尺度、手势、视线、反应镜头。
- 何时用：赋予物件意志：气球、机器、遗物、像同事一样拍的动物。人类要把它当搭档看。
- 不该用：机位装在物体里（Object POV）；人体摆成画（Tableau）；画个笑脸贴纸。
- 易混：Object POV 是机位挂载；Macro 只把物体当质感。
- 提示词：中文：气球停在孩子头高，单人镜头，孩子转头看它像在等回答；给远景入场、中景"对话"、近景反应。原文：*an object or animal given human scale, gesture, or eyeline, singles and looks as if it had a will, not a camera inside the object.*
- 翻车：机位装进物体；物体只是静物无视线。修：给它视线、高度和反应覆盖，让他人把它当伙伴。

### 27. 百眼（Argus）
- 定义：画面被"看"填满——身上多余瞳孔、视角群、眼睛组成的生物或城市。
- 何时用：偏执、神性、互联网"看得太多"、监控变成解剖。
- 不该用：普通肖像；整齐的两格分屏；同一人复制（Duplication）；镜面切面（Kaleidoscope）。
- 提示词：数清眼睛，作为物体摆放（皮肤上、墙上、围绕静止中心），有一个可读主体做"王"；器官眼各有小眼神光，摄像头各有小指示灯。原文：*Argus image of [Subject], many eyes, many viewpoints, a creature or a city of looking. Count the eyes. Keep a center.* 禁止用光晕冒充瞳孔。
- 翻车：脸上光晕或两格分屏。修：可数的瞳孔/视点，有中心的眼群。

### 28. 焦外光斑（Bokeh）
- 定义：焦外点光的成像性格——形状、边缘、顺滑度；镜片决定圆、椭圆、猫眼、旋涡、洋葱圈，不是模糊滑块。
- 何时用：让脸前后的世界变成光而不是信息；一个平面真实，其余是镜头笔迹。
- 不该用：需要看清房间、招牌、视线、地理；抠像式背景替换。
- 易混：Shallow Focus 是薄焦平面，Bokeh 是焦外长相；Rack Focus 是移焦动作。
- 提示词：写光斑形状和高光来源。中文：狭小公寓近景肖像，琥珀台灯和品红霓虹化成圆/椭圆光斑，近眼锐利。原文：*Creamy bokeh field behind [Subject], circular or oval highlight discs from practicals, subject sharp, background as light not as a masked blur.*
- 翻车：头发像贴纸被抠出，没有高光圆斑，背景被替换。修：保留光学圆斑、边缘猫眼、真实的前后距离。

### 29. 泡泡（Bubbles）
- 定义：空气里充满小透镜——肥皂膜折射主体、彩虹边、湿高光；每个泡是光学件，不是焦外圆。
- 何时用：欢乐、溺水、咒语、水下呼吸。
- 不该用：会议室；没有膜面的火花（Particles）；镜面/湿街平面反射（Reflections）；冒充夜街焦外。
- 提示词：逆光或侧光照肥皂膜，每个泡显示高光和脸的折射，边缘薄膜彩色，主体透过泡群可读。原文：*Bubbles around [Subject], refraction worlds that still read as joy or threat. Demand soap-film surfaces, rainbow edges, and a repeated face in the spheres.* 禁止只是焦外灯斑。
- 翻车：没有表面/折射/湿边的圆。修：肥皂膜小透镜，空气皮肤上的高光。

### 30. 色差（Chromatic Aberration）
- 定义：不同波长焦点不同造成的彩边。横向色差：高反差边缘红青边、越靠画边越重；纵向色差：焦前焦后不同色。
- 何时用：低保真夜景、光学性而非调色性的梦、大光圈广角；让镜片"招供"。
- 不该用：整帧 RGB 通道错位（那是数字处理）。
- 易混：Lens Flare 是散射鬼影；Fisheye 是几何；Vintage Cine Glass 常含色差＋雾＋暗角。
- 提示词：原文：*Chromatic aberration on [Subject], red-cyan fringing at high-contrast edges, stronger toward the corners, vintage or simple glass, not a full RGB channel offset.*
- 翻车：主体变三色重影。修：颜色只在高反差边，离中心越远越强，核心图像对齐。

### 31. 动态照片（Cinemagraph）
- 定义：一张静态照片里只有一个元素循环运动（蒸汽、窗上雨、头发、眨眼），其余全冻结。
- 何时用：时尚、会呼吸的海报、只漏出一处运动的记忆、封面开场。
- 不该用：整个场景都在动；全部停止（Freeze Frame）；整镜循环（Infinite Loop）；整段正放倒放（Boomerang）；Time-Lapse 是整个世界步进。
- 提示词：锁机位，只点名一个循环元素。中文：女人坐在雨窗前完全静止，只有窗上雨痕和一缕热气在动。原文：*Almost still on [Subject], only one named element loops, locked camera, seamless cycle.*（静帧版：*almost a still, one isolated motion looping*）。别同时眨眼＋窗帘飘＋霓虹闪。
- 翻车：多处在动、循环接缝跳一下、全冻没有活区。修：一个遮罩元素、隐形接缝、其余取自单帧。
- AI 实操：生成锁机位视频后后期遮罩冻结（ffmpeg/AE），比让模型"只动一处"可靠。适合我们静帧动起来的需求。

### 32. 拼贴（Collage）
- 定义：用撕、剪、混合的碎片（不同胶片、纸、印刷、实拍）在一个平面拼出画面，接缝可见，是"构造"不是光学融合。
- 何时用：片头、讽刺、剪贴簿式记忆、拒绝摄影统一的图形段落。
- 不该用：两张照片应融为密度（Double Exposure）；实拍与动画共享一个被拍的空间却无撕边（Mixed Media）。
- 易混：Double Exposure 无剪刀；Mixed Media 是大家族；Split Screen 有设计边界通常是实拍。
- 提示词：原文：*Collage frame of [Subject], torn layers, mixed stocks, cut paper and live action sharing one plane, visible edges, not a smooth optical overlay.* 中文：真人脸、城市碎片、旧报纸拼成肖像，撕边、胶带、不同颗粒、套印错位。
- 翻车：半透明融合、各块颗粒一致、只有一条干净分界。修：颗粒不匹配、撕/剪边、图形叠放。

### 33. 独眼镜头（Cyclope）
- 定义：一只巨大的"虹膜"在看——鱼眼当怪物眼，一个圆孔，凑得太近；镜头即生物。
- 何时用：监控、怪物、HAL 式机器、非人的凝视。
- 不该用：美颜特写；带手的人类主观（First-Person）；只要极广几何（用 Fisheye）。
- 提示词：极端鱼眼或圆形虹膜遮罩，主体贴近镜片让鼻子/机器填满圆孔，边缘桶形畸变，保留一个眼神光，高度是生物的高度。原文：*Cyclope view of [Subject], a single giant iris, fisheye as a monster eye, one hole looking.* 禁止"稍广的脸"和多余人手。非必要不倾斜。
- 翻车：普通鼻子＋长方形房间。修：近处五官如山，房间成球，一只虹膜。

### 34. 数据损坏（Datamosh）
- 定义：故意的编码失败——关键帧被删，帧间预测继续，运动矢量把上一画面拖进下一组，脸流进下一镜。
- 何时用：MV、被损坏的记忆、失败的广播。正片很少长用（毁覆盖）。
- 不该用：整帧卡顿（Stutter）、色差彩边、长快门拖影（那是摄影）。
- 提示词：原文：*Datamosh corruption around [Subject], frames bleeding into the next, codec wreckage as image, not a shutter smear.* 中文：从脸切到城市，脸的像素被残余运动矢量拖过天际线，方块状残留。
- 翻车：干净重复帧、胶片运动模糊、三色重影。修：跨剪辑点的块状时间渗漏、上一画面残像、没有新 I 帧。
- AI 实操：后期用 ffmpeg 删 I 帧做真 datamosh，模型生成的"故障"多是假 RGB 错位。

### 35. 深焦（Deep Focus）
- 定义：近景到远景多个平面同时清晰，是连续的景深，不只是调度上分层。
- 何时用：故事是整个空间——窗外孩子与签字的大人、近处盖章的手与远门口等待的人；镜头拒绝替观众选择。
- 不该用：要排除世界的亲密；光不够小光圈；两个清晰平面中间夹模糊带（Split Diopter/合成）。
- 易混：Shallow Focus 隔离；Layered Depth 是构图堆叠；Rack Focus 替观众选；Forced Perspective 常需深焦避免露馅。
- 提示词：原文：*Deep focus on [Subject] and the far plane, near action and distant doorway both sharp, no rack focus, no split-diopter seam, the eye may wander.* 中文：锁定广角，前景职员的手和远处门口焦虑访客都清晰。
- 翻车：竖直模糊条、两平面颗粒不同、静帧里藏着移焦。修：一个连续体积、透视匹配、两距离都清晰无接缝。

### 36. 微缩模型摄影（Diorama）
- 定义：拍真实比例模型，让它冒充巨大物体/环境；靠质感、机速、景深、运动卖尺度，不靠移轴虚化。
- 何时用：触感化、被建造的世界——飞船、工业天际线、童话酒店。
- 不该用：移轴拍真城市（Tilt-Shift）；两演员不同距离骗尺寸（Forced Perspective）；景深薄带会暴露是模型。
- 提示词：原文：*Diorama view of [Subject], physical miniature, tactile surfaces, deep enough focus for full-size scale, slow camera, not tilt-shift toy blur.* 中文：精细模型货运飞船，面板线、污渍、小窗灯，硬质远距主光像遥远太阳，缓慢掠过，深焦黑背景。水火烟靠高速摄影。
- 翻车：薄焦带、玩具式快动作、纹理粗、液体像桌上倒水。修：更细节、更小光圈、更慢、尺度感知的特效。

### 37. 镜头畸变（Distortions）
- 定义：光学让直线弯曲、拉伸、融化——桶形、枕形、胡子形、超广拉伸，或透过屈光镜、瓶子、雨玻璃拍。
- 何时用：地点不安全/主观——发烧、偷窥孔、狂欢、敌意房间。选一个畸变家族保持一致。
- 不该用：干净标准镜主镜头；只有光晕无变形；镜面万花筒；只有色边（CA）。
- 提示词：原文：*Optical distortion around [Subject], stretched edges, barrel or melted geometry from ultra-wide or fisheye glass close to the face, the lens lying about space, not a flare pack.* 中文：紧张室内，14mm 贴脸近拍，边缘拉伸，房间弯曲。
- 翻车：彩虹条、圆形舷窗贴纸、直线房间加融化贴图。修：选镜头家族，线条弯，近脸膨胀，畸变依附镜头。

### 38. 双重曝光（Double Exposure）
- 定义：两个以上影像记录叠在同一帧（机内倒片、光学印片、数字加色合成）。
- 何时用：记忆叠房间、灵魂叠风景、后加的火焰元素；两段时间共享密度。
- 不该用：两个实体身体需要互相遮挡、接触阴影、递东西（Duplication/分割遮片）；该用叠化从一时走到另一时。
- 易混：Dissolve 是时间交替，DE 同时存在；Morph 改几何；DE 永不切。
- 提示词：原文：*Double exposure of [Subject] overlaid with a second named image, faces in cities, a ghost in rain, optical composite in camera, both exposures visible, not a morph and not a split-screen join.* 中文：人脸叠在雨湿屋顶上。锁机位。
- 翻车：一张淡入下一张、两个实心人无共享密度、脸融成楼。修：两图并存，刻意设透明度或遮片，决定第二层是鬼还是实体。
- AI 实操：后期叠两轨最可控（也符合独立成轨铁律）。

### 39. 分身/复制主体（Duplication）
- 定义：同一演员以实体身体多次出现在同一画面（双胞胎、隔桌对坐的自己），靠分割遮片/运动控制/锁机位合成，不是半透明叠印。
- 何时用：身份在空间里分裂——双胞胎、作家与兄弟、遇见自己；相遇要显得物理上平常。
- 不该用：第二个自己是鬼（Double Exposure）；可见分界的分屏；一个身体融成另一个（Morph）。两个长得像的人不算。
- 提示词：原文：*Duplication of [Subject], the same figure twice in one frame, twins of identity, solid bodies with matched light and contact shadows, not a double-exposure ghost, not a visible split-screen line.* 中文：厨房桌两侧同一个女人的两个版本，姿态服装不同，共享阴影，锁机位。
- 翻车：半透明、桌面中缝、颗粒/主光不配、手悬空。修：锁机位或运控底板、同一身份、共享阴影、规划遮挡；接触与递物分镜或后期补。
- AI 实操：同一参考图锁脸分别生成两段后遮罩合成；直接让模型生"同一人两个"常脸漂。

### 40. 回声残影（Echo Print）
- 定义：沿运动方向偏移、低透明度的前一帧残影——上一个姿势仍印在这一帧，是污渍不是第二幅完整画面。
- 何时用：一个眼神、一拳、一次离开之后，上一个姿势挥之不去。
- 不该用：引入必须作为实体在场的双胞胎。
- 易混：Double Exposure 是两幅完整画面；Step Printing 重复离散帧。
- 提示词：原文：*Afterimages of [Subject] trail the present, an echo print of the previous moment.* 写偏移方向。一个主光照活体，残影无第二盏灯；禁止第二个完整场景。
- 翻车：两个同样实、同样亮、同样清晰的身体。修：一个活主体＋更淡的偏移副本，无第二灯。
- AI 实操：后期 ffmpeg tmix/lagfun 或延迟叠加即可，不需要进提示词。

### 41. 视频回授（Feedback）
- 定义：摄影机对准自己的实时输出，画面嵌套成同一张脸的无限走廊。
- 何时用：关于观看、广播、困在信号里的心智；片头。
- 不该用：简单动作循环（Infinite Loop）；需要地理的对话背景墙纸。
- 易混：Kaleidoscope 是镜像对称切面。
- 提示词：原文：*Recursive video feedback of [Subject], the image eating itself into a tunnel.* 点名第一代源（一张脸、一个房间）。微偏轴成走廊，正对成套框。
- 翻车：镜像楔形或重复行走、无嵌套屏幕。修：机位对准自己输出，代代缩小成隧道。

### 42. 胶片颗粒（Film Grain）
- 定义：乳剂中银盐/染料云的随机质感或其数字模拟；是显影出来的表面，不是叠在干净渲染上的 PNG。
- 何时用：画面要像被曝光、冲洗过——蓝调屋顶、冬日站台、手持室内。颗粒随密度缩放。
- 不该用：锐利数字画面上的默认"电影感"；每帧相同或浮在运动模糊上面的颗粒层。
- 易混：Halation 是高光溢出；Filmic Faded 是对比/色彩决定；Light Leak 是边缘漏光。
- 提示词：原文：*Visible film grain over [Subject], 35mm or 16mm dye-cloud texture, temporally unstable, denser in shadows, not a cheap overlay.* 16mm 粗于 35mm/65mm；加颗粒后不要再锐化。
- 翻车：每帧相同、死白里有斑点、无视运动的墙纸。修：逐帧变化、按画幅定大小、按密度加权。
- AI 实操：颗粒后期统一加（ffmpeg noise 时间变化＋亮度加权），比各段生成时写更统一。

### 43. 漂浮坠落（Floating Fall）
- 定义：身体悬在缓慢下坠中，头发、外套重力延迟，但路径始终向下。
- 何时用：被推下后的那一秒、坠落之梦、要"悬住"的特技；像赞美诗又像灾难。
- 不该用：悬停（Levitation，无净下降）；实时下坠；全画面等比升格（那是普通慢动作）；楼梯摔跤喜剧（除非笑点就是时间变软）。
- 提示词：原文：*[Subject] falls in slow, floating pieces, delayed gravity, a dream of dropping.* 写高度、地面、路径向下；头发/外套/碎片的延迟大于躯干；侧光把身体从虚空分离；机位跟落时楼体要有掠过视差。
- 翻车：身体从不下降；只是放慢的普通坠落。修：净下降、布料延迟、地面可读。

### 44. 悬浮界面（Floating UI / HUD）
- 定义：可读的界面、标注、数据面板悬在场景空间里，信息住在空间中；座舱就是房间。
- 何时用：飞行员、医生、侦探"读空气"的时刻。
- 不该用：像台标一样贴在画框上（那是下三分之一字幕）；无数据要读的装饰。
- 易混：Projections 投到墙和身体上；Video Game 借可玩镜头语法。
- 提示词：原文：*Floating UI over [Subject], HUD, callouts, and interface planes in 3D space, the screen as a cockpit.* 写清面板上用平常话写了什么、字清晰、机位动时面板视差；面板微自发光但不取代脸上主光。禁止看不清的乱码。
- 翻车：字贴画框边；墙上爬光无悬面。修：有深度和视差的界面，人仍像在房间里被照亮。
- AI 实操：AI 生成的界面文字多是乱码——界面应后期做独立 MG 轨（符合铁律）。

### 45. 焦点游移（Focal Shift）
- 定义：镜头中焦平面从一个对象/距离移到另一个，注意力随之被拉走；机身可不动。含慢移焦、急移焦、连续多次移焦。
- 何时用：谁重要变了但地理不变——前景的杯子/枪/听者让位给必须回答的人。
- 不该用：两平面都需可读；静态浅景深肖像；两端都不清晰（那是跑焦）。
- 易混：Rack Focus 是标准两点约两秒；Shallow Focus 是状态，Shift 是状态间的移动。
- 提示词：原文：*Focus pulls from a foreground object onto [Subject], or the reverse.* 写两个平面、镜头（50–85mm 近 T2）、机身不动。
- 翻车：做成剪辑；移焦时细节变形（脸扭曲）。修：两个标记距离、浅景深、焦平面干净移动。

### 46. 焦点跳转（Focus Change）
- 定义：焦平面跳/硬滑到新事实，中途虚糊很短，一落定新平面即掌镜。
- 何时用：线索、枪、偷听者必须立刻抢镜。
- 不该用：要看焦平面慢慢走过房间（Focal Shift）；两平面都清晰；在多个平面慢慢搜索。
- 提示词：原文：*Focus changes from one plane onto [Subject] or away from them.* 写两平面、中途虚很短；75–100mm 跳得狠，广角弱。
- 翻车：长时间糊；硬切从没拉焦。修：一个浅景深、快跳或硬滑、新的清晰主人。

### 47. 强迫透视（Forced Perspective）
- 定义：用机位、距离、布景几何改变表观大小/距离，谎言只在拍摄视点成立。
- 何时用：不用数字缩放改变尺寸——霍比特人与人同桌、成人缩进巨大童年厨房。
- 不该用：自由运动机位（除非运控匹配）；整个世界做成模型（Diorama）；移轴假微缩（Tilt-Shift）。
- 提示词：原文：*Forced perspective with [Subject], scale altered by camera placement and scaled furniture, giant or miniature in camera, locked viewpoint, matching eyelines, not a digital resize.*
- 翻车：脚悬空、视线错位、虚化暴露真实距离、机位绕拍。修：一条轴、按比例的接触面、光匹配、深焦撑住两种尺度。
- AI 备注：AI 可直接"画"出尺寸反差，但提示里要写接触阴影、视线、锁机位，否则脚悬空。

### 48. 生成式视觉（Generative）
- 定义：展示"过程"——按规则生长的形、粒子、迭代，画面由系统造出，制作可见。
- 何时用：世界或一张脸还在组装中的那一拍。
- 不该用：编码伤口（Datamosh）；人变野兽（Transformation）；给成品肖像刷一层风格。
- 提示词：原文：*Generative image of [Subject], forms grown by rule, particles, and iteration, cinema made by a system. Name the rule and the light on the bits.* 把生长物当可打光的物质，写规则、碎片尺度、硬/软光扫过；锁机位让生长成为运动；结尾主体可认。
- 翻车：块状编码拖影，或脸无规则液化。修：点名迭代规则、可数的碎片、系统朝向的主体。

### 49. 光晕溢出（Halation）
- 定义：强光穿过乳剂、在片基反射后散回，在高光周围形成偏红/暖色光圈；是胶片行为，不是柔光镜，不是镜内光晕。
- 何时用：要像胶片显影——钨丝灯实景光、Super 8 台灯、小公寓窗户。绑定到视点，别让每个镜面反光都溢。
- 不该用：整帧均匀模糊冒充模拟；眼睛发奶白且高光边无额外光晕（那是柔焦/虚焦）。
- 易混：Lens Flare 是镜内散射；Film Grain 是质感；Vintage Cine Glass 可同时带溢光和暗角但成因不同。
- 提示词：原文：*Halation glow around highlights on [Subject], red-edge bloom of film stock, lamps breathing, eyes and fabric texture preserved, not a global fog.* 中文：雨窗边女人，琥珀灯在"呼吸"，窗外霓虹有暖晕，眼睛锐利。
- 翻车：均匀模糊、无红边、高光压成死白。修：只在亮边发光，保留暖边，脸部质感保住。

### 50. 红外摄影（Infrared）
- 定义：拍近红外反射（约 700–900nm）而非热量——树叶发白、天空发黑、皮肤蜡质；仍是那个地点的照片。
- 何时用：不离开实景就让风景像外星——禁忌森林、演唱会 IR 风、不是绿管夜视的监控静帧。
- 不该用：全黑中狩猎（夜视）；看体温（热成像）。
- 易混：Night Vision 绿色颗粒；Thermal 伪彩；Monochrome 是可见光黑白。
- 提示词：原文：*Infrared look on [Subject], foliage going pale, skies black, skin waxy, near-infrared photograph, not night-vision green, not a thermal palette.* 中文：山脊上的骑手，树变粉笔白，天空黑，皮肤略非人，仍明显是白天风景。
- 翻车：绿荧光颗粒、铁虹热成像面具、普通黑白暗树。修：叶与天关系反转，保持反射光照片，无护目镜 HUD。

### 51. 万花筒（Kaleidoscope）
- 定义：用镜子或径向重复把一个主体切成对称图案；或调度本身就是万花筒（俯拍放射舞群）。
- 何时用：图案即重点——歌舞段、珠宝盒内景、脸的装饰性碎裂、主观崩坏。
- 不该用：星门式拉丝（Slit-Scan）；无重复的俯拍；撕边拼贴。没有镜面逻辑和径向重复就只是一个乱画面。
- 提示词：原文：*Kaleidoscopic fragmentation of [Subject], mirrored shards, radial symmetry, Busby Berkeley from inside a jewel, not a slit-scan tunnel.* 中文：红裙人物被镜面切成碎片，珠宝般对称。
- 翻车：拉丝向消失点、普通俯拍、纸片层。修：清楚的镜轴、同一主体的重复碎片、珠宝对称。
- AI 实操：后期用 ffmpeg 镜像/kaleido 滤镜更准。

### 52. 镜头光晕（Lens Flare）
- 定义：杂光在玻璃、镀膜、镜筒壁散射产生的鬼影、光条或雾化；跟随光源角度，被遮挡就变暗。
- 何时用：观察者被压倒——遭遇之光、迎面车灯、打开通向白昼的门；观众要感到镜头在挣扎。
- 不该用：没有光源能解释时（那是贴图）；夜景室内无灯却贴彩虹条。
- 易混：Anamorphic 是水平条；Halation 是乳剂溢光；Light Leak 是机身漏光从画边进。
- 提示词：原文：*Lens flare across [Subject], the sun or a hard practical striking the front element, veiling contrast, ghost orbs tracking the source, source-linked not floating.* 中文：救援队员推开机库门，阳光入镜，画面发白雾化，她身体挡住太阳后清晰。写光源、相对镜头角度、是雾化/鬼影/两者。
- 翻车：光源被挡光晕不变、不理遮挡。修：画面里或近旁放真光源，伪影跟随它。

### 53. 悬浮（Levitation）
- 定义：身体/物体安静地、不可能地悬停，支撑被隐藏；头发和布料仍下垂，脚下空隙是证据。
- 何时用：重量可选但表演仍像人——起跳、最高点、落地；悬停本身就是事实。
- 不该用：坠落（哪怕慢：Floating Fall）；机位下坠（Falling）。
- 易混：Bullet Time 绕冻结姿势转；Floating Fall 仍向下。
- 提示词：原文：*[Subject] hangs in air, slow drift, no visible support.* 写脚下空隙、布料下垂、起跳/落地；硬侧光让空隙可见；写起跳、轨迹、顶点、落地，不要模糊的"飞"。
- 翻车：没起跳没落地、橡皮四肢、布料像在水下漂。修：可读空隙、布料下垂、人的蹬地或落稳。

### 54. 闪白（Light Flash）
- 定义：画面短暂爆到白/近白再恢复——灯泡、爆炸、记忆倾泻；常把剪辑藏在峰值，是时间事件不是常驻光晕。
- 何时用：剪辑该疼——记忆刺痛、爆炸、人群相机闪光、思维跳帧。白就是剪辑。
- 不该用：留在画面里的太阳鬼影（Flare）；两暗画面硬接无爆白（Smash）；装饰性光条停留。
- 易混：Fade 慢到黑/白是章节；Iris 收圆；Flash 很快。
- 提示词：原文：*A hard light flash blows out [Subject] then settles back, as a memory or explosion sting.* 中文：强闪把脸打爆，再沉入下一段记忆。恢复期可带残留雾。
- 翻车：彩虹条从不白场；全细节硬切。修：几帧削到白再恢复；转场则把接缝藏在峰值。
- AI 实操：后期做（白场 4–8 帧＋曝光曲线），不进提示词；每段最多一次。

### 55. 漏光（Light Leak）
- 定义：没经过镜头的光从机身缝隙照到底片，从画边或片路刮痕雾化，彩负上常偏橙红。
- 何时用：记忆、意外、模拟故障；机身也是故事的一部分。可点缀剪辑点或染整段。
- 不该用：干净数字室内的默认怀旧调色；色块在画中央且跟随太阳（那是 Flare）；只有高光边发光（Halation）。
- 提示词：原文：*Analog light leak washing [Subject], orange or red fog eating the frame edge, unfiltered light on the emulsion, not a source-linked lens flare.* 中文：公寓肖像，左侧橙色"咬口"侵入，窗户实景光正常。
- 翻车：色块跟着灯走；灯泡红圈但画边干净。修：雾从画边机身缝起，与画内光源无关。

### 56. 遮罩取景（Masking）
- 定义：用遮片、取景物或图形窗口让"观看"成为切割画面的形状——望远镜、锁孔、硬边孔洞。
- 何时用：偷窥、监视、透过物体看的片头。
- 不该用：只想更紧的景别；画幅外框本身变化（Ratio Switch）；布景里的门（Frame within Frame）。
- 易混：Iris 是开合转场，遮罩可整镜停留。
- 提示词：原文：*Masked frame around [Subject], a shape cutting the picture, binoculars, a keyhole, a graphic window.* 写形状、孔内是被拍的真实场景、外围不透明；不要拉伸画面填孔；按孔的形状构图。
- 翻车：软暗边（暗角）或整帧变宽。修：硬形状、孔洞、为孔构图。
- AI 实操：后期加遮罩最稳。

### 57. 变形转换（Morph，作为剪辑接法）
- 定义：在时间中插值对应几何，把一张脸/形状/物体变成另一个；连续的"成为"，不是透明度交替，也不是两层叠加。
- 何时用：故事就是变形——液态金属人、面具即解剖、一人变成另一人；观众要"看着它变"。时长是语法（六秒的变形是一句话）。
- 不该用：两画面只换主导（Dissolve）、共存（Double Exposure）、跨剪辑押韵（Match Cut）。还能看见两张完整的鬼脸＝叠化；硬切只轮廓相同＝图形匹配。
- 易混：Duplication 两个实体并存，Morph 一变一。
- 提示词：原文：*[Subject] morphs into another form or face over 6 seconds, a continuous transformation, not a dissolve.* 写两个状态和时长；建立对应（眼对眼、轮廓对轮廓）。
- 翻车：两个鬼影、相似形状硬切、只褪纹理不扭曲。修：要求对应特征移动、展示"不合法"的中间态、落在一个实体形态上。

### 58. 混合媒介（Mixed Media）
- 定义：实拍与字体、插画、素材资料在同一平面碰撞，没有一种拍摄方式拥有画面真相。
- 何时用：故事本身就是一堆文件、广播、手绘；平滑化会说谎时——新闻、记忆、身体无法统一媒介。
- 不该用：应像一台摄影机的优雅合成；全是同一张照片撕碎（Collage）；只有文字作为物体（Typography）；给要求胶片统一感的场景贴贴纸。
- 提示词：原文：*Mixed media around [Subject], live action, type, illustration, and stock colliding in one plane. Name each medium. Keep edges visible.* 各媒介光不必匹配（不匹配是不同来源的证据），保留一个可读主体做中心；禁止统一调色掩盖碰撞。
- 翻车：调过色的实拍上放个字体；一种质感一种颗粒一种主光。修：至少两种拍摄方式、边缘外露、一个可读主体。
- 对我们：科普片的"实拍/AI 画面＋MG＋字卡"正是混合媒介，各层独立成轨，可刻意不统一。

### 59. 形变插值（Morphing，作为摄影效果）
- 定义：通过几何插值把一个形状连续变成另一个，身份是"能看见轮廓的叠化"。
- 何时用：几秒连续视野里一个形态必须成为另一个，地标对应可见。
- 不该用：人不变、房间该变（Transformation/Set Transition）；化妆和表演可分阶段完成；两个无共享地标的无关镜头之间当花哨剪辑。
- 易混：Morph（第 57 条）是把扭曲作为两镜接缝；本条是插值本身；Transformation 可以是实物化妆或换世界。
- 提示词：原文：*[Subject] morphs into another form over the shot.* 锁两个端点的姿势、视线、主光；设地标匹配（眼对眼、嘴对嘴、剪影对剪影）；前景与背景分离以免扭曲拖动房间；控制哪个特征先变；中点是设计过的中间态，不是融化。禁止不匹配姿势的交叉叠化。
- 翻车：两图无共享轮廓地淡变；脸液化无中点设计。修：姿势匹配、光匹配、地标移动。
- AI 备注：AI 首尾帧模式天然做 morph，但务必两张端点图姿势/视线/光一致。

### 60. 夜视（Night Vision）
- 定义：像增强——残余光子（常加近红外照明）经光电阴极、微通道板打到荧光屏；绿、颗粒、灯周围溢光，带护目镜/瞄准镜/监控框。
- 何时用：作为视点——突袭、发现的录像、戴夜视镜的地下室；有人在黑暗中猎/躲。
- 不该用：月光场景、白色红外树林、体温轮廓；给普通夜景主镜头染绿。
- 易混：Thermal 看热；Infrared 是近红外反射照片；Found Footage 是夜视常栖身的"借口外壳"。
- 提示词：原文：*Night-vision green phosphor of [Subject], grainy image intensification, blooming lamps, goggle or sight framing, surveillance or military eye, not a thermal palette.*
- 翻车：正常对比只偏色、热色人体、无颗粒无溢光。修：高增益噪点、荧光色、高光溢出、剧情内设备取景。

### 61. 物件传送门（Object Portal）
- 定义：把道具当虫洞——包、屏幕、不该通向那里的门，打开到另一空间；"物件就是剪辑"。
- 何时用：地理必须穿过一个我们已相信的道具跳转；角色爬进道具到达房间容不下的地方。
- 不该用：机位直接穿墙无特殊物件（Pass Through）；墙只是光幕（Projection）；门只是门却加光晕。
- 提示词：原文：*Object portal through [Subject], a thing opening onto another space, a bag, a screen, a doorway that should not lead there. Name the prop, the rim, and the far geography inside it.* 道具有厚度、边缘、主光；边缘与内部有视差；周围房间留在本世界；手、边缘、接触阴影卖孔洞。
- 翻车：发光门洞或整景融化、道具无厚度。修：可读物件、有视差的孔、两个地理在边缘相遇。
- AI 价值：可作段落转场——A 段结尾推入屏幕/门洞，B 段从另一侧出。

### 62. 粒子（Particles）
- 定义：空气里充满可数的碎片——灰尘、火花、花粉、灰烬，每颗都接住光；可清点的大气，不是一层雾。
- 何时用：神圣房间、谷仓、战后、撒面粉的厨房；光束是我们看见它们的理由。
- 不该用：空气应隐形；只要光束（Volumetric Light）；有折射膜（Bubbles）。
- 易混：Dust Motes 专指光束中的尘；Volumetric 是被散射显形的光柱。
- 提示词：原文：*Particles around [Subject], dust, sparks, pollen, a weather of bits, light catching each one. Name the species, a backlight, and that the bits are discrete.* 禁止无颗粒的雾。
- 翻车：一层毯子没有单粒。修：逆光、点名种类、可数的微粒。

### 63. 摄影测量质感（Photogrammetry）
- 定义：从重叠照片重建 3D 几何与纹理，真实地点变成扫描网格；法线略错、纹理拉伸、孔洞是采集证据。
- 何时用：真实地点要"可检视如模型"、略过于虚拟；被测绘的感觉；机位可自由环绕。
- 不该用：手工微缩（Diorama）；冒充科学模拟（黑洞可视化是"模拟主导影像"，不是扫描）。
- 易混：Video Game 是引擎光和手作资产。
- 提示词：原文：*Photogrammetry look of [Subject], scanned space, slightly wrong mesh, a real place turned into a model. Name overlapping-photo texture, a hole or stretch, and an orbit or inspection camera.* 禁止玩具模型和完美游戏渲染。
- 翻车：手绘微缩可爱感，或无照片纹理的 PBR 塑料。修：照片皮肤贴在不完美几何上，接缝保留。

### 64. 投影（Projections / Projection Mapping）
- 定义：把影像投到被摄影机再拍下的表面——前投（回射幕）、背投（车窗后）、建筑投影映射；投影机是光源，布景也是屏幕。
- 何时用：大环境须与实拍前景共存；建筑本身就是显示屏；车内对话。
- 不该用：双重曝光（无投影机）；从未打到表面的数字背景。生成图可模仿外观，不能证明用了投影机。
- 易混：Practical Lighting 是场景里的灯；投影是影像不只是照明。
- 提示词：原文：*Projected imagery crawling over [Subject] and architecture, a plate on a screen or faces on walls, foreground lit to match the projection, in-camera process not a double-exposure ghost.*
- 翻车：半透明叠加无视墙面、消失点不一致、背景相对前景视差滑动。修：共享视点、投在具名表面、主光匹配、背景板运动克制。

### 65. 移焦（Rack Focus）
- 定义：连续镜头中焦平面从一个对象移到另一个，构图基本不变；靠对焦环转动转移注意。
- 何时用：不剪就换镜头主人——追者与被追者、线索与脸、听者与刚进门的人。慢移是一句话，快移是一拳。
- 不该用：两平面须同时清晰（Deep Focus/Split Diopter）；机位该真移动；剪辑更干净时。
- 易混：Shallow Focus 是静态；Push In 移机位，Rack 不改地图只改焦点。
- 提示词：原文：*Focus racks from a named foreground element onto [Subject] over about two seconds, shallow depth of field, locked camera, no zoom.* 中文：桌上铜钥匙清晰、门口女人虚，约两秒焦点移到她脸上，钥匙虚掉，无人移动。
- 翻车：没有虚焦、细节融化（模型发明了叠化）、用变焦冒充。修：保持构图，一面虚一面实，身份稳定。
- 注：Focal Shift / Focus Change / Rack Focus 三条是一家——Rack＝标准两点约 2 秒；Shift＝"移动本身是事件"含慢/多次；Change＝快跳。

### 66. 画幅切换（Ratio Switch）
- 定义：画面可见边界本身变化——容器变宽或收窄，故事换了语域；不拉伸，而是露出新区域或收紧裁切。
- 何时用：角色把世界推开（方→宽）、新时代配新画框、自由或束缚要"感到画框边缘"。
- 不该用：变焦；画内遮罩（Masking）；只是换景别。
- 提示词：原文：*The frame around [Subject] changes aspect ratio during the sequence, a visible crop or reveal.* 写起止画幅、图像不拉伸；两种画幅都留安全构图区。
- 翻车：身体被拉胖、镜头冲进无遮幅移动。修：裁切或露出额外画面，几何保持。
- AI 实操：生成按最大画幅（我们竖屏 1080×2100）构图，后期做遮幅动画，绝不让模型自己改画幅。

### 67. 尺度突变（Scale Shift）
- 定义：同一房间里身体突然变巨/变小（爱丽丝物理），家具、阴影、接触要匹配新比例。注：同名也被用来指"不等长故事时间线"（敦刻尔克海陆空三条钟），那是剪辑尺度，别在一条提示里混用。
- 何时用：人在自家走廊变成玩具、玩偶屋里的怪物——相对大小就是这镜的情节。
- 不该用：只是特写放大细节而身体与房间比不变。
- 易混：Forced Perspective 是对齐两个真实尺寸；Magnification 是比特写更近。
- 提示词：原文：*Scale shift of [Subject], the body suddenly giant or tiny against the same room, Alice physics. Name the room, the new size, and matching shadows.* 同一主光下巨人投更大阴影；禁止只是特写、禁止拉伸建筑。
- 翻车：大脸＋正常房间；镜头冲进无家具尺度变化。修：同一建筑、新的身体房间比、贴合的接触。

### 68. 自拍双胞胎（Selfie Twin）
- 定义：手机伸臂取景里同一张脸出现两次，一臂距离的"再看一眼"。
- 何时用：身份笑点、逃不出自己影像的角色、社交分身。
- 不该用：房间里双胞胎的大全景（Duplication）；一个人看镜头（Fourth Wall）；两个相似陌生人。
- 提示词：原文：*Selfie twin of [Subject], two of the same face in a phone-arm frame, identity as a double take. Demand the same person twice, compact-camera distortion, and a phone-arm wide.* 短焦、手臂暗示或可见、轻微桶形、脸占近场、同一个小光源（屏幕/窗/机顶灯）。
- 翻车：不同的脸，或长焦无手机语法。修：同一身份两次，一臂距离，广而近。

### 69. 剪影盒（Shadow Box）
- 定义：用层叠剪纸讲故事，深度＝堆叠的剪影，"黑暗的立体模型"；人物无补光，远近是硬逆光前的纸层。
- 何时用：要像纸做的夜间剧场（皮影感）。
- 不该用：真实地点的单个逆光人（Silhouette）；有画脸的微缩（Diorama）；脸必须有皮肤和眼神光时。
- 提示词：原文：*Shadow-box of [Subject], layered cut-outs, depth as stacked silhouettes, a diorama of darkness. Name several planes, a hard backlight, and no fill on the figures.* 机位缓移时层间视差；颜色只在逆光或少数着色层里。
- 翻车：有皮肤质感，或只有一层黑。修：多层剪纸、光源在后、人物不补光。
- 对我们：适合科普/历史片的皮影化叙事段落。

### 70. 浅焦（Shallow Focus）
- 定义：只让很窄的深度范围清晰，前后脱焦；由距离、焦段、光圈共同决定，不是模糊按钮。
- 何时用：不邀请其他东西——玻璃后的售票员、拥挤车站里的特写；模糊要说清"我们和谁在一起"。
- 不该用：调度在纵深里展开、需交代地理、背景反应必须可读；头发被抠像、背景是没有光斑的涂抹（那已离开摄影）。
- 易混：Bokeh 是模糊长相；Deep Focus 相反；Rack 从浅焦出发移动焦点；85mm 常出此效果但任何焦段靠近开大都行。
- 提示词：原文：*Very shallow focus on [Subject], T1.4, near eye sharp, background dissolved into optical discs, intimacy by exclusion, not a cutout mask.* 写光圈、清晰平面（近眼）、背景是光学虚化不是替换。
- 翻车：发丝贴纸边、两只耳朵和眼睛一样清楚、无光斑。修：真实距离差、一只眼做焦平面、光学衰减、可读光斑。

### 71. 狭缝扫描（Slit-Scan）
- 定义：透过窄缝随时间曝光移动的图稿或移动机位，把空间拉成条纹和走廊，时间沿一个轴铺开；结构化几何，不是随机粒子隧道。
- 何时用：非普通空间的穿行——星门、心智展开、把时间抹成建筑的片头。
- 不该用：万花筒镜面；真实街道延时；火花星云。随机霓虹粒子复现不了狭缝几何。
- 易混：Time-Lapse 世界仍是世界；Motion Blur 是正常照片里运动物体的拖尾。
- 提示词：原文：*Slit-scan streaking around [Subject], time smeared along one axis, structured corridor of light with a stable vanishing point, Star Gate language, no random neon particles.*
- 翻车：杂乱粒子、无狭缝轴、无消失点、镜像花。修：一个拖抹轴、重复平面、受控汇聚。

### 72. 砸抢式影像（Smash and Grab）
- 定义：冲击即覆盖——玻璃、抢夺、手持混乱，偷走一个瞬间；机位在犯罪里面，太近也太晚。
- 何时用：抢劫、狗仔、恐慌、在最糟的一秒加入已经在跑的故事。
- 不该用：轴线清楚的武打；静态采访的纪录呼吸；只在剪辑里撞（Crash Cut）；安静房间里的手持（Handheld）。
- 提示词：原文：*Violent handheld smash around [Subject], impact, grab, escape.* 碎片飞向镜头，点名被抢物，允许运动拖影，禁止漂亮居中、禁止英雄摆拍站在整齐破窗前；硬闪可冻住一片碎玻璃。
- 翻车：宽大店面、居中打斗者、无玻璃朝镜头。修：脏边缘、镜头前碎片、手已经在离开。

### 73. 贴纸撕起（Sticker Peel）
- 定义：画面像从底纸上揭起——背胶反光、模切层从世界剥离；厚度、卷曲、胶是物理。
- 何时用：片头、身份笑话（脸是贴纸）、揭开海报下面是什么。
- 不该用：打斗；仍需地理的追逐转场；只是静态撕纸拼贴；人站在海报前。
- 提示词：原文：*A sticker layer peels off [Subject] or the frame, revealing another layer. Name the curl direction and the backing.* 纸齿或乙烯光泽，一个揭起方向，背面背胶反光，露出底层，小硬光打卷边。
- 翻车：无卷曲、无胶、无模切边。修：揭起层、背胶高光、底下的揭示。
- AI 实操：属于 MG 转场，后期做（独立轨）。

### 74. 热成像（Thermal）
- 定义：映射发射的长波红外（热）而非反射光；白热/黑热/铁虹调色板对应温度。
- 何时用：故事是热——猎手视觉、搜救、边境突袭、外星瞄准；镜头是法证的或掠食的。
- 不该用：绿色夜视；白叶红外照片；常规主光塑形。玻璃挡长波红外（窗后的脸会失效）。
- 提示词：原文：*Thermal palette of [Subject], heat as color, faces as warm masks, ironbow or white-hot, search-and-rescue or predator vision, not night-vision green, not pale infrared foliage.* 中文：寒冷山脊上骑手与马是暖色形体，呼气成烟柱，石头暗。调色板全程一致。
- 翻车：绿颗粒溢光路灯、白树黑天、正常主光塑形。修：按温度的色调、暖身体冷环境、点名调色板。

### 75. 转化（Transformation）
- 定义：身体、房间或物体在连续视野中变成别的东西，镜头一直看着，有稳定锚点让"成为"可读。两类：主体稳定、世界变（吻让餐厅变成回忆）；身体分阶段变（人变兽）。
- 何时用：不允许观众用剪辑跳过"变"的过程——记忆房间、生物、物质成形。
- 不该用：只需一条轮廓的地标扭曲（Morphing 更干净）；新场景直接开始即可；两张不匹配静帧间 morph；身体和世界同时随机融化（锚点丢了）。
- 易混：Morphing 是地标插值；Transformation 可是实物化妆、建筑、换世界；狼人片是表演＋化妆。
- 提示词：原文：*[Subject] transforms across the shot, a visible change of state. Name what stays (pose, face, contact) and what changes (room, species, substance).* 新状态的光对皮肤仍要合理；身体变化要有重量与用力。
- 翻车：脸和墙一起融化，无锚点。修：稳定的感知中心＋设计过的状态变化。
- AI 价值：AI 视频最擅长的戏法之一，铁律：提示里必须先写"什么不变"。

### 76. 动态字体（Typography）
- 定义：文字作为物体进入镜头世界——占据空间、有尺度、视差、表面；句子在画面里，不是挂着的字幕。
- 何时用：词要与人共享空间；片头用字母讲一个微型故事；在动作前/中教给观众模式。
- 不该用：下三分之一字幕；一张漂亮字卡不等于片头；多媒介平等碰撞（Mixed Media）；撕纸无可读字（Collage）；肖像上的乱码。
- 提示词：原文：*Typography in the world of [Subject], words as objects, titles that occupy space, kinetic type. Name the words, the surface they sit on, and the light.* 选一个视觉规则（墨水变地图、字母立在布景里、字追随身体），为准确拼写留空间，先动画推进再落字幕，机位推时字与墙有视差。禁止装饰性乱码、禁止无位置的漂浮字幕。
- 翻车：AI 生成的字认不出；字贴画框不在布景空间。修：准确的字、一个表面、一个推进的规则。
- 对我们：字永远后期做 MG 独立轨；若要"在世界里"，生成时只留出空白表面（墙、纸面），后期贴字＋跟踪。

### 77. 暗角（Vignette）
- 定义：画面边缘因光学衰减、镜筒机械遮挡、滤镜或调色而变暗/降饱和/降对比；光学暗角随镜头，后期椭圆是"画上去的"。
- 何时用：把视线聚在中心、模仿老镜头、承认离轴更暗；要轻，边仍存在。
- 不该用：每个大全景压重椭圆；边缘压到黑像聚光灯、形状完美几何与镜头无关；压没群像边上的人。
- 易混：Cameo Lighting 黑在布景里；Vintage Cine Glass 含暗角＋像差；Halation 是高光发光。
- 提示词：原文：*Natural optical vignette around [Subject], corners a stop down, attention pooled in the center, vintage falloff not a post oval.*
- 翻车：完美黑椭圆、边缘人被压死、与镜头无关。修：柔和、按档位衰减、保留边缘信息、匹配镜头。

### 78. 摇摆立体图（Wigglegram）
- 定义：两三帧在几厘米立体基线间来回抖，深度像"坐立不安"。
- 何时用：要立体感却不运镜——肖像、产品、深度笑点、光栅明信片/立体 GIF 感。
- 不该用：真实跟拍（Parallax 来自机位行进）；机位抖动；同一视点卡顿（Stutter）。
- 提示词：原文：*A short wiggle between two viewpoints of [Subject], stereoscopic shiver. Name a small baseline and a locked subject. Ban a dolly and ban handheld shake.* 两帧同高同镜同光，A-B-A 闪烁，前景位移大于背景，无摇镜模糊。
- 翻车：运动模糊、连续路径。修：两张相距几厘米的清晰静帧闪烁。
- AI 实操：生成一张图→用深度图做左右视点→后期 A-B-A 循环，比视频模型可靠。

### 79. X 光（X-Ray）
- 定义：透过表面看见更致密结构——骨骼、线路、身体如图解；物理是透射而非反射。
- 何时用：医学感、机器视觉、行李、胸腔——故事需要"看穿"。
- 不该用：热（Thermal）；近红外白叶（Infrared）；普通皮肤上的青色调色。
- 提示词：原文：*X-ray view of [Subject], interior structure, bones or wiring, a body as diagram. Demand transmission, a readable skeleton or circuit, and no thermal palette.* 硬而均匀的背透光，致密部分显结构，表面妆少。
- 翻车：热成像色、透明人＋正常房间无结构。修：骨骼或线路就是画面，图形化、透射。
- 对我们：科普片解剖/机械内部常用；可与 MG 叠加。

### 80. 走马盘（Zoetrope）
- 定义：显示运动内部的帧——旋转动作的频闪切片，运动像一鼓姿势；看见采样而非平滑模糊。
- 何时用：要点是"运动由帧组成"、维多利亚式视觉暂留玩具、旋转被采样成姿势。
- 不该用：普通慢动作；从不旋转的木偶定格（Stop Motion）；重复帧拉长时间（Step Printing）；给走路加一层卡顿调色。
- 提示词：原文：*Stroboscopic zoetrope slices of [Subject] in repeating action. Demand discrete sharp poses, a spin or cycle, and visible sampling. Ban smooth blur.* 频闪或快门光冻住每个姿势，间隙是重点，机位锁在鼓或重复奔跑上。
- 翻车：流畅升格，或走路卡顿但无"鼓状切片"。修：频闪锐利姿势围绕重复旋转。

---

## 三、时间与运动（time-and-motion）

### 81. 回旋镖（Boomerang）
- 定义：短动作正放后沿同样帧倒放，常循环；一条路径上的往返，不是单向倒回。
- 何时用：把小动作变玩具——甩头发、水花、跳跃顶点、永远关不上的门。两个方向都要好看；接缝在接近静止的顶点或匹配姿势处。
- 不该用：哀伤、以倒转物理为故事（单向 Reverse Motion 是咒语）；只向前缝合的循环（Infinite Loop）；台词（词不能倒着说）；单向倒回车祸。
- 易混：Moonwalk 是身体在实时里撒谎；Cinemagraph 只循环一处。
- 提示词：原文：*[Subject] plays forward then reverses along the same motion, a seamless boomerang loop. Same path, no new action on the way back, no one-way reverse.* 静帧只能写手势顶点。锁机位，接触干净。
- 翻车：只上升的雨、从不倒回的循环。修：明确同一组帧先正后倒，接缝匹配。
- AI 实操：后期 ffmpeg reverse＋concat 即可，不进提示词。

### 82. 子弹时间（Bullet Time）
- 定义：动作冻结或极慢，视点绕着走——机位速度与主体时间脱钩，瞬间变成可检视的空间（时间切片环绕）。
- 何时用：一瞬决定要变成建筑——检视已发生的冲击、跳跃、闪避；碎片、雨、衣摆悬停让我们绕着看；路径是一个运动（通常弧线）。
- 不该用：晚餐戏、抒情行走、锁机位冲击研究（用 Freeze/Frozen in Motion）；主体按拉长速率仍在动而机位不动（Slow Motion）；环绕之上再加变焦。
- 易混：360 Orbit 绕的是活时间；Freeze Frame 机位也停；Frozen in Motion 可让一人在静止世界里动。
- 提示词：写两只钟——动作停/压缩，机位沿路径继续。原文：*Time freezes around [Subject] while the camera orbits, a bullet-time array move. No handheld slow-mo, no lock-off freeze.* 碎片可数、刚性、能撑过弧线；解剖与阴影一致。
- 翻车：主体在动、机位不绕；冻结无视差。修：主体冻结或近冻结，机位绕具名弧线，碎片悬停，阴影一致。

### 83. 快动作（Fast Motion）
- 定义：降格拍摄或重定时让动作比实际快，人群拖影、云飞、劳动荒诞高效。
- 何时用：实时装不下的生活——停不下的工厂、过度高效的城市、危险在于"不停"的追逐。轻微加速可能更好笑或更压抑。
- 不该用：天气、施工、夜变昼（要用间隔采样 Time-Lapse）；机位穿越空间而小时塌缩（Hyperlapse）；接触和重力必须诚实的表演。
- 易混：Speed Ramp 是镜内变速；Slow Motion 相反。
- 提示词：原文：*Fast-motion view of [Subject] and the environment, time compressed, crowds and weather racing, coherent hands and footsteps, not a motionless sun over a smoking crowd.* 写计划速比；声音走自己的钟（变调脚步会露馅）。
- 翻车：人群狂奔但太阳和影子不动；人瞬移而非迈步。修：保持连续动作＋计划速比，检查接触；要小时塌缩就换间隔摄影。

### 84. 定格（Freeze Frame）
- 定义：停在一帧，叙事时间停止，机位、主体、世界都不再产生新采样；可结束故事、落笑点、把脸作为证据呈现。
- 何时用：事实就是这张画面——海边的男孩、旁白给一生贴标签、不该延续到下一秒的胜利。声音可继续（旁白、歌、人群），定格像图注而非撞车。
- 不该用：停住的身体周围仍需运动（Frozen in Motion）；机位要绕瞬间（Bullet Time）；活群演摆拍（Tableau）；台词意义在下一个词。
- 易混：Slow Motion 仍在采样；对定格画面做光学推近（四百击结尾）是在照片上运镜，不是新实拍。
- 提示词：原文：*Action around [Subject] freezes into a still frame and holds. Camera stops. No orbit, no hanging debris that later falls.* 静帧：带颗粒的照片、决定性表情或身体形状、无拖影。
- 翻车：雨/衣摆悬停而视点还在走；半空雕塑有视差。修：机位与世界停在一帧；要绕瞬间就换技法。
- AI 实操：后期抽帧定格＋旁白/音乐继续，零成本；不必让模型生成"定格"。

### 85. 冻结中的运动（Frozen in Motion）
- 定义：环境和大部分人停止，指定角色和/或视点继续动；"谁可以动"的规则就是整个效果。
- 何时用：让心智脱离后果——超人感知、想走出广场的愿望、厨房一瞬被拉长成一次散步。
- 不该用：全画面停（Freeze）；机位绕压缩事件（Bullet Time）；人群狂奔主角不动（Timelapse Human）；主角和街一起冻（那就是静帧）。
- 提示词：写清"谁在动"。原文：*Action around [Subject] freezes mid-move while [Subject] and/or the camera may still travel. Coherent suspended poses, no breathing crowds, no racing extras, no array orbit unless you actually want bullet time.* 头发、天气、影子、散落物遵守同一冻结规则。
- 翻车：全静止、绕雕像环绕、人像烟。修：写冻结规则、群演悬停、只让指定身体或机位继续。
- AI 风险：模型常让"冻结"群演呼吸微动——提示要强调 statue-still，并考虑主体与背景分开生成后合成。

### 86. 无限循环（Infinite Loop）
- 定义：末帧缝到首帧，运动永不抵达结局。两种同名：视觉无缝循环；叙事上的"重复的一天"（变量在变）。别在一条提示里混。
- 何时用：运动或一天无法结束——可缝合的走路循环、重置的早晨。
- 不该用：正反往返玩具（Boomerang）；大部分静止只一处动（Cinemagraph）；一次全变（没有基线）；接缝闪一下（那只是剪辑）。
- 提示词：原文：*A seamless loop of [Subject], end matching start, no cut visible. Forward motion unless you explicitly want a boomerang.* 叙事循环：建立重置提示和稳定基线，每轮只变少量动作。静帧：可同时作首尾的姿势。
- 翻车：可见倒带；重置但首尾帧不匹配。修：末帧对首帧、方向一致、只改想改的变量。
- AI 实操：用首尾帧同图的模式生成；或后期在相似帧处交叉淡化。

### 87. 长镜头（Long Take）
- 定义：异常长、不明显剪辑的镜头，保留连续表演、空间、动作或时长；调度与机位是同一句话，观众离不开这个房间。
- 何时用：不兼容的事实必须共存于一个地理——无聊挨着危险、玩笑挨着伤口、后备箱有炸弹而人们闲聊。时长即张力。
- 不该用：可藏接缝的炫技骑行（Oner）；需要孤立一张脸的覆盖；两分钟静态特写冒充全景；没有纵深事件的走廊炫技。
- 易混：Oner 可缝合，长镜头的主张是连续时间；Master Shot 为剪辑服务，长镜头往往就是这场戏。
- 提示词：原文：*An unbroken long take following [Subject] through the space with no cut. Name foreground, midground, and background actions on one timeline.* 机位路线清晰、注意力变化但不丢人类锚点、每个区域有可理解且与机位同步的动作。
- 翻车：缝合的 Oner 冒充真不剪；拥挤全景无定时动作；甩进黑暗、卡车横穿、群演只占位置。修：一个公开的镜头、纵深中不同动作、机位路线、人类锚点。
- AI 限制：单次生成 5–15 秒，真长镜头靠多段＋隐形剪辑缝成 Oner。

### 88. 短快门（Low Shutter）
- 定义：短快门角度/短曝光，让运动边缘在每帧内都清晰；正常速率下动作显得突兀、断续（减少运动模糊，不是长曝光拖影）。注意：摄影里"low shutter speed"指长曝光，电影里"low shutter angle"恰相反。
- 何时用：冲击与感官压力要"暴露"——雨成珠、四肢成切碎的位置、落地不丝滑；战斗、恐慌。
- 不该用：夜车光带、抒情拖影、丝滑慢动作；跳帧冒充短快门。
- 易混：Motion Blur 相反；Slow Motion 因高帧率显清晰但时钟拉长；Stutter 是丢帧。短快门、低帧率、跳帧、变速是四个独立控制。
- 提示词：原文：*Handheld close action of [Subject], normal playback speed, short-exposure droplets, sharply segmented body movement, no smooth slow motion, no artificial frame skipping.* 24fps 下 180°≈1/48s，45°≈1/192s。
- 翻车：光带、看不清的雨。修：写短快门角度或 1/200s 级曝光、低运动模糊、断续边缘。

### 89. 摩登漫步（Moonwalk）
- 定义：向后滑行却读作向前的神话——躯干直立、一脚滑一脚推、脚跟不像走路那样抬；活时间里的步态谎言，不是倒放。
- 何时用：步态本身是奇观——舞蹈、不服从地板的反派、像冰面的人行道。湿沥青或舞台助读。
- 不该用：碎石路追逐、哀伤倒回、玩具循环；同时旋转或悬浮。
- 易混：Reverse Motion 整个世界倒带；Double Dolly 人和机位在同一平台，世界在滑。
- 提示词：原文：*[Subject] glides backward as if the floor were ice, a moonwalk path. Heel does not lift like a walk. No spin, no float off the ground, no world rewind.* 衣摆随滑动拖尾而非像步伐弹跳。
- 翻车：普通倒着走、倒放（脚跟抬起、摆臂、雨上升）。修：平滑滑行、躯干直立、贴地、世界仍向前。

### 90. 运动模糊（Motion Blur）
- 定义：曝光期间主体或机位运动造成的拖尾；快门相对运动开得越久，画面越像在涂抹，边缘故意失效。
- 何时用：速度或创伤该糊——车灯成光带、数不清的身体、一帧内抹掉地理的甩镜。
- 不该用：要离散碎片感的断续战斗（Low Shutter）；在清晰素材上加模糊滤镜冒充快门。
- 提示词：原文：*Heavy motion blur as [Subject] or the camera moves, light streaking, shutter dragged. If every raindrop is crisp, the shutter was too short.* 夜间灯光帮忙写出光带；静帧中主体只有静止时才清晰。
- 翻车：清脆雨滴、切碎四肢无光带。修：拖长快门或加大运动直到光拖尾；要 SPR 节奏就换技法，不加模糊滤镜。

### 91. 一镜到底（Oner）
- 定义：设计成看起来一条过、无可见剪辑；可以是真一条，也可以是缝合（接缝藏在甩镜、黑暗、穿过的身体里）。
- 何时用：地理、呼吸、编排要像一次连续推进——后台螺旋、战壕、穿公寓救援；机位和调度是一台机器。
- 不该用：伦理主张是"未剪的时长"（Long Take）；只需主镜头的安静两人对话；把三个机位剪顺了就叫 oner。
- 易混：Steadicam 是支撑；Invisible Cut 是接缝；Tracking/Follow 可在 oner 里但不等于 oner。
- 提示词：原文：*A continuous oner following [Subject] through connected actions without a visible cut. Name rooms, turns, and the human anchor. Hidden cuts only if they would not read.* 跨缝合处匹配光与视线、呼吸一致。
- 翻车：普通覆盖；呼吸节奏变化、群演位置跳、甩镜不匹配。修：一条可见路径、隐藏接缝两侧能量匹配、不插入暴露接缝的镜头。
- AI 价值：多段生成缝 Oner 是我们的主要长镜头路径：每段结尾占满遮挡/甩镜，下一段从同一遮挡/甩镜接出。

### 92. 倒放（Reverse Motion）
- 定义：录好的动作倒着播，果在因前——雨上升、烟被吸回、碎物复原。是倒放，不是倒叙结构。
- 何时用：戏法摄影、想"撤销"的哀伤、物理反向的世界；单个倒放手势像咒语，整场倒放打斗像熵逆流。
- 不该用：只要玩具循环（Boomerang）；剧情从果讲到因但镜头正常播放（倒叙，如《记忆碎片》）。别在一条提示里混这两台机器。
- 易混：Slow Motion 只改速率不改方向；Infinite Loop 可保持向前。
- 提示词：原文：*The action around [Subject] plays in reverse: rain rising, smoke inhaling, motion undone.* 静帧写一个征候（雨向上悬、玻璃半复原、烟被吸入）。正向拍好接触清楚的动作再倒放；布料只有正向时诚实，倒放才可信（穿外套倒放＝不可能的脱衣）。
- 翻车：正常速度场景乱序；正放后弹回。修：倒放一个录好的动作，让液体/布料/碎片沿单一路径反向。
- AI 实操：生成正向，后期倒放，比让模型"倒着演"可靠。

### 93. 慢动作/升格（Slow Motion）
- 定义：动作在银幕上占用比实际更长时间，通常 120–240fps 拍、24 放；多出的采样显露布料延迟、粒子悬停、冲击力学。
- 何时用：一秒本身就装着一场戏——坠落、决定性的眼神、力学重要的一击；拉长成恐惧、哀伤或检视。声音是一半意义：拉长的同期声让世界变重；实时声配慢画面像回忆或谎言。
- 不该用：需要速度、喜剧节奏；要绕冻结姿势检视（Bullet Time）；复制帧加拖影（Step Printing）；每一拳都慢（速率就失去意义）；整场打斗默认慢。
- 易混：Speed Ramp 镜内变速后恢复；Freeze 停止采样；Fast/Time-Lapse 是压缩。
- 提示词：原文：*Slow-motion 6-second shot of [Subject], time stretched, particles hanging in light, 120fps feel, locked or simple camera, no frozen background orbit.* 写帧率感和多出的时间揭示什么；要真实中间运动，不要插值糊状。120fps＋180° 快门≈1/240s，需更多光。
- 翻车：身体停着而机位在动；没有新运动帧的静帧。修：主体持续穿过动作，解剖和重力连续，写 120–240fps 回放而非绕雕塑。

### 94. 变速（Speed Ramp）
- 定义：单个镜头内改变速率——接近和恢复保持能量，一个有动机的瞬间（冲击、眼神、转身）被拉长，然后时钟回来。"时间上的特写"。
- 何时用：在打斗或眼神里标记一个瞬间——滑板在跳台顶点离开。
- 不该用：整拍都该慢（Slow Motion）；只需放大冲击（Crash Zoom）；用变速掩盖看不清的编排；每刀都变（强调死掉）。速率不回来＝那是慢动作。
- 提示词：原文：*Speed ramp: real-time movement of [Subject] suddenly stretches into slow motion at the key beat, then recovers. One coherent action, readable contacts, natural gravity.* 写实时接近、拉长节拍、恢复三段；运动模糊随加速曲线匹配。
- 翻车：一直不回实时；变速处姿势跳。修：写接近、停留、释放，身体在曲线中连续。
- AI 实操：生成正常速（或"慢动作感"）素材，后期做曲线变速；需要慢段有真实采样时用 RIFE 补帧但要检查糊状。

### 95. 抽帧印片（Step Printing）
- 定义：光学/数字地重复或省略帧，运动以可见的时间台阶推进；配合低帧率和长曝光，每帧内部拖影、序列一顿一顿前进——延迟的质感，不是干净高帧率慢动作。
- 何时用：无法以正常速度移动的渴望——雨中行走、像被回忆的追逐、从城市洪流中被隔离的人。
- 不该用：可读的冲击研究、必须机械精确的打斗、像受损心智跳帧的焦虑（Stutter）；把节奏插值抹平（走路变丝绸就离开了这门技法）。
- 易混：Slow Motion 密采样平滑；Stutter 丢/重复帧不要求长曝光拖影；Stop Motion 是手摆姿势。
- 提示词：原文：*Step-printed slow motion of [Subject], stuttering duplicated frames, lyrical delay rather than smooth slow-mo. No generic glitch, no interpolated in-betweens.* 实景灯饱和，孤独人物比人群更可读；静帧写清晰人物＋强烈拖影路人。
- 翻车：干净高帧率无台阶无拖影；datamosh 叠层。修：写低帧率、长快门、复制帧、可数的节奏。
- AI 实操：后期做：抽到 6–8fps 再复制回 24/30fps＋tmix 拖影；不要指望模型。

### 96. 定格动画（Stop Motion）
- 定义：逐帧调整实物并拍摄，姿势到姿势、略断续，材料可触。
- 何时用：运动要"像被做出来的"——木偶、替换脸、雕塑恐龙、布料毛的狐狸；重量、质感、小瑕疵就是表演。
- 不该用：真人加卡顿滤镜；街景抽帧（Step Printing）；毛发像真动物一样流动（离开了手艺）。生成的"定格风"是美学，逐帧制作是方法，说清要哪个。
- 提示词：原文：*Stop-motion cadence of [Subject], pose to pose, slightly staccato. Stable lights and set, readable hand-object contact, no fluid live-action fur.* 写材料与增量、可见关节、一致材质、锁机位、重复的光。
- 翻车：材质变形、纸融化、头发连续流动。修：模型一致、刻意姿势变化、锁机位、可重复光。
- AI 实操：生成后降到 12fps（一拍二）可增强定格感。

### 97. 卡顿剪辑（Stutter / Stop-Stutter）
- 定义：丢帧或重复帧让播放跳、世界时钟打嗝；焦虑的节奏，不是抽帧印片的抒情拖影，也不是跳切的空间跳。
- 何时用：思维本身受损——执念、恐慌、把时间切成碎片的头痛。少量是抽搐，大量是癫痫。
- 不该用：王家卫式雨（Step Printing）；戈达尔式不连续地理（Jump Cut）；定格手艺；除非故事是坏文件否则别加编码故障。
- 提示词：原文：*Stuttering playback of [Subject], frames repeating and skipping, anxious rhythm. Same setup, no lyric blur, no datamosh.* 从干净素材按计划的不规则网格删/复制帧；身份与空间连续，打嗝读作时间不是剪辑。
- 翻车：浪漫长曝光人群；身体位置突变读作剪辑。修：空间连续、节奏不规则、数清缺失帧。
- AI 实操：纯后期。

### 98. 延时摄影（Time-Lapse）
- 定义：长间隔采样，慢变化以连续运动播放——小时变秒、影子扫过、人群成流；是间隔摄影，不是加速普通镜头。
- 何时用：揭示没人能站够久看到的模式——天气、施工、交通、植物、城市空了又满。人常不再是主角而成为系统；机位通常锁定，唯一的运动是时间。
- 不该用：喜剧式降格表演；静止英雄在狂奔人群里（另一配方 Timelapse Human）；机位要走街（Hyperlapse）；人群快但太阳不动却称"昼夜"。
- 提示词：原文：*Time-lapse around [Subject], light and crowds moving at accelerated speed while the camera stays or moves slowly. Shadows must travel. Buildings stay solid.* 昼夜过渡要曝光渐变，窗灯随天暗亮起；全天主张则太阳和影子必须移动。
- 翻车：太阳不动下的拖影行人；建筑变形。修：写小时变秒、稳定机位、影子连续移动。
- AI 风险：模型做延时常让建筑"呼吸"——提示写 buildings stay solid，并锁机位。

### 99. 延时造型（Timelapse Glam）
- 定义：造型过程的间隔摄影——衣服、头发、妆高速变化，脸保持不动；人是静止轴，服装是变化的天气。
- 何时用：把变身当成劳动展示，而不是剪到新服装；造型师蜂拥、衣架飞。
- 不该用：风景一天、狂奔人群、冻结世界；脸/颅骨漂移。用剪辑拼服装变换是蒙太奇不是间隔采样。
- 提示词：原文：*Time-lapse around a still [Subject] as stylists and wardrobe change at high speed. Same skull, same eyeline, clothes as weather, no identity morph.* 锁身份、视线、机位；造型师的手可拖影，脸不行；服装与发型按离散可读步骤变化。
- 翻车：颅骨在变；城市延时无造型工作。修：守住身份与机位、间隔采样服装、造型师的手做蜂群。

### 100. 延时人像（Timelapse Human）
- 定义：一个人保持实时，人群被间隔采样成烟——一个静止意志站在奔涌系统里；与"冻结世界、英雄行走"时钟相反。
- 何时用：孤独是速率差——主角在 24fps 里决定、等待、哀伤，城市是几小时；通勤者成流。机位通常锁定，主角允许极轻摇晃。
- 不该用：世界冻结英雄行走（Frozen in Motion）；天气是主体（Timelapse Landscape）；主角全速走过延时人群（破坏契约）。黑客帝国大厅常被误归，那是子弹时间。
- 提示词：原文：*Crowds time-lapse around a still [Subject], the city racing, the person holding. No frozen pigeons, no orbit, no hero sprinting through stopped extras.* 主角身上的影子不要像一整天那样移动，除非那是故事。
- 翻车：群演停、主角走；绕悬停铜管环拍。修：主体停住、人群奔、锁机位、人如烟。
- AI 实操：分两层生成后合成最稳（锁机位延时背景＋实时主角）。

### 101. 延时风景（Timelapse Landscape）
- 定义：对一个地方的光与天气间隔采样，小时在秒内播完，云和影子扫过；地理是演员，人若在场只是尺度标记。
- 何时用：故事是一片天、沙漠、作为气候的城市网格、经历几个太阳的山脊；一天在山脊、广场、城堡上翻过。
- 不该用：服装过程、烟中静止英雄、降格表演；机位一步步走街（Hyperlapse）；只有车灯拖尾而太阳卡住。
- 提示词：原文：*Time-lapse of light and weather over the landscape of [Subject]. Shadows sweep, clouds race, architecture holds. No morphing cliffs, no crowd-only acceleration.* 间隔按过程选（云快于影子日，星更慢）；锁机位或运控摇；昼夜曝光渐变，太阳弧线连续。
- 翻车：太阳不动下人群狂奔；山在融化。修：小时变秒、影子移动、地面坚实、机位稳定或缓慢设计。

---

# 文末总结

## (a) AI 短视频剪辑规则

### 段与段怎么接（按优先级，每个接点必须先选"物种"，禁止"丝滑转场"空词）
1. **动作接（Match on Action，同场景）**：A 段末尾动作做到加速段/中点（不是落地后），B 段同一只手、同速度、同方向、同物体位置接完。重复部分不超过几帧，动作不能完成两次。换景别或角度幅度要明显（远↔近），否则就成了跳切。
2. **运动接（Match Motion，换场景）**：AI 段落间最实用。A 末尾主体向画右扑出/跃下/转身，B 开头同方向、同速度、同运动相位落地在新世界。向量不能变，世界可以变。可叠甩镜模糊加固。
3. **视线接（Eyeline）**：A 末尾人物看向画外某方向并停住"听/看"，B 给出所看之物，方向一致。（原文 J/L 切的"脸是桥"就是视线＋声音的组合。）
4. **声音接（J/L 切、声音桥）**：J：B 段的声音提前在 A 画面下进入（先听到下一房间）；L：A 段的声音延续到 B 画面（忏悔后停在听者脸上）。必须说清滞后揭示了什么。全部后期做，声轨独立成轨。
5. **图形匹配（Graphic Match）/ 匹配剪辑（Match Cut）**：A 末帧与 B 首帧主形状同大小、同画面位置（圆对圆、地平线高度对齐），两物分明，硬切。Match Cut 还要承载意义（工具→工具、火柴→太阳）。
6. **隐形接（Invisible Cut）**：A 末尾推进到占满画面的遮挡物（人背、黑墙、门框、甩镜模糊），B 从同一遮挡物离开；光、颗粒、运动模糊匹配。用于把多段缝成 Oner。
7. **反差接（Smash / Crash）**：Smash 要求 A 停足、挣来一种状态（安静、暗、小、圆满），B 至少换两个轴（声+尺度、调子+时间）。Crash 则 B 直接在事件中间开场。注意：这两种接法 A 段**可以**停在静止状态，与"结尾停在动作中间"规则不冲突——那条只适用于连贯接。
8. **标点类（Fade / Dissolve / Light Flash / Iris / Wipe）**：后期做，按含义用——Fade＝章节/昏迷/结束；Dissolve＝时间流逝/回忆；闪白＝刺痛/记忆/爆炸；Wipe＝翻页式换地；Iris＝点出细节/复古。

### 每 15 秒段的节奏结构（基于原文"快切需要停顿作落点""Smash 先挣状态""变速＝接近-停留-释放"推导）
- **0–2s 入口**：承接上一段的接点（动作/运动/视线/声音），不重新建立。若是开场，可用 Crash 直接从事件中间进入，或一个短建立。
- **2–10s 推进**：2–4 个镜头，景别递进（全→中→近，或手→物→脸），时长逐步缩短；一镜一事。
- **10–13s 落点**：一个停顿或一个强调——停住的反应、一次变速拉长、一次轴线跳切或一次 Smash。快的模式必须给最后一击一个落地处（原文：*If the pattern never rests, the last hit has nowhere to land.*）。
- **13–15s 出口**：为下一段准备接点——停在动作中间（连贯接）、或停在挣来的安静状态（下一段要 Smash）、或一个视线/声音钩子。
- 标点（叠化、闪白、黑场）每段最多一个；Smash 不能每段都用。

### 慢动作/变速使用纪律
1. 慢动作只给"一秒里装着一场戏"的时刻；不默认用，不每拳都用；整片慢的总时长建议不超过 10–15%（经验值，原文只说"别每拳都慢"）。
2. 优先用 **变速（Speed Ramp）** 而不是整段慢：实时接近→关键瞬间拉长→恢复实时。速率不回来就不叫变速。
3. 先定声音：拉长的同期声＝沉重；实时声配慢画面＝回忆/谎言；不写声音就别上慢镜。
4. 慢动作要真实中间运动：布料延迟、粒子悬停、重力连续；插值糊状就是废片。AI 生成时直接写"slow motion, 120fps feel"让模型生成真慢，比后期把 24fps 硬拉慢可靠；后期补帧必须逐帧检查。
5. 分清四件事：慢动作（拉长采样）≠子弹时间（冻结+环绕）≠定格（停止采样）≠抽帧印片（复制帧+拖影的抒情延迟）。提示里只写一种。
6. 分清快门：短快门＝清脆断续（战斗、恐慌）；长快门＝拖影（速度、创伤、夜车）。"low shutter speed"（摄影）与"low shutter angle"（电影）意思相反，提示里写具体物理效果，别写这个词。
7. 漂浮坠落、悬浮、冻结中的运动都要写"谁动、往哪动、重力作用于什么"——净下降与否、布料方向、哪些东西冻住。

## (b) 生成时写进提示词 vs 留到后期

**必须在生成时写进提示词（模型要在画面里"演"出来的）**
- Match on Action / Match Motion 的**素材准备**：A 段结尾的动作方向、速度、相位；B 段开头同向同速。（接本身后期切）
- Graphic Match / Match Cut 的**构图匹配**：主形状大小、画面位置——两段分别生成时写同一构图。
- Invisible Cut 的**遮挡物**：A 末尾推进到人背/黑墙占满画面；B 从同一遮挡物拉出。
- 镜头内转场：Set Transition（布景变化，写清"人不变"）、Transformation（写什么不变、什么变）、Morph/Morphing（首尾帧模式，端点姿势光一致）、Object Portal（推入道具孔洞）、Rack Focus/Focal Shift/Focus Change（焦点转移）。
- 时间物理：Slow Motion（真慢，写 fps 感）、Bullet Time、Frozen in Motion、Floating Fall、Levitation、Time-Lapse 各型（写影子移动、建筑不动）、Moonwalk、Low Shutter/Motion Blur。
- 光学：Lens Flare（写光源）、Anamorphic Flare、Bokeh、Shallow/Deep Focus、Distortions、Halation（可两边都做）。
- 拍摄语言：Smash and Grab、Anthropo、Cyclope、Forced Perspective、Scale Shift、Shadow Box、Diorama、Infrared/Thermal/Night Vision/X-Ray 的整体外观。

**留到后期剪（模型做不准、或违背独立成轨铁律、或零成本可做）**
- 所有剪辑点本身：硬切、跳切、轴线跳切（同轴两段分别生成后切）、交叉剪辑、蒙太奇、快切、碎片剪辑、Crash/Smash 的时长控制。
- 声音相关：J/L 切、声音桥、Smash 的声音同撞/延迟爆响、定格后旁白继续。
- 标点与遮罩：Dissolve、Fade、Light Flash、Flash Cut（精确帧数）、Wipe、Iris、Masking、Ratio Switch、Split Screen、Match Split、Sticker Peel。
- 时间处理：Freeze Frame、Boomerang、Reverse Motion（生成正向后倒放）、Speed Ramp 曲线、Step Printing、Stutter、Infinite Loop 接缝、Cinemagraph 遮罩冻结、Echo Print、Zoetrope 频闪感（可两边）。
- 质感层：Film Grain、Light Leak、Vignette、Chromatic Aberration、Datamosh（真 datamosh 用删 I 帧）、Kaleidoscope、Feedback、Wigglegram（深度图做视点）。
- 文字与界面：Typography、Floating UI/HUD、Mixed Media 的字/图层——一律 MG 独立轨（AI 文字多乱码）。
- 合成类：Double Exposure、Duplication、Collage、Timelapse Human 双层合成。
- 原则：生成提示里禁止写"转场""酷炫过渡""seamless""cool transition"；只写画面里真实发生的动作、遮挡、构图、焦点和光。
