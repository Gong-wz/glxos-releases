# GLXOS Releases

本仓库为 **GLXOS（Linux Web OS）** 的官方公开成品发布仓，提供经 **Ed25519 签名**的静态单二进制（`linux/amd64`、`linux/arm64`）、Linux 通用安装脚本以及在线自动更新清单（`manifest.json` / `manifest.json.sig`）。

- **最新版本**：`v1.0.5`（[查看全部版本](https://github.com/Gong-wz/glxos-releases/releases)）
- **零外置依赖**：单二进制内嵌完整前端静态资源 + 纯 Go SQLite（WAL）+ 本地私有 Root CA HTTPS

---

## 核心特性（v1.0.5）

- **个人云盘与效率套件**：基于 Go `os.Root` 沙箱的个人文件空间、断点续传、回收站、媒体预览、WebDAV 与分享；内置笔记/思维导图、日历、记账与即时聊天。
- **共享应用中心、影院与客厅 TV 模式**：受管容器一键部署与全员共享、跨源隔离反代、MoonCast 免登与个人网盘视频流直连、适配大屏遥控器的客厅 TV 模式与扫码配对登录。
- **服务端加密 AI 网关与配额治理**：OpenAI 兼容上游密钥 `AES-256-GCM` 密文落盘、SSE 流式转发、统一推理强度切换、套餐继承与按人覆盖的 Token 日/月限额与用量环。
- **多用户云工作区与服务器运维**：桌面/IDE 按需唤醒与休眠、自动算力与并发席位控制、实时主机遥测、Docker 容器管理、原生 PTY Web 终端、公网域名与 WAF 防护、远端 VPS 监控、加密备份恢复。

---

## Linux 一键安装

支持 Ubuntu / Debian / RHEL / Rocky / Alma / Fedora / Arch / openSUSE / Alpine（自动识别 `systemd` / `OpenRC`、SELinux 与防火墙）：

### x86_64 (`amd64`)

```bash
curl -fL https://github.com/Gong-wz/glxos-releases/releases/latest/download/glxos-linux-amd64 -o glxos
curl -fL https://github.com/Gong-wz/glxos-releases/releases/latest/download/install-linux.sh -o install-linux.sh
curl -fL https://github.com/Gong-wz/glxos-releases/releases/latest/download/SHA256SUMS.txt -o SHA256SUMS.txt
grep 'glxos-linux-amd64' SHA256SUMS.txt | awk '{print $1 "  glxos"}' | sha256sum -c -
sudo sh install-linux.sh ./glxos
```

### ARM64 (`arm64`)

```bash
curl -fL https://github.com/Gong-wz/glxos-releases/releases/latest/download/glxos-linux-arm64 -o glxos
curl -fL https://github.com/Gong-wz/glxos-releases/releases/latest/download/install-linux.sh -o install-linux.sh
curl -fL https://github.com/Gong-wz/glxos-releases/releases/latest/download/SHA256SUMS.txt -o SHA256SUMS.txt
grep 'glxos-linux-arm64' SHA256SUMS.txt | awk '{print $1 "  glxos"}' | sha256sum -c -
sudo sh install-linux.sh ./glxos
```

安装完成后，浏览器打开 `https://<服务器IP>:8443`（或 `http://<服务器IP>:8080`）按向导初始化管理员账号即可使用。

---

## 在线自动更新与离线升级包

- **在线升级**：已安装的 GLXOS 实例可在「设置 → 系统更新」直接检测本仓库最新版本，下载后由内置 Ed25519 公钥自动校验 `manifest.json.sig` 与二进制 SHA-256 哈希，由 `glxos-helper` 原子替换并带健康看门狗自动回滚。
- **离线升级**：无法直连 GitHub 的内网主机，可下载对应架构的 `glxos-update-linux-<arch>.tar.gz` 离线更新包，在面板「设置 → 系统更新 → 离线包上传」完成验签升级。

---

## 发布资产说明

每个 Release 均包含以下 8 个文件：

| 文件 | 说明 |
| :--- | :--- |
| `glxos-linux-amd64` | Linux `x86_64` 静态单二进制（`CGO_ENABLED=0`，内嵌前端） |
| `glxos-linux-arm64` | Linux `arm64` 静态单二进制（`CGO_ENABLED=0`，内嵌前端） |
| `glxos-update-linux-amd64.tar.gz` | `x86_64` 签名离线升级包（含二进制 + 清单 + 签名） |
| `glxos-update-linux-arm64.tar.gz` | `arm64` 签名离线升级包（含二进制 + 清单 + 签名） |
| `install-linux.sh` | Linux 双进程最小权限通用安装脚本 |
| `manifest.json` | 在线更新元数据与各架构 SHA-256 摘要 |
| `manifest.json.sig` | 对应 `manifest.json` 的 Ed25519 签名 |
| `SHA256SUMS.txt` | 全部发布资产的 SHA-256 校验清单 |

## License

MIT License