# [ v1.0.19](https://github.com/Cateners/tiny_computer/releases/tag/v1.0.19)

如果你想使用小小电脑，只需下载安装下面的tiny-computer-xfce.apk即可！

如果遇到黑屏的问题，请提一个issue告诉我。

因为关闭垂直同步疑似解决了黑屏问题，所以我将不再提供lxqt版本。

如果你已经安装了v1.0.10及以后的版本，可以尝试更新到此版本，可能有问题也可能没问题，建议首先做好备份。

更早的版本请卸载后再安装。

给特定用户的信息
如果你想从v1.0.10及以后的版本升级，请务必在启动后进行重置启动命令(在高级设置)和重新安装引导包(在全局设置)操作，否则新功能可能无法使用。

默认情况下，即使更新了本软件，引导包、快捷指令、容器系统也并不会被更新。

软件只支持arm64设备，默认用户tiny密码tiny，vnc端口5904密码12345678，novnc端口36082，pulseaudio端口4718，Termux X11占用端口7897；本软件不会和termux冲突。

详细改进
软件本体的改进
切换微信至官方测试版；
这次的版本不再需要伪装系统到UOS了；
旧版本升级注意：最好卸载掉之前的UOS微信。
添加了清理apt缓存的指令；
跨架构/跨系统支持改为Windows支持；
现在直接使用Hangover运行Windows软件，所以移除了Box64/Box86/Wine等程序的相关指令；
旧版本升级注意：移除所有之前的安装。
减少了横屏时显示的宽度，应该能优化横屏显示；
修复Termux:X11作为独立的Task出现。
容器的改进
更新Debian到12.8版本，更新了软件包；
修复了xfce使用Termux:X11时占用过高的问题；
旧版本升级注意：请把底部面板的电量管理插件移除（右键-面板-面板首选项-项目）。
应该彻底修复了中文偶尔会失效的问题。
不过保险起见我还是保留了修复中文的快捷指令；
旧版本升级注意：把/etc/locale.gen文件里包含zh_CN.UTF-8的那行代码解除注释。

Assets 6

[debian-xfce.tar.xz](https://github.com/Cateners/tiny_computer/releases/download/v1.0.19/debian-xfce.tar.xz)
876 MB
3 days ago

[tiny-computer-gxde.apk](https://github.com/Cateners/tiny_computer/releases/download/v1.0.19/tiny-computer-gxde.apk)
1.83 GB
3 days ago

[tiny-computer-xfce.apk](https://github.com/Cateners/tiny_computer/releases/download/v1.0.19/tiny-computer-xfce.apk)
965 MB
3 days ago

[tiny-computer-xfce.apk.sha1](https://github.com/Cateners/tiny_computer/releases/download/v1.0.19/tiny-computer-xfce.apk.sha1)
40 Bytes
3 days ago

Source code
(zip)
3 days ago

Source code
(tar.gz)
3 days ago

8 people reacted