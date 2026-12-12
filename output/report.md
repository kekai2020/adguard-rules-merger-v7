# AdGuard Rules Merger V7 — 规则分析报告

> 内容版本 88c3dd3445c1 | 源：17/17

## 一、概览

| 指标 | 数值 |
|------|------|
| Block 规则 | 1,958,849 |
| Allow 白名单 | 121 |
| 综合去重率 | 23.8% |
| 聚合精简 | 40,040 |
| 冲突消解 | 8 |
| 带 $ 修饰符规则 | 5 |
| 总耗时 | — |

## 二、优化流水线

| 阶段 | 规则数 | 本阶段减少 |
|------|--------|-----------|
| 原始规则（Raw） | 2,570,876 | - |
| 去重后（精确 569,260 / 规范化 2,592 / 正则 0） | 1,999,024 | -571,852 |
| 聚合后（精确 40,038 / 通配符 2 / 升级 0） | 1,958,984 | -40,040 |
| 冲突消解后 | 1,958,970 | -8 |

## 三、规则类型与类别分布

### 规则类型

| 类型 | 数量 |
|------|------|
| domain | 1,958,835 |
| ip | 74 |
| regex | 61 |

### 类别分布（Block）

| 类别 | 数量 |
|------|------|
| malware | 829,144 |
| other | 688,341 |
| ads | 373,825 |
| phishing | 66,934 |
| tracking | 393 |
| mining | 212 |

## 四、按源贡献分析（独占 vs 共享）

> 统计覆盖最终输出规则（含正则规则）。输出覆盖 = 该源参与的最终规则数（独占+共享）；覆盖率 = 输出覆盖/原始规则；独占率 = 独占/输出覆盖。

| 源 | 原始规则 | 输出覆盖 | 覆盖率 | 独占规则 | 与他源共享 | 独占率 |
|------|---------|---------|--------|---------|-----------|--------|
| HaGeZi's Threat Intelligence Feeds | 828,141 | 827,338 | 99.9% | 716,783 | 110,555 | 86.6% |
| HaGeZi's Gambling Blocklist | 701,698 | 701,685 | 100.0% | 686,979 | 14,706 | 97.9% |
| HaGeZi's Ultimate Blocklist | 272,336 | 269,882 | 99.1% | 135,177 | 134,705 | 50.1% |
| Phishing Army | 150,391 | 124,334 | 82.7% | 55,184 | 69,150 | 44.4% |
| CHN: AdRules DNS List | 224,495 | 220,439 | 98.2% | 11,780 | 208,659 | 5.3% |
| CHN: anti-AD | 102,937 | 102,227 | 99.3% | 7,543 | 94,684 | 7.4% |
| AdGuard DNS filter | 202,888 | 200,307 | 98.7% | 4,783 | 195,524 | 2.4% |
| Phishing URL Blocklist (PhishTank and OpenPhish) | 15,952 | 14,777 | 92.6% | 2,019 | 12,758 | 13.7% |
| ShadowWhisperer's Dating List | 1,463 | 1,463 | 100.0% | 1,362 | 101 | 93.1% |
| Malicious URL Blocklist (URLHaus) | 2,533 | 2,427 | 95.8% | 1,064 | 1,363 | 43.8% |
| OISD Blocklist Small | 64,488 | 63,697 | 98.8% | 202 | 63,495 | 0.3% |
| Stalkerware Indicators List | 929 | 464 | 49.9% | 195 | 269 | 42.0% |
| HaGeZi's DNS Rebind Protection | 74 | 74 | 100.0% | 74 | 0 | 100.0% |
| Scam Blocklist by DurableNapkin | 916 | 911 | 99.5% | 4 | 907 | 0.4% |
| NoCoin Filter List | 312 | 269 | 86.2% | 3 | 266 | 1.1% |
| HaGeZi's Windows/Office Tracker Blocklist | 406 | 393 | 96.8% | 2 | 391 | 0.5% |
| AWAvenue Ads Rule | 917 | 745 | 81.2% | 0 | 745 | 0.0% |

## 五、源间重复矩阵（两两重复规则数 + 重复率）

> 每格 `共同规则数 (重复率%)`，重复率 = Jaccard = 共同/并集（对称）；对角线为该源输出覆盖数。颜色：🟥≥80% 🟧50–80% 🟨20–50% 🟩<20%（含 0）

| # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **1** | **827,338** | 🟩 13,286 (0.9%) | 🟩 40,494 (3.8%) | 🟩 5,808 (0.6%) | 🟩 4,396 (0.4%) | 🟩 59,754 (6.7%) | 🟩 3,790 (0.4%) | 🟩 3,798 (0.4%) | 🟩 3,580 (0.4%) | 🟩 837 (0.1%) | 🟩 13 (0.0%) | 🟩 810 (0.1%) | 🟩 1 (0.0%) | 🟩 259 (0.0%) | · | 🟩 55 (0.0%) | · |
| **2** | 🟩 13,286 (0.9%) | **701,685** | 🟩 1,352 (0.1%) | 🟩 373 (0.0%) | 🟩 313 (0.0%) | 🟩 26 (0.0%) | 🟩 129 (0.0%) | 🟩 63 (0.0%) | 🟩 5 (0.0%) | 🟩 2 (0.0%) | · | 🟩 3 (0.0%) | · | · | · | · | · |
| **3** | 🟩 40,494 (3.8%) | 🟩 1,352 (0.1%) | **269,882** | 🟨 84,368 (20.8%) | 🟨 80,662 (20.7%) | 🟩 6,821 (1.8%) | 🟨 62,221 (20.1%) | 🟨 55,830 (20.1%) | 🟩 2,499 (0.9%) | 🟩 954 (0.4%) | 🟩 85 (0.0%) | 🟩 364 (0.1%) | 🟩 715 (0.3%) | 🟩 72 (0.0%) | 🟩 389 (0.1%) | 🟩 134 (0.0%) | · |
| **4** | 🟩 5,808 (0.6%) | 🟩 373 (0.0%) | 🟨 84,368 (20.8%) | **220,439** | 🟥 187,974 (80.8%) | 🟩 44 (0.0%) | 🟨 88,750 (37.9%) | 🟨 59,954 (26.7%) | 🟩 30 (0.0%) | 🟩 8 (0.0%) | 🟩 38 (0.0%) | 🟩 907 (0.4%) | 🟩 554 (0.3%) | 🟩 3 (0.0%) | 🟩 116 (0.1%) | 🟩 80 (0.0%) | · |
| **5** | 🟩 4,396 (0.4%) | 🟩 313 (0.0%) | 🟨 80,662 (20.7%) | 🟥 187,974 (80.8%) | **200,307** | 🟩 25 (0.0%) | 🟨 78,903 (35.3%) | 🟨 59,405 (29.0%) | 🟩 26 (0.0%) | 🟩 5 (0.0%) | 🟩 32 (0.0%) | 🟩 24 (0.0%) | 🟩 247 (0.1%) | 🟩 2 (0.0%) | 🟩 25 (0.0%) | 🟩 37 (0.0%) | · |
| **6** | 🟩 59,754 (6.7%) | 🟩 26 (0.0%) | 🟩 6,821 (1.8%) | 🟩 44 (0.0%) | 🟩 25 (0.0%) | **124,334** | 🟩 12 (0.0%) | 🟩 13 (0.0%) | 🟩 11,922 (9.4%) | 🟩 9 (0.0%) | · | 🟩 7 (0.0%) | · | · | · | · | · |
| **7** | 🟩 3,790 (0.4%) | 🟩 129 (0.0%) | 🟨 62,221 (20.1%) | 🟨 88,750 (37.9%) | 🟨 78,903 (35.3%) | 🟩 12 (0.0%) | **102,227** | 🟨 42,784 (34.7%) | 🟩 26 (0.0%) | 🟩 549 (0.5%) | 🟩 25 (0.0%) | 🟩 10 (0.0%) | 🟩 711 (0.7%) | 🟩 5 (0.0%) | 🟩 69 (0.1%) | 🟩 258 (0.3%) | · |
| **8** | 🟩 3,798 (0.4%) | 🟩 63 (0.0%) | 🟨 55,830 (20.1%) | 🟨 59,954 (26.7%) | 🟨 59,405 (29.0%) | 🟩 13 (0.0%) | 🟨 42,784 (34.7%) | **63,697** | 🟩 15 (0.0%) | 🟩 5 (0.0%) | 🟩 23 (0.0%) | 🟩 13 (0.0%) | 🟩 691 (1.1%) | 🟩 1 (0.0%) | 🟩 27 (0.0%) | 🟩 51 (0.1%) | · |
| **9** | 🟩 3,580 (0.4%) | 🟩 5 (0.0%) | 🟩 2,499 (0.9%) | 🟩 30 (0.0%) | 🟩 26 (0.0%) | 🟩 11,922 (9.4%) | 🟩 26 (0.0%) | 🟩 15 (0.0%) | **14,777** | 🟩 9 (0.1%) | · | 🟩 3 (0.0%) | 🟩 1 (0.0%) | 🟩 1 (0.0%) | · | 🟩 2 (0.0%) | · |
| **10** | 🟩 837 (0.1%) | 🟩 2 (0.0%) | 🟩 954 (0.4%) | 🟩 8 (0.0%) | 🟩 5 (0.0%) | 🟩 9 (0.0%) | 🟩 549 (0.5%) | 🟩 5 (0.0%) | 🟩 9 (0.1%) | **2,427** | · | 🟩 1 (0.0%) | · | 🟩 1 (0.0%) | · | · | · |
| **11** | 🟩 13 (0.0%) | · | 🟩 85 (0.0%) | 🟩 38 (0.0%) | 🟩 32 (0.0%) | · | 🟩 25 (0.0%) | 🟩 23 (0.0%) | · | · | **1,463** | 🟩 2 (0.1%) | · | · | · | · | · |
| **12** | 🟩 810 (0.1%) | 🟩 3 (0.0%) | 🟩 364 (0.1%) | 🟩 907 (0.4%) | 🟩 24 (0.0%) | 🟩 7 (0.0%) | 🟩 10 (0.0%) | 🟩 13 (0.0%) | 🟩 3 (0.0%) | 🟩 1 (0.0%) | 🟩 2 (0.1%) | **911** | · | · | · | 🟩 1 (0.1%) | · |
| **13** | 🟩 1 (0.0%) | · | 🟩 715 (0.3%) | 🟩 554 (0.3%) | 🟩 247 (0.1%) | · | 🟩 711 (0.7%) | 🟩 691 (1.1%) | 🟩 1 (0.0%) | · | · | · | **745** | 🟩 1 (0.1%) | 🟩 6 (0.5%) | · | · |
| **14** | 🟩 259 (0.0%) | · | 🟩 72 (0.0%) | 🟩 3 (0.0%) | 🟩 2 (0.0%) | · | 🟩 5 (0.0%) | 🟩 1 (0.0%) | 🟩 1 (0.0%) | 🟩 1 (0.0%) | · | · | 🟩 1 (0.1%) | **464** | · | · | · |
| **15** | · | · | 🟩 389 (0.1%) | 🟩 116 (0.1%) | 🟩 25 (0.0%) | · | 🟩 69 (0.1%) | 🟩 27 (0.0%) | · | · | · | · | 🟩 6 (0.5%) | · | **393** | · | · |
| **16** | 🟩 55 (0.0%) | · | 🟩 134 (0.0%) | 🟩 80 (0.0%) | 🟩 37 (0.0%) | · | 🟩 258 (0.3%) | 🟩 51 (0.1%) | 🟩 2 (0.0%) | · | · | 🟩 1 (0.1%) | · | · | · | **269** | · |
| **17** | · | · | · | · | · | · | · | · | · | · | · | · | · | · | · | · | **74** |

**源编号对照**（按输出覆盖降序）

| # | 源 | 输出覆盖 |
|---|---|----------|
| 1 | HaGeZi's Threat Intelligence Feeds | 827,338 |
| 2 | HaGeZi's Gambling Blocklist | 701,685 |
| 3 | HaGeZi's Ultimate Blocklist | 269,882 |
| 4 | CHN: AdRules DNS List | 220,439 |
| 5 | AdGuard DNS filter | 200,307 |
| 6 | Phishing Army | 124,334 |
| 7 | CHN: anti-AD | 102,227 |
| 8 | OISD Blocklist Small | 63,697 |
| 9 | Phishing URL Blocklist (PhishTank and OpenPhish) | 14,777 |
| 10 | Malicious URL Blocklist (URLHaus) | 2,427 |
| 11 | ShadowWhisperer's Dating List | 1,463 |
| 12 | Scam Blocklist by DurableNapkin | 911 |
| 13 | AWAvenue Ads Rule | 745 |
| 14 | Stalkerware Indicators List | 464 |
| 15 | HaGeZi's Windows/Office Tracker Blocklist | 393 |
| 16 | NoCoin Filter List | 269 |
| 17 | HaGeZi's DNS Rebind Protection | 74 |

### 源间重复 Top 20（双向覆盖率明细）

> 每对源共同拥有的规则数；覆盖率 = 共同规则数 / 该源输出覆盖数。

| 源 A | 源 B | 共同规则数 | 重复率 | A 覆盖率 | B 覆盖率 |
|------|------|-----------|--------|---------|---------|
| AdGuard DNS filter | CHN: AdRules DNS List | 187,974 | 🟥 80.8% | 93.8% | 85.3% |
| CHN: anti-AD | CHN: AdRules DNS List | 88,750 | 🟨 37.9% | 86.8% | 40.3% |
| CHN: AdRules DNS List | HaGeZi's Ultimate Blocklist | 84,368 | 🟨 20.8% | 38.3% | 31.3% |
| AdGuard DNS filter | HaGeZi's Ultimate Blocklist | 80,662 | 🟨 20.7% | 40.3% | 29.9% |
| AdGuard DNS filter | CHN: anti-AD | 78,903 | 🟨 35.3% | 39.4% | 77.2% |
| CHN: anti-AD | HaGeZi's Ultimate Blocklist | 62,221 | 🟨 20.1% | 60.9% | 23.1% |
| CHN: AdRules DNS List | OISD Blocklist Small | 59,954 | 🟨 26.7% | 27.2% | 94.1% |
| Phishing Army | HaGeZi's Threat Intelligence Feeds | 59,754 | 🟩 6.7% | 48.1% | 7.2% |
| AdGuard DNS filter | OISD Blocklist Small | 59,405 | 🟨 29.0% | 29.7% | 93.3% |
| HaGeZi's Ultimate Blocklist | OISD Blocklist Small | 55,830 | 🟨 20.1% | 20.7% | 87.6% |
| CHN: anti-AD | OISD Blocklist Small | 42,784 | 🟨 34.7% | 41.9% | 67.2% |
| HaGeZi's Threat Intelligence Feeds | HaGeZi's Ultimate Blocklist | 40,494 | 🟩 3.8% | 4.9% | 15.0% |
| HaGeZi's Threat Intelligence Feeds | HaGeZi's Gambling Blocklist | 13,286 | 🟩 0.9% | 1.6% | 1.9% |
| Phishing Army | Phishing URL Blocklist (PhishTank and OpenPhish) | 11,922 | 🟩 9.4% | 9.6% | 80.7% |
| Phishing Army | HaGeZi's Ultimate Blocklist | 6,821 | 🟩 1.8% | 5.5% | 2.5% |
| CHN: AdRules DNS List | HaGeZi's Threat Intelligence Feeds | 5,808 | 🟩 0.6% | 2.6% | 0.7% |
| AdGuard DNS filter | HaGeZi's Threat Intelligence Feeds | 4,396 | 🟩 0.4% | 2.2% | 0.5% |
| HaGeZi's Threat Intelligence Feeds | OISD Blocklist Small | 3,798 | 🟩 0.4% | 0.5% | 6.0% |
| CHN: anti-AD | HaGeZi's Threat Intelligence Feeds | 3,790 | 🟩 0.4% | 3.7% | 0.5% |
| Phishing URL Blocklist (PhishTank and OpenPhish) | HaGeZi's Threat Intelligence Feeds | 3,580 | 🟩 0.4% | 24.2% | 0.4% |

## 六、各源自去重率

> 输出覆盖 = 去重/聚合后该源仍覆盖的规则数（含正则规则）；自去重率 = 1 - 输出覆盖/原始。

| 源 | 原始规则 | 去重后有效 | 自去重率 |
|------|---------|-----------|---------|
| HaGeZi's Threat Intelligence Feeds | 828,141 | 827,338 | 0.1% |
| HaGeZi's Gambling Blocklist | 701,698 | 701,685 | 0.0% |
| HaGeZi's Ultimate Blocklist | 272,336 | 269,882 | 0.9% |
| CHN: AdRules DNS List | 224,495 | 220,439 | 1.8% |
| AdGuard DNS filter | 202,888 | 200,307 | 1.3% |
| Phishing Army | 150,391 | 124,334 | 17.3% |
| CHN: anti-AD | 102,937 | 102,227 | 0.7% |
| OISD Blocklist Small | 64,488 | 63,697 | 1.2% |
| Phishing URL Blocklist (PhishTank and OpenPhish) | 15,952 | 14,777 | 7.4% |
| Malicious URL Blocklist (URLHaus) | 2,533 | 2,427 | 4.2% |
| ShadowWhisperer's Dating List | 1,463 | 1,463 | 0.0% |
| Scam Blocklist by DurableNapkin | 916 | 911 | 0.5% |
| AWAvenue Ads Rule | 917 | 745 | 18.8% |
| Stalkerware Indicators List | 929 | 464 | 50.1% |
| HaGeZi's Windows/Office Tracker Blocklist | 406 | 393 | 3.2% |
| NoCoin Filter List | 312 | 269 | 13.8% |
| HaGeZi's DNS Rebind Protection | 74 | 74 | 0.0% |

## 七、冲突分析（白名单覆盖拦截）

> 被白名单移除的拦截规则；展示双方来源。精确=域名完全匹配，级联=白名单父域覆盖子域。

| 域名 | 被拦规则 | 被拦来源 | 白名单规则 | 白名单来源 | 类型 |
|------|---------|---------|-----------|-----------|------|
| `app.adjust.com` | `||app.adjust.com^` | AdGuard DNS filter | `@@||app.adjust.com^` | CHN: anti-AD | 精确 |
| `autocomplete.clearbit.com` | `||autocomplete.clearbit.com^` | HaGeZi's Ultimate Blocklist | `@@||autocomplete.clearbit.com^` | CHN: anti-AD | 精确 |
| `settings-win.data.microsoft.com` | `||settings-win.data.microsoft.com^` | HaGeZi's Ultimate Blocklist | `@@||settings-win.data.microsoft.com^` | CHN: anti-AD | 精确 |
| `ad.ourgame.com` | `||ad.ourgame.com^` | HaGeZi's Ultimate Blocklist, CHN: AdRules DNS List | `@@||ad.ourgame.com^` | AdGuard DNS filter | 精确 |
| `ads.privacy.qq.com` | `||ads.privacy.qq.com^` | HaGeZi's Ultimate Blocklist | `@@||ads.privacy.qq.com^` | CHN: anti-AD | 精确 |
| `backscatterer.org` | `||backscatterer.org^` | HaGeZi's Ultimate Blocklist | `@@||backscatterer.org^` | HaGeZi's DNS Rebind Protection | 精确 |
| `ad.10010.com` | `||ad.10010.com^` | AWAvenue Ads Rule, OISD Blocklist Small, CHN: anti-AD, HaGeZi's Ultimate Blocklist, CHN: AdRules DNS List | `@@||ad.10010.com^` | AdGuard DNS filter | 精确 |
| `wpad.www.tendawifi.com` | `||wpad.www.tendawifi.com^` | CHN: AdRules DNS List | `@@||tendawifi.com^` | HaGeZi's DNS Rebind Protection | 级联 |

## 八、$ 修饰符分布

> 保留 `$` 修饰符（important / badfilter 等），这些列表是 AdGuard Home 语法适配的，修饰符有 DNS 层语义。

| 修饰符 | 规则数 | 占比 |
|--------|--------|------|
| `$important` | 5 | 100.0% |

## 九、白名单威胁情报审计

> 多层防御体系：本地 DNS/DoH、离线启发式、同形字检测 + 免费威胁情报（URLhaus/ThreatFox/RDAP/诈骗检测/DNSBL）+ 可选在线情报（VirusTotal/AI/GSB/PhishTank/urlscan/CT）。🔴 恶意建议移除此白名单；🟡 可疑需人工确认；🟢 安全可放心放行。需在配置中启用 `whitelist_audit.enabled`。

- 🔴 恶意：0
- 🟡 可疑：17
- 🟢 安全：100
- ⚪ 未知：3

### 防御层概览

| 层级 | 检测内容 | 状态 | 成本 | 命中数 |
|------|---------|------|------|--------|
| DNS 解析 | NXDOMAIN/私有IP检测 | ✅ 启用 | 免费 | 0 |
| DoH 加密解析 | NextDNS 加密传输，失败回退系统DNS | ✅ 启用 | 免费 | — |
| URLhaus | 恶意软件分发域名 | ✅ 启用 | 免费 | 0 |
| ThreatFox | C2 命令控制域名 | ✅ 启用 | 免费 | 0 |
| RDAP 域名年龄 | 新注册<30天标记 | ✅ 启用 | 免费 | 0 |
| MarketNow 诈骗检测 | 拼写劫持/可疑TLD/未注册 | ✅ 启用 | 免费 | 0 |
| DNSBL 黑名单 | Spamhaus DBL + SURBL | ✅ 启用 | 免费 | 0 |
| VirusTotal | 多引擎厂商信誉 | ⬜ 未启用 | 需API Key | - |
| AI/LLM 分类 | 低置信语义分类 | ⬜ 未启用 | 需API Key | - |
| 内置离线启发式 | 滥用TLD/连字符等（常驻，无开关键） | ✅ 启用 | 免费 | 0 |
| 同形字/拼写劫持 | Cyrillic/Greek 折叠+编辑距离 | ✅ 启用 | 免费·默认开 | 0 |
| MX/SPF 缺失线索 | 需 DNS，默认关 | ⬜ 未启用 | 可选 | - |
| Google Safe Browsing | 在线情报 | ⬜ 未启用 | 需API Key | - |
| PhishTank | 钓鱼库 | ⬜ 未启用 | 需API Key | - |
| urlscan 沙箱 | 可疑页面扫描 | ⬜ 未启用 | 需API Key(可选) | - |
| 证书透明度 CT | 接口预留，默认关 | ⬜ 未启用 | 可选 | — |

### 白名单域名类别分布

| 类别 | 数量 | 占比 |
|------|------|------|
| 广告/营销 | 3 | 2.5% |
| 分析/追踪 | 3 | 2.5% |
| CDN/基础设施 | 1 | 0.8% |
| 微软/Windows 遥测 | 10 | 8.3% |
| 社交/分享 | 3 | 2.5% |
| 电商/支付 | 3 | 2.5% |
| 隐私/安全 | 7 | 5.8% |
| 其他 | 90 | 75.0% |

### 分类置信度分布

> 高置信度=注册域名精确匹配(PSL)，可直接信任；中置信度=子域名前缀匹配，建议人工确认；低置信度=无法分类，需外部API或人工判断。

| 置信度等级 | 数量 | 占比 |
|-----------|------|------|
| 高置信度 (注册域名匹配) | 26 | 21.7% |
| 中置信度 (子域名前缀) | 4 | 3.3% |
| 低置信度 (无法分类) | 90 | 75.0% |

| 域名 | 评级 | 类别 | 置信度 | 原因 | 来源 |
|------|------|------|--------|------|------|
| `ad.cityu.edu.hk` | 🟡 可疑 | 其他 | 0.00 | 解析到私有/回环 IP: ['172.26.255.12', '172.26.255.11', '172.26.255.1', '172.26.255.2'] | CHN: anti-AD |
| `avqs.mcafee.com` | 🟡 可疑 | 隐私/安全 | 0.90 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `avts.mcafee.com` | 🟡 可疑 | 隐私/安全 | 0.90 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `counter-strike.net` | 🟡 可疑 | 其他 | 0.00 | 拼写劫持仿冒品牌 stripe（编辑距离 1） | CHN: anti-AD |
| `dishy.starlink.com` | 🟡 可疑 | 其他 | 0.00 | 解析到私有/回环 IP: ['192.168.100.1'] | HaGeZi's DNS Rebind Protection |
| `edge-enterprise.activity.windows.com` | 🟡 可疑 | 微软/Windows 遥测 | 0.90 | 解析到私有/回环 IP: ['127.0.0.1'] | CHN: anti-AD |
| `edge.activity.windows.com` | 🟡 可疑 | 微软/Windows 遥测 | 0.90 | 解析到私有/回环 IP: ['127.0.0.1'] | CHN: anti-AD |
| `fritz.nas` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `fritz.powerline` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `fritz.repeater` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `fritz.smartgateway` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `mail.abusix.zone` | 🟡 可疑 | 其他 | 0.00 | 拼写劫持仿冒品牌 gmail（编辑距离 1） | HaGeZi's DNS Rebind Protection |
| `meizu.coapi.moji.com` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | CHN: anti-AD |
| `msirouter.login` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `plex.direct` | 🟡 可疑 | 其他 | 0.00 | 解析到私有/回环 IP: ['0.0.0.0'] | HaGeZi's DNS Rebind Protection |
| `router.asus.com` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `speedport.ip` | 🟡 可疑 | 其他 | 0.00 | DNS NXDOMAIN（域名已过期，白名单可能无效） | HaGeZi's DNS Rebind Protection |
| `mwlogin.net` | ⚪ 未知 | 其他 | 0.00 | DNS 查询失败 (timeout)，但威胁情报无命中 | HaGeZi's DNS Rebind Protection |
| `tplinkdeco.net` | ⚪ 未知 | 其他 | 0.00 | DNS 查询失败 (timeout)，但威胁情报无命中 | HaGeZi's DNS Rebind Protection |
| `tplinklogin.net` | ⚪ 未知 | 其他 | 0.00 | DNS 查询失败 (timeout)，但威胁情报无命中 | HaGeZi's DNS Rebind Protection |
| `3gppnetwork.org` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `acer-connect.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `ad-block.dns.adguard.com` | 🟢 安全 | 隐私/安全 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ad-gone.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ad-putting.gw.zt-express.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ad.10010.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `ad.abchina.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `ad.azure.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ad.kazakinfo.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `ad.ourgame.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `ad.siemens.com.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `adcdn.pingan.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `ads.finance` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ads.privacy.qq.com` | 🟢 安全 | 社交/分享 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ads.taboola.com` | 🟢 安全 | 广告/营销 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `advert.kf5.com` | 🟢 安全 | 广告/营销 | 0.60 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `advertisement.taobao.com` | 🟢 安全 | 电商/支付 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `analysis.chess.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `analysis.windows.net` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `api.ads.tvb.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `api.huangye.miui.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `app-advertise.zhihuishu.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `app.adjust.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `app.powerbi.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `asusrouter.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `autocomplete.clearbit.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `b.barracudacentral.org` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `backscatterer.org` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `baozhang.baidu.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `bl.blocklist.de` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `bl.spamcop.net` | 🟢 安全 | 隐私/安全 | 0.90 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `buyad.bi-xenon.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `captcha.su.baidu.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `center-h5api.m.taobao.com` | 🟢 安全 | 电商/支付 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `chart-embed.service.newrelic.com` | 🟢 安全 | 分析/追踪 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `cudy.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `direct.quickconnect.to` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `dns.msftncsi.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `dnsbl.dronebl.org` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `dnswl.org` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `dq.spamhaus.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `dxcloud.episerver.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `fritz.box` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `ftp.bmp.ovh` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `future.biz.weibo.com` | 🟢 安全 | 社交/分享 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `hash.cymru.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `homeylocal.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `hostkarma.junkemailfilter.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `img.ads.tvb.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | AdGuard DNS filter |
| `insideruser.microsoft.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `ipv4only.arpa` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `log.mmstat.com` | 🟢 安全 | CDN/基础设施 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `mailspike.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `mijnmodem.kpn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `miwifi.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `msftconnecttest.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `my.meraki.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `myunraid.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `news-app.abumedia.yql.yahoo.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `nokiawifi.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `nordspam.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `orbilogin.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `orbilogin.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `passport.bobo.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `psbl.surriel.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `routerlogin.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `routerlogin.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `s.mvconf.f.360.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `sdkapi.sms.mob.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `settings-win.data.microsoft.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `skyapi.onedrive.live.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `skydrivesync.policies.live.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `sophosxl.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `spameatingmonkey.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `spamhaus.org` | 🟢 安全 | 隐私/安全 | 0.90 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `spamrats.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `stat.jseea.cn` | 🟢 安全 | 分析/追踪 | 0.60 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `stats.gov.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `stats.uptimerobot.com` | 🟢 安全 | 分析/追踪 | 0.60 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `storage.live.com` | 🟢 安全 | 微软/Windows 遥测 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `surbl.org` | 🟢 安全 | 隐私/安全 | 0.90 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tendawifi.com` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tj.gov.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `tongji.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `tongji.edu.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `tor.dan.me.uk` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `torexit.dan.me.uk` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tplinkap.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tplinkmodem.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tplinkplc.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tplinkrepeater.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tplinkwifi.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tplogin.cn` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `tracker.eu.org` | 🟢 安全 | 广告/营销 | 0.60 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `tube.e.kuaishou.com` | 🟢 安全 | 社交/分享 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `uceprotect.net` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `uland.taobao.com` | 🟢 安全 | 电商/支付 | 0.90 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `uribl.com` | 🟢 安全 | 隐私/安全 | 0.90 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |
| `widget.intercom.io` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | CHN: anti-AD |
| `zyxel.box` | 🟢 安全 | 其他 | 0.00 | DNS 正常解析，无威胁情报标记 | HaGeZi's DNS Rebind Protection |

## 十、规则语法支持度

| 规则类型 | 语法示例 | 状态 | 处理方式 | 数量 |
|---------|---------|------|---------|------|
| Block 域名 | `||example.com^` | ✅ 支持 | 核心输出 | 1,958,835 |
| 通配符 | `||*.example.com^` | ✅ 支持 | 聚合覆盖子域 | 0 |
| Allow 白名单 | `@@||example.com^` | ✅ 支持 | 分离到 whitelist.txt | 121 |
| 正则 | `/ads.*/` | ✅ 保留 | 原样保留 | 61 |
| IP 规则 | `||8.8.8.8^` | ✅ 支持 | 按域名字符串处理 | 74 |
| Hosts | `0.0.0.0 example.com` | ✅ 支持 | 转换为 `||domain^` | - |
| $ 修饰符 | `||x.com^$important` | ✅ 保留 | 保留修饰符，纳入去重键，跳过聚合，$important 抗白名单 | 5 |
| CSS/JS | `##.ad` | ❌ 丢弃 | DNS 层不支持 | 0 |

## 十一、域名后缀 Top 20

| 后缀 | 规则数 |
|------|--------|
| fbcdn.net | 9,189 |
| whatsapp.net | 5,595 |
| hl.cn | 3,724 |
| cloudfront.net | 2,468 |
| web.app | 1,929 |
| wixstudio.com | 1,912 |
| pages.dev | 1,881 |
| firebaseapp.com | 1,865 |
| amazonaws.com | 1,517 |
| run.app | 1,260 |
| r2.dev | 1,037 |
| weebly.com | 997 |
| vercel.app | 987 |
| lovable.app | 761 |
| edgeone.dev | 667 |
| co.com | 644 |
| workers.dev | 624 |
| googleapis.com | 559 |
| blogspot.com | 455 |
| aws-prd.net | 448 |

## 十二、性能与诊断

| 指标 | 数值 |
|------|------|
| 总耗时 | — |
| 源成功率 | 17/17 |
| 缓存命中 | — |
| 精确去重 | 569,260 |
| 规范化去重 | 2,592 |
| 正则去重 | 0 |
| 质量过滤丢弃 | 37 |
| 模式丢弃 | 1,041 |
| CSS 丢弃 | 0 |
| 本次新增域名 | 0 |
| 本次移除域名 | 0 |
| 平均域名长度 | 17.5 字符 |
| 最短/最长域名 | 2 / 212 字符 |

---
*AdGuard Rules Merger V7 · 自动生成 · 内容版本 88c3dd3445c1*
