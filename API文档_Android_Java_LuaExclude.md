[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_Android_Java) > LuaExclude

# LuaExclude

- [简介](#Summary)

## Summary

该类型主要对导出到lua中的类型进行注解，告诉框架原生类型那些属性、方法是不被导出到lua中的。用于控制lua对原生类型的访问权限。在需要排除的方法或属性中加入该注解即可实现导出限制。

###### 声明

```java 
@Inherited
@Retention(RetentionPolicy.RUNTIME)
@interface LuaExclude;
```

###### 示例

下例演示了如何限制`Person`类的`age`属性和`walk`方法导出到lua中

```objc

public class Person implements LuaExportType
{
    public String name;

    @LuaExclude
    public int age;
    
    public void say(String text)
    {
        Log.v("lsc", String.format("%s say: %s", name, text));
    }

    @LuaExclude
    public void walk()
    {
        Log.v("lsc", String.format("%s walk", name));
    }

    public static Person createPerson()
    {
        return new Person();
    }
}
```

