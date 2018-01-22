统接SDK接入遇到的问题
ANDROID:
Q：统接接入ShareSDK 选择QQ分享完成后返回游戏会显示两个选择IOCN。
A：AndroidManifest.xml 配置文件中 涵盖以下重复代码配置，删除其中一段问题修复。


Q：统接加入ShareSDK YSDK渠道微信登录游戏白屏重启。
A：清单配置文件包含多余WXEntryActivity 微信回调类配置，去除ShareSDK 保留YSDK 回调配置问题修复。 


Q：Unity3D 游戏接入统接SDK 在支付界面下官网渠道支付完成后 无法收到客户端支付回调。
A：回传给Unity3D的回调已经发送，但是由于当前还停留在支付界面Activity回调被阻断，界面关闭后可正常接收（SDK回调回传机制游戏可忽略）