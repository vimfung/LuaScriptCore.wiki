# LSCContext

## Summary

LuaScriptCore框架的核心类型之一，想要让iOS/OS X原生代码与lua进行交互则必须由这个上下文对象来管理所有的交互细节。其封装了一系列的方法用于简化桥接过程，不需要使用者熟悉lua的c api接口。只要像平时编写代码一样实现业务逻辑即可。同时，每个LSCContext对象所维护的lua环境是相对独立的，不能进行数据上的共享。

###### 继承

`LSCContext` > `NSObject`

## Constructor

### init

LSCContext只带有默认构造方法，不需要传递任何参数，初始化后即可调用相关的实例方法来实现交互。

## Instance Methods



