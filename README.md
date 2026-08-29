# Dev Pocket

一个无广告、浏览器本地优先的开发者工具箱，帮助快速处理时间戳、JSON、Base64 与常见网络拨测命令。

## 功能

- **时间工具**：显示当前时间；支持毫秒/秒时间戳与公元时间双向转换；可选择常见时区，一键复制结果。
- **JSON Studio**：格式化、压缩、转义和去转义 JSON / 文本，并在本地显示解析错误。
- **Base64**：基于 UTF-8 的文本编码与解码，支持中文和 Emoji。
- **网络拨测**：浏览器内 HTTPS 可达性探测，并生成 Ping、Telnet、MTR 的终端命令。

> 浏览器的安全模型不允许网页直接发起 ICMP、原始 TCP 或 MTR 请求。因此网络页的真实在线测试为 HTTPS 可达性；Ping、Telnet 与 MTR 命令可复制到本机终端运行。

## 本地运行

需要 Node.js 18 或更高版本。

```powershell
pnpm install
pnpm dev
```

浏览器打开终端显示的本地地址即可使用。生产构建：

```powershell
pnpm build
```

## 隐私

时间戳、JSON 和 Base64 的转换均在浏览器中完成，不会上传输入内容。网络探测仅会请求你主动填写的目标地址。

## 许可协议

本项目使用 [MIT License](LICENSE)。
