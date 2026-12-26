# 安卓桌宠 APP

[下载 APK](https://github.com/Jessicaisleep/columbina-pet/releases/latest/download/dsh-pet-mobile-debug.apk) · [查看发布说明与 SHA-256](https://github.com/Jessicaisleep/columbina-pet/releases/latest)

适用于 Android 7.0 或更高版本。安装包为调试签名的 `dsh-pet-mobile-debug.apk`，包名 `com.dshpet.mobile`。两个项目提供同一文件，只需安装一次。请从 Release 附件下载，源码压缩包中不含 APK。

## 首次连接

1. 电脑上启动 [Windows 独立版](https://github.com/Jessicaisleep/columbina-pet/releases/latest)。电脑和手机连入同一个可信局域网。
2. 右键桌宠打开 AI 设置，进入 **手机连接**，允许手机访问并保存。按提示重启后，点击 **生成配对码**。
3. 打开手机 APP，输入电脑设置页显示的地址和 6 位配对码。配对码 5 分钟内有效，只能使用一次。连接失败时，请核对地址、端口和网络，再生成新码。
4. 在 **切换** 里选择电脑和宠物。聊天记录按角色区分，切换电脑也会切换数据。

DSH 两只版的插件包不启动独立端的配对服务。如果插件界面没有“手机连接”，请使用上面的电脑独立版。两边的电脑端数据分开保存。

## 使用与权限

- APK 内置三组共 150 段动画。能切换的宠物由电脑端提供的列表决定。
- 悬浮桌宠需要“显示在其他应用上层”权限。语音功能需要麦克风权限。按需开启即可。
- 读屏会把可见文字摘要提供给配对电脑作为对话上下文。处理敏感内容时请关闭读屏。
- 模型服务需要自行设置。若不再使用某台手机，请在电脑端的已配对设备列表里移除它。
- 同签名的版本可以尝试覆盖安装。若系统拒绝更新，请先保留重要数据，避免直接卸载导致本地数据丢失。

角色素材不在代码的 MIT 许可范围内，详见 [许可与素材说明](../LICENSE)。
