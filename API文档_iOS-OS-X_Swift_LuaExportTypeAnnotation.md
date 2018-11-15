[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Swift) > LuaExportTypeAnnotation

# LuaExportTypeAnnotation

- [简介](#Summary)
- [协议方法](#Protocol-methods)
  - [excludeExportClassMethods()](#excludeexportclassmethods)
  - [excludeProperties()](#excludeproperties)
  - [excludeExportInstanceMethods()](#excludeexportinstancemethods)

## Summary

该类型主要对导出到lua中的类型进行注解，告诉框架原生类型那些属性、方法是不被导出到lua中的。用于控制lua对原生类型的访问权限。

###### 声明

```swift
protocol LuaExportTypeAnnotation
```

###### 示例

下例演示了如何限制`Person`类的`age`属性和`walk`方法导出到lua中

```swift

@objc(Person)
class Person: NSObject, LuaExportType {
    
    @objc var name : String = ""

    @objc var age : Int = 0

    @objc class func createPerson() -> Person
    {
        return Person()
    }

    @objc func say(text : String) -> Void
    {
        print("\(name) say : \(text)")
    }

    @objc func walk() -> Void
    {
        print("\(name) walk")
    }

    static func excludeProperties() -> [String]! 
    {
        return ["age"]
    }

    static func excludeExportInstanceMethods() -> [String]!
    {
        return [#selector(Person.walk).description)]
    }
}

```

## Protocol Methods

### excludeExportClassMethods()

指定导出类型中哪些类方法不被导出到lua中，该方法要求返回一个数组，数组中包含需要排除的方法的`selector`字符串。

###### 声明

```objc
func excludeExportClassMethods() -> [String]
```

###### 返回值

返回需要排除的类方法`selector`字符串数组。

---

### excludeProperties()

指定导出类型中哪些属性不被导出到lua中，该方法要求返回一个数组，数组中包含需要排除的属性名称字符串。

###### 声明

```swift
func excludeProperties() -> [String]
```

###### 返回值

返回需要排除的属性名称字符串数组

---

### excludeExportInstanceMethods()

指定导出类型中哪些实例方法不被导出到lua中，该方法要求返回一个数组，数组中包含需要排除的实例方法的`selector`字符串。

###### 声明

```swift
func excludeExportInstanceMethods() -> [String]
```

###### 返回值

返回需要排除的实例方法selector字符串数组
