[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_Android_Java) > LuaBaseObject

# LuaBaseObject

- [简介](#Summary)
- [构造器](#Constructor)
  - [LuaBaseObject()](#Luabaseobject-1)

## Summary

LuaScriptCore框架的根类，所有框架对象都继承于它。该类型与JNI环境关联，在JNI会有对应的类型与Java层中对象相对应，在Java对象被释放时可以及时通知JNI层进行对象的释放。

###### 包

`cn.vimfung.luascriptcore`

###### 继承

`LuaBaseObject` > `Object`

## Constructor

### LuaBaseObject()

构造对象实例，该构造方法不建议直接调用，没有实质的意义。一般对象的构造都发生在JNI层，通过这样的方式创建的实例对象没有对应的JNI对象。

###### 声明

```java
LuaBaseObject ();
```

###### 返回值

新创建的对象实例