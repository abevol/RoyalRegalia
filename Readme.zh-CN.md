# Royal Regalia · 君王御宝

[English](Readme.md) | **简体中文**

[![加入 Discord 社区](https://img.shields.io/badge/Discord-加入社区-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/McKKWcfzGD) [![加入 QQ 群 426165208](https://img.shields.io/badge/QQ群-426165208-12B7F5?style=for-the-badge&logo=tencentqq&logoColor=white)](https://qm.qq.com/q/hs3bhC6kEg)

**Royal Regalia（君王御宝）** 是专为 **《Kingdom Two Crowns（双冠王国）》** 打造的生态化像素器物增强套件，完整支持单人、本地双人分屏与线上联机，兼容 `IL2CPP` 与 `Mono` 双游戏版本。

- **发布形态**：仅公开发布经混淆加固与密码学签名的编译产物，提供一站式可视化安装管理器与离线整合包。
- **核心特性**：支持游戏内自动更新、功能模块无重启实时热更新、旧版配置与迷雾存档无损迁移及完整文件校验修复。

## 界面预览

![Preview](preview.png)

## 安装、校验与卸载

1. 点击直链下载对应平台安装器（如需查看更新日志或离线整合包，可前往 [最新发布页面](https://github.com/abevol/RoyalRegalia/releases)）：
   - **Windows**：[**RoyalRegaliaSetup.exe**](https://github.com/abevol/RoyalRegalia/releases/latest/download/RoyalRegaliaSetup.exe)（双击启动可视化管理界面）
   - **Linux x64**：[**RoyalRegaliaSetup-linux-x64**](https://github.com/abevol/RoyalRegalia/releases/latest/download/RoyalRegaliaSetup-linux-x64)（终端交互向导 + CLI 双模，支持桌面、Steam Deck 与 WSL）：
     ```bash
     curl -fsSL https://github.com/abevol/RoyalRegalia/releases/latest/download/RoyalRegaliaSetup-linux-x64 -o RoyalRegaliaSetup-linux-x64 && chmod +x RoyalRegaliaSetup-linux-x64 && ./RoyalRegaliaSetup-linux-x64
     ```
     原生 Linux 版安装完成后，请在 Steam 游戏启动选项中填入 `./run_bepinex.sh %command%`。
2. 功能特性：
   - **智能探测与模块同步**：自动定位 Steam 版《Kingdom Two Crowns》目录，判别 `IL2CPP` 与 `Mono` 分支并部署匹配的 BepInEx 6 底座；已安装目录自动同步现有模块勾选并补勾新版新增默认模块（全新安装默认勾选全部功能模块，除舆图画卷外均可按需取消勾选）。
   - **旧版无损迁移**：自动将历史 `KingdomMod.OverlayMap` 配置文件与探索进度存档迁移至 `BepInEx\config\RoyalRegalia\` 并清理冲突旧插件。
   - **数字签名校验与修复**：使用 Ed25519 公钥与 SHA-256 校验全部核心文件与模块包，支持一键差分修复。
   - **分级干净卸载**：可选择保留配置与探索存档仅移除模组，或彻底还原纯净游戏目录。

### 命令行静默参数

```text
RoyalRegaliaSetup.exe --install [--repair] [--offline] [--game-dir <路径>] [--modules Cartography,SteedPlume,Stewardship,RoyalDice,Fellowship] [--mirror <镜像URL>]
RoyalRegaliaSetup.exe --verify [--game-dir <路径>]
RoyalRegaliaSetup.exe --uninstall [--purge] [--remove-bepinex] [--game-dir <路径>]
RoyalRegaliaSetup.exe --status [--game-dir <路径>]
```

## 内置御宝模块

### 舆图画卷

将地图与情报彻底融入双冠世界观的顶部活体微缩生态画卷，包含六大 DLC 生态程序化像素地标、燕尾王旗、360° 天象星盘、双绳国力木简卷帘、撕边手札悬停浮窗、脚下感应详情签牌、护林界树红绳与防误砍保护（覆盖乞丐营地、商贩屋与未击杀野猪/河马窝）、世界空间血条与再生计时环、赶鹿方向与距离标尺、怪门警戒与产怪提醒、右上角「君王御令」火漆设置面板，以及可选的原版新岛首日教学锁修复、传送阵淡出异常修复、挑战岛放弃异常修复（支持放弃后停留在挑战与暂停菜单）与原版噪声日志抑制。

- `M`：显示或隐藏舆图画卷
- `Ctrl + F`：切换全图视野
- `Ctrl + F5` / `Ctrl + F8`：局内快捷读档 / 快捷存档

### 坐骑灵羽

环绕坐骑的传统祥云造型像素踏云灵羽，具备如意卷云首、叠云身与随风翻卷的双歧流云尾，随骑乘朝向实时翻转，直观呈现当前耐力气锋、饱食金霞瑞云托带与力竭双拍赤纹脉动，并随六大生态与昼夜火光自动调色。

- `N`：显示或隐藏坐骑灵羽

### 皇家营造

可选的平衡性与便捷性增强模块，涵盖防御塔升级价格、建造工时与跳级优化、钱袋持币容量扩充、支付长按连投（同时支持少单多次连续购买与单次大额金币投币加速，并保留独立的「船坞长按连投」开关，开启前者时自动隐藏后者且对船坞同样生效）、金库长按直存（在营业中的银行家或城堡金库门旁长按支付键可将随身金币渐进加速直飞入金库，避免落地被臣民拾走，短按仍保留原版抛币，并附带世界空间鎏金像素直存印记与实时枚数统计）以及随城堡等级提升的金库每日利息上限。可在安装器或游戏内「君王御令」设置面板中随时按需启用或热卸载恢复原版数值。

### 御苑骰戏

位于城堡右侧城墙外侧的生态自适应酒馆法克尔骰摊，由游方骰客 NPC 驻守。完整还原《天国：拯救》法克尔计分规则，内置 6 种可收集王国异骰（支持行内 `[-]`/`[+]` 步进、左键循环增配/清零与右键逐枚卸下）、4 档真实金币赌注与喷泉返奖、血月之夜 200% 双倍彩池与必得异骰、个人战绩存档（胜负、净赢、连胜与单轮最高分）、全键盘与手柄（Xbox / PlayStation / Switch）无鼠标操作与呼吸焦点框、鲜明的君王/骰客回合阵营视觉区分（对称像素御冠与骰客头像、御金/绯红计分卡与锁定架、敌方绯红选骰描边、八角内沿轻氛围边晕、骰客回合观战底栏与零停顿换边飘带）、防 `G` 键误触分屏弹窗拦截、原生低延迟酒馆音效、中英俄三语配音（中文支持云健、晓晓、东北方言与关闭配音一键切换，英俄界面支持配音开关切换），以及云端「御苑榜」五维排行榜（盈金榜、单轮王、连胜榜、胜场榜与满 10 局胜率榜，支持总榜/月榜切换，采用 Ed25519 与 HMAC 双签名实时认证、服务端发种确定性重放防改分及边缘缓存）。

- 靠近骰摊按 `G` 或长按 `↓`：入座对弈
- 界面内操作：方向键 / `WASD`（或手柄十字键 / 左摇杆）导航，`Enter` 确认，`V` 切换或关闭配音，`L` 榜单，`H` 规则，`Esc` 逐层返回或离桌；大厅 `1`–`4` 选档、`[-]`/`[+]` 步进配装、`F` 纯白木局、`Space` 开局；对局 `1`–`6` 选骰、`A` 智能选牌、`R` 锁定重投或热骰续投、`Space` 收分落袋、`Backspace` 清空选骰

### 王庭同袍

突破好友限制的联机大厅模块，支持与使用本模组的玩家共同游玩。可在卷轴大厅内创建或浏览公开与私密房间、通过 6 位房码定向查找房间，并配有左下角粗像素悬木牌状态挂件实时显示房间数与联机状态（随六大生态、昼夜光影与冬季积雪联动，可在大厅界面内一键开关）。

- `F8`：打开或关闭王庭同袍联机大厅

## 自动更新与模块热更新

- 游戏启动及运行期间会自动检查签名更新清单（支持自定义镜像源回退），已安装功能模块（舆图画卷、坐骑灵羽、皇家营造、御苑骰戏、王庭同袍）下载验签后会在游戏内无缝热更新并立即生效，无需重启游戏。
- 当未来版本引入新的必选或默认功能模块时，默认会自动静默下载验签并热加载生效（同时尊重 `AutoInstallNewModules` 配置、显式禁用项及通过安装器主动取消勾选的可选模块，不强推非默认可选平衡模块）；核心底座与 `Bootstrap` 引导程序更新会在后台校验就绪后于下次重启游戏生效，并自动同步本地校验清单 `manifest.local.json` 与 `install-state.json`。
- 按 `Ctrl + Shift + U` 可在游戏内随时手动触发一次更新检查。

## 配置与多语言

配置文件与地图探索存档位于 `Kingdom Two Crowns\BepInEx\config\RoyalRegalia\`：

- `BepInEx\config\RoyalRegalia.cfg`：模块开关、新增模块自动静默安装（`AutoInstallNewModules`）与自动更新镜像源设置。
- `Cartography.cfg`、`MarkerStyle.cfg`、`GuiStyle.*.cfg`：舆图行为、标记样式与界面字体布局配置。
- `SteedPlume.cfg`、`Stewardship.cfg`、`RoyalDice.cfg` 与 `Fellowship.cfg`：坐骑灵羽、皇家营造、御苑骰戏与王庭同袍模块独立配置（含排行榜开关与可选自定义昵称，以及联机大厅热键与悬木牌挂件开关）。
- `RoyalDiceProfile.dat`：御苑骰戏异骰收藏、出战配置、个人战绩存档与本地排行榜 Ed25519 身份密钥（备份此文件即可跨设备延续排行榜身份）。
- **内置三语支持**：简体中文（`zh-CN`）、英文（`en-US`）与俄文（`ru-RU`）语言资源已内嵌于模块内部，不再写出外部语言配置文件；可在游戏内「君王御令」设置面板或 `Cartography.cfg` 的 `Language` 项中随时切换。
