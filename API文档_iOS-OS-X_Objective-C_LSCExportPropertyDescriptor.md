[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCExportPropertyDescriptor

# LSCExportPropertyDescriptor

- [简介](#Summary)

## Summary

导出属性描述，用于描述导出类型的导出属性相关信息。该类型不需要开发者进行初始化，一旦原生类型实现[`LSCExportType`](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C_LSCExportType)则会将类型导出，并生成对应的导出属性的描述对象。

###### 继承

`LSCExportPropertyDescriptor` > `NSObject`