# AdGuard Rules Merger V7 — 规则分析报告

> 内容版本 a1f16648d97c | 源：17/17

## 一、概览

| 指标 | 数值 |
|------|------|
| Block 规则 | 1,946,865 |
| Allow 白名单 | 121 |
| 综合去重率 | 23.9% |
| 聚合精简 | 40,087 |
| 冲突消解 | 8 |
| 带 $ 修饰符规则 | 5 |
| 总耗时 | — |

## 二、优化流水线

| 阶段 | 规则数 | 本阶段减少 |
|------|--------|-----------|
| 原始规则（Raw） | 2,558,114 | - |
| 去重后（精确 567,851 / 规范化 3,176 / 正则 0） | 1,987,087 | -571,027 |
| 聚合后（精确 40,085 / 通配符 2 / 升级 0） | 1,947,000 | -40,087 |
| 冲突消解后 | 1,946,986 | -8 |

## 三、规则类型与类别分布

### 规则类型

| 类型 | 数量 |
|------|------|
| domain | 1,946,851 |
| ip | 74 |
| regex | 61 |

### 类别分布（Block）

| 类别 | 数量 |
|------|------|
| malware | 826,288 |
| other | 681,976 |
| ads | 369,809 |
| phishing | 68,238 |
| tracking | 398 |
| mining | 156 |

## 四、按源贡献分析（独占 vs 共享）

> 统计覆盖最终输出规则（含正则规则）。输出覆盖 = 该源参与的最终规则数（独占+共享）；覆盖率 = 输出覆盖/原始规则；独占率 = 独占/输出覆盖。

| 源 | 原始规则 | 输出覆盖 | 覆盖率 | 独占规则 | 与他源共享 | 独占率 |
|------|---------|---------|--------|---------|-----------|--------|
| HaGeZi's Threat Intelligence Feeds | 825,310 | 824,526 | 99.9% | 713,708 | 110,818 | 86.6% |
| HaGeZi's Gambling Blocklist | 695,556 | 695,543 | 100.0% | 680,616 | 14,927 | 97.9% |
| HaGeZi's Ultimate Blocklist | 272,133 | 269,660 | 99.1% | 133,227 | 136,433 | 49.4% |
| Phishing Army | 149,235 | 123,402 | 82.7% | 56,184 | 67,218 | 45.5% |
| CHN: AdRules DNS List | 223,397 | 219,308 | 98.2% | 11,752 | 207,556 | 5.4% |
| CHN: anti-AD | 101,861 | 101,153 | 99.3% | 7,544 | 93,609 | 7.5% |
| AdGuard DNS filter | 201,729 | 199,115 | 98.7% | 4,721 | 194,394 | 2.4% |
| Phishing URL Blocklist (PhishTank and OpenPhish) | 15,990 | 14,837 | 92.8% | 2,096 | 12,741 | 14.1% |
| ShadowWhisperer's Dating List | 1,463 | 1,463 | 100.0% | 1,360 | 103 | 93.0% |
| Malicious URL Blocklist (URLHaus) | 2,452 | 2,347 | 95.7% | 1,027 | 1,320 | 43.8% |
| Stalkerware Indicators List | 929 | 462 | 49.7% | 191 | 271 | 41.3% |
| OISD Blocklist Small | 65,412 | 63,684 | 97.4% | 178 | 63,506 | 0.3% |
| HaGeZi's DNS Rebind Protection | 74 | 74 | 100.0% | 74 | 0 | 100.0% |
| Scam Blocklist by DurableNapkin | 938 | 933 | 99.5% | 4 | 929 | 0.4% |
| NoCoin Filter List | 312 | 269 | 86.2% | 3 | 266 | 1.1% |
| HaGeZi's Windows/Office Tracker Blocklist | 406 | 398 | 98.0% | 1 | 397 | 0.3% |
| AWAvenue Ads Rule | 917 | 745 | 81.2% | 0 | 745 | 0.0% |

## 五、源间重复矩阵（两两重复规则数 + 重复率）

> 每格 `共同规则数 (重复率%)`，重复率 = Jaccard = 共同/并集（对称）；对角线为该源输出覆盖数。颜色：🟥≥80% 🟧50–80% 🟨20–50% 🟩<20%（含 0）

| # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **1** | **824,526** | 🟩 13,666 (0.9%) | 🟩 42,496 (4.0%) | 🟩 6,373 (0.6%) | 🟩 4,874 (0.5%) | 🟩 57,623 (6.5%) | 🟩 4,157 (0.5%) | 🟩 4,192 (0.5%) | 🟩 3,340 (0.4%) | 🟩 797 (0.1%) | 🟩 17 (0.0%) | 🟩 808 (0.1%) | 🟩 2 (0.0%) | 🟩 262 (0.0%) | · | 🟩 112 (0.0%) | · |
| **2** | 🟩 13,666 (0.9%) | **695,543** | 🟩 1,247 (0.1%) | 🟩 374 (0.0%) | 🟩 316 (0.0%) | 🟩 24 (0.0%) | 🟩 131 (0.0%) | 🟩 65 (0.0%) | 🟩 5 (0.0%) | 🟩 2 (0.0%) | · | 🟩 3 (0.0%) | · | · | · | · | · |
| **3** | 🟩 42,496 (4.0%) | 🟩 1,247 (0.1%) | **269,660** | 🟨 84,861 (21.0%) | 🟨 81,144 (20.9%) | 🟩 6,809 (1.8%) | 🟩 61,376 (19.8%) | 🟩 54,808 (19.7%) | 🟩 2,514 (0.9%) | 🟩 954 (0.4%) | 🟩 85 (0.0%) | 🟩 368 (0.1%) | 🟩 715 (0.3%) | 🟩 73 (0.0%) | 🟩 395 (0.1%) | 🟩 134 (0.0%) | · |
| **4** | 🟩 6,373 (0.6%) | 🟩 374 (0.0%) | 🟨 84,861 (21.0%) | **219,308** | 🟥 186,839 (80.7%) | 🟩 46 (0.0%) | 🟨 87,678 (37.7%) | 🟨 60,058 (26.9%) | 🟩 30 (0.0%) | 🟩 8 (0.0%) | 🟩 38 (0.0%) | 🟩 929 (0.4%) | 🟩 554 (0.3%) | 🟩 3 (0.0%) | 🟩 116 (0.1%) | 🟩 80 (0.0%) | · |
| **5** | 🟩 4,874 (0.5%) | 🟩 316 (0.0%) | 🟨 81,144 (20.9%) | 🟥 186,839 (80.7%) | **199,115** | 🟩 25 (0.0%) | 🟨 77,836 (35.0%) | 🟨 59,505 (29.3%) | 🟩 26 (0.0%) | 🟩 5 (0.0%) | 🟩 32 (0.0%) | 🟩 24 (0.0%) | 🟩 247 (0.1%) | 🟩 2 (0.0%) | 🟩 25 (0.0%) | 🟩 37 (0.0%) | · |
| **6** | 🟩 57,623 (6.5%) | 🟩 24 (0.0%) | 🟩 6,809 (1.8%) | 🟩 46 (0.0%) | 🟩 25 (0.0%) | **123,402** | 🟩 11 (0.0%) | 🟩 11 (0.0%) | 🟩 11,918 (9.4%) | 🟩 9 (0.0%) | · | 🟩 7 (0.0%) | · | · | · | · | · |
| **7** | 🟩 4,157 (0.5%) | 🟩 131 (0.0%) | 🟩 61,376 (19.8%) | 🟨 87,678 (37.7%) | 🟨 77,836 (35.0%) | 🟩 11 (0.0%) | **101,153** | 🟨 42,974 (35.3%) | 🟩 25 (0.0%) | 🟩 542 (0.5%) | 🟩 25 (0.0%) | 🟩 9 (0.0%) | 🟩 711 (0.7%) | 🟩 5 (0.0%) | 🟩 69 (0.1%) | 🟩 258 (0.3%) | · |
| **8** | 🟩 4,192 (0.5%) | 🟩 65 (0.0%) | 🟩 54,808 (19.7%) | 🟨 60,058 (26.9%) | 🟨 59,505 (29.3%) | 🟩 11 (0.0%) | 🟨 42,974 (35.3%) | **63,684** | 🟩 13 (0.0%) | 🟩 5 (0.0%) | 🟩 23 (0.0%) | 🟩 13 (0.0%) | 🟩 692 (1.1%) | 🟩 1 (0.0%) | 🟩 26 (0.0%) | 🟩 49 (0.1%) | · |
| **9** | 🟩 3,340 (0.4%) | 🟩 5 (0.0%) | 🟩 2,514 (0.9%) | 🟩 30 (0.0%) | 🟩 26 (0.0%) | 🟩 11,918 (9.4%) | 🟩 25 (0.0%) | 🟩 13 (0.0%) | **14,837** | 🟩 9 (0.1%) | · | 🟩 3 (0.0%) | 🟩 1 (0.0%) | 🟩 1 (0.0%) | · | 🟩 2 (0.0%) | · |
| **10** | 🟩 797 (0.1%) | 🟩 2 (0.0%) | 🟩 954 (0.4%) | 🟩 8 (0.0%) | 🟩 5 (0.0%) | 🟩 9 (0.0%) | 🟩 542 (0.5%) | 🟩 5 (0.0%) | 🟩 9 (0.1%) | **2,347** | · | 🟩 1 (0.0%) | · | 🟩 1 (0.0%) | · | · | · |
| **11** | 🟩 17 (0.0%) | · | 🟩 85 (0.0%) | 🟩 38 (0.0%) | 🟩 32 (0.0%) | · | 🟩 25 (0.0%) | 🟩 23 (0.0%) | · | · | **1,463** | 🟩 2 (0.1%) | · | · | · | · | · |
| **12** | 🟩 808 (0.1%) | 🟩 3 (0.0%) | 🟩 368 (0.1%) | 🟩 929 (0.4%) | 🟩 24 (0.0%) | 🟩 7 (0.0%) | 🟩 9 (0.0%) | 🟩 13 (0.0%) | 🟩 3 (0.0%) | 🟩 1 (0.0%) | 🟩 2 (0.1%) | **933** | · | · | · | 🟩 1 (0.1%) | · |
| **13** | 🟩 2 (0.0%) | · | 🟩 715 (0.3%) | 🟩 554 (0.3%) | 🟩 247 (0.1%) | · | 🟩 711 (0.7%) | 🟩 692 (1.1%) | 🟩 1 (0.0%) | · | · | · | **745** | 🟩 1 (0.1%) | 🟩 6 (0.5%) | · | · |
| **14** | 🟩 262 (0.0%) | · | 🟩 73 (0.0%) | 🟩 3 (0.0%) | 🟩 2 (0.0%) | · | 🟩 5 (0.0%) | 🟩 1 (0.0%) | 🟩 1 (0.0%) | 🟩 1 (0.0%) | · | · | 🟩 1 (0.1%) | **462** | · | · | · |
| **15** | · | · | 🟩 395 (0.1%) | 🟩 116 (0.1%) | 🟩 25 (0.0%) | · | 🟩 69 (0.1%) | 🟩 26 (0.0%) | · | · | · | · | 🟩 6 (0.5%) | · | **398** | · | · |
| **16** | 🟩 112 (0.0%) | · | 🟩 134 (0.0%) | 🟩 80 (0.0%) | 🟩 37 (0.0%) | · | 🟩 258 (0.3%) | 🟩 49 (0.1%) | 🟩 2 (0.0%) | · | · | 🟩 1 (0.1%) | · | · | · | **269** | · |
| **17** | · | · | · | · | · | · | · | · | · | · | · | · | · | · | · | · | **74** |

**源编号对照**（按输出覆盖降序）

| # | 源 | 输出覆盖 |
|---|---|----------|
| 1 | HaGeZi's Threat Intelligence Feeds | 824,526 |
| 2 | HaGeZi's Gambling Blocklist | 695,543 |
| 3 | HaGeZi's Ultimate Blocklist | 269,660 |
| 4 | CHN: AdRules DNS List | 219,308 |
| 5 | AdGuard DNS filter | 199,115 |
| 6 | Phishing Army | 123,402 |
| 7 | CHN: anti-AD | 101,153 |
| 8 | OISD Blocklist Small | 63,684 |
| 9 | Phishing URL Blocklist (PhishTank and OpenPhish) | 14,837 |
| 10 | Malicious URL Blocklist (URLHaus) | 2,347 |
| 11 | ShadowWhisperer's Dating List | 1,463 |
| 12 | Scam Blocklist by DurableNapkin | 933 |
| 13 | AWAvenue Ads Rule | 745 |
| 14 | Stalkerware Indicators List | 462 |
| 15 | HaGeZi's Windows/Office Tracker Blocklist | 398 |
| 16 | NoCoin Filter List | 269 |
| 17 | HaGeZi's DNS Rebind Protection | 74 |

### 源间重复 Top 20（双向覆盖率明细）

> 每对源共同拥有的规则数；覆盖率 = 共同规则数 / 该源输出覆盖数。

| 源 A | 源 B | 共同规则数 | 重复率 | A 覆盖率 | B 覆盖率 |
|------|------|-----------|--------|---------|---------|
| AdGuard DNS filter | CHN: AdRules DNS List | 186,839 | 🟥 80.7% | 93.8% | 85.2% |
| CHN: anti-AD | CHN: AdRules DNS List | 87,678 | 🟨 37.7% | 86.7% | 40.0% |
| CHN: AdRules DNS List | HaGeZi's Ultimate Blocklist | 84,861 | 🟨 21.0% | 38.7% | 31.5% |
| AdGuard DNS filter | HaGeZi's Ultimate Blocklist | 81,144 | 🟨 20.9% | 40.8% | 30.1% |
| AdGuard DNS filter | CHN: anti-AD | 77,836 | 🟨 35.0% | 39.1% | 76.9% |
| CHN: anti-AD | HaGeZi's Ultimate Blocklist | 61,376 | 🟩 19.8% | 60.7% | 22.8% |
| CHN: AdRules DNS List | OISD Blocklist Small | 60,058 | 🟨 26.9% | 27.4% | 94.3% |
| AdGuard DNS filter | OISD Blocklist Small | 59,505 | 🟨 29.3% | 29.9% | 93.4% |
| Phishing Army | HaGeZi's Threat Intelligence Feeds | 57,623 | 🟩 6.5% | 46.7% | 7.0% |
| HaGeZi's Ultimate Blocklist | OISD Blocklist Small | 54,808 | 🟩 19.7% | 20.3% | 86.1% |
| CHN: anti-AD | OISD Blocklist Small | 42,974 | 🟨 35.3% | 42.5% | 67.5% |
| HaGeZi's Threat Intelligence Feeds | HaGeZi's Ultimate Blocklist | 42,496 | 🟩 4.0% | 5.2% | 15.8% |
| HaGeZi's Threat Intelligence Feeds | HaGeZi's Gambling Blocklist | 13,666 | 🟩 0.9% | 1.7% | 2.0% |
| Phishing Army | Phishing URL Blocklist (PhishTank and OpenPhish) | 11,918 | 🟩 9.4% | 9.7% | 80.3% |
| Phishing Army | HaGeZi's Ultimate Blocklist | 6,809 | 🟩 1.8% | 5.5% | 2.5% |
| CHN: AdRules DNS List | HaGeZi's Threat Intelligence Feeds | 6,373 | 🟩 0.6% | 2.9% | 0.8% |
| AdGuard DNS filter | HaGeZi's Threat Intelligence Feeds | 4,874 | 🟩 0.5% | 2.4% | 0.6% |
| HaGeZi's Threat Intelligence Feeds | OISD Blocklist Small | 4,192 | 🟩 0.5% | 0.5% | 6.6% |
| CHN: anti-AD | HaGeZi's Threat Intelligence Feeds | 4,157 | 🟩 0.5% | 4.1% | 0.5% |
| Phishing URL Blocklist (PhishTank and OpenPhish) | HaGeZi's Threat Intelligence Feeds | 3,340 | 🟩 0.4% | 22.5% | 0.4% |

## 六、各源自去重率

> 输出覆盖 = 去重/聚合后该源仍覆盖的规则数（含正则规则）；自去重率 = 1 - 输出覆盖/原始。

| 源 | 原始规则 | 去重后有效 | 自去重率 |
|------|---------|-----------|---------|
| HaGeZi's Threat Intelligence Feeds | 825,310 | 824,526 | 0.1% |
| HaGeZi's Gambling Blocklist | 695,556 | 695,543 | 0.0% |
| HaGeZi's Ultimate Blocklist | 272,133 | 269,660 | 0.9% |
| CHN: AdRules DNS List | 223,397 | 219,308 | 1.8% |
| AdGuard DNS filter | 201,729 | 199,115 | 1.3% |
| Phishing Army | 149,235 | 123,402 | 17.3% |
| CHN: anti-AD | 101,861 | 101,153 | 0.7% |
| OISD Blocklist Small | 65,412 | 63,684 | 2.6% |
| Phishing URL Blocklist (PhishTank and OpenPhish) | 15,990 | 14,837 | 7.2% |
| Malicious URL Blocklist (URLHaus) | 2,452 | 2,347 | 4.3% |
| ShadowWhisperer's Dating List | 1,463 | 1,463 | 0.0% |
| Scam Blocklist by DurableNapkin | 938 | 933 | 0.5% |
| AWAvenue Ads Rule | 917 | 745 | 18.8% |
| Stalkerware Indicators List | 929 | 462 | 50.3% |
| HaGeZi's Windows/Office Tracker Blocklist | 406 | 398 | 2.0% |
| NoCoin Filter List | 312 | 269 | 13.8% |
| HaGeZi's DNS Rebind Protection | 74 | 74 | 0.0% |

## 七、冲突分析（白名单覆盖拦截）

> 被白名单移除的拦截规则；展示双方来源。精确=域名完全匹配，级联=白名单父域覆盖子域。

| 域名 | 被拦规则 | 被拦来源 | 白名单规则 | 白名单来源 | 类型 |
|------|---------|---------|-----------|-----------|------|
| `ad.10010.com` | `||ad.10010.com^` | AWAvenue Ads Rule, OISD Blocklist Small, HaGeZi's Ultimate Blocklist, CHN: AdRules DNS List, CHN: anti-AD | `@@||ad.10010.com^` | AdGuard DNS filter | 精确 |
| `ad.ourgame.com` | `||ad.ourgame.com^` | HaGeZi's Ultimate Blocklist, CHN: AdRules DNS List | `@@||ad.ourgame.com^` | AdGuard DNS filter | 精确 |
| `wpad.www.tendawifi.com` | `||wpad.www.tendawifi.com^` | CHN: AdRules DNS List | `@@||tendawifi.com^` | HaGeZi's DNS Rebind Protection | 级联 |
| `autocomplete.clearbit.com` | `||autocomplete.clearbit.com^` | HaGeZi's Ultimate Blocklist | `@@||autocomplete.clearbit.com^` | CHN: anti-AD | 精确 |
| `settings-win.data.microsoft.com` | `||settings-win.data.microsoft.com^` | HaGeZi's Ultimate Blocklist | `@@||settings-win.data.microsoft.com^` | CHN: anti-AD | 精确 |
| `ads.privacy.qq.com` | `||ads.privacy.qq.com^` | HaGeZi's Ultimate Blocklist | `@@||ads.privacy.qq.com^` | CHN: anti-AD | 精确 |
| `backscatterer.org` | `||backscatterer.org^` | HaGeZi's Ultimate Blocklist | `@@||backscatterer.org^` | HaGeZi's DNS Rebind Protection | 精确 |
| `app.adjust.com` | `||app.adjust.com^` | AdGuard DNS filter | `@@||app.adjust.com^` | CHN: anti-AD | 精确 |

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
| DNS 解析 | NXDOMAIN/私有IP检测 | ✅ 启用 | 免费 | 15 |
| DoH 加密解析 | NextDNS 加密传输，失败回退系统DNS | ✅ 启用 | 免费 | — |
| URLhaus | 恶意软件分发域名 | ✅ 启用 | 免费 | 0 |
| ThreatFox | C2 命令控制域名 | ✅ 启用 | 免费 | 0 |
| RDAP 域名年龄 | 新注册<30天标记 | ✅ 启用 | 免费 | 0 |
| MarketNow 诈骗检测 | 拼写劫持/可疑TLD/未注册 | ✅ 启用 | 免费 | 0 |
| DNSBL 黑名单 | Spamhaus DBL + SURBL | ✅ 启用 | 免费 | 0 |
| VirusTotal | 多引擎厂商信誉 | ⬜ 未启用 | 需API Key | - |
| AI/LLM 分类 | 低置信语义分类 | ⬜ 未启用 | 需API Key | - |
| 内置离线启发式 | 滥用TLD/连字符等（常驻，无开关键） | ✅ 启用 | 免费 | 0 |
| 同形字/拼写劫持 | Cyrillic/Greek 折叠+编辑距离 | ✅ 启用 | 免费·默认开 | 2 |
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
| `ad.cityu.edu.hk` | 🟡 可疑 | 其他 | 0.00 | 解析到私有/回环 IP: ['172.26.255.11', '172.26.255.1', '172.26.255.2', '172.26.255.12'] | CHN: anti-AD |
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
| Block 域名 | `||example.com^` | ✅ 支持 | 核心输出 | 1,946,851 |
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
| fbcdn.net | 9,204 |
| whatsapp.net | 5,600 |
| hl.cn | 3,702 |
| cloudfront.net | 2,487 |
| web.app | 1,938 |
| wixstudio.com | 1,930 |
| firebaseapp.com | 1,870 |
| pages.dev | 1,776 |
| amazonaws.com | 1,523 |
| run.app | 1,267 |
| r2.dev | 1,059 |
| weebly.com | 1,033 |
| vercel.app | 966 |
| edgeone.dev | 818 |
| lovable.app | 761 |
| co.com | 647 |
| workers.dev | 642 |
| googleapis.com | 559 |
| aws-prd.net | 447 |
| blogspot.com | 428 |

## 十二、性能与诊断

| 指标 | 数值 |
|------|------|
| 总耗时 | — |
| 源成功率 | 17/17 |
| 缓存命中 | — |
| 精确去重 | 567,851 |
| 规范化去重 | 3,176 |
| 正则去重 | 0 |
| 质量过滤丢弃 | 37 |
| 模式丢弃 | 1,039 |
| CSS 丢弃 | 0 |
| 本次新增域名 | 0 |
| 本次移除域名 | 0 |
| 平均域名长度 | 17.5 字符 |
| 最短/最长域名 | 2 / 212 字符 |

---
*AdGuard Rules Merger V7 · 自动生成 · 内容版本 a1f16648d97c*
