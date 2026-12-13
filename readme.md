# 初春图床 OneImg · Picora 插件

![插件图标](assets/icon.svg)

为 [Picora](https://github.com/alnitak44/Picora) 添加 [OneImg 初春图床](https://github.com/onexru/oneimg) 支持的原生插件。
用站点后台生成的 **API Token** 上传图片，返回的链接、缩略图和图片 ID 随上传记录保存，可在图片详情里删除云端图片。

> 当前为 **测试版**（1.0.0-beta.1）：上传与云端删除已按 OneImg 的公开 API 实现，接口若调整可能失效，反馈请附诊断日志。

## 功能

- 一个插件类型可建多组配置（不同站点、不同 Token 互不干扰）
- 自动解析 `url` / `thumbnail_url` / `id`，缩略图与图片 ID 一并保存
- 支持单张图片云端删除（调用 `DELETE /api/images/:id`）
- 单张上传失败时按站点返回的 `error_code` / `message` 给出可读错误，不误判成功
- 网络权限绑定用户填写的图床地址，不使用通配主机

## 安装

1. 在 Picora「插件中心 → 模块仓库」安装「初春图床 OneImg」；
2. 或下载 Release 里的 `oneimg-<版本>.picora-plugin.zip`，在「安装插件」中导入；
3. 打开「仓库 → 添加配置」，选择「初春图床 OneImg」，填写图床地址与 API Token。

## 站点准备

1. **开启 API**：登录 OneImg 后台，在「设置 → API」页签启用 API。未开启时所有带 Token 的请求都会返回 401。
2. **生成 API Token**：在同一页签点击生成，Token 以 `oi_` 开头，默认有效期 30 天；按需选择 7 / 30 / 90 / 365 天或永久有效。
3. **确认权限范围**：新 Token 默认包含 `image:read`、`upload:write`、`image:delete`。要使用云端删除，Token 必须含 `image:delete`；**v4.0.2 及更早版本生成的 Token 不含该权限**，请重新生成（重新生成会吊销旧 Token）。
4. **图片格式**：OneImg 只接受 JPEG / PNG / GIF / WebP（按文件内容校验），单文件默认上限 10 MiB（后台可下调，硬上限 32 MiB），单边不超过 8192 px，总像素不超过 1600 万。

## 配置项

| 配置项 | 说明 |
| :--- | :--- |
| 图床地址 | OneImg 站点访问地址，例如 `https://img.example.com`，即部署时配置的 `APP_URL`。不要带 `/api`，不要带查询参数或 `#` |
| API Token | 后台「设置 → API」生成的 Token，以 `oi_` 开头，不是登录密码 |

## 上传流程

- 请求：`POST {图床地址}/api/upload/images`，multipart，文件字段 `file`，请求头 `Authorization: Bearer <Token>`
- 判定：HTTP 200 且响应 `data.files[0].success` 为 `true`（OneImg 在所有文件都失败时返回 HTTP 400，部分失败时返回 200）
- 记录：`data.files[0].url` 图片链接、`thumbnail_url` 缩略图、`id` 图片 ID（用于删除）
- 相对链接会按上传接口地址补全

## 云端删除

1. 在「插件中心 → 初春图床 OneImg → 插件详情」开启**同步删除云端图片**（安装或更新后默认关闭）。
2. 之后在图片详情点「删除云端图片」，或从相册删除记录。
3. 只能删除同一配置组上传、且配置未修改过的图片；服务端还会校验图片归属，普通账号的 Token 只能删除自己上传的图片。

限制：Token 需含 `image:delete` 权限；开启「多存储同步」时，删除会先清理各存储副本，若有副本删除失败会返回 502 并保留记录，可稍后重试。

## 常见问题

| 现象 | 处理 |
| :--- | :--- |
| 401 | Token 填错、已过期，或后台未开启 API |
| 403 | Token 缺少对应权限；删除时报 403 多半是旧 Token 没有 `image:delete` |
| `file_too_large` | 超过后台单文件上限，压缩后重试 |
| `image_dimensions` | 超过 8192 px 或 1600 万像素，先缩小尺寸 |
| `unsupported_format` | 不是 JPEG / PNG / GIF / WebP，或内容与扩展名不符 |
| `quota_exceeded` | 账号上传配额用尽，删图或联系管理员调整配额 |
| `storage_failed` / `record_failed` | 存储源写入或记录保存失败，稍后重试或检查存储配置 |
| 429 / 503 | 服务器上传槽或转码繁忙，稍后重试 |
| 404 / 返回 HTML | 图床地址填错，或反向代理没有把 `/api` 转发到 OneImg |

更多细节见「设置 → 诊断日志」，日志不会写入 Token 与响应正文。

## 权限与安全

- 网络权限绑定「图床地址」配置项的协议、主机与端口，不使用通配主机
- 允许明文 HTTP，便于内网 / 测试环境；公网建议 HTTPS
- 仅读取用户主动选择的上传文件，不枚举本地文件、不执行脚本
- 云端删除需用户单独授权，只能删除本插件、本配置组上传的单张图片
- API Token 只能访问图片相关接口，但请勿使用管理员账号的 Token 分发给别人

## 开发

```text
.
├── plugin.json       插件元信息
├── uploader.json     程序入口：配置字段、权限、上传与删除请求
├── readme.md         本文档（同时打进插件包）
├── LICENSE
├── assets/icon.svg   图标
├── tools/pack.ps1    打包脚本
└── docs/开发说明.md   接口细节、设计取舍与发布流程
```

打包：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\pack.ps1 -Force
```

输出 `releases/oneimg-<版本>.picora-plugin.zip` 并打印 SHA256。插件协议见 [Picora 插件开发文档](https://github.com/alnitak44/Picora/blob/main/docs/PLUGINS.md)。

## 致谢与许可

- 图床程序：[onexru/oneimg](https://github.com/onexru/oneimg)（MIT）

本仓库代码以 MIT 许可发布，详见 [LICENSE](LICENSE)。

> 非官方插件，与 OneImg 项目无隶属关系，仅调用其公开 API。
