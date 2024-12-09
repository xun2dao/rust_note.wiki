trait是rust中非常重要的一个特性，其主要扮演两个角色：协议和约束。协议表示类型需要遵循的行为，可以用来约定某种共享的能力，约束则是限定传入类型的范围。

## 1. 基本使用
### 1.1 trait bounds
### 1.2 默认函数

## 2. trait的高级使用
### 2.1 关联类型
在trait中，可能会添加一个关联类型，用来绑定当前trait中，内部数据的类型。语法为 `type Item = some_type`。
比如Iterator数据结构，就有一个Item关联类型，如下图所示。
![image](https://github.com/user-attachments/assets/74b2f3ea-b3c6-41d0-acfd-b2fd384d66a3)

### 2.2 完全限定语法与消歧义

### 2.3 **Iterator中的默认类型参数**

### 2.4 trait之间的依赖
trait之间可能存在依赖，比如，要实现某个trait A，需要类型B已经实现了trait C。
我们可以这样定义有依赖的trait:
```rust
pub trait A : C { // trait A依赖trait C
    fn some_func(&self){
    }
}

#[derive(C)] // 如果B没有实现trait C，编译器会直接报错
struct B {
}

impl A for B {
    fn some_func(&self) {
    }
}

### 2.5 newtype 模式：为外部类型实现外部trait


<img width="300" alt="image" src="https://github.com/user-attachments/assets/f9dba909-b2a4-4a2c-9759-f9e58924c9d1">




```