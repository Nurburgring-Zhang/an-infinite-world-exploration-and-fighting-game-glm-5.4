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
| 世界规模 | **36 个关卡**、**12 座城邦**、**10 种地貌** |
| 玩法循环 | 开放世界探索 → 收集**天枢枢印** → 战斗 / 解谜 / 试炼 → **Boss 战**通关 → 下一地图 |
| 战斗系统 | 轻击 / 重击、Q·E·R 三系神通、Shift 踏云步闪避、格挡、连招与精力/法力管理 |
| 程序化生成 | 地形、植被、城邦、迷雾、粒子按世界坐标实时生成，斜 45° 等距呈现 |
| 渲染 | Three.js（WebGL2）+ Bloom 泛光 + 调色后期 |
| 交付形态 | **单个 HTML 文件**（约 890KB，零外链、离线可运行） |

## 操作说明

`WASD` 移动 · `左键` 轻击 · `右键` 重击 · `Q / E / R` 神通 · `Shift` 踏云步 · `V` 格挡 · `F` 交互/拾取 · `I` 行囊 · `J` 任务 · `K` 典籍 · `M` 舆图 · `N` 音乐 · `L` 开启试炼

---

## 视觉展示

### 标题与舆图

| 标题界面 | 舆图导航（十二城邦） |
| :---: | :---: |
| ![标题](./screenshots/ui-title.jpg) | ![舆图](./screenshots/ui-map.jpg) |

### 野外探索 · 十二城邦与多种地貌

巡界使在斜 45° 开放世界中穿行，每座城邦拥有独立地貌与色调。

| 赤霞古城 | 云梦水城 | 翠篁山城 | 玄铁要塞 |
| :---: | :---: | :---: | :---: |
| ![chixia](./screenshots/world-chixia.jpg) | ![yunmeng](./screenshots/world-yunmeng.jpg) | ![cuizhu](./screenshots/world-cuizhu.jpg) | ![xuantie](./screenshots/world-xuantie.jpg) |

| 九幽魔市 | 霜寂雪城 | 幽冥墓城 | 星陨城 |
| :---: | :---: | :---: | :---: |
| ![jiuyou](./screenshots/world-jiuyou.jpg) | ![shuangji](./screenshots/world-shuangji.jpg) | ![youming](./screenshots/world-youming.jpg) | ![xingyun](./screenshots/world-xingyun.jpg) |

| 佛国遗迹 | 天工坊 | 龙脊山城 | 浮空仙岛 |
| :---: | :---: | :---: | :---: |
| ![foguo](./screenshots/world-foguo.jpg) | ![tiangong](./screenshots/world-tiangong.jpg) | ![longji](./screenshots/world-longji.jpg) | ![fudao](./screenshots/world-fudao.jpg) |

### 战斗 · 面对野兽

轻击连招与 Q·E·R 神通，主角与敌人同框清晰。

| 翠篁遭遇战 | 佛国遗迹激战 | 天工坊混战 |
| :---: | :---: | :---: |
| ![c1](./screenshots/combat-cuizhu.jpg) | ![c2](./screenshots/combat-foguo.jpg) | ![c3](./screenshots/combat-tiangong.jpg) |

### 收集 · 天枢枢印

枢印光柱自地而起，按 `F` 拾取，集齐十二枚以改写世界结局。

![collect](./screenshots/collect-seal.jpg)

### Boss 战 · 天枢试炼

每关配有专属 Boss，登场时屏幕上方显示 Boss 血条。

| 霜将·白狼 | 水魅·青绫 | 机关师·墨线 |
| :---: | :---: | :---: |
| ![b1](./screenshots/boss-18.jpg) | ![b2](./screenshots/boss-6.jpg) | ![b3](./screenshots/boss-24.jpg) |

> 全部 36 关各配一名 Boss：赤瞳魔将·血目、断桥鬼母·白骨、九幽魔尊·无生、星陨魔·坠辉、齿轮暴君·万齿、残佛·金身、仙庭执剑·白鹭，直至终章**万象天枢·归一**。

### 实机游玩演示

完整连贯演示见仓库根目录 `gameplay_demo.webm`，或 [下载观看](https://raw.githubusercontent.com/Nurburgring-Zhang/an-infinite-world-exploration-and-fighting-game-glm-5.4/main/gameplay_demo.webm)。

---

## 本地运行

直接用浏览器打开 `index.html` 即可，无需服务器、无需联网、无需构建。

```bash
open index.html          # macOS
python3 -m http.server   # 或起静态服务后访问 http://localhost:8000
```

## 关于截图

本页所有截图与演示视频均通过无头浏览器（Playwright 驱动本机 Chrome + WebGL2）在**线上版本**上自动化采集，画面为真实游戏内容。

---

*Generated with GLM-5.4 · Built with Three.js · Hosted on GitHub Pages*
