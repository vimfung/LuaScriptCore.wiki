[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_Android_Java) > LuaValue

# LuaValue

- [简介](#Summary)
- [构造器](#Constructor)
- [属性](#Properties)
  - [valueType](#valuetype)
- [类方法](#Class-Methods)
  - [nilValue](#nilvalue)
  - [numberValue:](#numbervalue)
  - [booleanValue:](#booleanvalue)
  - [stringValue:](#stringvalue)
  - [integerValue:](#integervalue)
  - [arrayValue:](#arrayvalue)
  - [dictionaryValue:](#dictionaryvalue)
  - [dataValue:](#datavalue)
  - [pointerValue:](#pointervalue)
  - [functionValue:](#functionvalue)
  - [tupleValue:](#tuplevalue)
  - [typeValue:](#typevalue)
  - [objectValue:](#objectvalue)
- [实例方法](#Instance-methods)
  - [toObject](#toobject)
  - [toString](#tostring)
  - [toNumber](#tonumber)
  - [toInteger](#tointeger)
  - [toDouble](#todouble)
  - [toBoolean](#toboolean)
  - [toData](#todata)
  - [toArray](#toarray)
  - [toDictionary](#todictionary)
  - [toPointer](#topointer)
  - [toFunction](#tofunction)
  - [toTuple](#totuple)
  - [toType](#totype)

## Summary

所有原生层与lua层的数据交互主要由该类型来封装和传递（对于导出类型也一样，只是在方法参数传入和返回时由`LuaContext`自动封装，不需要开发者介入）。其统一了交互中传输的数据类型，帮助开发者快速理解并对其进行使用。

###### 包

`cn.vimfung.luascriptcore`

###### 继承

`LuaValue` > `NSObject`

## Constructor

### LuaValue()

创建包含`null`的`LuaValue`对象。在给lua传递一个`nil`值时，可以通过该方法创建对象并传给lua层。

###### 声明

```java
LuaValue ();
```

###### 返回值

包含`null`的`LuaValue`对象实例

###### 示例

下例演示在注册方法中返回`nil`到lua层

```java
context.registerMethod("testMethod", new LuaMethodHandler() {
    @Override
    public LuaValue onExecute(LuaValue[] arguments) {
       return new LuaValue();
    }
});
```
---

### LuaValue (value)

创建包含某种类型数据(包含整型、浮点型、布尔型、字符串、二进制数组、数组、字典、`LuaPointer`、`LuaFunction`、`LuaTuple`等)的`LuaValue`对象。其中lua中整型会以`number`表示，同时也没有对应的二进制数据类型，会转换成`string`类型存储。

###### 声明

```java
LuaValue (Integer value);
LuaValue (Long value);
LuaValue (Double value);
LuaValue (Boolean value);
LuaValue (String value);
LuaValue (byte[] value);
LuaValue (Byte[] value);
LuaValue (List<?> value);
LuaValue (Map<?, ?> value);
LuaValue (LuaPointer value);
LuaValue (LuaFunction value);
LuaValue (LuaTuple value);
LuaValue (Object value);
```

###### 参数

- value: 任意数据类型

###### 返回值

新创建的`LuaValue`对象实例

## Instance Methods

### valueType

表示包含值的类型，为枚举类型，取值如下：

|名称|说明|
|---|---|
|`LuaValueType.Nil`|空值，`nil`|
|`LuaValueType.Number`|数值类型|
|`LuaValueType.Boolean`|布尔类型|
|`LuaValueType.String`|字符串类型|
|`LuaValueType.Array`|数组类型|
|`LuaValueType.Map`|字典类型|
|`LuaValueType.Pointer`|指针类型|
|`LuaValueType.Object`|对象类型|
|`LuaValueType.Integer`|整型|
|`LuaValueType.Data`|二进制数据类型|
|`LuaValueType.Function`|方法类型|
|`LuaValueType.Tuple`|元组类型|

###### 声明

```java
LuaValueType valueType ();
```

###### 返回

值的类型

---

### toInteger

将包含的值转换为整型值并返回，有以下几种情况：

1. 为数值类型，直接转换
2. 为字符串类型，当只包含数字内容，则直接转换，否则为0
3. 为对象或指针类型，返回对象或指针的地址值。

###### 声明

```java
long toInteger();
```

###### 返回值

转换后的整型值

---

### toDouble

将包含的值转换为浮点数并返回，有以下几种情况：

1. 为数值类型，直接转换
2. 为字符串类型，当只包含数字内容，则直接转换，否则为0
3. 为对象或指针类型，返回对象或指针的地址值。

###### 声明

```java
double toDouble();
```

###### 返回值

转换后的浮点数

---

### toBoolean

将包含的值转换为布尔值并返回，有以下几种情况:

1. 为数值类型时，当数值为0则转换为`false`，否则为`true`
2. 为字符串类型时，当字符串内容为不为零的数值字符串,"YES","true"时为`true`，其他的为`false`
3. 非上述两种类型时，如果值不为`null`则为`true`，否则为`false`

###### 声明

```java
boolean toBoolean();
```

###### 返回值

转换后的布尔值

---

### toString

将包含的值转换为字符串并返回。有以下几种情况：

1. 为数值类型，直接转换为对应数字的字符串
2. 为字符串类型，直接返回
3. 为指针类型，返回指针的地址字符串
4. 为对象类型，返回对象描述信息

###### 声明

```java
String toString();
```

###### 返回值

转换后的字符串

---

### toByteArray

将包含的值转换为二进制数据并返回。有以下几种情况:

1. 为二进制数据类型，直接返回
2. 为字符串类型，转换为UTF8编码的二进制数据
3. 非上述类型，返回`null`

###### 声明

```java
byte[] toByteArray();
```

###### 返回值

转换后的二进制数据。

---

### toArrayList

返回包含的数组对象。如果非数组类型`LuaValue`对象，则返回`null`。

###### 声明

```java
ArrayList toArrayList();
```

###### 返回值

数组对象

---

### toList

返回包含的数组对象。如果非数组类型`LuaValue`对象，则返回`null`。

###### 声明

```java
List<?> toList();
```

###### 返回值

数组对象

---

### toHashMap

返回包含的哈希表对象。如果非哈希表类型`LuaValue`对象，则返回`null`。

###### 声明

```java
HashMap toHashMap();
```

###### 返回值

`HashMap`对象

---

### toMap

返回包含的`Map`对象。如果非`Map`类型`LuaValue`对象，则返回`null`。

###### 声明

```java
Map<?, ?> toMap();
```

###### 返回值

`Map`对象

---

### toObject

将包含的值转换为对象并返回。这种方式可以获取`LSCValue`所包含的值，在不关心值类型的情况下可以使用。

###### 声明

```objc
- (id)toObject;
```

###### 返回

转换后的对象

---



### toNumber

将包含的值转换为数值并返回。有以下几种情况：

1. 为数值类型，直接转换
2. 为字符串类型，当只包含数字内容，则直接转换，否则为0
3. 为对象或指针类型，返回对象或指针的地址值。

###### 声明

```objc
- (NSNumber *)toNumber;
```

###### 返回值

转换后的数值

---

### toPointer

将包含的值转换为指针并返回。如果是指针类型`LSCValue`对象则直接返回，否则返回值的指针地址并封装为`LSCPointer`返回。

###### 声明

```objc
- (LSCPointer *)toPointer;
```

###### 返回值

转换后的指针对象。

---

### toFunction

返回包含的lua方法，如果非lua方法类型的`LSCValue`对象，则返回`nil`。

###### 声明

```objc
- (LSCFunction *)toFunction;
```

###### 返回值

lua方法对象

---

### toTuple

返回包含的元组，如果非元组类型的`LSCValue`对象，则返回`nil`。

###### 声明

```objc
- (LSCTuple *)toTuple;
```

###### 返回值

元组

---

### toType

返回包含的导出类型，如果非导出类型的`LSCValue`对象，则返回`nil`。

###### 声明

```objc
- (LSCExportTypeDescriptor *)toType;
```

###### 返回值

导出类型
