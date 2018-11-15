[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Swift) > LuaTuple

# LuaTuple

- [简介](#Summary)
- [构造器](#Constructor)
  - [init()](#init)
- [属性](#Properties)
  - [count](#count)
- [实例方法](#Instance-methods)
  - [addReturnValue(returnValue:)](#addreturnvaluereturnvalue)
  - [returnValue(for:)](#returnvaluefor)

## Summary

lua中返回值可以设置为一个元组(`tuple`)进行返回，这样就可以让一个方法返回多个返回值。对于原生代码并没有元组这样的特性，为了让原生层与lua层相对应，`LuaTuple`类型就是为模拟lua中的元组而诞生。它实质是一个类似数组的容器，可以将需要返回的值放入该容器中进行返回，在传输到lua时，LSC框架会对其进行转换成元组类型。

###### 继承

`LuaTuple` > `NSObject`

## Constructor

### init()

`LuaTuple`初始化时不需要传递任何参数，初始化后即可调用相关的实例方法来实现交互。

## Properties

### count

元组中的元素数量。通过`addReturnValue(returnValue:)`方法添加返回值会使该属性自增。

###### 类型

`Int`

## Instance Methods

### addReturnValue(returnValue:)

添加返回值，可以传入任意类型数据，框架会根据数据类型进行相对应的转换。

###### 声明

```swift
func addReturnValue(returnValue:Any) -> Void
```

###### 参数

- returnValue: 返回值

---

### returnValue(for:)

获取某个索引下的返回值。注：如果传入不存在的下标索引，会导致方法抛出异常。

###### 声明

```swift
func returnValue(for: Int) -> Any
```

###### 参数

- for: 返回值在元组容器中的下标索引

###### 返回值

对应下标中的返回值。