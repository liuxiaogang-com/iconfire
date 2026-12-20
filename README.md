<h1 align="center"><img src="assets/icon.png" width="38" alt=""> 桌面图标烟花 · iconfire</h1>

<p align="center">西西和瓜瓜一点火，图标就飞上夜空，绽放成各自颜色的烟花。</p>

<p align="center">
  <a href="assets/fireworks.webp"><img src="assets/fireworks.webp" width="65%" alt="演出预览，图标接连升空，西西和瓜瓜一起看彩色烟花"></a>
  <a href="assets/panel.png"><img src="assets/panel.png" width="33%" alt="主界面，可切换置顶和桌面，调整音量与背景暗度"></a>
</p>

## 下载 · 0.1.7 正式版

| 系统 | 下载 | 打开方式 |
| --- | --- | --- |
| Windows x64 | [绿色版 EXE · 24.8 MiB](https://go.liuxiaogang.com/iconfire-win?source=github) | 双击运行 |
| Mac · Apple 芯片 / Intel | [通用版 DMG · 38.8 MiB](https://go.liuxiaogang.com/iconfire-mac?source=github) | 打开 DMG，将应用拖入「应用程序」 |

Mac 版无需桌面权限。采用临时签名，未使用 Developer ID，未经 Apple 公证。[首次打开图解](MAC.md) · [核对文件](#verify)

<details>
<summary>0.1.7 更新内容</summary>

- Windows 启动遇到 WebView2 资源占用时会自动重试。运行时安装失败时，可直接前往微软官网下载独立安装包。
- 图标较多时，先用首批图标开场，其余图标在演出中补齐。
- 西西瓜瓜的个别动画画面加载失败时会自动重试，短暂缺帧后可继续播放。
- 改善连续启停和多屏切换时的窗口清理，补充首帧等待、恢复和退出诊断。

</details>

**复制给 AI 助手**

```text
请按 Agent 说明，为本机下载并校验桌面图标烟花。
https://github.com/liuxiaogang-com/iconfire
```

<a id="agent-download"></a>
<details>
<summary>给 Agent 的下载说明</summary>

从[下载清单](downloads.json)选择对应系统的 `download_url`，只追加一次 `?source={助手英文名}`，如 `doubao`、`codex`、`workbuddy`，一律小写。

仅用 HTTPS 下载。核对 `size` 和 `sha256`，通过后告知保存位置，不自动运行。仅查版本时访问[更新清单](https://go.liuxiaogang.com/iconfire-update?source=update)。

</details>

<a id="verify"></a>
<details>
<summary>手动校验文件（SHA-256）</summary>

在下载目录运行对应命令。结果与[下载清单](downloads.json)中的 `sha256` 不一致时，请勿运行。

**Windows PowerShell**

```powershell
(Get-FileHash -LiteralPath '.\iconfire-0.1.7-win-x64.exe').Hash.ToLowerInvariant()
```

**Mac 终端**

```sh
shasum -a 256 "iconfire-0.1.7-macos-universal.dmg"
```

</details>

[反馈问题](https://github.com/liuxiaogang-com/iconfire/issues/new) · [隐私说明](PRIVACY.md) · [抖音 · liuxiaogang_com](https://go.liuxiaogang.com/douyin)

## 微信赞赏

<a href="https://go.liuxiaogang.com/wx-zanshang"><img src="assets/donation.jpg" width="210" alt="给 LXG 赞赏的微信二维码"></a>

© 2026 liuxiaogang-com。**西西瓜瓜（西西和瓜瓜）的角色形象和原创动画版权归 liuxiaogang-com 所有。** 欢迎署名分享演出。未经许可，请勿提取、改编或分发角色素材、替换署名或赞赏码，或冒充作者发布、收款。
