[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_Android_Java) > LuaPointer

# LuaPointer

- [简介](#Summary)
- [构造器](#Constructor)

## Summary

lua中的`light userdata`是一种可以指向原生对象的变量。它不负责变量内存的管理，使用单纯的指针引用。在LSC框架的原生代码中将此种变量视作一种数据类型并定义为`LuaPointer`。该类型目的是将原生各种对象指针进行封装并转换为`light userdata`。该类型在Java中不能直接创建，只用于框架内部传递数据使用。

###### 继承

`LuaPointer` > `NSObject`

## Constructor

该类型在Java中不能直接创建，只用于框架内部传递数据使用。
