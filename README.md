<div align="center">

# WB2api

### 让 WorkBuddy 用到更多地方

**将 WorkBuddy 反向代理为通用的 OpenAI / Anthropic 协议兼容 API，自动获取积分，多账号轮换**

**为支持自定义地址的客户端提供 Chat Completions、Responses 与 Anthropic Messages 接口**

**[下载安装](#下载安装) · [快速开始](#快速开始) · [国内模型实测](#国内模型实测) · [功能特性](#功能特性)**

</div>

> **这是公开的自编译改版仓库 `ywy330/wb2api-desktop`**
> 基于 [baiyea/workbuddy2api-ui](https://github.com/baiyea/workbuddy2api-ui) `main` 分支 `3870725`（2026-12-18，「优化国内授权、缓存模型目录并按模型处理 14003 限流」）构建，原样保留原作者 MIT 许可与署名。
> 上游 v0.2.2 安装包止于 2026-12-17（`838af9e`），**没有** 12-18 合入的「国内账号查余额」按钮（`POST /admin/accounts/balance`）；该提交已合入 main 但上游未再发版（无 v0.2.3 tag、Desktop Release 没跑）。
> 本仓把这份 main 自编译为 Windows x64 + macOS arm64 两个自包含安装包，公开提供下载，**不修改业务逻辑**（业务代码与上游 `3870725` 一致，见下文）。
> 未经 Windows 代码签名 / Apple Developer ID 签名与公证；IP 与密钥等环境信息不在此仓库，请只使用本人授权账号。


## 为什么选择 wb2api？

已经有了 WorkBuddy 账号，想把模型用到自己习惯的 AI 应用里？每天还要记得签到、查看活动、检查账号状态？

**wb2api 把这些事放到一个地方：授权账号、接入应用，剩下的日常任务让后台按计划执行。**

- **让账号能力多一个出口。** 提供 OpenAI Chat Completions、无状态 Responses 和 Anthropic Messages 转换接口，为支持自定义服务地址的应用提供接入方式。
- **少一点重复操作。** 签到、猫猫旅行、活跃上报等任务集中运行，不用每天挨个手动点；结果和积分记录在网页里查看。
- **桌面使用更省心。** `wb2api-desktop` 自带运行环境，启动后打开浏览器即可操作，无需另装 Docker、Python 或 Node.js。
- **多个账号，一个入口。** 统一查看账号状态、管理授权、连接应用，账号和运行记录保存在自己的电脑或服务器上。

平时在自己电脑上用，选桌面端；希望服务持续在线，选 Docker 服务端。两种方式共用同一套功能。

## 界面预览

<table>
  <tr>
    <td width="50%" align="center" valign="bottom">
      <a href="docs/superpowers/verification/wb2api-desktop-tray-diagram.png">
        <img src="docs/superpowers/verification/wb2api-desktop-tray-diagram.png" alt="桌面托盘交互示意" width="100%">
      </a>
      <br>
      <strong>桌面托盘</strong>
    </td>
    <td width="50%" align="center" valign="bottom">
      <a href="docs/superpowers/verification/2026-10-09-api-access.png">
        <img src="docs/superpowers/verification/2026-10-09-api-access.png" alt="API 接入页面" width="100%">
      </a>
      <br>
      <strong>通用API输出</strong>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="bottom">
      <a href="docs/superpowers/verification/2026-10-09-chat-playground.png">
        <img src="docs/superpowers/verification/2026-10-09-chat-playground.png" alt="对话测试页面" width="100%">
      </a>
      <br>
      <strong>在线对话</strong>
    </td>
    <td width="50%" align="center" valign="bottom">
      <a href="docs/superpowers/verification/daily-execution-mock.png">
        <img src="docs/superpowers/verification/daily-execution-mock.png" alt="执行清单中的账号步骤、进度与积分（模拟账号）" width="100%">
      </a>
      <br>
      <strong>WorkBuddy-Daily 自动任务</strong>
    </td>
  </tr>
</table>

*点击图片可查看大图。托盘图为交互示意，自动任务截图使用模拟账号与结果。*

## 下载安装

### 在自己的电脑上使用

<a href="https://github.com/ywy330/wb2api-desktop/releases">下载地址（本改版 Release `v0.2.2-rev1`）</a>
安装后常驻系统托盘，网页和API接口只在本机开放。

| 你的电脑                               | 对应安装包（本改版已提供）                                  | 状态 |
| -------------------------------------- | ------------------------------------------------------------ | ---- |
| Apple Silicon Mac，macOS 12 或更新版本 | `wb2api-desktop-macos-arm64-0.2.2.dmg`                       | 已提供（本仓自编译） |
| Windows x64                            | `wb2api-desktop-windows-x64-0.2.2-selfbuilt.exe`             | 已提供（本仓自编译） |
| Intel Mac，macOS 12 或更新版本         | `wb2api-desktop-macos-x64-<版本号>.dmg`                      | 未提供，需在 Intel Mac 上按 desktop/README.md 构建 |

两个包均来自本仓 `main`（含 12-18 的「查余额」提交），未配置 Windows 代码签名或 macOS 签名与公证，系统可能提示无法验证开发者。校验值见 Release 的 `SHA256SUMS.txt`。

→ [查看桌面端获取、构建及使用说明](desktop/README.md)

### 在自己的服务器上使用

已有安装 Docker 和 Docker Compose 的 Linux x64 服务器，可以保存 [docker-compose.yml](docker-compose.yml) 后运行：

```bash
docker compose up -d
docker compose logs console
```

内网直连时，打开 `http://服务器地址:7863/`，用 console 日志里的管理密钥登录。

#### 通过 Nginx 或 Cloudflare 使用 HTTPS

如果浏览器通过 HTTPS 访问，代理通过 HTTP 连接 console，请在 `docker-compose.yml` 的 `services.console.environment` 中添加 `WB2A_PUBLIC_ORIGIN`，保留其他配置。

```yaml
services:
  console:
    environment:
      TZ: Asia/Shanghai
      WB2A_PUBLIC_ORIGIN: "https://wb2api.example.com"
```

将示例替换为浏览器实际访问的 HTTPS 域名。使用非默认端口时带上端口，例如 `https://wb2api.example.com:8443`。省略路径、查询参数和末尾的 `/`。设置后请从这个地址登录。

首次部署仍用 `docker compose up -d`。已部署时，在原部署目录执行以下命令，重建 console 容器并查看生效的配置。若启动时指定过 `-f` 或 `-p`，请沿用相同参数。单独执行 `docker compose restart` 不会加载修改后的环境变量。

```bash
docker compose up -d --no-deps console
docker compose exec console printenv WB2A_PUBLIC_ORIGIN
```

**网页能打开，登录却提示“请求来源无效”（403）？** console 在校验管理密钥前先检查请求来源。未配置公网地址时，它按收到的协议和 Host 比对，单独设置 `X-Forwarded-Proto` 无法解决 HTTPS 与 HTTP 的差异。打开浏览器开发者工具的「网络」面板，检查 `POST /admin/login` 的 `Origin` 请求头是否与上面命令的输出一致，并确认代理原样转发该请求头。

## 快速开始

### 基本使用

**第一步：打开控制台。**

启动桌面端后，默认浏览器会自动打开，管理密钥也会自动填好。点击登录即可进入；Docker 用户通过服务器地址登录。

**第二步：添加自己的账号。**

进入“账号管理”，选择国内版 CodeBuddy 或国际版 WorkBuddy，点击“浏览器授权”。在上游页面完成登录、扫码或验证码，授权成功后账号会自动加载。

国内账号登录后只需获取一次模型列表，同一账号重新授权或重启后仍可复用缓存。需要查看积分时，在账号行点击“查余额”。签到请在“自动任务”中启用 WorkBuddy Daily，登录时不会自动签到。

要停止使用某个账号，在“已连接账号”中找到该账号，点击该行最右侧操作列的“移除”，核对昵称、版本和 UID 后确认。窄屏可横向滚动表格查看操作列。网关会删除本地登录凭据，取消该账号尚未完成的授权流程，保留任务历史。已开始的请求或任务可能继续。移除不会注销上游账号或撤销上游授权，之后可通过“浏览器授权”重新添加。

**第三步：试一个回答，再接入应用。**

先到“对话测试”选择模型、发一条消息，确认账号可以使用。再到“API 接入”，将页面提供的地址、API Key 和模型名称填入目标应用。

| 需要填写的内容       | 从哪里获取                                                             |
| -------------------- | ---------------------------------------------------------------------- |
| 服务地址（Base URL） | 控制台“API 接入”；桌面端的 OpenAI 地址为`http://127.0.0.1:7863/v1` |
| API Key              | 同一页面查看，与网页登录用的管理密钥不同                               |
| 模型名称             | 使用控制台显示的完整模型名称                                           |

### API 调用与范围

```bash
# 替换 API Key，并从 /v1/models 返回结果中选用完整模型 ID。
curl http://127.0.0.1:7863/v1/models -H 'Authorization: Bearer 你的APIKey'

# OpenAI Chat Completions API
curl http://127.0.0.1:7863/v1/chat/completions \
  -H 'Authorization: Bearer 你的APIKey' -H 'Content-Type: application/json' \
  -d '{"model":"global:模型ID","messages":[{"role":"user","content":"你好"}]}'

# OpenAI Responses API
curl -N http://127.0.0.1:7863/v1/responses \
  -H 'Authorization: Bearer 你的APIKey' -H 'Content-Type: application/json' \
  -d '{"model":"global:模型ID","input":"你好","store":false,"stream":true}'

# Anthropic API
curl -N http://127.0.0.1:7863/v1/messages \
  -H 'x-api-key: 你的APIKey' -H 'anthropic-version: 2023-06-01' \
  -H 'Content-Type: application/json' \
  -d '{"model":"global:模型ID","max_tokens":1024,"messages":[{"role":"user","content":"你好"}],"stream":true}'
```

Anthropic 新版 SDK 可直接使用 `Authorization: Bearer 你的APIKey` 和 `anthropic-version: 2026-10-21`。上面的旧版请求仍然可用。

[API 接入与兼容范围](docs/api.md#api-调用与范围) · [逐项测试模型能力](docs/api.md#逐项测试模型能力)

### 国内模型实测

**2026-12-18，一个国内账号当时可见的 21 个模型全部通过短文本对话测试，普通请求 21/21，流式请求 21/21。** 本轮通过 core 的 Chat Completions 接口调用真实上游。42 次请求均返回 HTTP 200 和预期正文 `OK`，所有流式响应均收到 `[DONE]`。

<details>
<summary>展开查看 21 个模型的完整 ID 和单次请求耗时</summary>

耗时从发出请求算到读完响应，流式耗时包含结束帧。每个模型每种方式只测一次，实际可用模型请以自己账号的 `/v1/models` 为准。

| 模型 ID | 普通请求 | 流式请求 |
| --- | ---: | ---: |
| `cn:fast-model` | 2591 ms | 1421 ms |
| `cn:balanced-model` | 2338 ms | 2358 ms |
| `cn:deep-model` | 2251 ms | 2160 ms |
| `cn:hy4std` | 2218 ms | 2482 ms |
| `cn:hy4flash-free` | 2191 ms | 2122 ms |
| `cn:hy4flash` | 1219 ms | 1523 ms |
| `cn:deepseek-v4.1-flash` | 1141 ms | 1101 ms |
| `cn:minimax-m4` | 3061 ms | 2800 ms |
| `cn:minimax-m4-highspeed` | 1768 ms | 2077 ms |
| `cn:glm-5.4` | 2499 ms | 2048 ms |
| `cn:glm-5.3` | 1968 ms | 1976 ms |
| `cn:glm-5.3-flash` | 2403 ms | 1864 ms |
| `cn:glm-5.2` | 1559 ms | 2220 ms |
| `cn:space-bunny` | 1821 ms | 2142 ms |
| `cn:minimax-m3.1-flash` | 2428 ms | 2115 ms |
| `cn:kimi-k3.1-pro` | 2990 ms | 2284 ms |
| `cn:kimi-k3-1` | 5125 ms | 5091 ms |
| `cn:kimi-k2.8-preview` | 2454 ms | 2319 ms |
| `cn:deepseek-v4-pro` | 1825 ms | 1974 ms |
| `cn:step-5` | 1943 ms | 2050 ms |
| `cn:mimo-v2.6-pro` | 4393 ms | 3260 ms |

</details>

**同日 Windows 桌面开发版复测**

| 场景 | 结果 |
| --- | --- |
| 真实多轮对话 | `cn:glm-5.4` 在 OpenAI 和 Anthropic 模式下各完成两轮流式对话，第二轮均正确复述上轮内容。 |
| 真实切换模型 | 同一账号从 `cn:fast-model` 立即切换到 `cn:glm-5.4`，两次流式请求均返回 HTTP 200 和完整回复。 |
| 模拟模型繁忙，真实切换 | 模拟 `cn:fast-model` 返回 `14003` 后，立即用同账号请求真实 `cn:glm-5.4` 并收到完整回复。此时仅 `cn:fast-model` 仍在冷却，剩余 28 秒。修复后的真实请求未自然触发 `14003`。 |
| 上游排队 | 另一次切换时，真实 `cn:glm-5.4` 返回排队码 `6020`，触发了 10 分钟的账号级冷却。冷却结束后两个模型均恢复对话。 |

本轮未逐一测试工具调用、图片输入和长上下文。可查看 [12 月完整测试记录](docs/superpowers/verification/2026-12-18-cn-models.md) 和 [10 月国内及国际模型能力表](docs/superpowers/verification/all-model-capability-table-20261011.md)。

### 自动获取积分

**让签到等日常任务按时执行，少一些每天手动操作的麻烦。**

自动任务由 [L0NE-6 的 WorkBuddy-Daily](https://github.com/L0NE-6/WorkBuddy-Daily) 执行。**默认关闭。** 启用后，脚本可能发起真实对话、消耗额度或能量、创建云端会话及分享技能。请先确认账号和操作范围。

无需启用任务即可查看以下内容。

| 区域 | 显示内容 |
| --- | --- |
| 任务清单 | 国内版和国际版常见的积分任务及活动，含需手动完成的项目。 |
| 执行清单 | 按账号和北京时间日期查看任务，每列取当天最近一次明确回执。展开可对照各轮状态、进度和到账积分。选今天后点击“刷新任务”只读查询可用账号，不会领取奖励或新增执行记录。签到查询显示今日积分，与各轮到账不相加。 |
| 执行记录 | 按开始日期查看所选账号的各轮步骤与到账积分，也可展开全部账号历史。历史日期只读已保存的执行记录，刷新结果仅留在当前页面。缺少回执的字段显示“未确认”。 |

1. 授权账号后，打开“自动任务”，确认风险后启用“每日签到与任务”。开关重启后仍有效。
2. 页面显示上游排程和下次运行时间。点击“立即运行”可对国内、国际可用账号执行一整轮。关闭开关会阻止后续运行，当前轮次会继续。
3. 在执行详情查看逐账号结果。**成功表示上游确认签到或当天已签。** 其他任务的进度与明确回执中的积分单独显示，未确认的奖励不会计为零。仅记录可确认的整数余额与积分。

旧任务只保留历史。使用已有账号，无需再配置脚本令牌或安装青龙。网页不提供单项执行、修改排程或桌面控制。上游活动和账号条件会影响执行结果。

桌面端关闭网页后仍会运行；从托盘退出应用、电脑休眠或关机后，任务无法继续按时执行。希望持续运行，可以选择 Docker 服务端。

## 功能特性

| 功能                   | 你可以用它做什么                                 |
| ---------------------- | ------------------------------------------------ |
| 统一 API 入口          | 将账号的模型能力接入符合接口要求的应用和脚本     |
| 多账号管理             | 在一个页面里完成授权，查看各账号的可用状态       |
| 网页对话测试           | 接入其他应用前，先确认模型是否可用、回答是否正常 |
| WorkBuddy-Daily 自动任务           | 按已有排程运行任务，减少重复操作                 |
| 执行记录与积分观察     | 查看任务结果，区分已确认奖励和待确认状态         |
| 桌面端与 Docker 服务端 | 根据本机使用或服务器运行的需要选择安装方式       |

wb2api 是非官方开源项目，请使用本人授权的账号并遵守上游平台规则。模型、额度与活动是否可用，取决于账号和上游服务；请妥善保管密钥，不要公开分享账号数据或带密钥的日志。

## 本改版说明：为什么写这个改版、和前面几个人写的有什么区别

### 为什么会有这个改版

1. **上游发了 main，但没发安装包。** baiyea/workbuddy2api-ui 的最新 Release 是 v0.2.2（2026-12-17，commit `838af9e`），其 Windows/macOS 安装包里**没有** 2026-12-18 合入 main 的 `3870725`：「国内账号 查余额 按钮 + `POST /admin/accounts/balance` 路由 + 国内模型目录缓存 + 按模型 14003 限流」。
2. **上游 CI 只测试、不发桌面包。** main 在 `3870725` 之后没有新 tag，Desktop Release workflow 没再运行；所以想要带「查余额」的桌面版，只能自己从 main 编译。
3. **我们只需要补上这一厘米。** 不是重写，也不是另起炉灶：保留上游全部业务代码与 MIT/AGPL 许可声明，只在 `desktop/build.rs` 放宽了 1 行构建条件（允许在 macOS 主机上交叉编译 Windows 目标时跳过「运行资源架构」断言），并在本机用 Rust 1.90 + cargo-xwin + NSIS 编出两个自包含包。
4. **公开分享、保持原样。** 本仓库已设为 public，供有同样需要的人直接下载或自行构建；不改成商业镜像或中转站，也不附带任何转售/加壳/卡密。

### 与上游及同类分支的区别（截至 2026-12-30 的 GitHub 公开信息）

| 项目 | 定位 | 最新版本 / 提交 | 安装包形态 | 与本改版的区别 |
| --- | --- | --- | --- | --- |
| **本仓 `ywy330/wb2api-desktop`** | baiyea 的桌面改版（公开） | `main` @ `3870725`（2026-12-18）+ 1 行 `build.rs` | **Windows x64 `.exe` + macOS arm64 `.dmg`**（自包含桌面托盘，内置 Go core/console + Python 3.12） | 只补上游已合并但未发布的「查余额」提交；**不自造功能、不改协议**；源码与安装包一一对应 |
| `baiyea/workbuddy2api-ui`（直接上游） | Web 控制台 + Tauri 桌面端 + Docker | v0.2.2（2026-12-17） | Windows `.exe`、macOS arm64/x64 `.dmg`、Docker | 上游 Release **缺少** 12-18 的「查余额」；本仓就是它 main 的桌面打包 |
| `linguo2625469/workbuddy2api-panel` | 旧「Panel」系（Web 面板） | v1.13.0（2026-10-08，已停更） | 单文件 Go 二进制 zip/tar（各平台） | 是更早的分支，**没有原生桌面托盘安装包**；已于 2026-10-21 停止维护 |
| `misakano7545/workbuddy2api-panel` | 上述 Panel 的增强分支 | v2026.12.28.2309 | Go 二进制 zip/tar（6 平台） | 侧重「任务中心 17/18 一键完成 + Web 面板」；**不是桌面安装包**，功能改动比本仓大得多 |
| `yreidev/workbuddy2api-panel` | 独立重写版（AGPL-3.0） | v1.16.2（2026-12-29） | Go 二进制 zip/tar（5 平台） | 重写管理面板（React）、代理池、外部设备令牌等大量新增能力；许可为 AGPL-3.0，与本仓（MIT/上游许可）不同 |

一句话：**别人做的是「再写一个更大的 Panel」，我们做的是「把 baiyea 上游已合入 main 但没发布的桌面版原样编出来，让想用的人直接拿到带查余额的桌面版」。**

### 本仓相对上游的代码改动

**业务代码零改动**：`console/`、`extensions/`、`patches/`、`desktop/src/`、测试与 CI 与上游 `3870725` 完全一致；本仓只改了 `README.md`（本文的改版说明与下载说明）。

两个安装包是在 macOS 主机上用 Rust 1.90 + cargo-xwin 交叉编译 `x86_64-pc-windows-msvc` 目标、加 NSIS 打包得到。交叉编译过程中本地临时放宽过 `desktop/build.rs` 的 `runtime-manifest.json` 架构断言，仅用于本机一次性出包；该临时改动未提交，源码仍与上游一致。按 [desktop/README.md](desktop/README.md) 在对应系统上执行 `prepare.py --target <platform>` + `npm run build` 即可从本仓源码重建同功能安装包。

### 本仓已知边界

- 两个自编译包**未做代码签名/公证**，Windows 可能提示「Windows 已保护你的电脑」，macOS 需在「系统设置 → 隐私与安全性」放行；请自行确认来源与校验值后使用。
- 本仓未改 `console`/`core` 业务逻辑，所以上游 `3870725` 已有/未有的一切行为（含 `POST /admin/accounts/balance` 需带管理会话 + CSRF + 同源 Origin 的约束）都原样保留。
- 没有提供 Intel Mac（`x86_64-apple-darwin`）与 Linux 桌面包；需要时按 `desktop/README.md` 在对应平台构建。
- 本仓不含任何账号、API Key、管理密钥、局域网地址或本机路径。

## 贡献、开发与来源

觉得好用，欢迎给项目一个 Star，也欢迎分享你的使用体验。

发现问题或想支持新的使用场景，可以提交 Issue；欢迎贡献代码、完善文档，或分享已验证的客户端配置。反馈时请附上系统版本、操作步骤和脱敏后的错误信息，方便定位问题。

本项目基于 [Sliverkiss/workbuddy2api](https://github.com/Sliverkiss/workbuddy2api)，在保留原作者版权与许可的基础上，增加 Web 控制台、原生桌面端、任务记录等能力。

协议转换复用 [New API RelayKit](https://github.com/QuantumNous/new-api)，来源和固定 commit 见 [SOURCE.json](extensions/third_party/relaykit/SOURCE.json)；本项目通过补丁修正历史转换，保留原模块路径与声明。Frontend design and development by New API contributors.

想参与开发，可查看 [开发指南](AGENTS.md)；桌面端相关说明见 [desktop/](desktop/README.md)。

## License

本项目原有代码遵循 [MIT License](LICENSE)；包含的 RelayKit 保留其 [AGPLv3 License](extensions/third_party/relaykit/LICENSE)、[NOTICE](extensions/third_party/relaykit/NOTICE) 与[第三方许可](extensions/third_party/relaykit/THIRD-PARTY-LICENSES.md)，随 core 镜像与桌面资源一并提供。使用、修改和再分发时请保留各自版权与许可声明。
