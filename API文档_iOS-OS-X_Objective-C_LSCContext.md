# LSCContext

## Summary

LuaScriptCore框架的核心类型之一，想要让iOS/OS X原生代码与lua进行交互则必须由这个上下文对象来管理所有的交互细节。其封装了一系列的方法用于简化桥接过程，不需要使用者熟悉lua的c api接口。只要像平时编写代码一样实现业务逻辑即可。同时，每个LSCContext对象所维护的lua环境是相对独立的，不能进行数据上的共享。

###### 继承

`LSCContext` > `NSObject`

## Constructor

### init

LSCContext只带有默认构造方法，不需要传递任何参数，初始化后即可调用相关的实例方法来实现交互。

## Instance Methods

### addSearchPath:

添加搜索路径。在lua脚本中当使用`require`来引用其他lua脚本时，默认情况下，lua解析器只会查找一些内置的搜索路径（如lua解析器所在目录，系统库目录等）。如果引用的脚本不在这些内置目录中则会提示无法找到对应的脚本文件。这时候就需要使用此方法来添加一个搜索路径，让解析器可以在指定的路径下查找lua脚本文件。

在`LSCContext`中默认添加了应用包目录作为搜索路径（即`[[NSBundle mainBundle] resourcePath]`）。

###### 声明

`- (void)addSearchPath:(NSString *)path;`

###### 参数

- path: 需要搜索的绝对路径地址。

###### 示例

```
NSString *resourcePath = [[NSBundle mainBundle] resourcePath];
[self addSearchPath:resourcePath];
```
---

### evalScriptFromString:

将lua脚本内容以字符串形式传给`LSCContext`来解析。这种方式使用灵活，可以在程序执行时动态生成脚本让上下文对象进行解析。脚本内容可以带有返回值（只要在内容最后写入`return`关键字即可返回想要的结果），在方法执行完后，返回值会封装在`LSCValue`对象中。

###### 声明

`- (LSCValue *)evalScriptFromString:(NSString *)string;`

###### 参数

- string: lua脚本字符串

###### 返回值

脚本的返回值会被封装在`LSCValue`对象中返回，开发者可以通过LSCValue来取得返回值并作后续的操作。

###### 示例

```
NSString *scriptText = @"return \"Hello World!\";";
LSCValue *retVal = [context evalScriptFromString:scriptText];
NSLog(@"retVal = %@", [retVal toString]);
```

---

### evalScriptFromFile:

通过传入lua脚本文件所在路径来解析脚本。传入路径分两种情况：如果脚本包含在应用包内，则可以通过传入相对路径来指定脚本路径。除了前面说到的情况外都必须传入绝对路径来指定脚本的位置。

###### 声明

```
- (LSCValue *)evalScriptFromFile:(NSString *)path;
```

###### 参数

- path: lua脚本文件所在路径

###### 返回值

脚本的返回值会被封装在`LSCValue`对象中返回，开发者可以通过LSCValue来取得返回值并作后续的操作。

###### 示例

```
NSString *scriptPath = [NSString stringWithFormat:@"%@/Documents/test.lua", NSHomeDirectory()];
LSCValue *retVal = [context evalScriptFromFile:scriptPath];
NSLog(@"retVal = %@", [retVal toString]);
```

---

### callMethodWithName:arguments:

使用该方法可以在原生层让一个lua层的方法进行调用执行并返回结果，传入方法名称和参数即可。其中方法的每个参数要求封装到一个`LSCValue`对象中，并且添到一个`NSArray`类型中传入给方法，数组的元素位置表示参数的顺序（下标0的元素表示方法第一个参数，下标1表示第二个参数，如此类推）。

对于`registerMethodWithName:block:`注册到lua的方法，同样可以使用该方法进行调用。

###### 声明

`- (LSCValue *)callMethodWithName:(NSString *)methodName arguments:(NSArray<LSCValue *> *)arguments;`

###### 参数

- methodName: 方法名称，全局方法可以直接写方法名，如果是某个对象/`Table`中的方法可以使用`xxx:methodName`或`xxx.methodName`方式传入（其中`xxx`为对象/`Table`的名称）。
- arguments: 参数列表，所需参数先放入`NSArray`对象中，再统一传入方法。

###### 返回值

方法的返回值会被封装在`LSCValue`对象中返回，开发者可以通过LSCValue来取得返回值并作后续的操作。

###### 示例

假设lua中存在下面一个方法

```
function testMethod(msg)

    return "say: " .. msg

end
```

原生层可以这样调用

```
NSArray<LSCValue *> *args = @[[LSCValue stringValue:@"Hello World"]];
LSCValue *retVal = [context callMethodWithName:@"testMethod" arguments:args];
NSLog(@"retVal = %@", [retVal toString]);
```
