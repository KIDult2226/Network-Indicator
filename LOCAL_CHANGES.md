# 本地改动说明（KIDult2226/Network-Indicator）

上游：`gemb0-0/Network-Indicator`  
工作分支：`main`（代码提交 `7885112`，本文件为后续文档提交）  
完整汇总：<https://github.com/KIDult2226/desktop-env-forks>

## 目标

在 DMS 顶栏网络弹层里显示逐进程网速，并补中文化和更宽的弹层。

## 已实现

- 下载/上传卡片后新增“进程”卡，数据来自 `NetUsageService` 的 per-socket 统计，取前 8 行。
- 总计/下载/上传按钮切换 `NetUsageService.sortBy`，点击与方向键共用 `selectItem`。
- 打开 popout 才启动 1.2s 轮询，关闭即停止。
- popout 宽度 420；插件自带 `translations/zh_CN.json`（约 50 条）。
- 顶部大卡片仍是网卡总量（`/proc/net/dev`），进程行是 per-socket，数值本来不相等。

## 验证

- 本机 DMS：`dms ipc call widget toggle networkIndicator` 打开弹层；用键盘切换排序并截图确认行序（总计→下载→上传）。
- 汉化通过 `I18n.trFor("networkIndicator", …)`，PluginService 自动注册。

## TODO

- 向上游 `gemb0-0/Network-Indicator` 开 PR；目前只有 fork。
- 增加“进程统计口径”说明，避免用户把网卡总量与 per-socket 总量对比。
- DMS 插件 API 变更后重新验证 `popout` 生命周期。

## 复现

```bash
git clone https://github.com/KIDult2226/Network-Indicator.git
```
