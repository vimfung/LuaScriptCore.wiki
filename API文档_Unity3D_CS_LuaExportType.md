[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_Unity3D_CS) > LuaExportType

# LuaExportType

- [简介](#Summary)

## Summary

`LuaExportType`主要用于将原生类型导出到lua中进行使用。由于lua并没有面向对象的特性，因此LSC提供了一套相对完成的面向对象协议，只要遵循`LuaExportType`则可以直接在lua中调用类型，并能像原生代码一样访问其方法和属性。更加详细的面向对象类型可以参考《LuaScriptCore面向对象》

###### 声明

```csharp
interface LuaExportType;
```

###### 示例

在原生层中声明一个`Person`类型

```csharp

public class Person : LuaExportType
{
    private string _name;

    public string name
    {
	get 
        {
           return _name;
        }
	set
	{
            _name = value;
        }
    }

    public void say(String text)
    {
        Debug.LogFormat("%s say: %s", name, text);
    }

    public static Person createPerson()
    {
        return new Person();
    }
}
```

在lua中可以这样使用

```lua
local person = Person:createPerson();
person.name = "vimfung";
person:say("Hello World");
```
