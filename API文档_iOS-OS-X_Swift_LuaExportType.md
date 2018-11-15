[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Swift) > LuaExportType

# LuaExportType

- [简介](#Summary)

## Summary

`LuaExportType`主要用于将原生类型导出到lua中进行使用。由于lua并没有面向对象的特性，因此LSC提供了一套相对完成的面向对象协议，只要遵循`LuaExportType`则可以直接在lua中调用类型，并能像原生代码一样访问其方法和属性。更加详细的面向对象类型可以参考《LuaScriptCore面向对象》

注：Swift中声明的导出类型以及其导出方法、属性都需要使用`@objc`关键字来进行描述，否则无法导出到lua。

###### 声明

```swift
protocol LuaExportType
```

###### 示例

在原生层中声明一个`Person`类型

```swift

@objc(Person)
class Person: NSObject, LuaExportType {
    
    @objc var name : String = "";

    @objc class func createPerson() -> Person
    {
        return Person();
    }

    @objc func say(text : String) -> Void
    {
        print("\(name) say : \(text)");
    }
}
```

在lua中可以这样使用

```lua
local person = Person:createPerson();
person.name = "vimfung";
person:say("Hello World");
```
