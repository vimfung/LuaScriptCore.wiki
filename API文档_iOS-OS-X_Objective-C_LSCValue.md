[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCValue

# LSCValue

## Summary

所有原生层与lua层的数据交互主要由该类型来封装和传递（对于导出类型也一样，只是在方法参数传入和返回时由`LSCContext`自动封装，不需要开发者介入）。其统一了交互中传输的数据类型，帮助开发者快速理解并对其进行使用。

###### 继承

`LSCValue` > `NSObject`

## Constructor

`LSCValue`不能使用构造来进行对象初始化，需要使用其提供的一系列类方法来进行对象构造。

## Class Methods

### nilValue

创建包含`nil`的对象。在给lua传递一个`nil`值时，可以通过该方法创建对象并传给lua层。

###### 声明

`+ (instancetype)nilValue;`

###### 返回值

包含`nil`的`LSCValue`对象实例

###### 示例

下例演示在注册方法中返回`nil`到lua层

```
[context registerMethodWithName:@"testMethod" block:^LSCValue* (NSArray<LSCValue *> *arguments) {

    return [LSCValue nilValue];

}];
```

---

### numberValue:

创建包含数值类型的对象。



