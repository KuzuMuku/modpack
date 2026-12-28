# 脆骨症：重生 Mod 玩法梳理与任务线章节设计

## 1. 说明

本文只统计 `mods` 目录中的**内容型 mod、系统型 mod、独立玩法 mod**，不包含：

- 纯前置库
- 纯性能优化
- 纯 UI / 小地图 / 便捷操作
- 纯配置界面与兼容层

同时结合了当前实例内已经存在的任务与阶段锁设计：

- `kubejs/startup_scripts/dimension_lock.js`
- `kubejs/server_scripts/dimension_monster_buff.js`
- `config/ftbquests/quests/chapter_groups.snbt`

当前整合包实际上已经存在一个很明确的维度主线骨架：

1. 主世界
2. 下界
3. 暮色森林
4. 天境
5. 幽匿异界（Otherside）
6. 末地

并且怪物强度按维度倍率递增：

- 主世界 `x1`
- 下界 `x2`
- 暮色森林 `x4`
- 天境 `x8`
- 幽匿异界 `x16`
- 末地 `x32`

这说明主线最适合继续围绕“**维度渐进探索 + 维度首领验证通关**”展开，而不是先做纯科技线或纯魔法线。

---

## 2. 本整合包的核心玩法模块

### 2.1 维度 / 探索 / 冒险主内容

#### 原版维度与推进

- `Minecraft 原版`
  - 提供主世界、下界、末地三段基础维度递进。
  - 下界和末地天然适合作为阶段门槛与材料门槛。
  - 末影龙、凋灵、监守者可以作为主线或隐藏线验证 Boss。

#### 维度型大型冒险 mod

- `The Twilight Forest`
  - 典型的副本式维度推进 mod。
  - 核心是按照地形与首领顺序，逐个破解维度封锁并推进新区域。
  - 非常适合做“第三阶段正式维度主线”。

- `The Aether`
  - 空岛维度探索，围绕铜/银/金三类地下城和对应 Boss 展开。
  - 强调垂直移动、跳跃、生存装备和空岛资源。
  - 很适合作为第四阶段“空岛文明探索”。

- `Deeper and Darker`
  - 以深暗之域和 `Otherside` 为核心，风格偏高压潜行、幽匿生态、深渊资源。
  - 维度氛围强，适合做后期高压探索章节。
  - 当前脚本中已经被放在第五阶段。

#### 海洋 / 遗迹 / 高危区域 mod

- `Aquamirae`
  - 主打冰冷海域、沉船废墟、迷宫与深海怪物。
  - 更像是“主世界大型冒险支线”，适合嵌入下界前后或暮色前后。
  - 可作为主线中的海洋试炼，也可独立做支线。

- `L_Ender's Cataclysm`
  - 提供大量高强度遗迹、召唤式或结构式 Boss、顶级战利品。
  - 更偏后期战斗内容，是整个整合包重要的 Boss 池。
  - 适合作为中后期“古代灾厄遗迹”战斗章节。

- `Bosses of Mass Destruction`
  - 提供四个独立结构 Boss，分布在主世界/下界/末地等不同区域。
  - 非常适合做“世界探索型首领支线”。

- `The Graveyard`
  - 墓园、亡灵、夜间事件、诅咒风格首领。
  - 适合作为前中期恐怖冒险支线。

- `Ice and Fire`
  - 大量高威胁神话生物，重点是龙、海蛇、独眼巨人、九头蛇、蛇发女妖等。
  - 这不是线性维度 mod，而是“世界级高压遭遇与驯养/讨伐体系”。
  - 非常适合作为贯穿式世界猎杀支线。

- `Alex's Mobs`
  - 主要是生态扩展和世界生物丰富化。
  - 偏探索与材料来源补充，不适合作为独立主线，但适合作为世界叙事底色。

#### 大型结构 / 世界生成 mod

- `When Dungeons Arise`
  - 向世界中投放大量大型地牢、遗迹和建筑。
  - 作用是持续提供探索目标、战利品热点和阶段性冒险目的地。

- `When Dungeons Arise: Seven Seas`
  - 海洋版大型结构补充。
  - 和 `Aquamirae`、海洋探索章节天然兼容。

- `YUNG's Better Dungeons`
  - 重做原版地牢，提升地下探索价值。

- `YUNG's Better Mineshafts`
  - 提升废弃矿井探索体验。

- `YUNG's Better Nether Fortresses`
  - 强化下界堡垒，提升下界主线可玩性。

- `YUNG's Better End Island`
  - 强化末地初始区域的叙事和难度感。

- `YUNG's Bridges`
  - 世界景观补充，增强旅行过程观感。

- `ChoiceTheorem's Overhauled Village`
  - 强化村庄与聚落风貌，增强早期探索与据点感。

- `Waystones`
  - 旅行节点系统。
  - 虽然偏便利，但在探索型整合包里也可以被任务化为“建立远征补给线”。

- `Nature's Compass`
  - 生态定位工具，降低找地形的重复劳动。
  - 更适合作为支线辅助奖励，而不是章节主体。

- `Lootr`
  - 个人化战利品箱，提升多人/重复探索体验。

- `Loot Journal`
  - 偏收集记录，可用来承接“图鉴式探索任务”。

---

### 2.2 技术与工程内容

- `Create`
  - 机械传动、应力系统、自动化生产线。
  - 适合承担整合包前中期工业基础。

- `Create: New Age`
  - 为 Create 增加电力/新能源方向补充。

- `Steam 'n' Rails`
  - 铁路、列车、站点运输。
  - 适合做中期大型物流章节。

- `Create Central Kitchen`
  - 把烹饪与自动化整合起来。

- `Create Connected`
  - 连接件与结构扩展，偏建造体验增强。

- `Create Enchantment Industry`
  - 经验、附魔与自动化生产结合。

- `Create Diesel Generators`
  - 动力能源与液体燃料生产补充。

- `Mekanism`
  - 高科技工业主线，涵盖矿物处理、气体、机器、电力链。
  - 适合作为中后期科技核心。

- `Mekanism: Generators`
  - 发电线补充，尤其是中后期能源升级。

- `Mekanism: Tools`
  - 工具与战斗装备补充。

- `Mekanism Extras`
  - 更高阶装备与机器等级延伸。

- `Applied Energistics 2`
  - 数字化存储、自动合成、终局物流网络。
  - 更适合作为后期“全局后勤中枢”。

- `AE2WTLib`
  - AE2 无线终端体系延展。

- `AE2 Crafting Station`
  - AE2 操作体验补强。

- `ExtendedAE`
  - AE2 高阶扩展。

- `extendedae_plus`
  - ExtendedAE 的进一步扩展。

- `ME Beam Former`
  - AE2 网络布线/传输方向的特殊补充。

- `Tom's Storage`
  - 前中期廉价仓储系统。
  - 适合作为 AE2 前的过渡存储章节。

- `Sophisticated Storage`
  - 模块化箱子、桶、储物升级。

- `Sophisticated Backpacks`
  - 模块化背包体系，提升远征能力。

---

### 2.3 魔法与超自然内容

- `Ars Nouveau`
  - 法术自定义、魔符、魔像/伙伴、魔法装置。
  - 偏“可编排法术系统”，适合做学徒到高阶法师成长线。

- `Iron's Spells 'n Spellbooks`
  - 更偏 RPG 式职业施法、法术书、法杖、法术掉落。
  - 比 Ars 更直接，战斗导向更强。

- `IronsArms`
  - Iron's Spells 的战斗/装备扩展。

- `Botania`
  - 以自然、魔力、花卉自动化为核心的科技化魔法 mod。
  - 适合承担“自然魔法工业线”。

- `ExtraBotany`
  - Botania 高阶内容与战斗内容补充。

- `Synergia`
  - 自定义元素反应系统。
  - 这是整合包的原创核心系统之一，不应被当作普通前置。

- `Organ API / Organ Effects / Organ Defaults / Organ KubeJS Extension / Organ Iron Spell Compat / Organ Synergia Compat`
  - 这是整合包的第二套原创核心系统。
  - 核心玩法明显是“器官安装、属性构筑、职业联动、元素联动”。
  - 已经和 `Create`、`Iron's Spells`、`Synergia` 存在定制联动，应被当作整合包世界观主系统来写。

---

### 2.4 工具、战斗、装备与生活内容

- `Tetra`
  - 模块化武器工具改造。
  - 适合做“手工业武器成长线”和 Boss 前装备优化线。

- `Farmer's Delight`
  - 农业与烹饪核心内容。

- `Aether Delight`
  - 天境食材联动。

- `Twilight Delight`
  - 暮色森林食材联动。

- `Chisel`
  - 建材装饰拓展。

- `Copycats`
  - Create/建筑伪装建材方向补强。

- `Supplementaries`
  - 世界交互、家居、冒险小道具内容补强。

- `Amendments`
  - 与 Supplementaries 风格相近的世界互动补充。

- `Touhou Little Maid`
  - 女仆伙伴、劳动与战斗协助、收集养成。
  - 很适合作为“旅行伙伴”支线。

- `Touhou Little Maid: Spell`
  - 女仆法术相关补充。

- `TACZ`
  - 枪械战斗体系。
  - 适合作为独立战斗支线，而不建议压进主线必修。

---

### 2.5 整合包自定义推进 mod

- `Game Phase`
  - 用于维度阶段锁，是主线顺序的硬控制器。

这意味着当前整合包最合理的定位不是“模组大杂烩”，而是：

> **以维度远征为主线，以器官构筑 + 元素反应为角色成长核心，以科技/魔法/生活/伙伴为可选支线的探索整合包。**

---

## 3. 推荐主线章节设计

## 总原则

主线不要按“模组分类”切，而要按“维度远征难度阶梯”切。  
每一章都应该有四个任务目标：

1. 抵达新维度/新区域
2. 建立驻点与补给
3. 获取该维度核心材料或机制
4. 击败该阶段验证 Boss，解锁下一章

---

### 主线第 0 章：欢迎来到世界

核心内容：

- 原版生存开局
- 初始器官/属性系统认知
- 初始战斗风格选择
- 建立第一处据点

任务重点：

- 认识器官系统、Synergia 反应系统、基础战斗与采集
- 找到村庄/遗迹/地牢，建立第一个补给点
- 用 `Tom's Storage` 或 `Sophisticated` 解决早期仓储

适配 mod：

- 原版
- CTOV
- YUNG 地牢/矿井
- Lootr
- Alex's Mobs
- Organ 系列
- Synergia

---

### 主线第 1 章：炙热炼狱

核心内容：

- 进入下界
- 获取下界基础资源、锻造材料、远征补给
- 开始接触更高等级战斗遗迹

任务重点：

- 建立下界交通与回程点
- 探索强化堡垒
- 处理早期下界强敌与 BOSS 支线入口

适配 mod：

- 原版下界
- YUNG's Better Nether Fortresses
- Bosses of Mass Destruction 的 Nether Gauntlet
- Cataclysm 的下界系遗迹与 Boss
- Create / Mekanism 的中期材料需求

---

### 主线第 2 章：落日森林

核心内容：

- 进入暮色森林
- 按 biome/progression 顺序推进 Boss
- 完成第一次完整的“维度副本链”

任务重点：

- Naga -> Lich -> Minoshroom / Hydra -> Knight Phantom -> Ur-Ghast -> Alpha Yeti -> Snow Queen
- 用任务明确标记每个区域入口、封锁原因与掉落用途
- 用维度首领作为“玩家是否掌握构筑”的第一次大考

适配 mod：

- Twilight Forest
- Twilight Delight

---

### 主线第 3 章：浮空岛

核心内容：

- 进入天境
- 适应高机动空岛生存
- 攻略三大地下城 Boss

任务重点：

- 先学会空岛移动、生存与资源循环
- 再推进 Bronze / Silver / Gold Dungeon
- 以 Valkyrie Queen、Slider、Sun Spirit 作为阶段验证

适配 mod：

- The Aether
- Aether Delight

---

### 主线第 4 章：幽冥之地

核心内容：

- 进入 Otherside
- 处理深暗生态与高压怪物
- 获取极后期深暗资源

任务重点：

- 把监守者与幽匿生态当作维度入口资格考核
- 在 Otherside 完成潜行、侦查、爆发战斗三种玩法测试
- 配合器官/元素反应构筑，让这一章成为 build 检验点

适配 mod：

- Deeper and Darker
- 原版 Deep Dark / Warden

---

### 主线第 5 章：终焉纪行

核心内容：

- 进入末地
- 完成原版终局
- 打开终局支线与超级 Boss 内容

任务重点：

- 末影龙、潜影城、鞘翅、终末物流化
- AE2 / Mekanism 进入终局级后勤
- 末地作为所有支线最终汇流点

适配 mod：

- 原版末地
- YUNG's Better End Island
- Bosses of Mass Destruction 的 Obsidilith
- Cataclysm / 其他终局遗迹

---

## 4. 推荐支线章节设计

支线应该遵守一个原则：**不阻塞主线，但能显著改变玩家战斗方式、后勤能力或生活质量。**

### 支线 A：技术与工程师

建议拆成 4 章：

#### A1. 传动技术

- `Create`
- 目标：建立初级动力、矿物处理、农场与基础自动化

#### A2. 全动化火力

- `Create: New Age`
- `Create Diesel Generators`
- `Steam 'n' Rails`
- 目标：把据点发展成真正工业基地与运输网络

#### A3. 核裂变与燃料

- `Mekanism`
- `Mekanism Generators`
- `Mekanism Tools`
- `Mekanism Extras`
- 目标：完成中后期能源、材料处理与高阶装备升级

#### A4. 面板与接口

- `Applied Energistics 2`
- `ExtendedAE`
- `extendedae_plus`
- `AE2WTLib`
- `ME Beam Former`
- `AE2 Crafting Station`
- 目标：完成终局仓储、自动合成、无线化

补充过渡章节：

- `Tom's Storage`
- `Sophisticated Storage`
- `Sophisticated Backpacks`

---

### 支线 B：奥术与魔法师

建议拆成 4 章：

#### B1. 学徒魔法

- `Ars Nouveau`
- 目标：学习法术编排、基础施法与魔法生产

#### B2. 巫术

- `Iron's Spells 'n Spellbooks`
- `IronsArms`
- 目标：形成职业型战斗流派

#### B3. 花与自然魔导

- `Botania`
- `ExtraBotany`
- 目标：建立自然魔力产线与特殊战斗装备

#### B4. 元素与器官共鸣

- `Synergia`
- `Organ*`
- 目标：让玩家理解整合包真正的构筑核心，不只是装装备，而是拼器官 + 元素 + 技能联动

这条支线应该是本包的“特色支线”，优先级甚至可以高于普通魔法 mod。

---

### 支线 C：工具与锻造师

建议拆成 3 章：

#### C1. 工匠

- `Tetra`
- 目标：从普通工具过渡到模块化武器

#### C2. 防御装具

- `Mekanism Tools`
- `Cataclysm` 掉落装备
- `Twilight / Aether` 阶段装备
- 目标：建立“打 Boss 前的装备强化 checklist”

#### C3. 建筑与表达

- `Chisel`
- `Copycats`
- `Supplementaries`
- `Amendments`
- 目标：提供高质量基地建设任务，而不是纯装饰摆设

---

### 支线 D：旅行与美食家

建议拆成 4 章：

#### D1. 露营与篝火

- `Farmer's Delight`
- 目标：早期食物、料理、便携补给

#### D2. 异界料理

- `Aether Delight`
- `Twilight Delight`
- `Create Central Kitchen`
- 目标：把维度特产做成远征增益体系

#### D3. 旅行伙伴

- `Touhou Little Maid`
- `Touhou Little Maid: Spell`
- 目标：伙伴培养、后勤协助、陪伴战斗

#### D4. 枪火试验场

- `TACZ`
- 目标：提供独立的现代战斗风格，不与主线强绑定

---

### 支线 E：世界级猎杀与遗迹勘探

这条支线建议单独作为“长期成就线”存在：

- `Ice and Fire`
- `Bosses of Mass Destruction`
- `L_Ender's Cataclysm`
- `Aquamirae`
- `The Graveyard`
- `When Dungeons Arise`

玩法定位：

- 不是顺序副本
- 而是“世界上不断出现的高危目标清单”
- 玩家可以随主线阶段逐步回来清掉这些目标

---

## 5. 建议的章节结构总表

### 主线章节

1. 欢迎来到世界
2. 炙热炼狱
3. 落日森林
4. 浮空岛
5. 幽冥之地
6. 终焉纪行

### 支线章节

1. 技术与工程师
2. 奥术与魔法师
3. 工具与锻造师
4. 旅行与美食家
5. 世界级猎杀与遗迹勘探

如果要和现有 `ftbquests` 保持兼容，建议保留现在的五大组名：

- 见闻与探索者
- 技术与工程师
- 奥术与魔法师
- 工具与锻造师
- 旅行与美食家

只需要把“见闻与探索者”进一步强化成真正的主线总目录即可。

---

## 6. Boss / 强敌总表

## 6.1 主线验证 Boss

### 原版

- `Ender Dragon`：末地主线终局验证
- `Wither`：可作为终局支线验证
- `Warden`：深暗/幽匿章节的准验证 Boss

### Twilight Forest

- `Naga`
- `Lich`
- `Minoshroom`
- `Hydra`
- `Knight Phantom`
- `Ur-Ghast`
- `Alpha Yeti`
- `Snow Queen`

### The Aether

- `Slider`：Bronze Dungeon
- `Valkyrie Queen`：Silver Dungeon
- `Sun Spirit`：Gold Dungeon

---

## 6.2 独立 Boss Mod

### Bosses of Mass Destruction

- `Night Lich`
- `Obsidilith`
- `Nether Gauntlet`
- `Void Blossom`

### L_Ender's Cataclysm

明确的 Boss / 大型首领：

- `Ender Guardian`
- `Netherite Monstrosity`
- `Ignis`
- `The Harbinger`
- `The Leviathan`
- `Ancient Remnant`
- `Maledictus`
- `Scylla`

高威胁精英 / 区域首领级单位：

- `Ender Golem`
- `Ignited Revenant`
- `Coralssus`
- `The Prowler`
- `The Watcher`
- `Aptrgangr`
- `Wadjet`
- `Kobolediator`
- `Amethyst Crab`
- `Clawdian`

### Aquamirae

明确首领 / 强敌：

- `Ghost of Captain Cornelia`
- `Mother of the Maze`
- `Maw`

高威胁海洋生物：

- `Eel`
- `Abyssal Scyphoid`
- `Anglerfish`

### The Graveyard

明确首领 / 事件首领：

- `Corrupted Champion`
- `Nameless Hanged`

高威胁亡灵单位：

- `Reaper`
- `Wraith`
- `Acolyte`
- `Nightmare`
- `Revenant`

---

## 6.3 世界级猎杀目标

### Ice and Fire

这部分更适合定义为“世界级猎杀目标”，不一定都带标准 Boss 条。

建议重点列入任务的高威胁目标：

- `Fire Dragon`
- `Ice Dragon`
- `Lightning Dragon`
- `Sea Serpent`
- `Cyclops`
- `Gorgon`
- `Hydra`
- `Death Worm`
- `Stymphalian Bird`
- `Dread Lich`
- `Ghost`
- `Myrmex Queen`

### Deeper and Darker

严格说该 mod 本体没有大量标准 Boss，但有高威胁核心敌对生态：

- `Warden`（原版，但被该章节吸纳为核心挑战）
- `Sculk Centipede`
- `Sculk Snapper`
- `Stalker`
- `Shriek Worm`
- `Shattered`

### Alex's Mobs

偏生态扩展，不建议列为 Boss 章节主表。  
如要做图鉴支线，可以把稀有生物作为收集目标，而不是 Boss 目标。

---

## 7. 对任务设计的直接建议

### 7.1 主线不要绑死科技或魔法

原因：

- 当前阶段锁是按维度写死的，不是按科技等级写死的。
- 科技与魔法更适合做“帮助通关主线的 build 支线”。

### 7.2 器官系统必须进入主线叙事

原因：

- 这是整合包最独特的原创玩法。
- 如果只把它放在支线里，玩家会把它当成杂项，不会形成世界观记忆点。

建议：

- 第 0 章就介绍器官
- 第 2~4 章逐步解锁高阶器官构筑
- 第 5 章要求玩家完成一次完整 build 成型

### 7.3 把 Cataclysm / BOMD / Ice and Fire 设计成“世界首领名单”

原因：

- 这三组内容不适合做单线强制任务
- 但极适合做长期猎杀板、赏金榜、远征清单

### 7.4 用烹饪和伙伴系统承担远征续航

推荐把以下内容绑定在一起：

- `Farmer's Delight`
- `Aether Delight`
- `Twilight Delight`
- `Touhou Little Maid`
- `Waystones`
- `Sophisticated Backpacks`

这样“远征准备”就会成为真正有玩法的章节，而不是杂物箱任务。

---

## 8. 最终结论

这个整合包最合理的任务框架是：

> **主线 = 维度递进远征**  
> **角色成长核心 = 器官系统 + 元素反应 + 战斗构筑**  
> **支线 = 科技、魔法、工具、生活、伙伴**  
> **长期目标 = 世界 Boss 清单与遗迹勘探**

如果按照现有脚本与模组组合来设计，最稳的章节顺序就是：

1. 欢迎来到世界
2. 炙热炼狱
3. 落日森林
4. 浮空岛
5. 幽冥之地
6. 终焉纪行

再额外配五条支线：

1. 技术与工程师
2. 奥术与魔法师
3. 工具与锻造师
4. 旅行与美食家
5. 世界级猎杀与遗迹勘探

这个结构和你们现有 `FTB Quests` 分组、`GamePhase` 维度锁、以及整合包原创系统的方向是统一的，后续可以直接按这个骨架展开正式任务文本。
