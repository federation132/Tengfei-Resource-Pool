# 腾飞计划 · 公共资源目录

这是腾飞计划使用的公开只读资源发布端。应用只从 `main` 分支读取经过签名验证的目录与文件；本仓库不发布 APK，不保存应用签名密钥或用户数据。

## 目录 1：应用市场 `market/`

- `market/index.json` 与 `market/index.json.sig`：目录版本 **6**、`schemaVersion: 2`，生成于 `2027-01-01T07:02:21.000Z`。签名是目录原始字节的分离式 ECDSA P-256 / SHA-256 签名（DER 后 Base64）；应用固定信任的公钥验签后读取签名内的应用名称、分类、发布日期、更新说明与历史版本。
- 当前目录列出 **10 款应用、11 个不可变版本归档**：原有 `dictionary`、`capsule`、`pickup`、`library`、`buildings`、`hours`、`countdown`、`weather`、`todo` 各 1.0.0，另保留 `pickup` 1.0.0 并提供 1.1.0 更新（新增复制驿站编号），以及全新应用 `breathe`「呼吸节拍」1.0.0（三种节奏、暂停继续、本地提示）。所有包均声明 `tengfei-android-dex-v1`，包含实际可执行 DEX；不是任意第三方 APK 商店，也不是运行远程 Kotlin 源码。
- `market/packages/<id>/<id>-<versionName>.tfplugin` 为各版本的归档容器，精确字节数、SHA-256、入口与新版的发布日期/更新说明都以 `schemaVersion: 2` 的已签名目录为准。历史版本文件继续留在原路径，永久可下载；当前目录旧 `course`/`qbank` 遗留文件不列出。客户端不得把未签名文件、目录未列出的旧文件或历史版冒充最新版。
- 目录摘要与验签为兼容旧目录继续支持 schema 1；当前发布端只写 schema 2。新增应用无需更新宿主，由已验签的 DEX 经受控加载器运行。

## 目录 2：可选字体与主题 `extras/`

- `extras/index.json` 与 `extras/index.json.sig`：目录版本 **1**，生成于 `2026-12-28T22:55:00+08:00`，原始 `index.json` 为 1,515 字节，SHA-256 `86aa9cf1a2a10d3cc959be64a70d4f345e2b82cd22519e0508b3f8e062f4d3fa`。
- 客户端固定读取 `extras/index.json` 与 `extras/index.json.sig`，先验签再解析；不采用目录自带的密钥、不执行配方中的远程代码，并拒绝降级。

| id | 类型 | 文件 | 大小（字节） | SHA-256 |
| --- | --- | --- | ---: | --- |
| `font_misans` | 字体 | `extras/fonts/misans-vf.ttf` | 20,093,424 | `0ddef90648998900175cfdca9a6f087a2544c182f130b0ad4f7e94a03a115e79` |
| `theme_md3e` | 主题配方 | `extras/themes/md3e.json` | 7,531 | `ccbe899d5306124379d285a5f6415b7c1972a6f36d39a1703075493a25ed4bf1` |
| `theme_glass` | 主题配方 | `extras/themes/glass.json` | 1,766 | `9909b881ea7db4303a898e443d0cc33aad8fefd9ac8fb45fadca0ee0bb104aa1` |

- `font_misans` 是官方 MiSans 发布包中的 `MiSans/可变字体/MiSansVF.ttf` 原始字节，仅改变发布路径；它是带有 `wght` 150–700 的真实可变字体。字体权利与使用条款以官方发布说明为准。
- `theme_md3e`（MD3E 表现力）是纯数据配方：主题色角色参数、15 级字阶、圆角阶梯与动效参数。`theme_glass`（液态玻璃）是纯数据材质配方：明暗配色、圆角、动效、背景混合与模糊/高光/投影数值。两者不包含可执行代码或原生库。
- 应用默认不携带这些可选包。下载到本机后需由用户手动选择启用；可在设置中移除，活动主题或字体缺失时回退原生经典主题或系统字体。

## 信任根与完整性

应用市场与可选资源共用同一发布者身份。应用固定信任的 SPKI 公钥（Base64）为：

```text
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAETWiWiBUn4J1+fNwfMMWMyKZb/gpGeFS5G/ka8NrtuV1uZxoG5OpiZUftM2bJzMzDEkcTKWChGky58cx8SWkPqA==
```

- 公开证书位于 `market/market-signing-certificate.pem`，证书 SHA-256 指纹为 `cc6e379833ebe3df79889059fe7b77b2c2569561191567b40b1606108d138901`。应用校验固定公钥，不依赖系统 CA、仓库内替换证书或在线密钥。
- 客户端对每个下载文件核对签名目录声明的精确大小与 SHA-256；主题还需通过结构/数值范围/固定 id 校验，字体只从固定目录条目映射到本机文件。大小、摘要、版本或标识不匹配即拒绝。
- 若未来轮换发布密钥，必须先通过新版本应用内置新的固定公钥，再迁移签名目录；不要通过 Issue 或仓库文件提交私钥。

## 发布与边界

- 仅发布者可以更新签名目录与文件；私钥保存在发布环境之外，不提交、不复制进仓库、不通过聊天发送。
- 下载地址示例：`https://raw.githubusercontent.com/federation132/Tengfei-Resource-Pool/main/extras/index.json`、`…/extras/index.json.sig`；文件路径与大小、摘要均以签名目录为准。
- 这些文件不含用户数据、账号或遥测。仓库内容经签名与校验仅证明发布来源与完整性，不等同于所有设备上的下载、渲染或字体回退已验收；实际验证记录见应用项目的 `tools/verification/`。
