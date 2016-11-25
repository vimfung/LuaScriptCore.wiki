# 集成说明

1. 下载源码到本地
2. 打开Release/Unity目录。
3. 直接双击“LuaScriptCore.unitypackage”文件，根据提示把包导入到Unity项目的Assets/Plugins目录中。
4. 导入成功后则可以正常使用LuaScriptCore了。

### 关于重新编译的问题

由于Unity3D涉及多平台的发布，目前仅支持iOS、Mac OS X以及Android平台，因此在重新编译库时根据需要选择对应的平台进行重新编译。

#### iOS/OSX平台重新编译

1. 打开Source/Unity3D/iOS_OSX/目录中的LuaScriptCore项目文件。
2. 选择你想要重新编译的平台，如果是iOS则选择LuaScriptCore-Unity-iOS-output的sheme，如果是OS X则选择LuaScriptCore-Unity-OSX-output的sheme。
3. Command + B 进行重新编译，编译后的库文件和头文件会放到Release/Unity/iOS或者Release/Unity/Editor目录下。
4. 将编译的库拷贝到Source/Unity3D/UnityProject/Assets/Plugins/LuaScriptCore/目录下覆盖同名目录。
5. 打开Source/Unity3D/UnityProject/目录下的Unity项目，选择项目结构列表中的Assets/Plugins/LuaScriptCore目录。
6. 点击右键，在弹出菜单中选择Export Package...，然后选择保存项目即可导出包。

#### Android平台重新编译

1. 打开Android Studio，然后导入Source/Unity3D/Android/目录下的项目。
2. Command + F9 重新编译目录。
3. 编译成功后，在模块的build/intermediates/bundles/release目录可以找到一个jni的文件夹。
4. 将jni/armeabi-v7a和jni/x86两个目录拷贝到Source/Unity3D/UnityProject/Assets/Plugins/LuaScriptCore/Android目录下覆盖同名目录。
5. 打开Source/Unity3D/UnityProject/目录下的Unity项目，选择项目结构列表中的Assets/Plugins/LuaScriptCore目录。
6. 点击右键，在弹出菜单中选择Export Package...，然后选择保存项目即可导出包。

# 使用说明

## 初始化LuaScriptCore

LuaScriptCore中提供了LuaContext这个上下文对象类来维护整个Lua的环境，考虑到场景切换后会导致挂载脚本对象回收问题，在Unity3D中可以使用LuaContext.currentContext这个单例方法来访问LuaContext中的所有功能，无需单独初始化LuaContext对象。如：

```
LuaContext context = LuaContext.currentContext;
```

## 解析Lua脚本

原生层中（这里指C#层）要操作Lua中的变量或者方法，通常使用到的就是组织Lua脚本来进行一些列的Lua操作（LuaScriptCore屏蔽了Lua库中的C Api，目的是让代码更加接近原生，使用起来更加得心应手），然后交由Context进行脚本的解析。如：

```
LuaContext.currentContext.evalScript ("print('Hello World');");
```

## 注册一个原生方法给Lua调用

对于一些耗时或者Lua无法实现的功能（如：手机设备的拍照），都可以考虑交由原生层来实现，然后提供接口让Lua进行调用。如下面获取应用信息的方法：

**在C#代码中定义方法**

```
LuaContext.currentContext.registerMethod("getDeviceInfo", (arguments) => {
        Dictionary<string, LuaValue> info = new Dictionary<string, LuaValue>();
        info.Add("productName", new LuaValue(Application.productName));
        return new LuaValue(info);
});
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

**在C#代码中通过context调用Lua方法**

```
LuaValue retValue = LuaContext.currentContext.callMethod ("add", 
                    new List<LuaValue> (){ new LuaValue (1000), new LuaValue (24)});
Debug.Log (string.Format ("result = {0}", retValue.toNumber ()));
```