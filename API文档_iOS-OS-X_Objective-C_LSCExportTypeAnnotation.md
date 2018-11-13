[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCExportTypeAnnotation

# LSCExportTypeAnnotation

- [简介](#Summary)

## Summary

该类型主要对导出到lua中的类型进行注解，告诉框架原生类型那些属性、方法是不被导出到lua中的。用于控制lua对原生类型的访问权限。

###### 声明

```objc 
@protocol LSCExportTypeAnnotation <NSObject>
```

###### 示例

下例演示了如何限制`Person`类的`age`属性和`walk`方法导出到lua中

```objc

@interface Person : NSObject<LSCExport, LSCExportTypeAnnotation>

@property (nonatomic, copy) NSString *name;

@property (nonatomic) NSInteger age;

+ (instancetype)createPerson;

- (void)say:(NSString *)text;

- (void)walk;

@end

@implementation Person

+ (instancetype)createPerson
{
    return [[Person alloc] init];
}

- (void)say:(NSString *)text
{
    NSLog(@"%@ say: %@", self.name, text);
}

- (void)walk
{
    NSLog(@"%@ walk", self.name);
}

+ (NSArray<NSString *> *)excludeProperties
{
    return @[@"age"];
}

+ (NSArray<NSString *> *)excludeExportInstanceMethods
{
    return @[NSStringFromSelector(@selector(walk))];
}

@end
```


