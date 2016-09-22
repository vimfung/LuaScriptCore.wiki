# 集成说明

1. 下载源码到本地
2. 打开Release目录，然后根据需要选择iOS或者OSX目录。
3. 直接拖动目录到XCode的工程下进行导入，导入时记得勾选"Copy items if needed"。
4. 导入成功后则可以正常使用LuaScriptCore了。

### 关于重新编译的问题

本项目提供的库是基于XCode 8.0进行编译的，如果想要要低于XCode 8.0上能够成功编译，需要进行库的重新编译，请根据下面的步骤实现：

1. 打开Source/iOS_OSX/目录中的LuaScriptCore项目文件。
2. 选择你想要重新编译的平台，如果是iOS则选择LuaScriptCore-iOS-output的sheme，如果是OS X则选择LuaScriptCore-OSX-output的sheme。
3. Command + B 进行重新编译，编译后的库文件和头文件会放到Release目录下替换原有的文件。

# 使用说明