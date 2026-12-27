# Dendrite

[English / 原文与详细命令](README.md)

Go 编写的 Matrix homeserver，由 Matrix.org Foundation 在 2019–2023 年开发。上游现由 [element-hq/dendrite](https://github.com/element-hq/dendrite) 维护；此仓库是历史源码快照，新生产实例务必另行检查维护安全版本。Beta，适合个人、小规模部署，支持账户设备、房间邀请、回填、媒体、收回、标签、回执、E2EE 密钥和设备列表等。大型集群/HA 和部分 API 未实现。上游历史测试数字不是现有承诺。

## 本地测试
Go 1.21+，独立测试目录：
```bash
go build -o bin/ ./cmd/...
./bin/generate-keys --private-key matrix_key.pem
./bin/generate-keys --tls-cert server.crt --tls-key server.key
cp dendrite-sample.yaml dendrite.yaml
```
配置测试 server name、数据库连接与密钥路径，确保使用独立 SQLite 或 PostgreSQL。
```bash
./bin/dendrite --tls-cert server.crt --tls-key server.key --config dendrite.yaml
./bin/create-account --config dendrite.yaml --username alice
```
客户端选择本机 localhost:8008/8448，两个自有测试账号创建私密房间，交换消息核对同步。自签名证书仅测试。正式联邦需可信 TLS、DNS/well-known/SRV 及适当反代，建议 PostgreSQL。排查联邦问题不能通过关闭 TLS；升级前需备份数据库与签名密钥。
[安装指南](docs/INSTALL.md) · [FAQ](docs/FAQ.md) · [Docker](build/docker) · [管理](docs/administration.md) · [贡献](CONTRIBUTING.md) · [许可](LICENSE)。上游其他链接、归属、完整功能清单见英语原文。
