# 腾飞计划 · 应用市场公共资源目录

这是腾飞计划应用市场的只读发布端。应用从 `main` 分支读取签名的目录与原生功能资源包；这里不发布 APK，不存放应用签名私钥，也不托管可执行第三方代码。

## 当前发布（目录版本 1）

- 生成时间：`2026-12-19T11:28:54.682Z`（UTC）。
- `market/index.json`：2635 字节的 UTF-8 JSON。列出 9 个可移除或按需获取的官方原生应用，每项包含 id、versionCode、versionName、runtime、文件名、字节数与 SHA-256。
- `market/index.json.sig`：对 `index.json` **原始字节**的分离式 ECDSA P-256 / SHA-256 签名（`SHA256withECDSA`，DER 编码后 Base64）。
- `market/market-signing-certificate.pem`：发布端自签 X.509 公钥证书。它是公开分发材料，不是私人密钥。
- `market/packages/<id>/<id>-<versionName>.tfplugin`：9 个原生功能资源 ZIP。每个只含 `manifest.json`、`resources/onboarding.txt`、`resources/data-policy.txt`，是启用宿主内置功能的说明/数据资源，不含 DEX、原生库、脚本或网页入口。

| id | 应用 | 版本 | 包字节数 |
| --- | --- | --- | ---: |
| `course` | 课程 | 1.0.0 / 1 | 1435 |
| `qbank` | 电子题库 | 1.0.0 / 1 | 1416 |
| `dictionary` | 英语词典 | 1.0.0 / 1 | 1403 |
| `capsule` | 时光胶囊 | 1.0.0 / 1 | 1442 |
| `pickup` | 取快递 | 1.0.0 / 1 | 1411 |
| `library` | 资料库 | 1.0.0 / 1 | 1421 |
| `buildings` | 教学楼 | 1.0.0 / 1 | 1365 |
| `hours` | 营业与热水 | 1.0.0 / 1 | 1467 |
| `countdown` | 倒计时 | 1.0.0 / 1 | 1405 |

`motivation`、`weather`、`notes`、`map`、`todo`、`browser` 是宿主内置保护功能，不会出现在目录或资源包里，也不能被获取、停用或移除。当前市场只管理腾飞计划已有的原生功能；增加新功能仍需发布新的应用版本，不能仅靠上传资源包添加功能。

## 信任根与完整性

应用固定信任的 SPKI 公钥（Base64）为：

```text
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAETWiWiBUn4J1+fNwfMMWMyKZb/gpGeFS5G/ka8NrtuV1uZxoG5OpiZUftM2bJzMzDEkcTKWChGky58cx8SWkPqA==
```

对应证书 SHA-256 指纹：`cc6e379833ebe3df79889059fe7b77b2c2569561191567b40b1606108d138901`。证书是自签的，应用不依赖系统 CA 或证书链来认证目录，而是固定校验上述公钥；只替换此仓库里的证书不能冒充发布者。

客户端先验证目录签名，再解析目录，然后对每个资源包核对签名目录列出的**精确字节数与 SHA-256**、固定运行时 `tengfei-native-v1` 和内置应用元数据，最后校验 ZIP 结构、UTF-8 编码、单项/总解压上限及资源清单。签名有效但大小、摘要、版本、运行时或保护的 id 不符合时仍拒绝。不要绕过这些检查手工复制包。

下载地址：

- `https://raw.githubusercontent.com/federation132/Tengfei-Resource-Pool/main/market/index.json`
- `https://raw.githubusercontent.com/federation132/Tengfei-Resource-Pool/main/market/index.json.sig`
- `https://raw.githubusercontent.com/federation132/Tengfei-Resource-Pool/main/market/packages/<id>/<id>-<versionName>.tfplugin`

## 发布与轮换

- 公共仓库只接收构建器生成的目录、签名、公开证书和资源包。私人 PKCS#12 密钥及凭据保存在发布者设备的工作区之外，不提交、不通过聊天或 Issue 发送。
- 发布者是唯一有权更新签名的角色；其他人可以验证或提出建议，但不能让官方客户端信任其签名。
- 更新时递增目录版本/生成时间与所需包版本，由持有私钥的发布者离线生成、提交并推送。新目录必须先经固定公钥验签，且不能把目录版本或应用版本降级。
- 如果更新签名密钥，需要先发布内置新固定公钥的应用版本，再切换目录签名；客户端不会信任目录临时携带的新密钥。私钥丢失或被泄露时不能靠替换仓库内证书恢复信任。
- 这些资源均为公开说明与元数据，不含用户数据、账号、密钥或遥测。客户端刷新/获取行为及未在设备验收的边界见腾飞计划项目的 `tools/market/README.md`。
