# MikuSB-S1

个人维护的 MikuSB 服务端修改版（本地 S1 环境）。上游项目：[dubstream3/MikuSB](https://github.com/dubstream3/MikuSB)。

本仓库只包含**代码与配置样例**，不含游戏资源、程序集、数据库和日志。仓库里的前端与脚本是部署副本，权威副本在运行目录 `S1\Web`、`S1\tools`。

> 上游是 C# 源码工程（`MikuSB/SdkServer/GameServer/...`）。本仓库的代码是从发布版程序集**反编译后修改**得到的单一工程 `MikuGameServer.csproj`，目录结构与上游源码树不同，**不能与上游分支直接合并**。改动说明见 `docs/CHANGELOG.md`。

---

## 使用说明

> 只想把服务端跑起来，不用管本仓库的代码结构 —— 去 [Releases](https://github.com/xianfishart/MikuSB-S1/releases) 下整合包，照下面几步装。开发相关的目录与构建说明在后面。

### 0. 登录账号

**账号填任意邮箱格式（`xxx@xxx.com`），密码随便输。** 没有注册流程，服务端也不校验密码。

### 1. 下载哪个

最新版：[v1.7](https://github.com/xianfishart/MikuSB-S1/releases/tag/v1.7)

| 文件 | 大小 | 说明 |
|---|---|---|
| `MikuSB-S1-v1.7-win-x64.zip` | 406.5 MB | 完整包，含 157 个邮件图片 |
| `MikuSB-S1-v1.7-win-x64-nomail.zip` | 95.3 MB | 轻量包，邮件正文能看，内嵌图是空白 |
| `MikuSB-S1-v1.7-NewFriendFacePatch.rar` | 194 KB | 可选，客户端补丁，给 6 位新好友配专属头像 |

两个整合包**功能完全一样**，只差 `MailContent\` 里的邮件图片，二选一即可（别叠加解压）。
下载后建议核对 SHA256：`certutil -hashfile 文件名 SHA256`，对应值写在 release 页正文里。

> GitHub 上只放服务端（约 406 MB）。客户端本体约 51 GB，不在这里，需要自备 6.2.0 客户端。

### 2. 组装目录

客户端 `Game`、`Engine` 与服务端 `S1` **必须同级** —— `Game.exe` 依赖 `../Content` 和 `../../Engine` 的相对路径，单独拷哪一边都起不来。

```
<任意目录>\
├─ Game\            客户端（原有，不动）
├─ Engine\          引擎（原有，不动）
└─ S1\              把 zip 里的 MikuSB-S1 解出来，改名为 S1
   ├─ 一键启动.cmd   ← 推荐入口
   ├─ 离线开关.cmd
   ├─ MikuSB.exe / MikuGameServer.dll
   ├─ Config\        配置、口令、存档、日志
   ├─ Resources\     游戏数据表
   ├─ MailContent\   邮件图片（仅完整包有）
   ├─ Web\           GM 后台网页
   ├─ Patch\         登录注入补丁，勿删
   └─ GongJu\        守护脚本 + bp\ 客户端补丁
```

目标位置已有旧 `S1` 时，先改名备份再放新的 —— 旧 `Config\Database` 里是存档，别直接覆盖。

### 3. 启动前改两处

1. `S1\Config\Config.json`
   - `Loader.GamePath` → 你的 `Game.exe` 完整路径
   - `Loader.Arguments` 里的 `-userdir=` → 你的客户端数据目录

   JSON 里反斜杠要写两个：

   ```json
   "GamePath": "Z:\\SnowBreakS1\\Game\\Binaries\\Win64\\Game.exe"
   "-userdir=Z:\\SnowBreakS1\\S1\\Client_User_Data"
   ```

2. `S1\Config\AdminToken.txt`：把 `change-me-please` 换成自己的口令。
   GM 后台地址就是 `http://127.0.0.1:21400/?token=你的口令`。

   口令写在 `AdminToken.txt` 里更稳：启动流程会按默认值重写 `Config.json`，写在那里面的可能被冲掉。

### 4. 新机器：绑回环地址

客户端登录服地址写死 `43.153.191.68:5200`，由 `Patch\MikuSB-Patch.dll` 重定向到 `127.0.0.1:21000`，所以这两个 IP 要先绑到回环网卡（**管理员** cmd）：

```
netsh interface ipv4 add address name="Loopback Pseudo-Interface 1" address=43.153.191.68 mask=255.255.255.255
netsh interface ipv4 add address name="Loopback Pseudo-Interface 1" address=10.128.16.213 mask=255.255.255.0
```

已加过会提示「对象已存在」，忽略即可。防火墙首次弹窗选「允许访问」，或手动放行 `MikuSB.exe` 的 21000 / 21500 / 21400 / 18888。

### 5. 启动

双击 `S1\一键启动.cmd`，它做三件事：

1. 若存在 `MikuGameServer.dll.new`，先换入成正式 DLL —— 所以升级只要把新 DLL 放成 `.new`，运行中不用手动覆盖；
2. 后台静默拉起看门狗 `GongJu\守护看门.ps1`，由它保活 `守护.ps1`；
3. 前台启动服务端。

看到「启动完成!」、21500 端口在监听即成功。然后在窗口里输入 `game` 回车拉起客户端 —— **不要直接双击 `Game.exe`**，客户端要由服务端拉起。

关掉窗口 = 停服务端；服务端消失 8 秒没回来，看门狗会自己退出，不会留在后台。
守护日志在 `GongJu\守护运行_*.log`，看门狗在 `GongJu\守护看门.log`。

> `守护.ps1` 负责客户端运行时注入（卡池跟随版本切换、DLC7/11 剧情页与闪屏修复、活动/商店页签等）。不开也能开服，但部分老版本活动会闪屏。
> 只想开服务端、不要守护：直接双击 `S1\MikuSB.cmd`。

### 6. 离线游玩

默认联网。想完全断网：

1. 双击根目录 `离线开关.cmd`，管理员权限点「是」；
2. 它把三个域名写进 hosts 指向 `127.0.0.1`，并把 `Config\OfflineMode.json` 的 `enabled` 置为 `true`：
   - `snowbreak-na-serverlist.amazingseasuncdn.com`
   - `snowbreak-ea-serverlist.amazingseasuncdn.com`
   - `snowbreak-sea-serverlist.amazingseasuncdn.com`

   三个都要写 —— 客户端按区域请求，只写 EA 会漏掉默认的 NA；
3. 重开 `一键启动.cmd`。服务端会在本机起 443/80 假 serverlist，断网也能取到列表、正常登录。

再双击一次即切回联网（三行 hosts 一并删除，`enabled=false`）。也支持参数：`离线开关.cmd on | off | status`，`status` 只查不改，会逐行显示三个域名是否指向 `127.0.0.1`。

### 7. GM 后台

`http://127.0.0.1:21400/?token=你的口令`

- **换登录背景**：「活动复刻」页每张版本卡下面有「登录背景 N 号」按钮，点一下即切换。背景只在客户端启动时读一次，改完要关游戏重进。
- **后勤发放**：按小队发放，分专属套 / 通用套 / 老四星套 / 三星套四段；「清除已强化后勤」只删装备等级 > 1 的后勤，1 级白卡、已装备、已锁定的一律保留。
- 图鉴全解锁、道具 / 角色 / 武器发放等，按页面提示操作即可。

### 8. 端口

| 端口 | 用途 |
|---|---|
| 21000 | 游戏 |
| 21500 | HTTP |
| 21400 | 管理面板 |
| 18888 | 本地代理 |
| 443 / 80 | 仅离线模式（假 serverlist，TLS） |

被别的程序占用会启动失败，先查：`netstat -ano | findstr ":21000 :21500 :21400 :18888"`。非必要别改端口，客户端是按 21000 写死的。

### 9. 常见故障

| 现象 | 原因 / 处理 |
|---|---|
| 服务端窗口一闪就退 | `Config.json` 被改坏（反斜杠、逗号），用记事本检查 |
| `Game.exe` 起不来 | `GamePath` 写错，或 `Game` / `Engine` 没和服务端放在同一父目录 |
| 卡在登录界面转圈 | 回环地址没加；或 `Patch\MikuSB-Patch.dll` 被删；或客户端不是用服务端窗口的 `game` 命令拉起的 |
| 管理面板打不开 | 21400 被占用，或 `AdminToken.txt` 与 URL 里的 token 不一致 |
| 进游戏闪屏 | 6.2.0 客户端 boss 挑战时间表问题，已由服务端补丁修正，别动 `Resources\` 里的文件 |
| 离线报 `Could not resolve host` | hosts 缺 NA 那行。`离线开关.cmd status` 看是否 3/3，不全就再 `on` 一次 |
| 离线报 libcurl 51 / `subjectAltName` | 老 DLL 的证书只写了 EA。确认 `MikuGameServer.dll` 是当前版本，再看 `Config\Logs\offline-serverlist.log` 有没有 `listening 127.0.0.1:443 tls` |
| 基地头顶一直有「!!」 | 客户端本地未读标记丢了，进游戏把那几项（戒指剧情 / 时装 / 好感剧情）点开一遍即可 |

### 10. 存档与包内不含的东西

- 存档 `S1\Config\Database\Miku.db`，日志 `S1\Config\Logs\`，客户端设置 `S1\Client_User_Data\`。GitHub 包是纯净版，这三处首次启动自动重建。
- 备份存档只需拷 `Config\Database\` 整个目录。换机器或换目录后大概率要重新登录一次，属正常现象。
- 换显卡 / 分辨率后画面设置不对：删 `Client_User_Data\Saved\Config\WindowsNoEditor\GameUserSettings.ini`，会重建默认值。
- 轻量包不含 `MailContent`：邮件正文照常收发，只是内嵌图片是空白。
- 别删 `Patch\` 和 `GongJu\bp\`：前者是登录地址重定向，后者是运行时 Lua 补丁（武器改造等阶、精神拟境 boss 词条、测评次数 999、后勤重修保号等），删了对应功能就没了。这层补丁不进存档、不改客户端文件。
- 从老包升级：中文名「工具」目录不会被自动删掉，装完可以整个删；程序两个名字都认、`GongJu` 优先。

---

## 目录

```
MikuGameServer.csproj      单一工程，dotnet build 产出 MikuGameServer.dll
S1Admin/                   GM 后台、调试口（本地新增模块）
MikuSB.GameServer.*/       游戏逻辑与协议处理（反编译 + 修改）
runtime/web/               GM 网页前端      → 部署到 <S1>\Web
runtime/config/            配置样例与小开关   → 部署到 <S1>\Config
runtime/tools/             登录背景相关脚本
docs/CHANGELOG.md          改动清单
LICENSE                    MIT（沿用上游）
```

## 构建

需要 .NET 10 SDK。

```
dotnet build -c Release
```

产物 `bin/Release/net10.0/MikuGameServer.dll`，覆盖到运行目录即可（覆盖前先备份旧 dll）。

## 运行目录（开发视角）

使用者视角的完整目录树与配置步骤见上面「使用说明」的 2、3 两节。开发时只需要关心这几处：

```
S1\
├─ MikuGameServer.dll        本仓库编译产物
├─ Config\
│  ├─ Config.json            从 runtime/config/Config.example.json 复制后修改
│  └─ Config.Local.json      机器相关覆盖（BindAddress 等），可选
├─ Web\                      runtime/web 的三个文件
└─ Resources\                游戏配置表与资源（不在本仓库）
```

口令更推荐写到独立的 `Config/AdminToken.txt`（一行文本）：启动流程会按默认值重写 `Config.json`，
写在里面的口令可能被冲掉；而 `ConsoleHost` 读取顺序是 **AdminToken.txt → Config.json 的 AdminToken → 占位值**。

## GM 后台

浏览器打开 `http://127.0.0.1:21400/`，口令就是 `HttpServer.AdminToken` 的值（网页会存到 localStorage 的 `mikush.admin.token`）。

调试口只监听 `127.0.0.1`。源码里**不写死口令**，`S1Admin/ConsoleHost.cs` 优先读 `Config/AdminToken.txt`，
其次读 `Config/Config.json` 的 `HttpServer.AdminToken`，都没有时用占位值 `dev-admin-token`。

## 改动摘要

- **GM 后台**：活动复刻页按期列表，每期一张卡 + 一颗「登录背景 N 号」按钮；`/api/replay`、`/api/loginbg` 两个调试接口；切期与换背景解耦。
- **活动复刻**：期号 pin、DLC 主入口横幅隐藏、`Config/EraLite.json` 的轻量复刻期（`dlcEra` 0=游戏默认，N=固定第 N 期，改文件即生效）。
- **登录背景**：用 mods 覆盖 pak 替换 `Game/Content/Startup/Settings/login.txt`，0~30 共 31 套；`tools/loginbg.py` 负责生成 pak，`loginbg_table.py` 维护「期号 → 编号」对照表。
- **前端**：换背景提示改为常驻可关，补全 toast 的显示/隐藏样式。

详细条目见 [`docs/CHANGELOG.md`](docs/CHANGELOG.md)。

## 注意

- 不含任何游戏资源、二进制或主数据；`Resources/`、`Config/Database/`、`*.pak` 都在 `.gitignore` 里。
- 仅用于本地研究与测试，请勿用于官方服务或商业用途。所有游戏相关商标与版权归其权利人所有。

## 许可

MIT，沿用上游（Copyright (c) 2026 Kei-Luna, Naruse and contributors）。
