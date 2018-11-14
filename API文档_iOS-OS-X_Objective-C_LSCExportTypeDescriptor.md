[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCExportTypeDescriptor

# LSCExportTypeDescriptor

- [简介](#Summary)

## Summary

导出类型描述，用于描述原生类型在lua中的表现形式。框架会根据该描述来对类型进行导出和并根据其对类型方法属性进行路由。该类型不需要开发者进行初始化，一旦原生类型实现[`LSCExportType`](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C_LSCExportType)则会将类型导出并创建对应的类型描述。

###### 继承

`LSCExportTypeDescriptor` > `NSObject`