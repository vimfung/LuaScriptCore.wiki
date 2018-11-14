[API文档](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3) > [类目录](https://github.com/vimfung/LuaScriptCore/wiki/API%E6%96%87%E6%A1%A3_iOS-OS-X_Objective-C) > LSCExportTypeDescriptor

# LSCExportTypeDescriptor

- [简介](#Summary)
- [构造器](#Constructor)
  - [initWithTypeName:nativeType:](#initwithtypenamenativetype)
- [属性](#Properties)
  - [typeName](#typename)
  - [prototypeTypeName](#prototypetypename)
  - [nativeType](#nativetype)
  - [classMethods](#classmethods)
  - [instanceMethods](#instancemethods)
  - [properties](#properties-1)
  - [parentTypeDescriptor](#parenttypedescriptor)
- [类方法](#Class-methods)
  - [objectTypeDescriptor](#objecttypedescriptor)
- [实例方法](#Instance-methods)
  - [subtypeOfType:](#subtypeoftype)
  - [classMethodWithName:arguments:](#classmethodwithnamearguments)
  - [instanceMethodWithName:arguments:](#instancemethodwithnamearguments)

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

### subtypeOfType:

判断是否为指定类型的子类。如果传入类型是该类型的直接或间接父类，则返回`YES`，否则返回`NO`。

###### 声明

```objc
- (BOOL)subtypeOfType:(LSCExportTypeDescriptor *)typeDescriptor;
```

###### 参数

- typeDescriptor: 要检测的类型

###### 返回值

如果传入类型是该类型的直接或间接父类，则返回`YES`，否则返回`NO`

---

### classMethodWithName:arguments:

使用该方法来实现类方法的路由，通过传入方法名称和参数来选择最符合要求的类方法进行返回。对于多态的方法参数的集合显得特别重要，方法会根据传入参数类型来决定使用那个方法。

###### 声明

```objc
- (LSCExportMethodDescriptor *)classMethodWithName:(NSString *)name arguments:(NSArray<LSCValue *> *)arguments;
```

###### 参数

- name: 方法名称
- arguments: 方法参数集合

###### 返回值

返回符合的方法描述，如果没有找到与`name`匹配的方法则返回`nil`。

---

### instanceMethodWithName:arguments:

与`classMethodWithName:arguments:`相同，使用该方法来实现实例方法的路由，通过传入方法名称和参数来选择最符合要求的类方法进行返回。

###### 声明

```objc
- (LSCExportMethodDescriptor *)instanceMethodWithName:(NSString *)name arguments:(NSArray<LSCValue *> *)arguments;
```

###### 参数

- name: 方法名称
- arguments: 方法参数集合

###### 返回值

返回符合的方法描述，如果没有找到与`name`匹配的方法则返回`nil`。