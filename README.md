# 噜噜 · Lulu Capybara

噜噜是一只软萌、圆滚滚、安静治愈的水豚 Codex 宠物。它使用 Codex v2 动画格式，包含 9 种标准动画和 16 个观察方向。

![噜噜待机动画](previews/idle.gif)

![噜噜挥手动画](previews/waving.gif)

![噜噜的 16 个观察方向](previews/look-directions.png)

## 安装

### Petdex

Petdex 发布准备中，人工收录请求正在 [crafter-station/petdex#568](https://github.com/crafter-station/petdex/issues/568) 跟踪。审核通过后，这里会更新为最终的一条命令安装方式。当前请使用 GitHub Release 手动安装。

### GitHub Release：Windows

1. 从 [噜噜 v1.0.0 Release](https://github.com/xionghaibin2023-ai/lulu-capybara-codex-pet/releases/tag/v1.0.0) 下载 `lulu-capybara-v1.0.0.zip`。
2. 在下载目录打开 PowerShell，运行：

```powershell
Expand-Archive .\lulu-capybara-v1.0.0.zip -DestinationPath "$env:USERPROFILE\.codex\pets" -Force
```

### GitHub Release：macOS / Linux

1. 从 [噜噜 v1.0.0 Release](https://github.com/xionghaibin2023-ai/lulu-capybara-codex-pet/releases/tag/v1.0.0) 下载 `lulu-capybara-v1.0.0.zip`。
2. 在下载目录运行：

```bash
mkdir -p ~/.codex/pets
unzip lulu-capybara-v1.0.0.zip -d ~/.codex/pets
```

安装后打开 Codex，进入 **Settings → Appearance → Pets**，选择“噜噜”。

## 包格式

- Codex pet id：`lulu-capybara`
- 图集：WebP RGBA，1536×2288
- 布局：8 列 × 11 行，每格 192×208
- 版本：`spriteVersionNumber: 2`

下载后可使用 Release 中的 `SHA256SUMS.txt` 校验文件完整性。

## 作者与许可

作者：`xionghaibin2023-ai`

噜噜的宠物素材以 [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/) 许可发布。允许署名、非商业地分享和改编；使用时请注明是否作出修改。详见 [LICENSE.md](LICENSE.md)。
