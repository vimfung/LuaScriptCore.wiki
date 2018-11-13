[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCExportTypeDescriptor

# LSCExportTypeDescriptor

- [简介](#Summary)
- [构造器](#Constructor)
- [实例方法](#Instance-methods)

## Summary

导出类型描述，用于描述原生类型在lua中的表现形式。框架会根据该描述来对类型进行导出和并根据其对类型方法属性进行路由。

###### 继承

`LSCExportTypeDescriptor` > `NSObject`

## Constructor

### initWithTypeName:nativeType:

通过该初始化方法可以构造一个导出类型，其要求传入类型名称和原生类型来进行一个映射绑定。其中类型名称为在lua中使用的名称，如果你传入带有命名空间类型名称，则会被转换为以"_"连接的类型名称，如：`cn.vimfung.lua.Person`，在lua中就会变成`cn_vimfung_lua_Person`。

###### 声明

```objc
- (instancetype)initWithTypeName:(NSString *)typeName nativeType:(Class)nativeType;
```

###### 参数

- typeName: 类型名称，表示导出到lua中的名称，一旦导出即可使用该名称来访问类型。
- nativeType: 对应映射的原生类型。

###### 返回值

新创建的导出类型实例



## Instance Methods
