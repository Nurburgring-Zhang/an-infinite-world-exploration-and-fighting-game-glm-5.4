# 万象天枢 · 天枢坠尘

> 一款**单文件、离线可玩**的开放世界探索 + 动作战斗网页游戏，由 **GLM-5.4** 生成。
> 斜 45° 等距视角 · AI 无限程序化生成 · 地下城式开放世界。

**🎮 [在线试玩](https://nurburgring-zhang.github.io/an-infinite-world-exploration-and-fighting-game-glm-5.4/)** （GitHub Pages，直接打开即玩，无需下载）

---

## 世界观

天枢崩裂，十二枚枢印散落十方。山川移位，古城重现，魔渊上浮。
你是最后一位**巡界使·沈砚**——从赤霞古城出发，寻回枢印，决定世界的结局。

## 核心特性

| 维度 | 内容 |
| --- | --- |
| 世界规模 | **36 个关卡**、**12 座城邦**、**10 种地貌**（云梦泽 / 翠篁幽林 / 玄铁荒原 / 九幽魔市 / 霜寂雪原 / 幽冥墓园 / 星陨之地 / 佛国遗迹 / 天工坊 / 龙脊山 / 浮空仙岛 …） |
| 玩法循环 | 开放世界探索 → 收集**天枢枢印** → 战斗 / 解谜 / 试炼 → **Boss 战**通关 → 下一地图 |
| 战斗系统 | 轻击 / 重击、Q·E·R 三系神通、Shift 踏云步闪避、格挡、连招与精力/法力管理 |
| 程序化生成 | 地形、植被、城邦、迷雾、粒子按世界坐标实时生成，斜 45° 等距呈现 |
| 渲染 | Three.js（WebGL2）+ Bloom 泛光 + 调色后期 |
| 交付形态 | **单个 HTML 文件**（约 890KB，零外链、离线可运行） |

## 操作说明

`WASD` 移动 · `左键` 轻击 · `右键` 重击 · `Q / E / R` 神通 · `Shift` 踏云步 · `V` 格挡 · `F` 交互/拾取 · `I` 行囊 · `J` 任务 · `K` 典籍 · `M` 舆图 · `N` 音乐 · `L` 开启试炼

---

## 视觉展示

### 标题与界面

| 标题界面 | 初入赤霞古城 | 战斗 HUD | 神通技能栏 | 舆图导航 |
| :---: | :---: | :---: | :---: | :---: |
| ![标题](./ui-title.jpg) | ![古城](./ui-city.jpg) | ![战斗](./ui-combat.jpg) | ![技能](./ui-skills.jpg) | ![舆图](./ui-map.jpg) |

### 野外探索 · 十二城邦与多种地貌

| 赤霞古城 | 云梦水城 | 翠篁山城 | 玄铁要塞 |
| :---: | :---: | :---: | :---: |
| ![1](./world-01-chixia.jpg) | ![2](./world-02-yunmeng.jpg) | ![3](./world-03-cuizhu.jpg) | ![4](./world-04-xuantie.jpg) |

| 九幽魔市 | 霜寂雪城 | 幽冥墓城 | 星陨城 |
| :---: | :---: | :---: | :---: |
| ![5](./world-05-jiuyou.jpg) | ![6](./world-06-shuangji.jpg) | ![7](./world-07-youming.jpg) | ![8](./world-08-xingyun.jpg) |

| 佛国遗迹 | 天工坊 | 龙脊山城 | 浮空仙岛 |
| :---: | :---: | :---: | :---: |
| ![9](./world-09-foguo.jpg) | ![10](./world-10-tiangong.jpg) | ![11](./world-11-longji.jpg) | ![12](./world-12-fudao.jpg) |

### 战斗

| 轻重击连招 | Q·E·R 神通 | 玄铁荒原遭遇战 |
| :---: | :---: | :---: |
| ![melee](./combat-melee.jpg) | ![skills](./combat-skills.jpg) | ![xuantie](./combat-xuantie.jpg) |

### 收集 · 天枢枢印

![收集枢印](./collect-seal.jpg)

### Boss 战 · 天枢试炼

| Boss 登场（霜将·白狼） | 试炼交锋 |
| :---: | :---: |
| ![boss](./boss-shuangjiang.jpg) | ![bossfight](./boss-fight.jpg) |

> 每个关卡都配有专属 Boss：赤瞳魔将·血目、断桥鬼母·白骨、水妖姬·洛神、九幽魔尊·无生、霜天魔将·玄冰、齿轮暴君·万齿、残佛·金身、仙庭执剑·白鹭，直至终章**万象天枢·归一**。

### 实机游玩演示

完整连贯演示（标题 → 入城 → 探索 → 战斗 → 神通 → 闪避 → 舆图 → Boss）见仓库根目录 `gameplay_demo.webm`，或 [下载观看](https://raw.githubusercontent.com/Nurburgring-Zhang/an-infinite-world-exploration-and-fighting-game-glm-5.4/main/gameplay_demo.webm)。

---

## 本地运行

直接用浏览器打开 `index.html` 即可，无需服务器、无需联网、无需构建。

```bash
# 任选其一
open index.html          # macOS
python3 -m http.server   # 或起一个静态服务后访问 http://localhost:8000
```

## 关于截图

本页所有截图与演示视频均通过无头浏览器（Playwright 驱动本机 Chrome + WebGL2）在**线上版本**上自动化采集，画面为真实游戏内容。

---

*Generated with GLM-5.4 · Built with Three.js · Hosted on GitHub Pages*
