


android
编译代码打包到手机     AwesomeProject文件目录使用cmd 输入命令  react-native run-android
小米手机小米系统报错：
* What went wrong:
Execution failed for task ':app:installDebug'.
> com.android.builder.testing.api.DeviceException: com.android.ddmlib.InstallException: Failed to establish session

解决办法：小米手机设置里-------开发者选项---------启用MIUI优化关闭

见：http://blog.csdn.net/eric_niezhangyu/article/details/51692297
