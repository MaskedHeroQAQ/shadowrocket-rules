# Shadowrocket 分流配置

本文件是 2026-12-08（北京时间）从 3x-ui 当前 Clash/Mihomo 订阅转换的快照。原配置包含 28 条入口规则和 14 个规则集，展开后共 456,134 条有效规则，文件约 17.2 MiB。

1. 在 Shadowrocket 首页添加现有的 3x-ui 节点订阅，保留节点原备注。
2. 登录 GitHub，打开 [shadowrocket.conf](shadowrocket.conf)，下载原始文件。用 iOS「文件」或分享菜单导入 Shadowrocket，在「配置」中选中该文件，并把「全局路由」设为「配置」。
3. 首次连接时确认「代理选择」选中「自动选择」，「WebRTC防护」默认选中 REJECT。

保留原规则顺序、域名直连、指定 VMR Reality、WebRTC 策略、广告规则集和最后的代理兜底。规则集已经内嵌，导入后可离线读取规则本身。Mihomo 的本机进程匹配在 iOS 版仅保留为注释，LAN 使用等价 CIDR 范围，CN GeoIP 使用 Shadowrocket 自己的数据库。DNS、Fake-IP 和嗅探采用 Shadowrocket 的独立设置。节点认证信息由现有节点订阅提供。

## 规则来源

- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)（GPL-3.0）
- [anti-AD](https://github.com/privacy-protection-tools/anti-AD)（MIT，使用 Mihomo 解码原 MRS）
- [独立 WebRTC 规则](https://github.com/MaskedHeroQAQ/clash-rules/blob/main/rulesets/webrtc.yaml)（上游 Niklaus88，MIT）

SHA-256 `dceaf531d664fc7ee175dbeb2664ea88694628143af868bc8d3fa6ecffc1744d`
