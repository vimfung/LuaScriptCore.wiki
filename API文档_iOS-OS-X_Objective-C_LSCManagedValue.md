[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCManagedValue

# LSCManagedValue

- [简介](#Summary)
- [构造器](#Constructor)
  - [initWithValue:context:](#initwithvaluecontext)
- [属性](#Properties)
  - [source](#source)

## Summary

该类型是为了使lua中的对象生命周期更加自然地融合到原生层中而设计。在ARC模式下，Objective-C所编写的代码都不需要调用`retain`和`release`方法来引用和释放对象。而[`LSCContext`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Objective-C_LSCContext)中所提供的[`retainValue:`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Objective-C_LSCContext#retainvalue)和[`releaseValue:`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Objective-C_LSCContext#releasevalue)方法在此模式下显得有些突兀，因此`LSCManagedValue`的诞生就是为了让这种引用次数机制向ARC模式靠拢。在需要引用的lua变量中，可以使用该类型实例化来持有变量，直到实例比销毁回收时，lua变量也会得到释放。

###### 继承

`LSCManagedValue` > `NSObject`

## Constructor

### initWithValue:context:

通过指定要引用的值对象[`LSCValue`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Objective-C_LSCValue)和指定的上下文对象来初始化一个`LSCManagedValue`实例。实例一旦创建就会对[`LSCValue`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Objective-C_LSCValue)所指定的值进行引用，直到实例销毁才将值进行释放操作。

###### 声明

```objc
- (instancetype)initWithValue:(LSCValue *)value context:(LSCContext *)context;
```

###### 参数

- value: 需要应用的值对象
- context: 上下文对象

###### 返回值

新创建的`LSCManagedValue`对象

## Properties

### source

被引用的值对象。`LSCManagedValue`不是直接对原始值进行管理，而是对封装原始值的`LSCValue`对象进行管理。可以通过这个属性来获取到原始的值。

###### 类型

[`LSCValue`](https://github.com/vimfung/LuaScriptCore/wiki/API文档_iOS-OS-X_Objective-C_LSCValue)