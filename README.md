# AutoClip Docker

自动同步上游 [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) 的 Release 标签并构建多架构 Docker 镜像，发布至 GitHub Container Registry（GHCR）。

- **镜像地址**：`ghcr.io/yangchuansheng/autoclip`
- **支持架构**：`linux/amd64`、`linux/arm64`
- **监听端口**：`8000`（Web UI 与 API 共用同一监听端口，健康检查 `/api/v1/health/`）

## 快速开始

```bash
docker run -d \
  --name autoclip \
  --restart unless-stopped \
  -p 8000:8000 \
  -e ENVIRONMENT=production \
  -e DEBUG=false \
  -e DATABASE_URL=sqlite:///./data/autoclip.db \
  -e AUTOCLIP_DATA_DIR=/app/data \
  -e AUTOCLIP_ALLOWED_ORIGINS=http://localhost:8000 \
  -e AUTOCLIP_ALLOWED_HOSTS=localhost,127.0.0.1 \
  -v autoclip-data:/app/data \
  -v autoclip-logs:/app/logs \
  -v autoclip-uploads:/app/uploads \
  ghcr.io/yangchuansheng/autoclip:latest
```

在公网或反向代理域名下部署时，设置 `AUTOCLIP_ALLOWED_ORIGINS`、`AUTOCLIP_ALLOWED_HOSTS` 和强随机 `AUTOCLIP_API_TOKEN`，随后可在 Web 设置页配置模型 API Key。

## 自动构建工作流

参考 [deepseek-harness-docker](https://github.com/yangchuansheng/deepseek-harness-docker) 配置两个 GitHub Actions 工作流：

1. **[build-image.yml](.github/workflows/build-image.yml)**：每 6 小时检测上游最新非草稿 Release，自动同步 Git Tag 并构建推送 `linux/amd64` 与 `linux/arm64` 镜像（标签包含 `<tag>`、`<version>`、`v<version>` 及 `latest`）。
2. **[build-image-latest.yml](.github/workflows/build-image-latest.yml)**：每天 UTC `00:13` 构建最新稳定版本并推送 `latest`、`<version>`、时间戳与 `sha-<short>` 标签。
