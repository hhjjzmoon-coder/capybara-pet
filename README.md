# 水豚桌宠（Capybara Pet）

一只住在你桌面上的小水豚：会走路、会打字、会听歌、会看视频，还能被你摸头、戳肚子、喂橘子。

![水豚](assets/capybara-front.png) ![柯基](assets/corgi-front.png) ![橘猫](assets/orangecat-front.png)

## 下载

**Windows 10/11 推荐：** [从 Microsoft Store 免费安装](https://apps.microsoft.com/detail/9P1Z610ZVF64)，自动更新，无需解压。

也可以前往 [Releases](https://github.com/hhjjzmoon-coder/capybara-pet/releases/latest) 下载：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 (x64) | `capybara-pet-win-1.0.0.zip` | 解压整个文件夹后双击 `水豚桌宠.exe` |
| macOS 12+ (Intel) | `capybara-pet-macos-1.0.0.dmg` | 拖入「应用程序」即可 |

> ⚠️ 本程序由个人开发者制作，未购买代码签名证书。
> - Windows 首次运行若提示「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」。
> - macOS 首次打开请右键 →「打开」→「仍要打开」。

## 功能

- **互动**：拖动、摸头（点上半身）、戳肚子（点下半身）、连点 5 下生气
- **自动反应**：你打字时敲键盘、写代码时专注、听歌时戴耳机、看视频时戴 3D 眼镜吃爆米花、深夜犯困、删文件时跑去扔垃圾、电量低时提醒充电
- **小道具**：喂橘子、说说心情、泡温泉、耍酷
- **多套形象**：水豚（原版）、皮卡丘、橘猫、狸花猫、田园犬、柯基，还支持从你自己的图片导入新形象（自动抠背景）
- **桌面体验**：随机散步、始终置顶、鼠标穿透、安静模式、大小三档、开机自启、创建桌面快捷方式

## Windows 使用方法

1. 下载 `capybara-pet-win-1.0.0.zip` 并**完整解压**（不要只拷 exe，旁边的 dll / resources 是运行必需的）
2. 双击 `水豚桌宠.exe`
3. 右键桌宠打开完整菜单；双击托盘图标可显示/隐藏
4. 设置保存在 `%APPDATA%\capybara-pet-win\`，删除该文件夹即恢复出厂设置

## Scoop 安装（Windows）

```powershell
scoop bucket add capybara https://github.com/hhjjzmoon-coder/scoop-bucket
scoop install capybara-pet
```

## 技术说明

- Windows 版基于 Electron 45 打包（win32-x64，仅支持 64 位 Windows 10/11）
- macOS 版为原生 x86_64 程序，需要 macOS 12 及以上
- 已移除全部遥测，程序不联网

## 许可证

[MIT](LICENSE)
