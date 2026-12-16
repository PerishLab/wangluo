# Wangluo

开工与交付或关闭 Issue 前须阅读 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、pull request、验收、版本与发布政策；本文件仅保留本封域章程与硬约束，不复写组织法源。

## Question

纯 `.sx` 生态在严拒历史弱传输协议、严禁外部 C/Rust 网络库桥接且要求协议状态机与宿主套接字 I/O 严格正交的前提下，如何确定性地交付现代安全传输协议栈与跨平台非阻塞网络客户端？此前，生态依赖临时外部桥接层承担在线网络请求，缺乏可独立对拍 RFC 向量的纯 `.sx` 域名解析、证书链核验、唯 TLS 1.3 状态机与应用层协议底座。

## Responsibility

Wangluo（正式封域 / Standing Bailiwick，`Project #19 · Simplex · Wenzi / Enigma / Wangluo`）拥有面向纯 `.sx` 的现代在线传输协议栈、非阻塞网络客户端与 HTTP/1.1 服务端 Lemma `perish/wangluo`。根 `simplex.toml`（`simplex.workspace/v1`）声明 `lemmas/wangluo` 成员；外部单元测试规格归档于 `https://specs.wangluo.perish.uk`，公开源码包与机械印章经 Wharf 受控发布至 `https://simplex.perish.uk/perish/wangluo/<x.y.z>/<channel>/{source.tar, seal.toml}`，发行元数据归档于 `https://releases.wangluo.perish.uk`。

- **Endpoint & Resolver**：纯 `.sx` 网络端点模型、DNS 报文编解码、防压缩指针环路校验与有界域名解析状态机。
- **Certificate & Trust**：独立 X.509 ASN.1 DER 解析、显式根信任锚、证书链路径验证、SAN 域名匹配与 EKU 严格校验状态机。
- **Transport（TLS 1.3 Sans-I/O）**：唯 TLS 1.3 记录层与握手状态机，物理拒止 TLS `<= 1.2` 与静态 RSA 密钥交换，预留 QUIC 密钥导出槽位。
- **HTTP、SSE、SigV4 & Reactor**：HTTP/1.1 流式分块解析与长连接复用、SSE 事件帧流、AWS S3 SigV4 规范化请求签名与分块流式上传，以及咬合三端非阻塞 Socket Reactor 与 `.race(Deadline)` 的端到端在线客户端。
- **HTTP/1.1 Server**：`server/` 负责有界保活槽位、请求切片、定长与分块响应及 SSE 推送。`edge/listener.sx` 与 `edge/server.sx` 负责监听、完成式收发、超时与关闭。

## Invariants

- **唯 TLS 1.3 与严格验链红线**：传输层物理锁定 TLS 1.3，严禁向下协商至 TLS 1.2 及更早版本，严禁提供跳过证书链、有效期或 SAN 主机名核验的不安全开关。
- **Sans-I/O 协议层与宿主 Reactor 隔离**：DNS、X.509、TLS 1.3、HTTP/1.1、SSE 与 S3 SigV4 帧状态机保持纯内存确定性 `Pull / Push` 计算，仅在最外层传输适配模块调用语言内建 `net`、`clock` 与 `entropy` 宿主能力。
- **纯 `.sx` 结构、词法与反魔法铁律**：全部源码遵守零注释、单字词表、`No Magic` 自证常量、`file <= 300`、`fanout <= 10`、`field <= 6`、`param <= 4`、`block <= 4`、零 `{ ... }` 骨架桩及零 SSA 克隆门禁。
- **外部规格与无锁四元组封印**：`lemmas/wangluo/simplex.toml` 严守 `simplex.lemma/v1` 四元组坐标契约，禁止引入 `simplex.lock` 或仓内 `tools/`；RFC 8448 等标准协议向量与异常报文拒绝用例统一由 `[release.specs]` 托管核验。

## Non-goals

- 不实现 TLS 1.2 及以下历史传输协议、静态 RSA 密钥交换或明文降级回退。
- 不重复实现底层对称/非对称密码学算术原语（统一消费 `perish/enigma`）或通用字节序/文本/压缩编解码底座（统一消费 `perish/wenzi`）。
- 不承载业务域特定 API 语义（如 GitHub 业务对象治理、对象存储业务账本或特定大模型提示词编排）。

## Authorities

- [plumb.toml](plumb.toml) 与 `simplex.toml`：仓库骨架席位声明、封域身份（`ns = "wangluo"`）、Wharf 纯 Lemma 发布配置（`https://releases.wangluo.perish.uk`）、外部规格源（`https://specs.wangluo.perish.uk`）及 `simplex.workspace/v1` 成员清单。
- `lemmas/wangluo/simplex.toml`：`perish/wangluo` 四元组 Lemma 清单（`simplex.lemma/v1`）。
- 生态规划归于 [Project #19 (`Simplex · Wenzi / Enigma / Wangluo`)](https://github.com/orgs/PerishLab/projects/19)；边界变更、协议扩展与验收统一记录于 `PerishLab/wangluo` GitHub Issues 与 pull requests。

## Verification

日常验证通过已安装的 `simplex` 驱动、`ectropy` 与 `plumb` 执行：
```sh
simplex format --check
simplex build --verify
simplex seal lemmas/wangluo
ectropy .
plumb doctor .
```
提交与推送前须跑通 `simplex seal lemmas/wangluo`、`ectropy .` 及 `plumb guard`。

## Exit

- **退役（Retire）**：若更高阶形式化验证协议栈完整覆盖本封域承诺且全生态完成无损迁移，则按治理程序冻结并退役本封域。
- **拆分（Split）**：若用户态 QUIC / HTTP/3 传输层或特定云厂商专有二进制传输协议形成独立演进节奏与显著体积边界，则拆分为独立下游或平行封域。
