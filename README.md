<div align="center">

# 子午线 · 星海重制版 · Windows

**MERIDIAN — 一艘船，一片失联的星海，还有下一次出击。**

深空远征 · 自动交战 · 舰船整备 · 单机挂机

**[下载 Windows 版](https://github.com/Crimson227/meridian-starsea-windows/releases/latest)**　·　[Mac 版](https://github.com/Crimson227/meridian-starsea/releases/latest)　·　[反馈问题](https://github.com/Crimson227/meridian-starsea-windows/issues)

`v1.53 · 移植测试包`　`Windows 10 / 11`　`Microsoft Edge`　`无需账号 · 离线游玩`


</div>

## 下一笔金币，花在火力还是装甲？

敌舰还剩一点血，你的主舰先撑不住了。再加一层装甲，还是抢在下一轮炮击前结束战斗？

《子午线》把这个选择放进一段深空航程：驾驶子午线号穿越失联航道，让舰炮自动交火，在每次停靠时决定怎样改装、何时再出发。打通一段航路，接到下一条信号，再看看星图上更远的地方。


## 舰炮会自己开火，航程由你决定

### 看一场交战，带着答案回船坞

出击前能看到敌舰的舰体、护甲与攻击，交战时能看到炮火、命中和双方剩余舰体，战后还能展开伤害详情。一次失利也能给下一次整备提供线索：火力不够、穿甲不足，还是需要多撑一轮？


### 把一艘小船，慢慢改成自己的主舰

**火力、装甲、校准**是三条主要强化方向，牵动攻击、穿透、生存、出手间隔和暴击。金币有限，先补哪一项，就成了每次停靠时的小算盘。整备界面还提供主炮试射、涂装和弹道切换。


### 星图的尽头，是第 460 关

从「外环试航」到「长夜尽头」，主线分为四段航程。普通交战、阶段关与星域首领交替出现，沿着星标一点点接通航路。想轻松巡航时，可以开启自动推进与自动强化策略；想亲自整备，可以在首领前停靠。


| 航程 | 关卡 | 航程 | 关卡 |
| --- | --- | --- | --- |
| 子午线航程 | 1–40 | 百关远征 | 41–100 |
| 前线远征 | 101–220 | 长夜远征 | 221–460 |

### 主线之外，还有一封迟到六年的离港申请

通过主线第 **16 关**后，登上打捞船「听潮号」，与退休船长闻秋一起返回封港的老家。**「返潮航线」包含八章、四十八关**，有自己的整备与战斗进程：从雾港来信、末班渡口，一直走到开港日。

启动演出、舰桥对话、章节故事，以及航行与首领战的不同音乐，共同串起这段旅程。


## 解压，登舰

1. 打开 **[Windows 下载页](https://github.com/Crimson227/meridian-starsea-windows/releases/latest)**。
2. 在 **Assets** 中下载 **`Meridian-Starsea-Windows-1.53.zip`**，**完整解压**到一个文件夹。
3. 双击根目录的 **`Play.cmd`**，游戏会通过 Microsoft Edge 以独立窗口打开。

> 启动时请保留 `Play.cmd` 和 `Meridian` 文件夹在同一级。下载游戏请选择专门的 Windows 安装包，GitHub 自动生成的 **Source code** 是仓库快照。

| 项目 | 当前 Windows 版 |
| --- | --- |
| 版本 | 1.53 · 移植测试包 |
| 建议系统 | Windows 10 / 11 |
| 所需组件 | Microsoft Edge、系统 PowerShell 与 robocopy |
| 启动入口 | `Play.cmd` |
| 下载大小 | 47.4 MB（47,356,582 字节） |
| 运行 | 独立游戏窗口，无需账号，可离线游玩 |

## 第一次出航的小提示

- **先看战况，再买强化。** 差一点打赢时，回看双方剩余舰体和伤害详情，比盲目平均加点更有方向。
- **倍速会逐步开放。** 2× 可在前期使用；通过第 16 关解锁 4×，通过第 40 关解锁 12×。战斗倍速与待机金币的实际计时分开。
- **开自动推进时，试试「首领前停靠」。** 普通关交给舰船，关键一战前留点时间整备。
- **换设备前，带上存档。** 在「设置与存档」中导出 JSON；更新游戏或迁移设备时，用它保留航程。

<details>
<summary><strong>启动、存档与 Mac 进度迁移</strong></summary>

### 解压后应该有哪些文件？

```text
Play.cmd
Meridian/
  index.html
  engine.js
  game/
  …其他运行资源
```

完整保留文件夹结构，在解压后的文件夹里运行启动脚本。

### 提示需要 Microsoft Edge？

先安装 Microsoft Edge，再重新运行 `Play.cmd`。脚本会检查 Edge 的常见系统与用户安装位置。

### 提示无法复制游戏？

确认 ZIP 已完整解压，且 `Play.cmd` 与 `Meridian` 文件夹位于同一级。启动脚本需要把资源复制到本机游戏目录。

### 存档在哪里？

启动脚本使用以下本地目录：

| 目录 | 用途 |
| --- | --- |
| `%LocalAppData%\MeridianRemaster\client153` | 启动时复制的游戏资源 |
| `%LocalAppData%\MeridianRemaster\profile` | 游戏专用 Edge 配置，进度保存在其中的本地存储里 |

清理这些目录或换设备之前，先在游戏内导出 JSON 存档。关闭窗口后，再次运行 `Play.cmd` 并选择继续远征即可接着玩。

### 可以从 Mac 版带来进度吗？

在 [Mac 1.53 版](https://github.com/Crimson227/meridian-starsea/releases/latest) 导出 JSON，再到 Windows 版「设置与存档」导入。核心远征进度可手动迁移；界面偏好与部分展示设置在各平台本地保存。

</details>

<details>
<summary><strong>版本状态与问题反馈</strong></summary>

当前发布保留 **Windows 1.53 移植测试包** 标识。Mac 版使用原生应用，Windows 版使用 Edge 独立窗口运行；Windows 平台的兼容性问题可在 [Issues](https://github.com/Crimson227/meridian-starsea-windows/issues) 反馈。

请附上 **Windows 版本、Edge 版本、游戏所在关卡、操作步骤和截图**。进度相关的问题也可以附上游戏内导出的 JSON 存档。

本仓库提供游戏包和游玩说明，可运行文件在 [Releases](https://github.com/Crimson227/meridian-starsea-windows/releases) 下载。

</details>

<details>
<summary><strong>安装包 SHA-256 校验</strong></summary>

文件：`Meridian-Starsea-Windows-1.53.zip`

```text
84f67040c29cc8fece7a6491cd1cd34ae96ec23627de7c25deca68f1c38b8c12
```

</details>

---

<div align="center">

**下一站，碎星航道。**

[下载 Windows 版](https://github.com/Crimson227/meridian-starsea-windows/releases/latest) · [查看 Mac 版](https://github.com/Crimson227/meridian-starsea)

</div>
