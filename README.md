# Clash Verge Rev (Mihomo) 强化直连规则配置

本项目提供一套适用于 **Clash Verge Rev (Mihomo 内核)** 的分流规则配置（`rules.yaml`），在精细化海外场景分流的基础上，重点强化了**中国大陆网站、政务系统、教育系统及本地 IP 的 100% 直连**，避免国内业务（尤其是政务、高校、网银等）因代理或 Fake-IP 导致访问异常。

> **原版来源与致谢**
> 本配置基于 [hcloudlab/Hrules](https://github.com/hcloudlab/Hrules) 进行二次优化，并引入了 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 提供的 `geosite/cn` 与 `geoip/cn` 二进制规则集（`.mrs`）。

---

## 核心特性

* **国内与政务/教育 100% 直连**：
  * 最高优先级强制直连所有 `.cn`（含 `.gov.cn`、`.edu.cn`、`.mil.cn`）以及中文顶级域名（`.中国`、`.政务`、`.公益` 等）。
  * 引入全量国内域名库 `geosite/cn.mrs`，覆盖未以 `.cn` 结尾的国内商业站点、高校附属系统及 CDN。
  * 底部保留不带 `no-resolve` 的国内 IP 规则（`geoip/cn.mrs`）兜底，确保冷门国内 IP 与域名均走直连。
* **DNS 与 Fake-IP 优化**：
  * 将所有 `.cn`、中文顶级域名及全量国内域名库加入 `fake-ip-filter` 白名单，并通过 `nameserver-policy` 指定国内 DNS（阿里 DNS / 腾讯 DNSPod）解析，防止政务网站、网银控件及校园网校验失败。
* **精细化海外场景分流**：
  * 内置多场景独立策略组，支持按需指定节点：
    * 🤖 AI 服务
    * 📺 流媒体 / 🌐 海外应用
    * 🍎 Apple / iCloud
    * 🏦 银行服务 / 📈 证券券商 / 💳 支付与跨境金融 / 💰 虚拟货币
  * 内置 `⚡ 最低延迟 [自动]` 测速组，自动过滤订阅中的剩余流量、到期时间等无效信息节点。

---

## 使用方法

### 方式一：搭配 3x-ui 面板生成订阅（推荐）

1. 登录 3x-ui 面板，进入 **面板设置 → 订阅设置 → Clash / Mihomo**。
2. 开启 **启用路由**。
3. 在 **全局路由规则** 中填入本仓库 `rules.yaml` 的 Raw 链接：
   ```text
   [https://raw.githubusercontent.com/hanyang0708/vpnRules/refs/heads/main/rules.yaml](https://raw.githubusercontent.com/hanyang0708/vpnRules/refs/heads/main/rules.yaml)