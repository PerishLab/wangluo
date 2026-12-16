# Wangluo

`perish/wangluo` 是 Simplex 的现代在线传输协议栈、非阻塞客户端与 HTTP/1.1 服务端 Lemma。协议帧与证书核验采用纯 `.sx` Sans-I/O 状态机，最外层在线会话咬合宿主非阻塞 Socket Reactor 与 `.race(Deadline)`。

## 分层边界

| 层次 | 职责 | 宿主副作用边界 |
| --- | --- | --- |
| `endpoint` / `name` | 网络端点、端口分类、静态主机表与 DNS 报文编解码（防压缩指针环路） | 纯内存确定性计算 |
| `trust` (X.509 / WebPKI) | 严格 ASN.1 DER 解析、PEM 信任锚、证书链有界验签及 SAN/EKU 核验 | 纯内存确定性计算（编码消费 `perish/wenzi`，验签消费 `perish/enigma`） |
| TLS 1.3 | 唯 TLS 1.3 Sans-I/O 记录层与握手状态机（拒止 TLS `<= 1.2`） | 纯内存状态推进（随机数经受控注入） |
| HTTP / SSE / SigV4 | HTTP/1.1 分块流式编解码、SSE 事件帧流与 AWS S3 SigV4 签名 | 纯内存确定性计算（编码消费 `perish/wenzi`） |
| HTTP/1.1 Server | 有界长连接、请求切片、响应编码与 SSE 推送 | 协议与槽位调度保持纯内存计算 |
| Reactor Session | 三端非阻塞套接字连接、超时竞速与端到端 HTTPS/SSE/S3 会话 | 唯一接触宿主 `net`、`clock`、`entropy` 的外层适配面 |

外部单元测试与协议向量归档于 [Wangluo 规格源](https://specs.wangluo.perish.uk)。

## 命名空间与模块契约

根 `simplex.toml` 的 `terms` 登记 18 个单字。协议入口使用 `dns`、`tls`、`http`、`sse` 和 `uri`，TLS 握手使用 `sni`、`alpn` 和 `hkdf`，证书解析使用 `der`、`pem`、`oid`、`san` 和 `eku`，验签使用 `ecdsa`、`edwards`（Ed25519）、`rsa` 和 `pss`。根模块名为 `wangluo`。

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
| `name.dns` | 查询类型/类与问题区段编码 |
| `name.reply` | 应答记录与分段扫描 |
| `name.answer` | 地址抽取与有界槽位保存/装载 |
| `name.seek` | 有界解析状态机：候选、查询、跟随、深度与环路失败 |

### `trust/`（N2 X.509 v3 / WebPKI 证书链验证）

接入 `perish/wenzi@0.1.0:stable` 与 `perish/enigma@0.1.0:stable`，以纯内存确定性计算交付零豁免 TLS 服务端证书链验证引擎（物理不提供跳过验链、有效期或主机名核验开关）。

| 模块 | 契约 |
| --- | --- |
| `trust.der` | 零回溯严格 ASN.1 DER TLV 读取与最短长度、`BOOLEAN`/`INTEGER`/`BIT STRING`/`OID` 规范校验，`Source.fixed` 将非零 `INTEGER` 转为定宽大端，`pair` 将完整的 ECDSA P-256 DER 签名转换为 64 字节 |
| `trust.clock` | RFC 5280 `UTCTime`（`1950..2049`）与严格 `Z` 结尾 `GeneralizedTime` 纪元秒解析及有效期判定 |
| `trust.scheme` | 签名与公钥 `AlgorithmIdentifier` 严格解析（Ed25519、ECDSA P-256、RSA PKCS#1 v1.5 SHA-256/512、RSA-PSS SHA-256/512；拒止 MD5/SHA-1 与未支持算法） |
| `trust.extend` | X.509 v3 扩展解析：`BasicConstraints`、`KeyUsage`、`ExtendedKeyUsage`、`SubjectAltName`，重复 OID 拒绝与未知 `critical` 扩展 fail-closed 拒绝 |
| `trust.certificate` | X.509 v3 证书解析：原始 `tbsCertificate` 切片捕获、版本与扩展约束、TBS/外层算法一致校验、DN 与 SPKI 提取 |
| `trust.verify` | 对接 `perish/enigma` 执行 Ed25519、ECDSA P-256（经 `der.pair` 转换）、RSA PKCS#1 v1.5 与 RSA-PSS 真实密码学验签 |
| `trust.guard` | RFC 6125 / WebPKI `SubjectAltName` 主机名匹配（绝不回退 CN；单层最左通配符 `*.example.com`；裸 IP 仅精确匹配 `iPAddress`） |
| `trust.pem` | 基于 `wenzi.base` 的严格 PEM `CERTIFICATE` 块与多证书信任锚集合加载器（拒绝损坏 Base64 与尾部垃圾） |
| `trust.chain` | 有界证书路径构建与逐级验签引擎（最大链深 8、环路检测、显式外部 `now: u64`、CA 约束与叶子 `serverAuth` / 签名用途核验） |

### `secure/`（N3 唯 TLS 1.3 Sans-I/O 引擎与 QUIC 密钥导出接缝）

以纯内存确定性 `Pull / Push` 交付唯 RFC 8446 TLS 1.3 客户端握手状态机、与记录层物理分家的密钥调度器/QUIC 导出接缝及 AEAD 记录层保护（仅提议与协商 `TLS_AES_128_GCM_SHA256 (0x1301)` 与 `TLS_CHACHA20_POLY1305_SHA256 (0x1303)`，物理拒止 TLS `<= 1.2`、降级哨兵与静态 RSA，全程消费 `perish/enigma` 与 `wangluo.trust` 零豁免验链）。

| 模块 | 契约 |
| --- | --- |
| `secure.alert` | TLS 1.3 协议常量、警报编码、HRR 特殊随机与 RFC 8446 §4.1.3 降级哨兵判定、常量时间比对与敏感内存清零擦除 |
| `secure.digest` | 转录哈希状态机，支持 `HelloRetryRequest` 时按 RFC 8446 §4.4.1 将首条 `ClientHello` 折叠为 `message_hash (0xFE)` |
| `secure.hkdf` | RFC 8446 §7.1 `HKDF-Expand-Label` / `Derive-Secret` 密钥调度器、`KeyUpdate` 流量密钥自举演进及 RFC 9001 QUIC `quic key`/`quic iv`/`quic hp` 导出接缝 |
| `secure.cipher` | TLS 1.3 AEAD 记录层保护（AES-128-GCM / ChaCha20-Poly1305、64 位序列号防溢出与 nonce 异或、内层去零填充与全零拒绝、验签失败即刻擦除） |
| `secure.record` | `TLSPlaintext` / `TLSCiphertext` 边界扫描（严格限制 `<= 16384 + 256`）、明文/加密成帧与警报编码输出 |
| `secure.offer` | 确定性 `ClientHello` 构造（显式注入 `random` 与 X25519 私钥，裸 IP 自动省略 SNI）与严格 `ServerHello` / `HelloRetryRequest` 校验 |
| `secure.message` | `EncryptedExtensions`、`Certificate`、`CertificateVerify`（经 `trust.verify.Signer.check` 验签，拒绝 RSA PKCS#1 v1.5）、`Finished`、`NewSessionTicket` 与 `KeyUpdate` 编解码与验签 |
| `secure.state` | 握手事件掩码、外部策略视图（`host` / `alpn` / `roots` / `now`）与 `wangluo.trust` 裁决到 TLS Alert 的确定性映射 |
| `secure.engine` | 与记录层解耦的纯握手状态机与流量密钥提供者（独立吐出 `Early` / `Handshake` / `Application` 流量秘密、`exporter_master_secret` 与 QUIC 密钥材料） |
| `secure.tls` | 端到端 Sans-I/O TLS 1.3 记录层客户端（兼容中间 `CCS`、合并握手记录拆帧、双向 `KeyUpdate`、优雅 `close_notify` 及终态错误锁死与擦除） |

`scheme.Rsa` 指 RSA PKCS#1 v1.5，`scheme.Pss` 指 RSA-PSS。`alert.Rsa` 和 `alert.Pss` 分别表示 TLS 的 `rsa_pss_rsae` 与 `rsa_pss_pss` 签名方案。这四个枚举的 `short` 和 `long` 分别对应 SHA-256 和 SHA-512。

### `wire/`（N4 HTTP/1.1 Sans-I/O 成帧、防走私与 SSE 增量解析）

以纯内存确定性 `Pull / Push` 切片游标交付 HTTP/1.1 客户端请求序列化、RFC 9112 防请求走私响应定界、Keep-Alive 连接复用裁决以及 WHATWG Server-Sent Events（`text/event-stream`）增量事件帧读取器，不含任何宿主套接字或时钟副作用。

| 模块 | 契约 |
| --- | --- |
| `wire.code` | HTTP/1.1 与 SSE 协议标记、版本、消息体定界模式、状态机阶段、事件掩码、拒绝码及零拷贝首部跨度表 `Table` |
| `wire.token` | RFC 9110 `tchar` 词法、请求目标（`origin-form` / `authority-form` / `*`）与 `Host` 权威段校验、防 CRLF/NUL 注入校验及无前导零防溢出十进制/十六进制编解码 |
| `wire.request` | HTTP/1.1 请求首部序列化器与 `Pull / Push` 切片游标 `Sender`（强制单一合法 `Host`、阻断首部 CR/LF/NUL 注入，支持无体、定长 `Content-Length` 与 `Transfer-Encoding: chunked` 流式写出及 trailer） |
| `wire.guard` | RFC 9112 §6 响应定界与防走私裁决（`TE + CL` 共存即刻 fail-closed 拒绝、多值/带符号/前导零/溢出 `CL` 拒绝、非末位/重复/未知 `TE` 拒绝、`HEAD`/`1xx`/`204`/`304` 零长体与 Keep-Alive 可复用判定） |
| `wire.header` | 任意字节分片边界下的增量响应状态行与首部块解析器（有界最大 16 KiB / 64 行，拒绝 `obs-fold`、冒号前空白、裸 CR/LF 与 NUL，支持零重分配复用） |
| `wire.chunk` | RFC 9112 §7.1 增量 `chunked` 解码器（防溢出十六进制块长、合规跳过 `;chunk-ext` 并拒裸 CR/LF、精确消费块尾 CRLF 与有界 trailer，保留粘包后续响应字节） |
| `wire.http` | 端到端 Sans-I/O HTTP/1.1 响应客户端状态机（跳过有界 `1xx` 中间响应、流式交付定长/分块/EOF 消息体、仅在完整读尽且协议允许保活时返回 `reuse = true` 并支持同连接连续复用） |
| `wire.sse` | WHATWG SSE（`text/event-stream`）增量读取器（跨分片 UTF-8 BOM 跳过、完整处理 `CRLF`/`LF`/独立 `CR` 且跨片 `\r`\|`\n` 零双触发、注释忽略、单前导空格剥离、多行 `data:` 拼接、跨事件持久 `last_event_id`、`retry` 与 `[DONE]` 判定） |

### `server/`（HTTP/1.1 服务端）

`reader.Reader.create(size, limits)` 为每条连接分配一次环形缓冲区、首部索引、跨窗口暂存区与分块控制行缓冲区。环容量取不超过 `size` 的最大二次幂。`policy.Limits` 的 `line`、`bytes` 分别限制请求行与首部块（各含行尾，首部块含结束空行，上限各 16 KiB），`count` 最多 64 项，`body` 按解码后的正文总字节计。

1. 在 `poll()` 返回 `Step.read` 时填充 `writable()` 并调用 `produce(n)`。收到 `Step.head` 后，可借用 `method()`、`target()`、`bytes()` 和 `headers()`，或通过 `header(i)` 取跨度、`find(name)` 忽略大小写查值。连续首部直接借用环窗口，分片首部在预分配区拼接。
2. 消费完首部或每个 `Step.data` 的 `data()` 切片后调用 `advance()`。借用只在当前步骤有效。定长和分块正文逐窗交付，保留下一条请求的字节。仅在 `Step.done` 且 `keep()` 成立时才能复用连接。
3. `response.Plan.head` 将状态行、定界信息、附加首部和连接策略写入调用方缓冲区，`write` 省略附加首部。支持 200、400、404、413、431、500。定长响应按声明长度发送正文，流式响应使用 `prefix`、数据、CRLF 与 `finish`。SSE 使用 `event.Event.chunk`，`last` 对应事件 ID，`retry` 为零时省略该行。
4. 错误请求保持终止状态，由 `response.refuse` 输出 400、413 或 431 并关闭连接。服务端要求 HTTP/1.1 和唯一有效的 Host，拒绝重复定界字段及 Content-Length 与 Transfer-Encoding 并存。

### `object/`（N5 AWS S3 / R2 SigV4 签名与 Create-Only CAS 状态机）

以纯内存确定性计算交付兼容 AWS S3 与 Cloudflare R2 的 AWS SigV4 逐字符规范化与四级 HMAC-SHA256 签名引擎、`GET` / `HEAD` 与强制绑定 `If-None-Match: *` 的 Create-Only `PUT` Sans-I/O 请求编码及响应分类状态机（全程消费 `perish/enigma`、`perish/wenzi` 与 `wangluo.wire`，零宿主时钟读取，物理禁止 `UNSIGNED-PAYLOAD` 旁路）。

| 模块 | 契约 |
| --- | --- |
| `object.mark` | 寻址风格（路径风格 / 虚拟主机风格）、原子操作（`read`/`head`/`create`）、响应分类（`good`/`missing`/`exists`/`denied`/`retry`/`other`/`fault`）、错误码、UTC 时间戳 `Stamp` 及凭证/目标视图 |
| `object.stamp` | 严格 `YYYYMMDDTHHMMSSZ` 格式化、解析与真实闰年日历校验（零宿主时钟隐式读取） |
| `object.encode` | RFC 3986 URI 规范化编码（保留 `A-Z a-z 0-9 - _ . ~` 与可选 `/` 分隔符，其余转大写 `%XX`）、空路径 `/` 规范化、64 位小写十六进制校验与字典序比较 |
| `object.canonical` | `CanonicalQueryString`（按编码后名/值升序排列，空值带 `=`）、`CanonicalHeaders`（头名小写、首尾与连续空白折叠、同名逗号合并）与 `CanonicalRequest` 组装（拒止非 64 位小写十六进制摘要） |
| `object.scope` | 四级 HMAC-SHA256 签名密钥派生（`AWS4` + secret -> `kDate` -> `kRegion` -> `kService` -> `kSigning` 且即时擦除中间密钥）、真实载荷 `SHA-256` 摘要及 `StringToSign`/`Authorization` 组装 |
| `object.signer` | 端到端 AWS SigV4 签名引擎与 `Proof`（强制注入 `host`、`x-amz-content-sha256`、`x-amz-date` 与可选 `x-amz-security-token`，阻断调用方覆盖保留头与 `UNSIGNED-PAYLOAD`） |
| `object.order` | S3 / R2 路径风格与虚拟主机风格 `Route` 寻址，以及串联 `wangluo.wire.request` 的 `GET` / `HEAD` / Create-Only `PUT`（强制注入并签入 `If-None-Match: *` 与 `Content-Length`）请求构建器 |
| `object.response` | 响应确定性分类（`200/201/204/206` 成功、`404` 缺失、`409/412` CAS 冲突、`401/403` 鉴权拒绝、`429/5xx` 限流/瞬态错误、畸形帧拒绝）及 `ETag` / `Content-Length` 提取 |
| `object.session` | 串联 `wangluo.wire` 的端到端 Sans-I/O S3 / R2 会话状态机（`HEAD` 带 `Content-Length` 零阻塞收束、Create-Only `PUT` 定长流式写出、分片响应解析与 Keep-Alive 连接复用） |

### `client/`（N6 零宿主可注入传输编排与高层客户端门面）

保持零宿主能力导入（不触碰 `net` / `clock` / `entropy` / `fs`，可在 `simplex specs` 零能力沙箱中以内存双工通道端到端验证），将 N1–N5 串联为统一的全栈 HTTPS REST / JSON、HTTPS SSE 流式事件与 S3 / R2 SigV4 客户端门面。

| 模块 | 契约 |
| --- | --- |
| `client.port` | 统一错误码 `Error`、地址与读写结果模型，以及可注入接口 `Wire`（字节流）、`Packet`（UDP/TCP DNS 报文）与 `Meter`（墙钟/单调钟/熵源）和 UTC 纪元秒到 `YYYYMMDDTHHMMSSZ` 转换 |
| `client.resolve` | 串联 `wangluo.name` 的有界域名解析编排器（裸 IP 直连、`/etc/hosts` 优先、UDP/TCP DNS 查询与 CNAME/A/AAAA 有界解析及截止期收敛） |
| `client.uri` | 严格 `https://` URL 解析、`Origin` 同源比对、有界重定向目标校验（物理阻断 `http://` 降级、跨源、跨端口、用户信息 `@` 与片段）及 `Host` 首部格式化 |
| `client.channel` | 基于 `wangluo.secure.tls` 与 `List<u8>` 队列的唯 TLS 1.3 加密通道（显式注入 `Meter` 熵源与墙钟、零豁免证书验链、`close_notify` 优雅关闭与异常擦除） |
| `client.pool` | 面向同源 HTTPS 会话的 Keep-Alive 连接复用池 `Pool`（同源与协议允许保活时零重连复用，记录复用次数与告警/错误状态） |
| `client.rest` | 通用 HTTPS REST / JSON 客户端门面 `Agent`（支持 `GET`/`POST`/`PATCH`/`PUT`/`DELETE`、自定义请求头、分块响应与 5 跳有界同源重定向及 `303` 转 `GET`） |
| `client.stream` | 通用 HTTPS SSE 流式事件门面 `Stream`（在 TLS 1.3 + HTTP/1.1 分块流上增量拉取 `event` / `data` / `id` / `retry` 与 `[DONE]`，直接支撑大模型流式外呼） |
| `client.object` | S3 / R2 SigV4 在线对象存储门面 `Store`（在 TLS 1.3 通道上驱动 `GET` / `HEAD` 与 Create-Only `PUT`，精确返回载荷、`ETag` 或 `404` / `412` CAS 状态） |

### `edge/`（N6 三端非阻塞宿主 Socket Reactor 边缘接线）

全仓唯一导入内建宿主能力（`net`、`clock`、`entropy`、`fs`）的最外层边缘适配子目录，面向 Linux（零 `libc` 直连系统调用）、Windows（`ws2_32` / `bcrypt`）与 macOS（`libSystem`）提供真实在线接线。

| 模块 | 契约 |
| --- | --- |
| `edge.meter` | 基于 `clock.wall` / `clock.steady` / `entropy.fill` 的宿主时钟与 CSPRNG 熵源适配器 `Meter`（单调截止期换算与 `clock.pause` 辅助） |
| `edge.file` | 基于 `fs.open` / `fs.read` / `fs.close` 的有界配置文件读取器，负责加载并解析 `/etc/hosts` 与 `/etc/resolv.conf` |
| `edge.socket` | IPv4（6 字节）/ IPv6（18 字节）端点编码、`Fault` 映射、基于 `net.open`/`connect`/`read`/`write`/`poll`/`close`（单窗 `<= 8192B`、`Fault.busy` 轮询重试）的非阻塞 TCP `Stream` 及异步 `net.arm` / `net.wait` 钩子 |
| `edge.packet` | 基于 `net` 的真实 UDP（`Kind.packet`/`Kind.gram`）与 TCP（`Kind.stream`/`Kind.wide` 2 字节大端长度前缀）DNS 报文收发器 `Dialer` |
| `edge.session` | 开箱即用的三端在线安全传输会话 `Session`（串联 `edge.{file,meter,packet,socket}` 与 `client.{resolve,pool}`，完成 DNS 解析、非阻塞 TCP、OS 熵源与墙钟注入及零豁免 TLS 1.3 握手，退出或异常时发送 `close_notify`、擦除密钥并关闭 OS 套接字） |
| `edge.client` | 基于 `edge.session.Session` 的三端在线 HTTPS REST / JSON（`Agent`）与 HTTPS SSE 流式事件（`Stream`）高层客户端门面 |
| `edge.store` | 基于 `edge.session.Session` 的三端在线 S3 / R2 SigV4 对象存取（`Store`）高层客户端门面 |
| `edge.listener` | `Listener.open` 绑定地址并监听，`local()` 返回实际端口，`incoming(due)` 完成接入且最多持有 64 个槽位 |
| `edge.server` | `Link.next` 在需要输入时等待 `net.recv`，拒绝非法请求时先发错误响应。用 `head`、`send`、`chunk`、`push`、`end` 等待相应字节全部发出 |

使用宿主适配器时，每个 `Link` 配一个 `Reader`。在 `Step.done` 时按 `Link.keep(input)` 决定响应保活策略，发毕调用 `Link.finish` 代替直接推进该步。每个 `push` 独立发出一帧 SSE。`pool.Budget` 的读、写、保活空闲预算均为正数，单位为纳秒。空闲后首批请求字节启动整次读取预算，后续碎片不会延长该预算。

由监听器所有者保留连接，将可变借用交给处理任务。停止接入时调用 `Listener.drain`，对在途连接调用 `Link.drain` 让当前响应完成后关闭。正常结束、拒绝、超时或任务取消后，均须由所有者调用原监听器的 `release(link)`，以关闭套接字并归还槽位。此接口提供 HTTP/1.1 TCP 接入，不承担服务端 TLS 终止。
