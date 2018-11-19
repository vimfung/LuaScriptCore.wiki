[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_Android_Java) > LuaEnv

# LuaEnv

- [简介](#Summary)
- [构造器](#Constructor)
- [类方法](#Class-methods)
  - [defaultEnv](#defaultenv)
- [实例方法](#Instance-methods)
  - [setAndroidApplicationContext](#setandroidapplicationcontext)
  - [getAndroidApplicationContext](#getandroidapplicationcontext)

## Summary

`LuaEnv`主要用于保存和设置用于框架的环境变量。Java的应用范围很广，不同的系统框架有着较大的差异。因此，该类型就起到了针对不同系统平台不同框架接入LSC时起到一个配置的作用，让使用方式更加统一。

###### 包

`cn.vimfung.luascriptcore`

###### 继承

`LuaEnv` > `Object`

## Constructor

该类型无法直接初始化，需要调用`defaultEnv`类方法来获取对象实例。

## Class Methods

### defaultEnv

获取默认的环境设置。

###### 声明

```java
LuaEnv defaultEnv ();
```

###### 返回值

默认的环境设置实例对象。

## Instance Methods

### setAndroidApplicationContext

在Android系统中，`Context`是应用中很重要的对象。使用该方法来设置应用上下文对象，让框架在必要的时候使用该对象来获取一些与系统相关的信息。

###### 声明

```java
void setAndroidApplicationContext(Context context);
```

###### 参数

- context: 应用上下文对象

---

### getAndroidApplicationContext

获取Android的应用上下文对象。

###### 声明

```java
Context getAndroidApplicationContext();
```

###### 返回值

Android的应用上下文对象。
