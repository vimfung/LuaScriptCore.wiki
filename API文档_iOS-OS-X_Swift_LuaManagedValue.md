[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Swift) > LuaManagedValue

# LuaManagedValue

- [简介](#Summary)
- [构造器](#Constructor)
  - [init(source:, context:)](#initsource-context)
- [属性](#Properties)
  - [source](#source)

## Summary

该类型是为了使lua中的对象生命周期更加自然地融合到原生层中而设计。在Swift中所有对象都是自动管理对象的生命周期。而[`LuaContext`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Swift_LuaContext)中所提供的[`retainValue(value:)`](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Swift_LuaContext#retainvaluevalue)和[`releaseValue(value:)`](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Swift_LuaContext#releasevaluevalue)方法在此模式下显得有些突兀，因此`LuaManagedValue`的诞生就是为了让这种引用次数机制向Swift的内存管理模式靠拢。在需要引用的lua变量中，可以使用该类型实例化来持有变量，直到实例比销毁回收时，lua变量也会得到释放。

###### 继承

`LuaManagedValue` > `NSObject`

## Constructor

### init(source:, context:)

通过指定要引用的值对象[`LuaValue`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Swift_LuaValue)和指定的上下文对象来初始化一个`LuaManagedValue`实例。实例一旦创建就会对[`LuaValue`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Swift_LuaValue)所指定的值进行引用，直到实例销毁才将值进行释放操作。

###### 声明

```swift
init(source : LuaValue, context : LuaContext)
```

###### 参数

- source: 需要应用的值对象
- context: 上下文对象

###### 返回值

新创建的`LuaManagedValue`对象

## Properties

### source

被引用的值对象。`LuaManagedValue`不是直接对原始值进行管理，而是对封装原始值的`LuaValue`对象进行管理。可以通过这个属性来获取到原始的值。

###### 类型

[`LuaValue`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Swift_LuaValue)