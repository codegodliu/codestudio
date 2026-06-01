---
title: C++Base
date: 2024-05-09 16:47:07
desc: C++Base
katex: true
locate: 武汉
leftend: 好好学习
rightend: 天天向上
rightbtn: hello
rightbtnlink: https://familycode.gitee.io
recommend: true
tags: C++
categories: C++
cover: /img/C++八股文/c++.jpg #https://s1.imagehub.cc/images/2024/04/15/20f14bf26a642f346575be86a56dc8ac.jpeg #/img/C++八股文/c++.jpg
---
# 模版

## 模版是什么

模版是一种使用“数据类型”作为参数来产生一系列函数或类的机制。它使类中某些数据成员或成员函数的参数、返回值能取得不同的类型。

模版分为函数模版和类模版

## 为什么需要模版

程序设计中会出现这样的问题：两个或者多个函数，其程序部分除了参数类型不同外，其余部分完全相同。如此需要编写多个重载函数。增加代码量。

## 模版函数和模版类

在声明一个函数模版后，编译系统发现有一个对应的函数调用时，将根据实参中的数据类型来确认是否与函数模版中对应的形参想匹配，然后生成一个重载函数。该重载函数定义体与函数模版的函数定义体相同，只是数据类型参数具体化了。

模版函数：函数模版的数据类型参数被具体化了，称为模版函数

模版类：在声明一个类模版后，可以创建该类模版的实例，称为模版类

## 函数模版

### 理解

函数模版：是对一批模样相同的函数的说明，是对这部分函数集合的公共描述，它不是某一个具体的函数，是带有“类型参数”的一种描述。

模版函数：是将函数模版内的“数据类型参数”取某一个具体的数据类型后得到的具体重载函数。

函数模版是抽象的，模版函数是具体的。

### 函数模版的定义

- 语法

```C++
template<class 模版类型形参表>
返回值类型 函数名(模版函数形参表)
{
    // 函数定义体
}
```

其中，模版类型形参表中的类型可以是任意类型，每一个类型参数前都需要加前缀class

```C++
#include<iostream>
using namespace std;

// 函数模版定义
template<class Type>
Type GetMax(Type a, Type b) {
    if(a > b) {
        return a;
    }
    return b;
}
int main() {
    // 生成模版函数
    cout << GetMax(1, 2) << endl;
    return 0;
}
```

注意：

1、函数模版的声明和定义必须是全局作用域；

2、函数模版不能被声明为类的成员函数；

3、虽然模版参数T可以实例化成各种类型，但是采用同一模版参数T的各参数之间必须保持完全一致的类型。因为模版类型参数不具有隐式类型转换的能力。

- 重载函数模版

函数模版可以重载。重载函数和函数模版同时存在时，编译时的函数匹配规则如下：

1、利用重载函数来寻找完全匹配重载函数，如没有转入2

2、利用函数模版来寻找完全匹配项，如没有则报错

```C++
#include<iostream>
using namespace std;

template<class Type>
Type GetMax(Type a, Type b) {
    cout<<"TemplateGetMax"<<endl;
    if(a > b){
        return a;
    }
    return b;
}
double GetMax(double a, double b) {
    cout<<"DoubleGetMax"<<endl;
    if(a > b) {
        return a;
    }
    return b;
}

int main(){
    // 匹配函数模版
    cout<<GetMax(1, 2)<<endl;
    // 匹配重载函数
    cout<<GetMax(1.0, 2.0)<<endl;

    return 0;
}
/*输出
TemplateGetMax
2
DoubleGetMax
2
*/
```

只有重载函数时，参数可以进行隐式类型转换。

```C++
#include<iostream>
using namespace std;

double GetMax(double a, double b) {
    cout<<"DoubleGetMax"<<endl;
    if(a > b) {
        return a;
    }
    return b;
}

int main(){
    // 参数隐式类型转换
    cout<<GetMax('a', 2)<<endl;
    return 0;
}
/*输出
DoubleGetMax
97
*/
```

## 类模版

### 理解

类模版与函数模版类似，它可以为各种不同的数据类型定义一种模版，在引用时使用不同的数据类型实例化该类模版，以生成具体的模版类，而模版类则可以用于生成具体的对象。所以类模版描述了代码相似的部分类的集合。

### 类模版的定义

- 语法

```C++
template<class 类型形参表>
class 类名 {
    // 类声明体
};

template<class 类型形参表>
返回值类型 类名<类型名表>::成员函数名1(形参表){
    // 成员函数1定义体
}

template<class 类型形参表>
返回值类型 类名<类型名表>::成员函数名2(形参表){
    // 成员函数2定义体
}

template<class 类型形参表>
返回值类型 类名<类型名表>::成员函数名n(形参表){
    // 成员函数n定义体
}
```

其中，类型形参表与函数模版中类型形参表的意义一样；类型形参表也可以包含表达式参数，例如`template<class T1, class T2, int exp1>`；类型名表是类型形参的使用。

- 生成具体对象语法

```C++
类模版名<类型实参表> 对象名(值实参表)
```

- 代码示例

```C++
#include<iostream>
using namespace std;

// 类模版
template<class Type>
class TNumber {
public:
    TNumber(Type);
    ~TNumber(){};
    void SetItem(Type);
    Type GetItem();
private:
    Type m_item;
};

template<class Type>
TNumber<Type>::TNumber(Type item) {
    m_item = item;
}

template<class Type>
void TNumber<Type>::SetItem(Type item) {
    m_item = item;
}

template<class Type>
Type TNumber<Type>::GetItem() {
    return m_item;
}

int main(){
    TNumber<int> obj1(1);
    cout<<obj1.GetItem()<<endl;
    obj1.SetItem(2);
    cout<<obj1.GetItem()<<endl;

    TNumber<double> obj2(10.01);
    cout<<obj2.GetItem()<<endl;
    obj2.SetItem(20.01);
    cout<<obj2.GetItem()<<endl;
    return 0;
}
/*输出
1
2
10.01
20.01
*/
```

### 类模版继承

继承方式有以下两种：

1、从类模版直接派生出新的类模版

2、用类模版生成的模版类派生出新类

- 从类模版直接派生出新的类模版

语法格式：

```C++
// 定义基类
template<class Type>
class TList
{
    // 基类类模版定义
};

// 用类模版定义派生类模版
template<class Type>
class TSet : public TList<Type>
{
    // 派生类类模版定义
};
```

代码示例

```C++
#include<iostream>
using namespace std;

// 定义基类
template<class Type>
class TList
{
    // 基类类模版定义
};

// 用类模版定义派生类模版
template<class Type>
class TSet : public TList<Type>
{
    // 派生类类模版定义
public:
    void SetData(Type);
    Type GetData();
private:
    Type m_data;
};

template<class Type>
void TSet<Type>::SetData(Type data) {
    m_data = data;
}

template<class Type>
Type TSet<Type>::GetData() {
    return m_data;
}

int main(){
    TSet<int> obj;
    obj.SetData(2);
    cout<<obj.GetData()<<endl; // 2
    return 0;
}
```

- 从类模版生成的模版类派生出新类

这种方式较少使用

语法格式：

```C++
// 定义基类
template<class Type>
class TList
{
    // 基类类模版定义
};

// 用类模版定义派生类模版
template<class Type>
class TSet : public TList<实参类型>
{
    // 派生类类模版定义
};
```

代码示例

```C++
#include<iostream>
using namespace std;

// 定义基类
template<class Type>
class TList
{
    // 基类类模版定义

};

// 用类模版定义派生类模版
template<class Type>
class TSet : public TList<double>
{
    // 派生类类模版定义
public:
    void SetData(Type);
    Type GetData();
private:
    Type m_data;
};

template<class Type>
void TSet<Type>::SetData(Type data) {
    m_data = data;
}

template<class Type>
Type TSet<Type>::GetData() {
    return m_data;
}

int main(){
    TSet<int> obj;
    obj.SetData(2);
    cout<<obj.GetData()<<endl; // 2
    return 0;
}
```

# 异常

## 什么是异常处理

在 C++ 中，程序的异常处理是一种非常重要的机制，能够帮助程序员更好地处理运行时产生的错误。异常处理机制是将程序中可能出现的错误情况进行抛出、捕获、处理等操作，从而能够让程序更具有健壮性。

## 为什么需要异常处理

能够让程序更具有健壮性和稳定性

## 抛出异常

当程序运行到了某一处不可处理的错误状态时，不仅仅只停留在出错的地方，而是通过抛出（throwing）一条表达式来引发（raised）一个异常，从而让其他能够处理这种错误的代码来处理这个错误状态。C++ 中使用 `throw` 来抛出异常，其具体语法与使用方法如下：

```C++
throw exception_type();
```

注意：

1、当执行一个throw时，跟在throw后面的语句将不再被执行；程序的控制权从throw转移到与之匹配的catch模块

2、栈展开

如果对抛出异常的函数的调用语句位于一个try语句块内，则检查与该try块关联的catch子句。如果找到了匹配的catch，就使用该catch处理异常。否则，如果该try语句嵌套在其他try块中，则继续检查与外层try匹配的catch子句。如果仍然没有找到匹配的catch，则退出当前这个主调函数，继续在调用了刚刚退出的这个函数的其他函数中寻找，以此类推。

```C++
#include<iostream>
using namespace std;

int main(){
    try
    {
        /* code */
        // throw 100;
        try
        {
            throw 200;
        }
        catch(exception &e) // 没有被捕获
        {
            std::cerr << e.what() << '\n';
        }
        
    }
    catch(int &e) // 捕获
    {
        cout<<e<<endl; // 输出200
    }
    
    return 0;
}
```

3、当执行完这个catch子句后，找到与try块关联的最后一个catch子句之后的点，并从这里继续执行

4、当找不到匹配的catch时，程序将调用标准库函数terminate，顾名思义，terminate负责终止程序的执行过程。

5、如果抛出异常发生在构造函数中，则当前的对象可能只构造了一部分；如果抛出异常发生在析构函数，会导致有些资源未被正确释放内存。

因为throw后的代码不执行，所以尽量不要在构造函数和析构函数中抛出异常。

## 捕获异常

C++ 中的异常处理机制使用 `try...catch` 结构来捕获异常。其中，`try` 代码块是用来包裹可能抛出异常的代码块。当这个代码块中的代码抛出了异常，其对应的 `catch` 代码块就会被执行。`catch` 所引用的异常类型必须与 `throw` 所抛出的异常类型一致，才能正确捕获并处理异常。

### catch形参引用与非引用

如果catch的参数是基类类型，可以使用其派生类类型的异常对象对其进行初始化。此时，如果catch的参数是非引用类型，则异常对象将被切掉一部分（只能使用基类的），这与将派生类对象以值传递的方式传给一个普通函数差不多；另一种情况，如果catch的参数是基类的引用，则该参数将以常规方式绑定到异常对象上（基类和子类都能用，一般是继承自库中异常类，使用多态的形式）。

### 最佳catch匹配

如果在多个catch语句的类型之间存在着继承关系，则应该把继承链最底端的类（子类）放在前面，而将继承链最顶端的类（基类 ）放在后面。因为catch是按照顺序匹配的，如果基类在前，也可能匹配上，但可能不是最佳的匹配

### 重新抛出

有时候，一个单独的catch语句不能完整地处理某个异常。这种情况可以进行重新抛出，使用`throw;`后面不接任何表达式（从而让此catch外的catch捕获）。空的throw语句只能出现在catch语句或catch语句直接或间接调用的函数之内

如果在外面使用`throw;`则会调用terminate终止程序

```C++
#include <iostream>  
#include <exception>  
  
class BaseException : public std::exception {  
public:  
    const char* what() const noexcept override {  
        return "BaseException caught";  
    }  
};  
  
class DerivedException : public BaseException {  
public:  
    const char* what() const noexcept override {  
        return "DerivedException caught";  
    }  
};  
  
void handleException() {  
    try {  
        // 假设这里抛出了DerivedException异常  
        throw DerivedException();  
    }  
    catch (const BaseException& e) {
        // 会被捕获，由于多态性，e.what()输出DerivedException caught
        std::cout << "Caught an exception of type BaseException or derived: " << e.what() << std::endl;  
  
        // 重新抛出异常，以便它可以被更外层的catch块捕获  
        throw; // 注意这里没有参数  
    }  
}  
  
int main() {  
    try {  
        handleException(); // 调用可能抛出异常的函数  
    }  
    catch (const DerivedException& e) {
        // throw;重新抛出DerivedException();所以此时catch匹配，e.what()输出DerivedException caught
        std::cout << "Specifically caught a DerivedException: " << e.what() << std::endl;  
        // 在这里可以针对DerivedException做特殊处理  
    }  
    catch (const std::exception& e) {  
        std::cout << "Caught a general exception: " << e.what() << std::endl;  
        // 在这里可以处理所有其他类型的std::exception异常  
    }  
    catch (...) {  
        std::cout << "Caught an unknown exception" << std::endl;  
        // 在这里可以处理所有未知类型的异常  
    }  
  
    return 0;  
}
/*输出
Caught an exception of type BaseException or derived: DerivedException caught
Specifically caught a DerivedException: DerivedException caught
*/
```

### 捕获所有异常

为了一次性捕获所有异常，使用省略号作为异常声明，这样的处理代码称为捕获所有异常的处理代码，形如`catch(...)`。一条捕获所有异常的语句可以与任意类型的异常匹配。

注意：如果`catch(...)`与其他几个catch语句一起出现，则catch(...)必须在最后的位置。出现在捕获所有异常语句后面的catch语句将永远不会被匹配。

### 函数try语句块与构造函数

处理构造函数初始值异常的唯一方法是将构造函数写成函数try语句块

函数try语句块使得一组catch语句既能处理构造函数体发生的异常，也能处理构造函数的初始化列表发生的异常

注意：在初始化构造函数的参数时（值拷贝可能发生其他的构造函数调用）也可能发生异常，这样的异常不属于函数try语句块的一部分

```C++
#include <iostream>  
#include <stdexcept>  
  
class MyClass {  
    int* ptr;  
public:  
    MyClass(int size) try : ptr(new int[size]) { // 成员初始化列表，无法直接加catch  
        // 如果new失败，会抛出std::bad_alloc异常  
        // 但是这个异常会在外围的try块中捕获  
        // 这里是构造函数的函数体开始  

    } catch (const std::bad_alloc& e) {  
        // 捕获在构造函数体内部抛出的异常  
        std::cerr << "Caught bad_alloc in constructor body: " << e.what() << std::endl;  
        // 在这里你可以选择抛出另一个异常，或者进行其他处理  
        // 但如果构造函数中发生了未处理的异常，对象将不会被构造，且析构函数不会被调用  
        // throw; // 重新抛出异常  
    } 
    ~MyClass() {  
        delete[] ptr; // 析构函数也可能抛出异常（比如delete失败，但很少见）  
    }  
};  
  
int main() {  
    try {  
        MyClass obj(1000000000000); // 尝试分配大量内存，可能失败  
    } catch (const std::bad_alloc& e) {  
        std::cerr << "Caught bad_alloc in main: " << e.what() << std::endl;  
    }  
    return 0;  
}
/*输出
Caught bad_alloc in constructor body: std::bad_array_new_length
Caught bad_alloc in main: std::bad_array_new_length
*/
```

### noexcept异常说明

- 概念

noexcept异常说明指定某个函数不会抛出异常

noexcept可以用于函数、函数指针、成员函数。在成员函数中，noexcept说明符需要跟在const及引用限定符之后，而在final、override或虚函数的=0之前。

```C++
#include <iostream>  
#include <stdexcept>  
#include<exception>
using namespace std;
  
void f() noexcept {
    cout<<"haha"<<endl;
}  

int main() {
    void (*ptr)() noexcept = f;  
    ptr();
    f();
    return 0;  
}
```

注意：编译器不会验证异常说明，也就是说即使声明了异常说明，而函数体内抛出了异常，编译器并不会报错。这种情况会终止程序。

优点：对于用户及编译器来说，预先知道某个函数不会抛出异常显然大有裨益。首先，知道函数不会抛出异常有助于简化调用该函数的代码；其次，如果编译器确认函数不会抛出异常，它就能执行某些特殊的优化操作，而这些优化操作并不适用于可能出错的代码。

- 异常说明实参

noexcept说明符接受一个可选的实参，该实参必须能转换为bool类型：如果实参是true，则函数不会抛出异常；如果实参是false，则函数可能抛出异常

noexcept有两层含义：当跟在函数参数列表后面时它是异常说明符；而当作为noexcept异常说明的bool实参出现时，它是一个运算符。

`void f() noexcept(noexcept(g()))`如果函数g承诺了不会抛出异常，则f也不会抛出异常；如果g没有异常说明符，或者g虽然有异常说明符但是允许抛出异常，则f也可能抛出异常。

```C++
#include <iostream>  
#include <stdexcept>  
#include<exception>
using namespace std;

void g() noexcept {
    cout<<"g()"<<endl;
}
void f() noexcept(noexcept(g())) {
    cout<<"f()"<<endl;
}  

int main() {
    
    f();
    g();
    return 0;  
}
```

### 异常说明与指针、虚函数和拷贝控制

指针：如果为某个指针做了不抛出异常的声明，则该指针将只能指向不抛出异常的函数。相反，如果显式或隐式地说明了指针可能抛出异常，则该指针可以指向任何函数，即使是承诺了不抛出异常的函数也可以

虚函数：如果一个虚函数承诺了它不会抛出异常，则后续派生出来的虚函数也必须做出同样的承诺；与之相反，如果基类的虚函数允许抛出异常，则派生类的对应函数既可以允许抛出异常，也可以不允许抛出异常

拷贝控制类似

```C++
#include <iostream>  
#include <stdexcept>  
#include<exception>
using namespace std;
class Base {
public:
    virtual void test() noexcept = 0;
};
class Son : public Base {
public:
    void test() noexcept;
};
void Son::test() noexcept {
    cout<<"Son test()"<<endl;
}
void f() {
    cout<<"f()"<<endl;
}  

int main() {
    void (*ptr)() noexcept = f;
    ptr = f;
    f();
    Son son = Son();
    Base& obj = son;
    obj.test();
    return 0;  
}
```

### 异常类体系与自定义异常

![img](data:image/png;base64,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)

类型exception仅仅定义了拷贝构造函数、拷贝赋值运算符、一个虚析构函数和一个名为what的虚成员。其中what函数返回一个const char＊，该指针指向一个以null结尾的字符数组，并且确保不会抛出任何异常。

类exception、bad_cast和bad_alloc定义了默认构造函数。类runtime_error和logic_error没有默认构造函数，但是有一个可以接受C风格字符串或者标准库string类型实参的构造函数，这些实参负责提供关于错误的更多信息。在这些类中，what负责返回用于初始化异常对象的信息。因为what是虚函数，所以当我们捕获基类的引用时，对what函数的调用将执行与异常对象动态类型对应的版本（自定义异常）。

自定义异常示例：

```C++
#include <iostream>
#include <exception>
using namespace std;

class MyException: public exception {
public:
    const char* what() const throw() {
        return "C++ Exception";
    }
};

int main() {
    try {
        throw MyException();
    } 
    catch(MyException& e) {
        cout << "MyException caught: " << e.what() << endl;
    } 
    catch(exception& e) {
        cout << "Other exception caught: " << e.what() << endl;
    }

    return 0;
}
/*输出
MyException caught: C++ Exception
*/
```

## 注意事项

在使用异常处理机制时需要注意以下几点：

1. 尽量避免过多的使用异常处理，因为异常处理会对程序的性能产生一定的影响，尤其是对于实时性要求比较高的程序。
2. 应该尽量使用内置的异常类型，不要过多自定义异常类型，以减少学习和维护成本。
3. 在抛出异常时，应该准确、明确地指定异常类型，以便在异常处理模块中能够准确处理。
4. 应该尽可能将异常处理写在合适的位置，以最大程度地保证程序的健壮性和稳定性。

# 命名空间

## 什么是命名空间

命名空间（namespace）为防止名字冲突提供了更加可控的机制。命名空间分割了全局命名空间，其中每个命名空间是一个作用域。通过在某个命名空间中定义库的名字，库的作者（以及用户）可以避免全局名字固有的限制。

## 为什么需要命名空间

解决名称冲突。命名空间是一种将代码包含在逻辑分组内的方式，来防止不同代码区域的名称之间的冲突。C++ 标准库定义了大量的名称，而我们在写程序时也使用了大量的名称，有些时候可能会产生命名冲突的问题，这就需要命名空间来解决。

## 定义命名空间

### 语法

```C++
namespace name {
    // 命名空间作用域 
}
```

其中，name是自己定义的命名空间名字。只要能出现在全局作用域中的声明就能放在命名空间作用域内

注意：

1、命名空间的名字也必须在定义它的作用域内保持唯一

2、命名空间既可以定义在全局作用域内，也可以定义在其他命名空间中，但是不能定义在函数或类的内部。

3、命名空间作用域后面无须分号。

### 每个命名空间都是一个作用域

命名空间中的每个名字都必须表示该空间内的唯一实体

定义在某个命名空间中的名字可以被该命名空间内的其他成员直接访问，也可以被这些成员内嵌作用域中的任何单位访问。

位于该命名空间之外的代码则必须明确指出所用的名字属于哪个命名空间（使用命名空间加双冒号形式）

### 命名空间可以是不连续的

如果定义一个名为nsp的命名空间。

则可能是定义了一个名为nsp的新命名空间，也可能是为已经存在的命名空间添加一些新成员。如果之前没有名为nsp的命名空间定义，则创建一个新的命名空间；否则，打开已经存在的命名空间定义并为其添加一些新成员的声明。

利用该特性，可以将几个独立的接口和实现文件组成一个命名空间（声明放在头文件，实现放在源文件）

1、命名空间的一部分成员的作用是定义类，以及声明作为类接口的函数及对象，则这些成员应该置于头文件中，这些头文件将被包含在使用了这些成员的文件中。

2、命名空间成员的定义部分则置于另外的源文件中。

```C++
// .h
namespace cplusplus
{
    class MyClass;
}
// .cpp
#include <iostream>
#include "factory.h"
namespace cplusplus {
    class MyClass {
        public:
            int x;
    };
}
int main() {
    cplusplus::MyClass obj;
    std::cout<< obj.x << std::endl;
    return 0;
}
```

注意：

1、不把#include放在命名空间内部。如果我们这么做了，隐含的意思是把头文件中所有的名字定义成该命名空间的成员

### 定义命名空间成员

在命名空间内，可以不加命名空间名的前缀，而直接写成员名

在命名空间外，需要加上命名空间名的前缀，标识该成员所属的命名空间

```C++
#include <iostream>
namespace cplusplus {
    class MyClass;
    void test(MyClass& obj); // MyClass无需加上前缀cplusplus
}
class cplusplus::MyClass{ // 命名空间外定义需要加上前缀
public:
    int x;
};
void cplusplus::test(cplusplus::MyClass& obj){
    std::cout<<obj.x<<std::endl;
}
int main() {
    cplusplus::MyClass obj;
    cplusplus::test(obj);
    return 0;
}
```

### 模版特例化

模板特例化必须定义在原始模板所属的命名空间中。和其他命名空间名字类似，只要我们在命名空间中声明了特例化，就能在命名空间外部定义它了

```C++
#include <iostream>

namespace cplusplus {
    template <class T> class MyClass {};
    template <> class MyClass<int>;
}
template <> class cplusplus::MyClass<int>
{
public:
    int x;
};
int main() {
    cplusplus::MyClass<int> obj;
    std::cout<<obj.x<<std::endl;
    return 0;
}
```

### 全局命名空间

全局作用域中定义的名字（即在所有类、函数及命名空间之外定义的名字）也就是定义在全局命名空间（globalnamespace）中。全局命名空间以隐式的方式声明，并且在所有程序中都存在。全局作用域中定义的名字被隐式地添加到全局命名空间中（如全局变量、全局函数、全局类）。

作用域运算符同样可以用于全局作用域的成员，因为全局作用域是隐式的，所以它并没有名字。下面的形式

```C++
::member_name
```

表示全局命名空间中的一个成员。

```C++
#include <iostream>

int x = 1;
int main() {
    std::cout<<::x<<std::endl;
    return 0;
}
```

### 嵌套命名空间

嵌套的命名空间是指定义在其他命名空间中的命名空间

内层命名空间声明的名字将隐藏外层命名空间声明的同名成员。在嵌套的命名空间中定义的名字只在内层命名空间中有效，外层命名空间中的代码要想访问它必须在名字前添加限定符

```C++
#include <iostream>

namespace cplusplus {
    namespace cplusplus1 {
        int x = 2;
    }
    namespace cplusplus2 {
        int x = 3;
    }
    int x = cplusplus1::x;
}
int main() {
    std::cout<<cplusplus::x<<std::endl; // 2
    return 0;
}
```

### 内联命名空间

和普通的嵌套命名空间不同，内联命名空间中的名字可以被外层命名空间直接使用。也就是说，我们无须在内联命名空间的名字前添加表示该命名空间的前缀，通过外层命名空间的名字就可以直接访问它。

```C++
#include <iostream>

inline namespace cplusplus {
    int x = 1;
}
namespace cplusplus {
    int y;
}
int main() {
    std::cout<<x<<std::endl;
    return 0;
}
```

注意：

1、关键字inline必须出现在命名空间第一次定义的地方，后续再打开命名空间的时候可以写inline，也可以不写。

### 未命名的命名空间

未命名的命名空间（unnamed namespace）是指关键字namespace后紧跟花括号括起来的一系列声明语句

说明：类似静态特性

1、未命名的命名空间中定义的变量拥有静态生命周期：它们在第一次使用前创建，并且直到程序结束才销毁。

2、一个未命名的命名空间可以在某个给定的文件内不连续，但是不能跨越多个文件。每个文件定义自己的未命名的命名空间，如果两个文件都含有未命名的命名空间，则这两个空间互相无关。

3、和其他命名空间不同，未命名的命名空间仅在特定的文件内部有效，其作用范围不会横跨多个不同的文件。

4、未命名的命名空间中定义的名字的作用域与该命名空间所在的作用域相同。如果未命名的命名空间定义在文件的最外层作用域中，则该命名空间中的名字一定要与全局作用域中的名字有所区别（不然就有名字冲突）

5、定义在未命名的命名空间中的名字可以直接使用

6、一个未命名的命名空间也能嵌套在其他命名空间当中。此时，未命名的命名空间中的成员可以通过外层命名空间的名字来访问

```C++
#include <iostream>

namespace {
    int x = 1;
}
namespace cplusplus {
    namespace {
        int x = 2;
    }
}
int main() {
    std::cout<<x<<std::endl; // 1
    std::cout<<cplusplus::x<<std::endl; // 2
    return 0;
}
```

### 未命名的命名空间取代文件中的静态声明

在标准C++引入命名空间的概念之前，程序需要将名字声明成static的以使得其对于整个文件有效。在文件中进行静态声明的做法是从C语言继承而来的。在C语言中，声明为static的全局实体在其所在的文件外不可见。

在文件中进行静态声明的做法已经被C++标准取消了，现在的做法是使用未命名的命名空间。

## 使用命名空间成员

可以使用`namespace_name::member_name`的形式访问命名空间成员，但是这种使用方式比较繁琐

接下来介绍几种其他方式

### 命名空间别名

命名空间的别名（namespace alias）使得我们可以为命名空间的名字设定一个短得多的同义词

语法：

```C++
namespace aliasName = namespace_name;
```

其中，aliasName就是namespace_name的别名

说明：

1、不能在命名空间还没有定义前就声明别名，否则将产生错误。

2、一个命名空间可以有好几个同义词或别名，所有别名都与命名空间原来的名字等价。

3、命名空间的别名也可以指向一个嵌套的命名空间

```C++
#include <iostream>

namespace cplusplus{
    int x = 1;
    namespace cplusplus2 {
        int y = 2;
    }
}
// 命名空间别名
namespace cplus = cplusplus;
namespace cplus2 = cplusplus::cplusplus2;

int main() {
    std::cout<<cplus::x<<std::endl; // 1
    std::cout<<cplus2::y<<std::endl; // 2
    return 0;
}
```

### using声明

- 说明

一条using声明（using declaration）语句一次只引入命名空间的一个成员。它使得我们可以清楚地知道程序中所用的到底是哪个名字。

- 作用域范围

从using声明的地方开始，一直到using声明所在的作用域结束为止。在此过程中，外层作用域的同名实体将被隐藏。未加限定的名字只能在using声明所在的作用域以及其内层作用域中使用。

```C++
#include<iostream>

namespace cplusplus {
    int x = 1;
}

int x = 2;
int main() {  
    // 该x只在main作用域有效
    using cplusplus::x; // 使用using声明命名空间成员，隐藏了外层作用域的x
    std::cout<<x<<std::endl; // 输出2
}
```

- using声明出现的位置

一条using声明语句可以出现在全局作用域、局部作用域、命名空间作用域以及类的作用域中。在类的作用域中，这样的声明语句只能指向基类成员（子类会隐藏父类的相同成员，一般在子类中使用using声明该基类成员）

```C++
#include<iostream>
class Base {  
public:  
    void foo() { 
        std::cout<<"Base::foo()"<<std::endl;
    }  
};  
  
class Derived : public Base {  
public:  
    using Base::foo; // 引入Base类的foo函数  
    void foo(int) {
        std::cout<<"Derived foo(int)"<<std::endl;
    } // 派生类自己的foo函数，隐藏了Base的foo  
};  
  
int main() {  
    Derived d;  
    d.foo(); // 如果没有使用using Base::foo，则是错误：调用不明确，因为有两个foo  
    d.foo(42); // 调用Derived的foo(int)  
  
    // 如果在Derived中使用了using Base::foo;  
    // 则d.foo(); 调用的是Base的foo  
}
```

### using指示

using指示在所在的作用域内，命名空间中所有的成员都可以直接访问，而不需要加上命名空间前缀来区别

- 语法

```C++
using namespace namespace_name
```

示例：

```C++
#include<iostream>

namespace cplusplus {
    int x = 1;
}
using namespace cplusplus; // using指示

int main() {  
    // x不用添加命名空间前缀
    std::cout<<x<<std::endl; // 输出1
}
```

- 作用域范围

using指示使得某个特定的命名空间中所有的名字都可见，这样我们就无须再为它们添加任何前缀限定符了

由于using指示引用命名空间中所有的名称，所以该作用域有同名的名称造成冲突

- using指示出现的位置

在全局作用域、局部作用域和命名空间作用域中，但是不能出现在类的作用域中。

```C++
#include<iostream>

namespace cplusplus {
    int i = 16, j = 15, k = 23;
}

int j = 0; // 正确：cplusplus的j隐藏在命名空间中
int main() {  
    // using指示，cplusplus中的名字被添加到当前作用域
    using namespace cplusplus;
    ++i; // cplusplus中的i设置为17
    // ++j; // 二义性错误：是全局的j还是cplusplus::j?
    ++::j; // 正确：将全局的j设定为1
    ++cplusplus::j; // 正确，将cplusplus::j设定为16
    int k = 97; // 当前局部的k隐藏了cplusplus::k
    ++k; // 将当前局部的k设定为98
}
```

- 注意

1、不要在头文件中使用using指示或者using声明，这会导致包含了该头文件的其他文件，在使用名称时容易造成名称冲突，所以建议在源文件中使用using指示或者声明

2、最好不要使用using指示，因为这会引用到该命名空间所有的名称，容易造成冲突。可以用于文件自身使用了using指示的文件中。这样比较好控制名称冲突。

## 类、命名空间与作用域

对命名空间内部名字的查找遵循常规的查找规则：即由内向外依次查找每个外层作用域。外层作用域也可能是一个或多个嵌套的命名空间，直到最外层的全局命名空间查找过程终止

对于位于命名空间中的类来说，常规的查找规则仍然适用：当成员函数使用某个名字时，首先在该成员中进行查找，然后在类中查找（包括基类），接着在外层作用域中查找，这时一个或几个外层作用域可能就是命名空间

限定符`A::C1::f3`指出了查找类作用域和命名空间作用域的相反次序。首先查找函数f3的作用域，然后查找外层类C1的作用域，最后检查命名空间A的作用域以及包含着f3定义的作用域。

```C++
#include<iostream>

namespace A {
    int i;
    int k;
    class C1 {
        public:
            C1(): i(0), j(0) {} // 正确，初始化C1::i和C1::j
            int f1() { return k; } // 返回A::k
            // int f2() { return h; } // 错误，h未定义
            int f3();
        private:
            int i;
            int j;
    };
    int h = i; // 用A::i进行初始化
}

int A::C1::f3() {
    return h; // 正确，返回A::h
}

int main() {  
    
}
```

### 实参相关的查找与类类型形参

当我们给函数传递一个类类型的对象时，除了在常规的作用域查找外还会查找实参类所属的命名空间。这一例外对于传递类的引用或指针的调用同样有效。

```C++
#include<iostream>

int main() {  
    // 常规输入s
    std::string s;
    std::cin >> s;
    // 使用operator>>函数没有加上命名空间前缀
    // 这是因为还会检查实参的作用域，类对象s的命名空间是std，而operator>>在其中定义
    operator>>(std::cin, s);
    std::cout<< s << std::endl;
}
```

### 友元声明与实参相关的查找

- 友元的使用

友元声明并不会自动改变友元函数或类的可见性（或作用域）

当一个类或函数被声明为另一个类的友元时，它获得了访问该类的私有和保护成员的权限。但这种访问权限是单向的，并且不改变友元本身的可见性或作用域。

```C++
// MyClass.h  
#ifndef MYCLASS_H  
#define MYCLASS_H  
  
class MyClass {  
private:  
    int privateMember;  
  
public:  
    MyClass(int value) : privateMember(value) {}  
  
    // 声明 friendFunction 为友元函数  
    friend void friendFunction(MyClass& obj);  
};  
  
// 注意：这里并没有定义 friendFunction，只是声明了它作为友元  
  
#endif // MYCLASS_H  
  
// MyClass.cpp  
#include "MyClass.h"  
#include <iostream>  
  
// 在这里定义 friendFunction  
void friendFunction(MyClass& obj) {  
    // 由于是友元，可以访问 MyClass 的私有成员  
    std::cout << "MyClass's privateMember: " << obj.privateMember << std::endl;  
}  
  
// main.cpp  
#include "MyClass.h"  
#include <iostream>  
  
int main() {  
    MyClass obj(42);  
  
    // 因为 friendFunction 在 MyClass.cpp 中定义了，并且被包含在项目中，  
    // 所以这里可以调用它  
    friendFunction(obj);  
  
    return 0;  
}
```

- 友元和命名空间

在C++中，当一个类或函数首次在友元声明中出现时，并且之前没有在该作用域或任何包含作用域中声明过，编译器会假设这个名称是指向最近的外层命名空间的成员

```C++
#include<iostream>
namespace A {
    class C {
        friend void f2(){
            std::cout << "f2" << std::endl;
        }
        friend void f(const C&){
            std::cout << "f" << std::endl;
        }
    };
}

void f(A::C& obj) {
    std::cout << "f1" << std::endl;
}
int main() {  
    A::C cobj;
    f(cobj); // 调用的全局定义域的f，输出f1
    // 想要调用到命名空间中的f，需要将全局作用域定义的f注释掉
    // 因为只有f是首次声明为友元，才是属于命名空间的
    // f2(); // 错误，找不到f2

}
```