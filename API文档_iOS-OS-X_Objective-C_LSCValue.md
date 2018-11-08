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

创建包含`nil`的`LSCValue`对象。在给lua传递一个`nil`值时，可以通过该方法创建对象并传给lua层。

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

创建包含数值的`LSCValue`对象。其传入值为`NSNumber`类型，可以包含整型或者浮点型，在lua层统一表现为`number`类型。

###### 声明

`+ (instancetype)numberValue:(NSNumber *)numberValue;`

###### 参数

- numberValue: `NSNumber`类型对象，可将整型值或浮点型值封装到该对象中传入方法。

###### 返回值

包含数值的`LSCValue`对象实例

---

### booleanValue:

创建包含布尔值的`LSCValue`对象。在Objective-C中的`YES`和`NO`，会分别对应lua中的`true`和`false`

###### 声明

`+ (instancetype)booleanValue:(BOOL)boolValue;`

###### 参数

- boolValue: 布尔值`YES`或`NO`

###### 返回值

包含布尔值的`LSCValue`对象实例

---

### stringValue:

创建包含字符串的`LSCValue`对象。

###### 声明

`+ (instancetype)stringValue:(NSString *)stringValue;`

###### 参数

- stringValue: 字符串

###### 返回值

包含字符串的`LSCValue`对象实例

---

### integerValue:

创建包含整型值的`LSCValue`对象。该方法允许传入一个整型数值来初始化对象，由于lua中所有数值类型都使用`number`（浮点数）来表示，因此在传递给lua后会进行转换。

###### 声明

`+ (instancetype)integerValue:(NSInteger)integerValue;`

###### 参数

- integerValue: 整型值

###### 返回值

包含整型值的`LSCValue`对象实例

---

### arrayValue:

创建包含数组(`NSArray`类型)的`LSCValue`对象。数组中的元素可以为任意类型，LSC会根据实际情况来解析并转换到lua对应的数据类型。

###### 声明

`+ (instancetype)arrayValue:(NSArray *)arrayValue;`

###### 参数

- arrayValue: 数组对象

###### 返回值

包含数组的`LSCValue`对象实例

###### 示例

```
NSArray *arr = @[@1024, @"Hello World"];
LSCValue *arrayVal = [LSCValue arrayValue:arr];
```

---

### dictionaryValue:

创建包含字典(`NSDictionary`类型)的`LSCValue`对象。字典中的元素可以为任意类型，LSC会根据实际情况来解析并转换到lua对应的数据类型。

###### 声明

`+ (instancetype)dictionaryValue:(NSDictionary *)dictionaryValue;`

###### 参数

- dictionaryValue: 字典对象

###### 返回值

包含字典的`LSCValue`对象实例

###### 示例

```
NSDictionary *dict = @{@"key1" : @1024, @"key2" : @"Hello World"};
LSCValue *dictVal = [LSCValue dictionaryValue:dict];
```

---




