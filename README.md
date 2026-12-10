# Wangluo

`perish/wangluo` 是 Simplex 的现代在线传输协议栈与非阻塞网络客户端 Lemma。协议帧与证书核验采用纯 `.sx` Sans-I/O 状态机，最外层在线会话咬合宿主非阻塞 Socket Reactor 与 `.race(Deadline)`。

## 分层边界

| 层次 | 职责 | 宿主副作用边界 |
| --- | --- | --- |
| `endpoint` / DNS | 网络端点、端口分类与 DNS 报文编解码（防压缩指针环路） | 纯内存确定性计算 |
| X.509 / WebPKI | ASN.1 DER 解析、显式信任锚、证书链路径及 SAN/EKU 核验 | 纯内存确定性计算（验签消费 `perish/enigma`） |
| TLS 1.3 | 唯 TLS 1.3 Sans-I/O 记录层与握手状态机（拒止 TLS `<= 1.2`） | 纯内存状态推进（随机数经受控注入） |
| HTTP / SSE / SigV4 | HTTP/1.1 分块流式编解码、SSE 事件帧流与 AWS S3 SigV4 签名 | 纯内存确定性计算（编码消费 `perish/wenzi`） |
| Reactor Session | 三端非阻塞套接字连接、超时竞速与端到端 HTTPS/SSE/S3 会话 | 唯一接触宿主 `net`、`clock`、`entropy` 的外层适配面 |

外部单元测试与协议向量归档于 [Wangluo 规格源](https://specs.wangluo.perish.uk)。
