# Shadowrocket Rules

小火箭（Shadowrocket）的配置和分类规则集（rule set）。

## 配置

| 文件 | 用在哪 | 没匹配到的 |
|---|---|---|
| [DNS_CN_iOS.conf](DNS_CN_iOS.conf) | 大陆，iPhone、iPad，用小火箭自带的 Tailscale | 代理 |
| [DNS_CN_macOS.conf](DNS_CN_macOS.conf) | 大陆，Mac，配 Tailscale App 一起用 | 代理 |
| [DNS_CN_Web3.conf](DNS_CN_Web3.conf) | 大陆，加上 Web3 规则集 | 代理 |
| [DNS_CNW.conf](DNS_CNW.conf) | 大陆（简版） | 代理 |
| [DNS_HK.conf](DNS_HK.conf) | 香港 | 直连 |
| [DNS_ACP.conf](DNS_ACP.conf) | 电脑，配 Tailscale App 一起用 | 代理 |

`DNS_CN_iOS.conf` 和 `DNS_CN_macOS.conf` 只有 Tailscale 的写法不同。改别的内容时，两个文件要一起改。

## Tailscale

`100.64.0.0/10` 是 Tailscale 设备的 IP 段，`*.ts.net` 是设备的名字。

| 位置 | iOS | macOS |
|---|---|---|
| Tailscale | 小火箭自带的 | 官方 App |
| `tun-excluded-routes` | 不能有这个 IP 段 | 不能有这个 IP 段 |
| `skip-proxy` | 不用写 | 写上 IP 段和 `*.ts.net` |
| `[Rule]` 最前面 | 走 `TAILSCALE` | 走 `DIRECT` |

iOS 上开启：小火箭 → 设置 → Tailscale → 启用，填认证密钥。认证密钥不要写进这个仓库。

## 分类规则集

一个文件只放一类，按要走的节点分类。下表的「CN 配置」指 `DNS_CN_iOS.conf` 和 `DNS_CN_macOS.conf`。

| 规则集 | 内容 | 策略 | CN 配置 | CN_Web3 配置 | HK 配置 |
|---|---|---|---|---|---|
| [CustomDirect](CustomDirect.list) | 要直连的网站 | DIRECT | 已写入 | 不需要 | 不需要 |
| [HK_Proxy](HK_Proxy.list) | 香港银行 | HK_Proxy | 已写入 | 不需要 | 不需要 |
| [US_Proxy](US_Proxy.list) | 美国银行、物流、通信 | US_WEST | 已写入 | 已写入 | 已写入 |
| [US_home](US_home.list) | 要美国家宽 IP 的服务 | US_Home | 已写入 | 不需要 | 已写入 |
| [Apple_AI](Apple_AI.list) | Apple 智能、Siri | HK_Proxy（CN_Web3 里走 PROXY） | 已写入 | 已写入 | 不需要 |
| [CN_Proxy](CN_Proxy.list) | 回国：QQ 音乐、特斯拉 | CN_Home | 不需要 | 不需要 | App 里配 |
| [EU_Proxy](EU_Proxy.list) | 欧洲银行、Bybit | 欧洲节点 | App 里配 | App 里配 | App 里配 |
| [Web3_Exchange](Web3_Exchange.list) | OKX、币安、DEX | 日本节点 | App 里配 | 已写入 | App 里配 |
| [Web3_US](Web3_US.list) | Coinbase、Kraken、Binance.US | US_WEST | App 里配 | 已写入 | App 里配 |
| [Web3_Wallet](Web3_Wallet.list) | 钱包、换币、MetaMask | 日本节点 | App 里配 | 已写入 | App 里配 |

每个文件开头都写了 NAME、用途和策略。

## 在小火箭里加规则集

1. 配置 → 点配置右边的 ⓘ → 规则 → 右上角 ➕
2. 类型选 `RULE-SET`
3. 粘贴链接：`https://raw.githubusercontent.com/lsvg/Shadowrocketrules/refs/heads/main/<文件名>.list`
4. 选上表里的策略，保存
5. 规则从上往下匹配。`Apple_AI` 要放在所有 Apple 规则前面。

## 加规则的约定

- 写法：`DOMAIN-SUFFIX,example.com`，一行一条。
- IP 规则必须加 `no-resolve`，不然会触发本地 DNS 查询，造成 DNS 泄漏。
- 新加一类：新建一个 `.list`，开头写 NAME、用途、策略，再在上表加一行。

## 防 DNS 泄漏

- 只用加密 DNS（DoH），备用 DNS 也是加密的。
- 走代理的网站，由代理服务器去解析。
- `hijack-dns` 接管写死 `8.8.8.8` 等 DNS 的 App。
- `allow-dns-all = false` 不让 HTTPS、TXT 等查询漏给阿里、腾讯（大陆配置）。开着时，电脑上用 `dig` 查 TXT、MX 会是空的。
- `stun-response-ip` 防止网页通过 WebRTC 看到真实 IP。

酒店、机场 Wi-Fi 要先登录时，先关小火箭，登录后再开。

## 检查

先打开小火箭，再用 Safari 打开下面的页面：

- Apple 地区：在大陆时打开 [这个页面](https://gspe1-ssl.ls.apple.com/pep/gcc)，显示 `HK` 就对了。
- DNS 和 WebRTC 泄漏：打开 [ipleak.net](https://ipleak.net)，一个页面就能看两项。
  - 在大陆：最上面的 IP 应该是节点的 IP。DNS 一栏不应有阿里、腾讯或运营商。
  - 在香港：DNS 一栏应该只有 Cloudflare 和 Google。
  - WebRTC 一栏应该是 `1.1.1.1` 或空的，不应是你自己的 IP。

不要用 browserleaks.com 测：它在国内列表里，在大陆会直连，测出来不准。

网页或 App 通话连不上时，先删掉配置里 `stun-response-ip` 那两行试试。

## 上游规则

配置里的 Apple、Google、Global、Telegram、China 等大列表，来自 [SynlenceRule](https://github.com/SynlenceLab/SynlenceRule)，每天自动更新。

链接格式：`https://raw.githubusercontent.com/SynlenceLab/SynlenceRule/main/Rules/Shadowrocket/<名字>/<名字>.list`

以前用的 blackmatrix7 已在 2026-11-28 归档，不再更新。App 里自己加的 blackmatrix7 链接，也换成上面的格式。
