# 集成说明

1. 下载源码到本地
2. 打开Release目录，然后根据需要选择iOS或者OSX目录。
3. 直接拖动目录到XCode的工程下进行导入，导入时记得勾选"Copy items if needed"。
4. 导入成功后则可以正常使用LuaScriptCore了。

### 关于重新编译的问题

本项目提供的库是基于XCode 8.0进行编译的，如果想要要低于XCode 8.0上能够成功编译，需要进行库的重新编译，请根据下面的步骤实现：

1. 打开Source/iOS_OSX/目录中的LuaScriptCore项目文件。
2. 选择你想要重新编译的平台，如果是iOS则选择LuaScriptCore-iOS-output的sheme，如果是OS X则选择LuaScriptCore-OSX-output的sheme。
3. Command + B 进行重新编译，编译后的库文件和头文件会放到Release目录下替换原有的文件。

# 使用说明

## 初始化LuaScriptCore

LuaScriptCore中提供了LSCContext这个上下文对象类来维护整个Lua的环境，所以使用LuaScriptCore的第一步就是对LSCContext进行初始化。如：

```
LSCContext *context = [[LSCContext alloc] init];
```

初始化完毕后才能进行下面的各种操作。

## 解析Lua脚本

原生层中要操作Lua中的变量或者方法，通常使用到的就是组织Lua脚本来进行一些列的Lua操作（LuaScriptCore屏蔽了Lua库中的C Api，目的是让代码更加接近原生，使用起来更加得心应手），然后交由Context进行脚本的解析。如：

```
[self.context evalScriptFromString:@"print('Hello World');"];
```

## 注册一个原生方法给Lua调用

对于一些耗时或者Lua无法实现的功能（如：手机设备的拍照），都可以考虑交由原生层来实现，然后提供接口让Lua进行调用。如下面获取手机设备信息的方法：

**在Objective-C代码中定义方法**

```
[self.context registerMethodWithName:@"getDeviceInfo" block:^LSCValue *(NSArray *arguments) {
            
    NSMutableDictionary *info = [NSMutableDictionary dictionary];
    [info setObject:[UIDevice currentDevice].name forKey:@"deviceName"];
    [info setObject:[UIDevice currentDevice].model forKey:@"deviceModel"];
    [info setObject:[UIDevice currentDevice].systemName forKey:@"systemName"];
    [info setObject:[UIDevice currentDevice].systemVersion forKey:@"systemVersion"];
    
    return [LSCValue dictionaryValue:info];
    
}];
```

**在Lua代码中调用方法**

```
local tbl = getDeviceInfo();
```

## 调用一个Lua方法

有时候需要通过调用Lua中的方法来取得返回值（在原生层中只能取得一个返回值），然后再做后续的处理，例如：

**在Lua代码中有add方法的定义**

```
function add (a, b)

    return a+b;

end
```

**在Objective-C代码中通过context调用Lua方法**

```
LSCValue *value = [self.context callMethodWithName:@"add"
                                         arguments:@[[LSCValue integerValue:1000],
                                                     [LSCValue integerValue:24]]];
NSLog(@"result = %@", [value toNumber]);
```

## 模块化扩展

LSCContext所定义的方法都是全局的，有时候需要对一系列的方法进行一个包装，希望这些方法都归类在某个模块下，一来方便根据模块来划分方法的功能，二来可以避免名称的冲突。因此，可以使用LSCModule来对Lua的功能进行扩展。需要根据下面步骤实现：

1. 新声明一个类继承于LSCModule类（必须继承于LSCModule类，否则会抛出异常）
2. 在创建的类中定义需要的方法（声明方法完全跟Objective-C的方法一样，但需要注意的是**结构体**是无法作为参数或者返回值与Lua进行交互）
3. 调用LSContext的registerModuleWithClass方法将定义的类型传入即完成功能模块的扩展。

下面例子定义了一个日志模块，如：

**在Objective-C代码中定义LSCModule的子类**

```
/**
 *  日志模块
 */
@interface LogModule : LSCModule

/**
 *  写入日志
 *
 *  @param message 日志信息
 */
- (void)writeLog:(NSString *)message;

@end

@implementation LogModule

- (void)writeLog:(NSString *)message
{
    NSLog(@"** message = %@", message);
}

@end
```

**注册模块**

```
[self.context registerModuleWithClass:[LogModule class]];
```

**在Lua代码中调用**

```
LogModule.writeLog('Hello Lua Module!');
```