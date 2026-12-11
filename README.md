# Wangluo

`perish/wangluo` 是 Simplex 的现代在线传输协议栈与非阻塞网络客户端 Lemma。协议帧与证书核验采用纯 `.sx` Sans-I/O 状态机，最外层在线会话咬合宿主非阻塞 Socket Reactor 与 `.race(Deadline)`。

## 分层边界

| 层次 | 职责 | 宿主副作用边界 |
| --- | --- | --- |
| `endpoint` / `name` | 网络端点、端口分类、静态主机表与 DNS 报文编解码（防压缩指针环路） | 纯内存确定性计算 |
| `trust` (X.509 / WebPKI) | 严格 ASN.1 DER 解析、PEM 信任锚、证书链有界验签及 SAN/EKU 核验 | 纯内存确定性计算（编码消费 `perish/wenzi`，验签消费 `perish/enigma`） |
| TLS 1.3 | 唯 TLS 1.3 Sans-I/O 记录层与握手状态机（拒止 TLS `<= 1.2`） | 纯内存状态推进（随机数经受控注入） |
| HTTP / SSE / SigV4 | HTTP/1.1 分块流式编解码、SSE 事件帧流与 AWS S3 SigV4 签名 | 纯内存确定性计算（编码消费 `perish/wenzi`） |
| Reactor Session | 三端非阻塞套接字连接、超时竞速与端到端 HTTPS/SSE/S3 会话 | 唯一接触宿主 `net`、`clock`、`entropy` 的外层适配面 |

外部单元测试与协议向量归档于 [Wangluo 规格源](https://specs.wangluo.perish.uk)。

## 命名空间与模块契约

### 顶层与 `name/`（N1 域名解析）

保留 `lemmas/wangluo/endpoint.sx` 位于顶层，DNS 与主机解析子系统收纳于 `lemmas/wangluo/name/`，不含宿主 `net` / `clock` / `entropy` 副作用。

| 模块 | 契约 |
| --- | --- |
| `endpoint` | IPv4/IPv6 端点、回环判定与端口分类 |
| `name.text` | 主机族、标点、有界扫描与地址比较 |
| `name.host` | 静态主机表行解析与按名查找 |
| `name.book` | 解析器配置：对端、搜索后缀、`dots` 与 `tries` |
| `name.label` | 域名标签编解码、压缩指针跳转与有界合法性 |
| `name.head` | DNS 报文头扫描、写出与 TCP 长度成帧 |
| `name.query` | 查询类型/类与问题区段编码 |
| `name.reply` | 应答记录与分段扫描 |
| `name.answer` | 地址抽取与有界槽位保存/装载 |
| `name.seek` | 有界解析状态机：候选、查询、跟随、深度与环路失败 |

### `trust/`（N2 X.509 v3 / WebPKI 证书链验证）

接入 `perish/wenzi@0.1.0:stable` 与 `perish/enigma@0.1.0:stable`，以纯内存确定性计算交付零豁免 TLS 服务端证书链验证引擎（物理不提供跳过验链、有效期或主机名核验开关）。

| 模块 | 契约 |
| --- | --- |
| `trust.frame` | 零回溯严格 ASN.1 DER TLV 读取与最短长度、`BOOLEAN`/`INTEGER`/`BIT STRING`/`OID` 规范校验 |
| `trust.clock` | RFC 5280 `UTCTime`（`1950..2049`）与严格 `Z` 结尾 `GeneralizedTime` 纪元秒解析及有效期判定 |
| `trust.scheme` | 签名与公钥 `AlgorithmIdentifier` 严格解析（Ed25519、ECDSA P-256、RSA PKCS#1 v1.5 SHA-256/512、RSA-PSS SHA-256/512；拒止 MD5/SHA-1 与未支持算法） |
| `trust.extend` | X.509 v3 扩展解析：`BasicConstraints`、`KeyUsage`、`ExtendedKeyUsage`、`SubjectAltName`，重复 OID 拒绝与未知 `critical` 扩展 fail-closed 拒绝 |
| `trust.paper` | X.509 v3 证书解析：原始 `tbsCertificate` 切片捕获、版本与扩展约束、TBS/外层算法一致校验、DN 与 SPKI 提取 |
| `trust.verify` | 对接 `perish/enigma` 执行 Ed25519、ECDSA P-256（含 DER `(r, s)` 标量转换）、RSA PKCS#1 v1.5 与 RSA-PSS 真实密码学验签 |
| `trust.guard` | RFC 6125 / WebPKI `SubjectAltName` 主机名匹配（绝不回退 CN；单层最左通配符 `*.example.com`；裸 IP 仅精确匹配 `iPAddress`） |
| `trust.armor` | 基于 `wenzi.base` 的严格 PEM `CERTIFICATE` 块与多证书信任锚集合加载器（拒绝损坏 Base64 与尾部垃圾） |
| `trust.chain` | 有界证书路径构建与逐级验签引擎（最大链深 8、环路检测、显式外部 `now: u64`、CA 约束与叶子 `serverAuth` / 签名用途核验） |

### `secure/`（N3 唯 TLS 1.3 Sans-I/O 引擎与 QUIC 密钥导出接缝）

以纯内存确定性 `Pull / Push` 交付唯 RFC 8446 TLS 1.3 客户端握手状态机、与记录层物理分家的密钥调度器/QUIC 导出接缝及 AEAD 记录层保护（仅提议与协商 `TLS_AES_128_GCM_SHA256 (0x1301)` 与 `TLS_CHACHA20_POLY1305_SHA256 (0x1303)`，物理拒止 TLS `<= 1.2`、降级哨兵与静态 RSA，全程消费 `perish/enigma` 与 `wangluo.trust` 零豁免验链）。

| 模块 | 契约 |
| --- | --- |
| `secure.alert` | TLS 1.3 协议常量、警报编码、HRR 特殊随机与 RFC 8446 §4.1.3 降级哨兵判定、常量时间比对与敏感内存清零擦除 |
| `secure.digest` | 转录哈希状态机，支持 `HelloRetryRequest` 时按 RFC 8446 §4.4.1 将首条 `ClientHello` 折叠为 `message_hash (0xFE)` |
| `secure.schedule` | RFC 8446 §7.1 `HKDF-Expand-Label` / `Derive-Secret` 密钥调度器、`KeyUpdate` 流量密钥自举演进及 RFC 9001 QUIC `quic key`/`quic iv`/`quic hp` 导出接缝 |
| `secure.cipher` | TLS 1.3 AEAD 记录层保护（AES-128-GCM / ChaCha20-Poly1305、64 位序列号防溢出与 nonce 异或、内层去零填充与全零拒绝、验签失败即刻擦除） |
| `secure.record` | `TLSPlaintext` / `TLSCiphertext` 边界扫描（严格限制 `<= 16384 + 256`）、明文/加密成帧与警报编码输出 |
| `secure.offer` | 确定性 `ClientHello` 构造（显式注入 `random` 与 X25519 私钥，裸 IP 自动省略 SNI）与严格 `ServerHello` / `HelloRetryRequest` 校验 |
| `secure.message` | `EncryptedExtensions`、`Certificate`、`CertificateVerify`（拒绝 RSA PKCS#1 v1.5）、`Finished`、`NewSessionTicket` 与 `KeyUpdate` 编解码与验签 |
| `secure.state` | 握手事件掩码、外部策略视图（`host` / `protocol` / `roots` / `now`）与 `wangluo.trust` 裁决到 TLS Alert 的确定性映射 |
| `secure.engine` | 与记录层解耦的纯握手状态机与流量密钥提供者（独立吐出 `Early` / `Handshake` / `Application` 流量秘密、`exporter_master_secret` 与 QUIC 密钥材料） |
| `secure.client` | 端到端 Sans-I/O TLS 1.3 记录层客户端（兼容中间 `CCS`、合并握手记录拆帧、双向 `KeyUpdate`、优雅 `close_notify` 及终态错误锁死与擦除） |
