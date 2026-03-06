# 三叶草远程管理服务

`admin` 负责 HMAC 鉴权和创建 session，`controller` 负责 claim、owner 绑定、WebSocket 数据面、SSH 会话接入和前端静态资源分发。仓库采用单 Go 模块加一个 Vue 3 前端工程。

## 目录

- `cmd/admin` / `cmd/controller`
- `internal/domain`
- `internal/infrastructure/session`
- `internal/infrastructure/httpadmin`
- `internal/infrastructure/httpcontroller`
- `internal/infrastructure/bridge/sshbridge`
- `internal/infrastructure/bridge/rdpbridge`
- `rdp-helper`
- `web`
- `docs/*.example.yaml`

## 依赖

- Go 1.25+
- Node.js 22+
- FreeRDP helper 与系统库: 仅 RDP 运行时需要

## RDP Helper 构建

`rdp-helper` 是固定的 `libfreerdp` 子进程桥接工程，使用 CMake 构建。

```bash
cd rdp-helper
cmake -S . -B build
cmake --build build --config Release
```

然后在 `docs/controller.example.yaml` 中把 `rdp.helperCommand` 指向生成的 helper，例如：

```yaml
rdp:
  helperCommand: "D:/path/to/rdp-helper/build/Release/rdp-helper.exe"
  enhancedSession:
    addressTemplate: "{host}/{vmid}"
    defaultPort: 3389
```

## 启动

```bash
go run ./cmd/controller -config docs/controller.example.yaml
go run ./cmd/admin -config docs/admin.example.yaml
```

```bash
cd web
npm install
npm run build
```

前端构建产物输出到 `web/dist`，controller 直接托管。

## 当前实现

- SSH 主路径可运行，支持 PTY、resize、粘贴、vim/top/less/nano 等全屏程序。
- WebSocket 使用 `type(uint16)+length(uint32)+payload` 二进制帧。
- 首次 claim 成功后写入 HttpOnly owner cookie，同一用户可断线重连；其他用户会被拒绝。
- RDP helper 已接入 FreeRDP 真实主循环，支持矩形更新、键鼠滚轮、动态分辨率、文本剪贴板和光标形状同步。
- `enhanced_session` 使用固定配置模板把 `{host}` 和 `{vmid}` 解析成目标地址，不引入插件层。
- 音频帧协议已保留浏览器 PCM 播放路径；当前 helper 仍只桥接系统 beep，尚未输出完整 `rdpsnd` PCM 流。
"# Clover" 
