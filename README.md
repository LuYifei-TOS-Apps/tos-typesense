# Typesense for TOS 7

Typesense 在 NAS 上为应用提供即时全文搜索、错别字容忍和筛选。此安装包使用 Typesense 30.2 官方镜像，支持 x86_64 和 aarch64 TNAS。[Typesense 文档](https://typesense.org/docs/)

## 首次连接

Typesense 提供 HTTP API。从客户端访问 8108 端口，使用下列步骤验证状态与认证。

1. 在 TOS 安装 Docker Engine 后安装并启动 Typesense。客户端地址为 `http://<NAS-IP>:8108`，可用浏览器打开 `/health` 查看状态。只向可信网络开放该端口。
2. 在 TOS Docker 管理器中打开 Typesense 容器终端，以容器默认用户运行 `cat /data/typesense/server.ini`，读取 `api-key`。这是首次启动时生成的管理密钥，请妥善保存。
3. 客户端通过 `X-TYPESENSE-API-KEY` 请求头发送密钥。创建集合和写入文档时使用有相应权限的密钥，为前端应用单独创建只允许搜索指定集合的密钥。[集合和文档 API](https://typesense.org/docs/30.2/api/) · [API 密钥权限](https://typesense.org/docs/guide/data-access-control.html)

## 数据与备份

TOS 为应用绑定的持久目录在容器内挂载为 `/data`。索引、集合和密钥位于 `/data/typesense`，可在 Docker 管理器中查看挂载源。备份前先停止应用，复制该目录并保留权限，限制对备份的读取。恢复后用原密钥连接。

[安装包与 SHA-256 校验文件](https://github.com/LuYifei-TOS-Apps/tos-typesense/releases) · [上游项目](https://github.com/typesense/typesense)

[隐私政策 / Privacy policy](PRIVACY.md)
