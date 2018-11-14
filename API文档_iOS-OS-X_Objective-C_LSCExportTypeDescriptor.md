[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCExportTypeDescriptor

# LSCExportTypeDescriptor

- [简介](#Summary)
- [构造器](#Constructor)
- [实例方法](#Instance-methods)

## Summary

导出类型描述，用于描述原生类型在lua中的表现形式。框架会根据该描述来对类型进行导出和并根据其对类型方法属性进行路由。

###### 继承

`LSCExportTypeDescriptor` > `NSObject`

## Constructor

### initWithTypeName:nativeType:

通过该初始化方法可以构造一个导出类型，其要求传入类型名称和原生类型来进行一个映射绑定。其中类型名称为在lua中使用的名称，如果你传入带有命名空间类型名称，则会被转换为以"_"连接的类型名称，如：`cn.vimfung.lua.Person`，在lua中就会变成`cn_vimfung_lua_Person`。

###### 声明

```objc
- (instancetype)initWithTypeName:(NSString *)typeName nativeType:(Class)nativeType;
```

###### 参数

- typeName: 类型名称，表示导出到lua中的名称，一旦导出即可使用该名称来访问类型。
- nativeType: 对应映射的原生类型。

###### 返回值

新创建的导出类型实例

## Properties

### typeName

在lua中的类型名称

###### 类型

`NSString`

---

### prototypeTypeName

原型类型名称，在lua的面向对象协议中，每个类型都包含一个原型（`prototype`）属性，该属性用于记录类型的实例方法和属性声明。

###### 类型

`NSString`

---

### nativeType

导出类型所关联的原生类型。

###### 类型

`Class`

---

### classMethods

导出类型的类方法集合，记录了每个类方法在lua中对应的方法名称以及其对应原生类方法。

###### 类型

`NSDictionary<NSString *, NSArray<LSCExportMethodDescriptor *> *>`

---

### instanceMethods

导出类型的实例方法集合，记录了每个类实例方法在lua中对应的方法名称以及其对应原生实例方法。

###### 类型

`NSDictionary<NSString *, NSArray<LSCExportMethodDescriptor *> *>`

---

### properties

导出类型的属性集合，记录了每个属性在lua中对应的属性名称以及其对应原生属性。

###### 类型

`NSMutableDictionary<NSString *, LSCExportPropertyDescriptor *>`

--- 

### parentTypeDescriptor

指向该类型的父类。由于lua没有面向对象特性缘故，导出类型的继承特性需要由此属性进行指定。在lua中即可实现类型继承。

###### 类型

`LSCExportTypeDescriptor`

## Class Methods

### objectTypeDescriptor

通过该方法获取所有类型的根类型描述。如果一个类型描述没有指定其`parentTypeDescriptor`属性，则默认继承于该类型。

###### 声明

```objc
+ (LSCExportTypeDescriptor *)objectTypeDescriptor;
```

###### 返回值

导出类型的根类型描述对象。

## Instance Methods

