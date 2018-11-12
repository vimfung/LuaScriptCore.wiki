[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCPointer

# LSCPointer

- [简介](#Summary)
- [构造器](#Constructor)
  - [initWithUserdata:](#initwithuserdata)
  - [initWithPtr:](#initwithptr)
- [实例方法](#Instance-methods)
  - [value:](#value)

## Summary

lua中的`light userdata`是一种可以指向原生对象的变量。它不负责变量内存的管理，使用单纯的指针引用。在LSC框架的原生代码中将此种变量视作一种数据类型并定义为`LSCPointer`。该类型目的是将原生各种对象指针进行封装并转换为`light userdata`。

###### 继承

`LSCPointer` > `NSObject`

## Constructor

### initWithUserdata:

通过传入一个`LSCUserdataRef`结构来初始化`LSCPointer`对象。其中`LSCUserdataRef`为结构体，用于表示lua种的`userdata`数据类型，
该构造方法的作用是让`light userdata`变量引用lua的另外一个`userdata`变量。

###### 声明

```objc
- (instancetype)initWithUserdata:(LSCUserdataRef)ref;
```

###### 参数

- ref: `userdata`数据结构，如果使用该结构体包含一个导出类型对象的指针，则在lua层也会对应地指向所引用的导出类型。

###### 返回值

新创建的`LSCPointer`对象

---

### initWithPtr:

通过传入一个指针类型来初始化`LSCPointer`对象。

###### 声明

```objc
- (instancetype)initWithPtr:(const void *)ptr;
```

###### 参数

- ptr: 变量指针。如果指针所指向的是一个导出类型，则lua层会对应指向所引用的导出类型；如果指向非导出类型，则被视作一个`userdata`变量。

###### 返回值

新创建的`LSCPointer`对象

## Instance Methods

### value

用于返回包含的指针变量的`LSCUserdataRef`结构体。需要注意的是，通过`initWithPtr:`初始化传入指针会被封装到`LSCUserdataRef`结构中，所以，该方法并非只有通过`initWithUserdata:`初始化对象才能调用。

###### 声明

```objc
- (const LSCUserdataRef)value;
```

###### 返回值

包含指针的`LSCUserdataRef`结构
