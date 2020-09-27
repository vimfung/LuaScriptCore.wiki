## 新增内容

- 数据模型`LuaValueType`扩展
- Lua接口适配器`LuaApiAdapter`扩展
- LuaScriptCore模块

### ExportType模块

- 导出类型过滤器`LuaExportFilter`
- 导出规则`LuaExportTypeRule`扩展

## 调整内容

- 注册lua方法的调整

旧版本中，注册方法需要通过`LuaContext`的`registerMethod`方法实现，如：
```
[context registerMethodWithName:@"log" block:^LSCValue *(NSArray<LSCValue *> *arguments) {
       
  NSLog(@"%@", [arguments[0] toString]);
  return nil;
  
}];
```
新版中中取消了`LuaContext`的`registerMethod`方法，直接使用`LuaFunctionValue`构建方法的实现，然后通过`LuaContext`的`setGlobal`方法注册，代码如下：
```
LSCFunctionValue *funcValue = [[LSCFunctionValue alloc] initWithHandler:^id<LSCValueType>(NSArray<id<LSCValueType>> *arguments) {

  return [LSCValue createValue:@1024];

}];
[context setGlobal:funcValue forName:@"func"];
```

## 移除内容

- 取消`LuaContext`的`registerMethod`方法
- 取消`LuaPointer`类型