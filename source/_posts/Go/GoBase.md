---
title: GoBase
date: 2024-04-20 01:35:07
desc: GoBase
katex: true
locate: 武汉
leftend: 好好学习
rightend: 天天向上
rightbtn: hello
rightbtnlink: https://familycode.gitee.io
recommend: true
tags: Go
categories: Go
cover: /img/Go/go.webp # https://s1.imagehub.cc/images/2024/04/20/d93739a98537e3587ef013211e248891.webp #
---
# 安装环境

# 特性

# Go基础

## 变量

变量是数据地址的名字，变量可以在程序中修改其值。用于数据变化

变量名不能包含空格，不能使用关键字（如if），

分为全局变量和局部变量

默认值：

- 整型：0
- 浮点型：0.0
- 布尔：false
- 字符串：空字符串
- 指针型：nil

### 作用域

变量有其生效的区域，这个区域，我们称之为`作用域`。

- 函数内部声明的变量，为`局部变量`，作用域仅限于函数内部
- 函数外部声明的变量，为`全局变量`，作用域在当前包有效，如果首字母大写，在所有包有效
- `{}`包括的区域，称之为代码块，如果变量定义在`{}`内部，只在代码块内有效

### 声明定义变量

```Go
package main
import "fmt"
func main(){
    //第一种：指定变量类型，声明后若不赋值，使用默认值
    //int 的默认值是0
    var a int
    fmt.Println("a=", a)
    
    //第二种：根据值自行判定变量类型(类型推导)
    var b= 10.11
    fmt.Println("b=", b)
    
    //第三种：省略var，注意:=左侧的变量不应该是已经声明过的，否则会导致编译错误
    //下面的方式等价var num string name = "tom"
    //:=的:不能省略，否则错误
    c := "tom"
    fmt.Println("c=", c)
}
```

### 批量定义变量

```Go
package main
import "fmt"
func main(){
    //一次性声明多个变量
    var n1, n2, n3 int
    fmt.Println("n1=", n1, "n2=", n2, "n3=", n3)
    
    //一次性声明多个变量的方式2
    var t1, t2, t3 = 100, "tom", 888
    fmt.Println("t1=", t1, "t2=", t2, "t3=", t3)
    
    //一次性声明多个变量的方式3，同样可以使用类型推导
    f1, f2, f3 := 100, "tom", 888
    fmt.Println("f1=", f1, "f2=", f2, "f3=", f3)
}
```

### 全局变量

定义成大写，可被其他文件调用。

全局变量的生命周期跟随程序的生命周期

```Go
package main
import "fmt"
//定义全局变量
var h1 = 100
var h2 = 200
var h3 = "jack"

//上面的声明方式，也可以改成一次性声明
var (
        n3 = 300
        n4 = 900
        n5 = "mary"
)
func main(){
    fmt.Println("h1=", h1, "h2=", h2, "h3=", h3)
    fmt.Println("n3=", n3, "n4=", n4, "n5=", n5)
}
```

## 常量

常量不能在整个程序生命周期内不能被修改

### 特性

(1)常量使用const关键字

(2)常量在定义的时候，必须初始化

(3)常量不能修改

(4)常量只能修饰bool、数值类型(int、float系列)、string类型

(5)语法：const identifier [type] =value

### 定义常量

在golang中并没有枚举这种类型，但在go中有类似的方式，就是使用`iota`常量生成器。从定义开始，iota值从0加1

```Go
package main

import "fmt"

// iota从定义开始，每行开始自增1
// 当遇到新的赋值后，例如d和f，后续没有重新赋值iota，那么后续常量还是之前的赋值，如e和g
// 又赋值为iota后，看自增到多少，如h和i
const (
   a = iota
   b        
   c = iota+2     
   d = "hi" 
   e      
   f = 100  
   g        
   h, i = iota + 1, iota 
)

func main() {
   fmt.Println(a, b, c, d, e, f, g, h, i)
   // 输出: 0 1 4 hi hi 100 100 8 7
   
    const name="tom" //ok
    const tax float64=0.8 //ok
    const a int //error,没有初始化值
    const b=9/3 //ok
    const c = getVal() //error
}
```

## 数据类型

值类型：基本数据类型（int系列，float系列，bool等），字符串，数组，结构体

引用类型：切片，map，channel，interface

Golang 更明确的数字类型命名，支持 Unicode，支持常用数据结构。

| 类型          | 长度(字节) | 默认值 | 说明                                      |
| ------------- | ---------- | ------ | ----------------------------------------- |
| bool          | 1          | FALSE  |                                           |
| byte          | 1          | 0      | uint8                                     |
| rune          | 4          | 0      | Unicode Code Point, int32                 |
| int, uint     | 4或8       | 0      | 32 或 64 位                               |
| int8, uint8   | 1          | 0      | -128 ~ 127, 0 ~ 255，byte是uint8 的别名   |
| int16, uint16 | 2          | 0      | -32768 ~ 32767, 0 ~ 65535                 |
| int32, uint32 | 4          | 0      | -21亿~ 21亿, 0 ~ 42亿，rune是int32 的别名 |
| int64, uint64 | 8          | 0      |                                           |
| float32       | 4          | 0      |                                           |
| float64       | 8          | 0      |                                           |
| complex64     | 8          |        |                                           |
| complex128    | 16         |        |                                           |
| uintptr       | 4或8       |        | 以存储指针的 uint32 或 uint64 整数        |
| array         |            |        | 值类型                                    |
| struct        |            |        | 值类型                                    |
| string        |            | ""     | UTF-8 字符串                              |
| slice         |            | nil    | 引用类型                                  |
| map           |            | nil    | 引用类型                                  |
| channel       |            | nil    | 引用类型                                  |
| interface     |            | nil    | 接口                                      |
| function      |            | nil    | 函数                                      |

### 整型

- 有符号整型

分类：int、int8、int16、int32、int64

数据范围：`-2^(n-1) 到 2^(n-1)-1`

正数使用原码表示，最高位为0，故int8的正数取值范围为0到2^(7)-1（0000 0000 ~ 0111 1111）

负数使用补码表示，最高位为1，故int8的负数取值范围为-2^(7)到-1（1000 0000 ~ 1111 1111）

```Go
package main

import (
   "fmt"
   "unsafe"
)

func main() {
   var a int=1
   var b int8=2
   // 其他int16,int32，int64类推
   fmt.Println("a=",a)
   fmt.Println("b=",b)

   //查看某个变量的数据类型
   //查看某个变量的占用字节大小
   // 输出：b的类型int8 b占用的字节数是1
   fmt.Printf("b的类型%T b占用的字节数是%d\n", b, unsafe.Sizeof(b))
}
```

- 无符号整型

uint、uint8、uint16、uint32、uint64、uintptr

无符号整型范围: ` 0 到 2^n-1`

```Go
package main

import (
   "fmt"
   "unsafe"
)

func main() {
   var a uint=1
   var b uint8=2
   // 其他uint16,uint32，uint64类推
   fmt.Println("a=",a)
   fmt.Println("b=",b)

   //查看某个变量的数据类型
   //查看某个变量的占用字节大小
   // 输出：b的类型uint8 b占用的字节数是1
   fmt.Printf("b的类型%T b占用的字节数是%d\n", b, unsafe.Sizeof(b))

   // uintptr用法
   // 无符号的整型 uintptr，是用于存放指针的，它没有指定具体的 bit 大小但是足以容纳指针
   // uintptr的值表示了内存中的一个地址位置，它是一个整数，用于存储和计算指针的数值，但并不直接引用任何对象
   // 定义一个 int 变量
   x := 42
   // 获取 x 的地址，并转换为 uintptr
   ptrUint := uintptr(unsafe.Pointer(&x))
   // 将 uintptr 转换回 *int 指针
   ptrInt := (*int)(unsafe.Pointer(ptrUint))
   // 通过转换后的指针修改 x 的值
   *ptrInt = 1337
   // 输出修改后的 x 值
   fmt.Println(x) // 输出: 1337
}
```

### 浮点型

Go语言支持两种浮点型数：`float32`和`float64`。

这两种浮点型数据格式遵循`IEEE 754`标准

`float32` 的浮点数的最大范围约为`3.4e38`，可以使用常量定义：`math.MaxFloat32`。

`float64` 的浮点数的最大范围约为 `1.8e308`，可以使用一个常量定义：`math.MaxFloat64`。

```Go
package main

import "fmt"

func main() {
   var a float32  = 5.21
   var b float64 = 13.14
   fmt.Println("a=",a,"b=",b)

   // 输出：c=0.123
   var c float64 = .123
   fmt.Println("c=", c)

   // 科学计数法表示
   d := 5.1234e2
   e := 5.1234e-2
   fmt.Println("d=",d,"e=",e)
   //输出：d= 512.34 e= 0.051234
}
```

### 复数类型

```
complex64`和`complex128
```

复数有实部和虚部，`complex64`的实部和虚部为32位，`complex128`的实部和虚部为64位。

```Go
package main

import "fmt"

func main() {
   var a complex64 = 5 + 21i
   var b complex128 = 13 + 14i
   fmt.Println("a=",a,"b=",b)

   // 计算复数的实部和虚部
   realPart := real(a)
   imagPart := imag(a)
   fmt.Println("realPart=",realPart,"imagPart=",imagPart)
}
```

### 布尔类型

布尔型数据只有true和false，且不能参与任何计算以及类型转换

```Go
package main

import (
   "fmt"
   "unsafe"
)

func main() {
   var a bool= false
   fmt.Println("a=", a)
   //注意事项
   //1、bool类型占用存储空间是1个字节
   fmt.Println("a的占用空间=", unsafe.Sizeof(a))
   //2、bool类型只能取true或者false

}
```

### 字符类型

组成每个字符串的元素叫做字符，可以通过遍历或者单个获取字符串元素获得字符。 字符用`单引号' '`包裹起来

字符有两种类型

- byte：也是uint8类型，表示 ASCII 码的一个字符。
- rune：也是int32类型，代表一个 Unicode 字符，当需要处理中文、日文或者其他复合字符时，则需要用到 rune 类型。

```Go
package main

import "fmt"

func main() {
   var a byte = 'a'
   // 输出对应的码值 a= 97
   fmt.Println("a=",a)
   // 输出对应的字符，a=a
   fmt.Printf("a=%c\n",a)

   // 使用rune表示中文，byte一个字节存不下
   var b rune = '中'
   fmt.Printf("b=%c\n",b)
   
   // 字符类型实际上存储的实对应码值，所以可以用整型存储
   var c int = '北'
   fmt.Printf("c=%c c对应的码值=%d\n", c, c)

}
```

### 字符串

- 特性：一个字符串是一个不可改变的字节序列，字符串可以包含任意的数据，但是通常是用来包含可读的文本，字符串是 UTF-8 字符的一个序列
- 字符串转义符：

| 转义 | 含义                               |
| ---- | ---------------------------------- |
| \r   | 回车符（返回行首）                 |
| \n   | 换行符（直接跳到下一行的同列位置） |
| \t   | 制表符                             |
| \'   | 单引号                             |
| \"   | 双引号                             |
| \\   | 反斜杠自身                         |

- 多行字符串

Go语言中要定义一个多行字符串时，就必须使用`反引号` ``字符

特点：反引号间换行将被作为字符串中的换行，但是所有的转义字符均无效，文本将会原样输出。

- 修改字符串

要修改字符串，需要先将其转换成`[]rune或[]byte`，完成后再转换为`string`。无论哪种转换，都会重新分配内存，并复制字节数组。

```Go
package main

import "fmt"

func main() {
    // 基本用法
    var a string = "我爱\ngo"
    fmt.Println(a)
    
    //多行字符串
    var b string =`
      我爱go\n
      hello world
    `
    fmt.Println("b=",b)
    
    // 字符串拼接
    // 分行时需要将+保留在上一行
    var c string = "hello" + "world" +
      "world" + "hello"
    fmt.Println("c=", c)
    // c[0] = 'c' // 错误，这里不能修改字符串的内容，go中的字符串是不可变的
    
    // 修改字符串
    var str string = "hello"
    ans := []byte(str)
    ans[0] = 'H'
    fmt.Println(string(ans)) // 输出：Hello
    
    str = "码斋"
    res := []rune(str)
    res[1] = '神'
    fmt.Println(string(res)) // 输出：码神
}
```

### 指针

作用：指向其他变量，用于操作该变量

```Go
package main

import "fmt"

func main() {
   /*
       &是取地址操作符
       *是取值操作符
       *数据类型是指针类型
   */
   var a int = 521
   fmt.Println("a=", a) // 输出： a=521

   // 基本用法，指向变量a
   var p *int = &a
   // 修改后，变量a的值会发生变化
   *p = 1314
   fmt.Println("a=", a) //输出：a=1314

   var ptr *int
   // *ptr = 10 // 错误，此时ptr是一个空指向，没有一个可用的内存地址供其操作

   // 使用new函数提前在内存中申请一块内存，这样就获得了一个内存地址，就不会报错了
   ptr = new(int)
   *ptr = 10
   fmt.Println("ptr=", *ptr)
}
```

### 数组

特点：

```Go
1. 数组：是同一种数据类型的固定长度的序列。
数组声明：var 数组变量名 [元素数量]Type
2. 数组定义：var a [len]int，比如：var a [5]int，数组长度必须是常量，且是类型的组成部分。一旦定义，长度不能变。
3. 长度是数组类型的一部分，因此，var a[5] int和var a[10]int是不同的类型。
4. 数组可以通过下标进行访问，下标是从0开始，最后一个元素下标是：len-1
for i := 0; i < len(a); i++ {
}
for index, v := range a {
}
5. 访问越界，如果下标在数组合法范围之外，则触发访问越界，会panic
6. 数组是值类型，赋值和传参会复制整个数组，而不是指针。因此改变副本的值，不会改变本身的值。
7.支持 "=="、"!=" 操作符，因为内存总是被初始化过的。
8.指针数组 [n]*T，数组指针 *[n]T。（指针数组：数组存储的是指针，是一个数组。数组指针：指针指向数组）
```

- 赋值初始化

```Go
package main

import "fmt"

func main() {
   // 方式一
   // 未赋值的元素有默认值
   var a [5]int = [5]int{1,2,3}
   fmt.Println(a) // 1 2 3 0 0

   // 方式二
   var b = [5]int{1,2,3}
   fmt.Println(b)

   // 方式三，元素个数推导
   var c = [...]int{1,2,3}
   fmt.Println(c)
   var d = [...]string{2:"嘿嘿",3:"嘻嘻"} // 使用索引号初始化元素。
   fmt.Println(d)

   // 方式四，类型推导
   e := [...]string{1:"哈哈",2:"嘿嘿",3:"嘻嘻"}
   fmt.Println(e)

}
```

- 取值

```Go
package main

import "fmt"

func main() {
   var a [5]int = [5]int{1,2,3,4,5}
   // 索引方式
   fmt.Println(a[2])

   // 遍历方式
   for i := 0; i < len(a); i++ {
      fmt.Println(a[i])
   }

   // for-range
   for i, v := range a {
      fmt.Println("i=", i, "v=", v)
   }
}
```

- 二维数组

特点：

```Plain
使用方式：先声明/定义再赋值
语法：var 数组名 [大小][大小]类型
使用方式2：直接初始化
1、声明：var 数组名 [大小][大小]类型 = [大小][大小]类型{{初值...},{初值...}}
2、赋值(有默认值，比如int类型 就是0)
3、说明：二维数组在声明/定义时也对应有四种写法[和一维数组类似]
var 数组名 [大小][大小]类型=[大小][大小]类型{{初值...},{初值...}}
var 数组名 [大小][大小]类型=[...][大小]类型{{初值...},{初值...}}
var 数组名=[大小][大小]类型{{初值...},{初值...}}
var 数组名=[...][大小]类型{{初值...},{初值...}}
```

二维数组初始化和遍历：

```Go
package main

import "fmt"

func main() {
   // 初始化，可以省略行的大小，通过总元素和列数进行推导
   var a [2][2]int = [2][2]int{{1,2},{3,4}}
   var b [2][2]int = [...][2]int{{1,2},{3,4}}
   var c = [...][2]int{{1,2},{3,4}}
   d := [...][2]int{{1,2},{3,4}}
   fmt.Println("b=", b, "c=", c, "d=", d)
   // 遍历
   for i := 0; i < len(a); i++ {
      for j := 0; j < len(a[i]); j++ {
         fmt.Println(a[i][j])
      }
   }

   // for-range遍历，外层相当于拿到了一维数组，再对一维数组进行for-range，进行取值
   for _, v := range a {
      for _, value := range v {
         fmt.Println("value=", value)
      }
   }
}
```

### 切片

- 介绍

```Go
切片的基本介绍
1 切片的英文是slice
2 切片是数组的一个引用，因此切片是引用类型，在进行传递时，遵守引用传递的机制
3 切片的使用和数组类似，遍历切片、访问切片的元素和求切片长度len(slice)都一样
4 切片的长度是可以变化的，因此切片是一个可以动态变化数组
5 切片定义的基本语法
 var 切片名 []类型
 var a []int


切片内存分布
1、slice的确是一个引用类型
2、slice从底层来说，其实就是一个数据结构（struct结构）
type slice struct{
        ptr *[2]int
        len int
        cap int
}
结构体内部的指针指向数组，切片的改变会引起数组的改变。并通过cap进行动态扩容。
```

- 定义和使用

方式一：直接引用其他数组

方式二：使用make分配内存

方式三：直接初始化

```Go
package main

import "fmt"

func main() {
   // 定义的切片如果没有初始化，是不可以直接操作的
   // 方式一：引用其他数据
   var a [5]int = [...]int{1,2,3,4,5}
   //声明/定义一个切片
   //slice就是切片名
   //a[1:3]表示slice引用到a这个数组
   //引用a数组的起始下标为1，最后的下标为3（但是不包含3）
   slice := a[1:3]
   fmt.Println("a=", a)
   fmt.Println("slice的元素是=", slice)       // 2,3
   fmt.Println("slice的元素个数=", len(slice)) // 求长度 // 输出：2
   fmt.Println("slice的容量是=", cap(slice))  //求容量，切片的容量是可以动态变化

   // 方式二：通过make来创建切片。
   /*
      基本语法：
      var 切片名 []type = make([]type,len,[cap])
      参数说明：type：就是数据类型；len：大小；cap：指定切片容量，可选
   */
   var slice2 []int = make([]int, 5, 5)
   slice2[0] = 1
   slice2[1] = 2
   slice2 = append(slice2, 2)
   fmt.Println(slice2) // 1 2 0 0 0 2
   /*
      总结：
      1、通过make方式创建切片可以指定切片的大小和容量，容量如果不设置，那么容量等于切片大小
      2、如果没有给切片的各个元素赋值，那么就会使用默认值
      3、通过make方式创建的切片对应的数组是由make底层维护，对外不可见，即只能通过slice去访问各个元素

   方式1和方式2的区别
   方式1是直接引用数组，这个数组是事先存在的，程序员是可见的
   方式2是通过make来创建切片，make也会创建一个数组，是由切片在底层进行维护，程序员是看不见的
   */

   // 方式三：直接初始化
   var arr []int = []int{1, 2, 3, 4, 5}
   fmt.Println(arr) // 1 2 3 4 5
}
```

- 遍历

```Go
package main

import "fmt"

func main() {
   var arr = []int{1, 2, 3, 4, 5}
   // 方式一：普通for循环
   for i := 0; i < len(arr); i++ {
      fmt.Println(arr[i])
   }

   // 方式二：for-range
   for i, v := range arr {
      fmt.Println("i=", i, "v=", v)
   }
}
```

- 常见方法

增加元素：append(splice, element)

拷贝元素：copy(newSplice, oldSplice)

删除元素：间接删除

```Go
package main

import "fmt"

/*
1、切片初始化时，var slice = arr[startIndex:endIndex]
说明：从arr数组下标为startIndex，取到下标为endIndex的元素（不含arr[endIndex]）
2、切片初始化时，仍然不能越界，范围在[0-len(arr)]之间，但是可以动态增长
(1)var slice = arr[0:end] 可以简写var slice = arr[:end]
(2)var slice = arr[start:len(arr)] 可以简写var slice = arr[start:]
(3)var slice = arr[0:len(arr)] 可以简写var slice = arr[:]
3、cap是一个内置函数，用于统计切片的容量，即最大可以存放多少个元素
4、切片定义完后，还不能使用，因为本身是一个空的，需要让其引用到一个数组，或者make一个空间供切片来使用
5、切片可以继续切片
6、用append内置函数，可以对切片进行动态追加
切片append操作的底层原理分析
(1)切片append操作的本质就是对数组扩容
(2)go底层会创建一个新的数组newArr(安装扩容后大小)
(3)将slice原来包含的元素拷贝到新的数组newArr
(4)slice重新引用到newArr
(5)注意newArr是在底层来维护的，程序员不可见
7、切片的拷贝操作
切片使用copy内置函数完成拷贝
说明：copy(para1,para2) para1和para2都是切片类型
8、切片是引用类型，所以在传递时，遵守引用传递机制
*/
func main() {
   //5
   var slice []int = make([]int, 5, 10)
   slice2 := slice[:]
   slice2[0] = 1
   fmt.Println("slice2=", slice2) // 1 0 0 0 0
   //切片是引用类型，改变元素的值，同时也会改变引用的值
   fmt.Println("slice=", slice) // 1 0 0 0 0

   // append 使用
   var slice3 []int = []int{1, 2, 3}
   slice3 = append(slice3, 4, 5, 6)
   //通过append将切片slice3追加给slice3，注意后面需要...
   slice3 = append(slice3, slice3...)
   fmt.Println("slice3", slice3) // 1 2 3 4 5 6 1 2 3 4 5 6

   // copy 使用
   var slice4 []int = []int{1, 2, 3, 4, 5}
   var slice5 = make([]int, 10)
   copy(slice5, slice4)
   fmt.Println("slice4=", slice4) // 1 2 3 4 5
   //slice4和slice5的数据空间是独立的
   fmt.Println("slice5=", slice5) // 1 2 3 4 5 0 0 0 0 0

   // 间接删除
   var slice6 = []int{1, 2, 3, 4, 5}
   slice6 = append(slice6[:2], slice6[3:]...)
   fmt.Println(slice6) // 1 2 4 5
}
```

- 排序

```Go
package main

import (
   "fmt"
   "sort"
)

/*
sort.Slice(s1, func(i, j int) bool { return s1[i] < s1[j] })
sort.Slice(s2, func(i, j int) bool { return s2[i] < s2[j] })
可以使用以上方法对切片快速进行排序
*/

func main() {
   var arr = []int{3, 2, 1, 5, 4}
   sort.Slice(arr, func(i, j int) bool {
      return arr[i] > arr[j]
   })
   fmt.Println(arr) // 5 4 3 2 1
}
```

- string和slice

```Go
package main

import "fmt"

/*
1、string底层是一个byte数组，因此string也可以进行切片处理
2、string和切片在内存的形式，string也代表一个地址
3、string是不可变的，也就是说不能通过str[0]='z'方式来修改字符串
4、如果需要修改字符串，可以先将string->[]byte 或者 []rune -> 修改 -> 重写转成string
*/
/*
s1, s2 := []byte(s), []byte(t)

*/
func main() {
   // 转为切片
   str := "hello"
   slice := str[2:]
   fmt.Println("slice=", slice) // llo 

   // 字符串不可变性
   //str[0]='z'//编译不通过，报错，原因是string是不可变的

   // 转为[]byte
   arr1 := []byte(str)
   arr1[0] = 'z'
   str = string(arr1)
   fmt.Println("str=", str) // zello

   //细节，我们转成[]byte后，可以处理英文和数字，但是不能处理中文
   //原因是[]byte字节来处理，而一个汉字，是3个字节，因此就会乱码
   //解决方法是将string转成[]rune即可，因为[]rune是按字符处理，兼容汉字
   arr2 := []rune(str)
   arr2[0] = '北'
   str = string(arr2)
   fmt.Println("str=", str) // 北ello
}
```

- 冒号使用

a[x:y:z]的含义：

切片内容： [x:y] 

切片长度：y-x 

切片容量：z-x

```Go
package main

import (
   "fmt"
)

func main() {
   var arr = []int{3, 2, 1, 5, 4}
   data := arr[2:4]
   fmt.Println("len=", len(data)) // 2
   fmt.Println("cap=", cap(data)) // 3

   data = arr[2:5:5]
   fmt.Println("len=", len(data)) // 3
   fmt.Println("cap=", cap(data)) // 3
}
```

- [][]T

[][]T，是指元素类型为 []T 。

```Go
package main

import (
   "fmt"
)

func main() {
   data := [][]int{
      []int{1, 2, 3},
      []int{4, 5},
      []int{6, 7, 8, 9},
   }
   fmt.Println(data)
   fmt.Println(data[1]) // 4 5
   fmt.Println(data[2][1]) // 7
}
```

### Map

- 介绍

```Go
1、map介绍
map是key-value数据结构，又称为字段或者关联数组。类似其它编程语言的集合，在编程中是经常使用到的
2、map声明
基本语法：
var map变量名 map[keytype]valuetype
(1)key可以是什么类型
go中的map，key可以是很多种类型，比如bool，数字，string，指针，channel，还可以是只包含前面几个类型的接口，结构体，数组
通常为int、string
注意：slice、map还有function不可以，因为这几个没法用==来判断
(2)valuetype可以是什么类型
valuetype的类型和key基本一样
通常为数字(整数，浮点数)，string，map，struct
注意：声明是不会分配内存的，初始化需要make，分配内存后才能赋值和使用
3、map是引用类型，遵守引用类型传递的机制，在一个函数接收map，修改后，会直接修改原来的map
4、map的容量达到后，再想map增加元素，会自动扩容，并不会发生panic，也就是说map能动态增长 键值对(key-value)
```

- 声明定义

map类型的变量默认初始值为nil，需要使用make()函数来分配内存。语法为：

```Plaintext
make(map[KeyType]ValueType, [cap])

其中cap表示map的容量，该参数虽然不是必须的，但是应该在初始化map的时候就为其指定一个合适的容量。
package main

import "fmt"

/*
map的使用方式
(1)方式1
var a map[string]string
a=make(map[string]string,10)
(2)方式2
var a = make(map[string]string)
(3)方式3
var a map[string]string = map[string]string{
   "no4":"武汉",
}
a["no1"]="湖北"
*/
func main() {
   //方式1
   var a map[string]string
   a = make(map[string]string, 10)
   a["name"] = "liu"
   fmt.Println(a)

   //方式2
   b := make(map[string]string)
   b["location"] = "武汉"
   fmt.Println(b)

   //方式3
   var heroes map[string]string = map[string]string{
      "hero": "zhu",
   }
   heroes["name"] = "feng"
   fmt.Println("heroes=", heroes)

   //案例
   /*
      演示一个key-value的value是map的案例
      比如：要存放3个学生信息，每个学生有name和sex信息
      思路：map[string]map[string]string
   */
   studentMap := make(map[string]map[string]string)
   studentMap["stu01"] = make(map[string]string, 3) //这句话不能少
   studentMap["stu01"]["name"] = "哈哈"
   studentMap["stu01"]["sex"] = "男"
   studentMap["stu01"]["address"] = "武汉"

   studentMap["stu02"] = make(map[string]string, 3) //这句话不能少
   studentMap["stu02"]["name"] = "嘿嘿"
   studentMap["stu02"]["sex"] = "女"
   studentMap["stu02"]["address"] = "武汉"
   fmt.Println(studentMap)
   fmt.Println(studentMap["stu02"])
   fmt.Println(studentMap["stu02"]["address"])
}
```

- 遍历

for-range

注意： 遍历map时的元素顺序与添加键值对的顺序无关。

```Go
package main

import "fmt"

//map的遍历使用for-range的结构遍历
//map的长度可以用len()
func main() {
   a := make(map[string]string)
   a["no1"] = "武汉"
   a["no2"] = "湖北"
   for k, v := range a {
      fmt.Printf("k=%v v=%v\n", k, v)
   }

   fmt.Println("a有", len(a), "对key-value") //2

   //使用for-range遍历一个结构比较复杂的map
   studentMap := make(map[string]map[string]string)
   studentMap["stu01"] = make(map[string]string, 3) //这句话不能少
   studentMap["stu01"]["name"] = "哈哈"
   studentMap["stu01"]["sex"] = "男"
   studentMap["stu01"]["address"] = "武汉"

   studentMap["stu02"] = make(map[string]string, 3) //这句话不能少
   studentMap["stu02"]["name"] = "嘿嘿"
   studentMap["stu02"]["sex"] = "女"
   studentMap["stu02"]["address"] = "武汉"
   for k1, v1 := range studentMap {
      fmt.Println("k1=", k1)
      for k2, v2 := range v1 {
         fmt.Printf("\t k2=%v v2=%v\n", k2, v2)
      }
      fmt.Println()
   }
}
```

- 增删改查

增改：map["key"]=value，不存在key，就是增；存在key，就是改

删：delete(map,"key")，删除key

查：value,ok=map["key"]，ok为true，则查到

```Go
package main

import "fmt"

/*
1、map增加和更新
map["key"]=value //如果key还没有，就是增加，如果key存在就是修改
2、map删除
说明：
delete(map,"key")，delete是一个内置函数，如果key存在，就删除该key-value，如果key不存在，不操作，但是也不会报错
细节说明：
(1)如果要删除map的所有key，没有一个专门的方法一次性删除，可以遍历一下key，逐个删除
(2)或者map = make(...)，make一个新的，让原来的成为垃圾，被gc回收
3、map查找
*/
func main() {
   a := make(map[string]string)
   a["no1"] = "武汉"
   a["no2"] = "湖北"

   //删除
   delete(a, "no1")
   delete(a, "no4") //不报错
   fmt.Println(a) // no2:湖北

   //全部删除
   a = make(map[string]string)
   fmt.Println(a) // 空[]

   //map查找
   b := make(map[string]string)
   b["no1"] = "猪猪"
   val, ok := b["no1"]
   fmt.Println(ok) //true
   if ok {
      fmt.Printf("有no1，key值为%v\n", val) // 执行
   } else {
      fmt.Printf("没有no1 key\n")
   }
}
```

- 切片map

```Go
package main

import "fmt"

/*
基本介绍：
切片的数据类型如果是map，则称为slice of map切片，这样使用则map个数就可以动态变化了
*/
func main() {
   //1、声明一个map切片
   var monsters []map[string]string
   monsters = make([]map[string]string, 2) //准备放入两个妖怪
   //2、增加一个妖怪的信息
   if monsters[0] == nil {
      monsters[0] = make(map[string]string, 2)
      monsters[0]["name"] = "牛魔王"
      monsters[0]["age"] = "500"
   }
   fmt.Println(monsters)

   //这里需要使用到切片的append函数，可以动态的增加monster
   //1、先定义个monster信息
   newMonster := map[string]string{
      "name": "火云邪神",
      "age":  "200",
   }
   monsters = append(monsters, newMonster)
   fmt.Println(monsters)
}
```

- map值切片

```Go
package main

import "fmt"

/*
基本介绍：
map的值是切片，值可以动态变化了
*/
func main() {
   var sliceMap = make(map[string][]string, 3)
   fmt.Println(sliceMap)
   fmt.Println("after init")
   key := "中国"
   value, ok := sliceMap[key]
   if !ok {
      value = make([]string, 0, 2)
   }
   value = append(value, "北京", "上海")
   sliceMap[key] = value
   fmt.Println(sliceMap) // 中国:[北京,上海]
}
```

- 排序

```Go
package main

import (
   "fmt"
   "sort"
)

/*
基本介绍：
(1)go中没有一个专门的方法针对map的key进行排序
(2)go中的map默认是无序的，注意也不是按照添加的顺序存放的，每次遍历，得到的输出可能不一样
(3)go中map的排序，是先将key进行排序，然后根据key值遍历输出即可
*/
func main() {
   map1 := make(map[int]int, 10)
   map1[10] = 100
   map1[1] = 13
   map1[4] = 56
   map1[8] = 90
   fmt.Println(map1)

   //如果按照map的key的顺序进行排序输出
   //1、先将map的key放入到切片中
   //2、对切片排序
   //3、遍历切片，然后按照key来输出map的值
   var keys []int
   for k, _ := range map1 {
      keys = append(keys, k)
   }
   //排序
   sort.Ints(keys) //递增排序
   fmt.Println(keys)

   for _, k := range keys {
      fmt.Printf("map1[%v]=%v\n", k, map1[k])
   }
   /* 输出
   map[1:13 4:56 8:90 10:100]
   [1 4 8 10]
   map1[1]=13
   map1[4]=56
   map1[8]=90
   */
}
```

### 结构体

### 接口

### channel

## 数据类型转换

Go语言中只有强制类型转换，没有隐式类型转换。该语法只能在两个类型之间支持相互转换的时候使用

强制类型转换的基本语法如下：

```
T(表达式)
```

### 基本类型相互转换

都使用强制类型转换

只有相同底层类型的变量之间可以进行相互转换，不同底层类型的变量相互转换时会引发编译错误（如bool转int）

```Go
package main

import "fmt"

func main() {
   // 基本用法
   // 被转换的是变量存储的数据，变量本身的数据类型并没有改变。比如a的类型还是int32
   var a int32 = 100
   var b float32 = float32(a)
   var c int8 = int8(a)
   var d int64 = int64(a)
   fmt.Printf("a=%v b=%v c=%v d=%v\n", a, b, c, d)
   
   // 高精度向低精度转换会损失精度
   var e int64 = 999999
   var f int8 = int8(e)
   fmt.Println("f=", f) // 输出f=63
}
```

### 基本类型转换string

- 方式一：`fmt.Sprintf`
- 方式二：strconv包下的函数`strconv.Formatxxx`
- 方式三：strconv包中的函数Itoa

```Go
package main

import (
   "fmt"
   "strconv"
)

func main() {
   var a int = 100
   var b float64 = 5.21
   var c bool = true
   var d byte = 'z'
   var str string

   // 方式一
   str = fmt.Sprintf("%d", a)
   fmt.Printf("str type %T str=%v\n", str, str)

   str = fmt.Sprintf("%f", b)
   fmt.Printf("str type %T str=%v\n", str, str)

   str = fmt.Sprintf("%t", c)
   fmt.Printf("str type %T str=%q\n", str, str)

   str = fmt.Sprintf("%c", d)
   fmt.Printf("str type %T str=%q\n", str, str)

   // 方式二
   str = strconv.FormatInt(int64(a), 10) // 10表示10进制
   fmt.Printf("str type %T str=%q\n", str, str)

   // 说明: 'f'格式  10：表示小数位保留10位 64：表示这个小数是float64
   str = strconv.FormatFloat(b, 'f', 10, 64)
   fmt.Printf("str type %T str=%q\n", str, str)

   str = strconv.FormatBool(c)
   fmt.Printf("str type %T str=%q\n", str, str)

   // 方式三
   var e int64 = 1314
   str = strconv.Itoa(int(e))
   fmt.Printf("str type %T str=%q\n", str, str)
}
```

### string转换基本类型

使用strconv.Parsexxx函数

```Go
package main

import (
   "fmt"
   "strconv"
)

func main() {
   var str string = "1314"
   // 转int
   // 只想获取到value int，不想获取err，所以使用_忽略
   a, _ := strconv.ParseInt(str, 10, 64) // 10是十进制，64返回的是int64
   fmt.Printf("a type %T=%v\n", a, a)

   // 转float
   str = "13.14"
   b, _ := strconv.ParseFloat(str, 64) // 64返回的是float64
   fmt.Printf("b type %T=%v\n", b, b)

   // 转bool
   str = "true"
   c, _ := strconv.ParseBool(str)
   fmt.Printf("c type %T=%v\n", c, c)

   // 当string不能转换为相应的基本数据类型时，会有默认值
   str = "1234"
   d, _ := strconv.ParseBool(str)
   fmt.Printf("d type %T=%v\n", d, d) // 输出： d type bool=false
}
```

## 运算符

用于数据类型之间的运算操作

### 算数运算符

| 运算符 | 描述 |
| ------ | ---- |
| +      | 相加 |
| -      | 相减 |
| *      | 相乘 |
| /      | 相除 |
| %      | 求余 |

 注：++（自增）和--（自减）在Go语言中是单独的语句，并不是运算符。

```Go
package main

import "fmt"

func main() {
   // 加法
   var a int = 5
   var b int = 5
   num := a + b
   fmt.Println("num=", num)

   // 减法
   num = a - b
   fmt.Println("num=", num)

   // 乘法
   num = a * b
   fmt.Println("num=", num)

   // 除法
   // 如果运算的数都是整数，那么除后，去掉小数部分，保留整数部分
   fmt.Println(10/4) // 输出：2
   var c float32 = 10/4
   fmt.Println(c) // 输出：2
   // 希望保留小数部分，则需要有浮点数参与运算
   var d float32 = 10.0 / 4
   fmt.Println(d)

   // 模运算
   // 公式：a%b = a - a / b * b
   fmt.Println("10%3=", 10%3) // 输出 1
   fmt.Println("-10%3=", -10%3) // 输出 -1
   fmt.Println("10%-3=", 10%-3) // 输出 1
   fmt.Println("-10%-3", -10%-3) // 输出 -1

   // ++和--使用
   // 只有后++，后--
   var e int = 10
   e++
   fmt.Println("e=", e) // 输出 11
   e--
   fmt.Println("e=", e) // 输出 10
}
```

### 关系运算符

判断两个变量的大小关系

| 运算符 | 描述                                                         |
| ------ | ------------------------------------------------------------ |
| ==     | 检查两个值是否相等，如果相等返回 True 否则返回 False。       |
| !=     | 检查两个值是否不相等，如果不相等返回 True 否则返回 False。   |
| >      | 检查左边值是否大于右边值，如果是返回 True 否则返回 False。   |
| >=     | 检查左边值是否大于等于右边值，如果是返回 True 否则返回 False。 |
| <      | 检查左边值是否小于右边值，如果是返回 True 否则返回 False。   |
| <=     | 检查左边值是否小于等于右边值，如果是返回 True 否则返回 False。 |

```Go
package main

import "fmt"

func main() {
   var a int = 9
   var b int = 8
   fmt.Println(a == b) // false
   fmt.Println(a != b) // true
   fmt.Println(a > b) // true
   fmt.Println(a >= b) // true
   fmt.Println(a < b) // false
   fmt.Println(a <= b) // false
   flag := a > b
   fmt.Println("flag=", flag) // true
}
```

### 逻辑运算符

用于两个变量或表达式的逻辑关系

| 运算符 | 描述                                                         |
| ------ | ------------------------------------------------------------ |
| &&     | 逻辑 AND 运算符。 如果两边的操作数都是 True，则为 True，否则为 False。 |
| ll     | 逻辑 OR 运算符。 如果两边的操作数有一个 True，则为 True，否则为 False。 |
| !      | 逻辑 NOT 运算符。 如果条件为 True，则为 False，否则为 True。 |

```Go
package main

import "fmt"
func test() bool {
   fmt.Println("test...")
   return true
}
func main() {
   var a int = 27
   // 逻辑与
   if a > 18 && a < 30 {
      fmt.Println("ok1") // 执行
   }

   // 逻辑或
   if a > 18 || a < 30 {
      fmt.Println("ok2") // 执行
   }

   // 逻辑非
   if !(a < 18) {
      fmt.Println("ok3") // 执行
   }

   // 短路与
   // 因为a<18为false，因此后面的test()就不执行
   if a < 18 && test() {
      fmt.Println("短路与") // 不执行
   }
   // 短路或
   // 因为a>18为true，因此后面的test()就不执行
   if a > 18 || test() {
      fmt.Println("短路或") //执行
   }
}
```

### 赋值运算符

将一个变量赋值给另一个变量

| 运算符 | 描述                                           |
| ------ | ---------------------------------------------- |
| =      | 简单的赋值运算符，将一个表达式的值赋给一个左值 |
| +=     | 相加后再赋值                                   |
| -=     | 相减后再赋值                                   |
| *=     | 相乘后再赋值                                   |
| /=     | 相除后再赋值                                   |
| %=     | 求余后再赋值                                   |
| <<=    | 左移后赋值                                     |
| >>=    | 右移后赋值                                     |
| &=     | 按位与后赋值                                   |
| l=     | 按位或后赋值                                   |
| ^=     | 按位异或后赋值                                 |

```Go
package main

import "fmt"

func main() {
   // 赋值
   var a int  = 10

   // 复合赋值，其余复合赋值运算符类似
   var b int = 20
   a += b
   fmt.Println("a=", a) // 30

   // 交换两个数
   // 方式1
   var temp int
   var c int = 1
   var d int = 2
   temp = c
   c = d
   d = temp
   fmt.Println("c=", c, "d=", d) // 输出：c=2,d=1

   //方式2
   c = c+d
   d = c-d
   c = c-d
   fmt.Println("c=", c, "d=", d) // 输出：c=1,d=2

   // 方式3
   c, d = d, c
   fmt.Println("c=", c, "d=", d) // 输出：c=2,d=1
}
```

### 位运算符

二进制：01组成

八进制：0-7，满8进1，以数字0开头表示

十六进制：0-9及A-F，满16进1，以0x或0X开头表示

```Go
package main

import "fmt"

func main() {
        var i int = 5
        //二进制输出，直接输出是十进制
        fmt.Printf("%b\n", i)

        //八进制：0-7，满8进1，以数字0开头表示
        var j int = 011 //011=8+1=9
        fmt.Println("j=", j)

        //0-9及A-F，满16进1，以0x或0X开头表示
        var k int = 0x11 //0x11=16+1=17
        fmt.Println("k=", k)
}
```

位运算符对整数在内存中的二进制位进行操作。

| 运算符 | 描述                                                         |
| ------ | ------------------------------------------------------------ |
| &      | 参与运算的两数各对应的二进位相与。（两位均为1才为1）         |
| l      | 参与运算的两数各对应的二进位相或。（两位有一个为1就为1）     |
| ^      | 参与运算的两数各对应的二进位相异或，当两对应的二进位相异时，结果为1。（两位不一样则为1） |
| <<     | 左移n位就是乘以2的n次方。“a<<b”是把a的各二进位全部左移b位，高位丢弃，低位补0。 |
| >>     | 右移n位就是除以2的n次方。“a>>b”是把a的各二进位全部右移b位。  |

```Go
package main

import "fmt"

func main() {
   var a int = 1 // 0001
   var b int = 3 // 0011
   // 与
   fmt.Println(a&b) // 1
   // 或
   fmt.Println(a|b) // 3
   // 异或
   fmt.Println(a^b) // 2
   //左移
   fmt.Println(a<<b) // 8
   //右移
   fmt.Println(a>>b) // 0


}
```

### 其他

- go没有三元运算符

```Go
package main

import "fmt"

func main() {
   //传统的三元运算
   //n=i>j?i:j
   //在golang中是没有这个传统三元运算的
   var n int
   var i int = 10
   var j int = 12

   if i > j {
      n = i
   } else {
      n = j
   }
   fmt.Println("n=", n)
}
```

- 变量输入

```Go
package main

import "fmt"

func main() {
   var name string
   var age byte
   var sal float32
   var isPass bool
   // 方式1 fmt.Scanln
   // 当程序执行到fmt.Scanln(&name)，程序会停止在这里，等待用户输入，并回车
   fmt.Scanln(&name)
   fmt.Scanln(&age)
   fmt.Scanln(&sal)
   fmt.Scanln(&isPass)
   fmt.Printf("名字是%v\n 年龄是%v\n 薪水是%v\n 是否通过考试%v\n", name, age, sal, isPass)

   // 方式2 fmt.Scanf，可以按指定的格式输入
   fmt.Println("请输入你的姓名，年龄，薪水，是否通过考试，使用空格隔开")
   fmt.Scanf("%s %d %f %t", &name, &age, &sal, &isPass)
   fmt.Printf("名字是%v\n 年龄是%v\n 薪水是%v\n 是否通过考试%v\n", name, age, sal, isPass)
}
```

## 流程控制

### 条件语句if

条件语句需要开发者通过指定一个或多个条件，并通过测试条件是否为 true 来决定是否执行指定语句，并在条件为 false 的情况在执行另外的语句。

- 单分支条件语句

```Go
package main

import "fmt"

func main() {
   var a int = 18
   // 单分支
   if a > 18 {
      fmt.Println("a不大于18")
   }
   // 在go中，支持在if中直接定义一个变量
   if b := 20; b > 18 {
      fmt.Println("b大于18")
   }
}
```

- 双分支条件语句

```Go
package main

import "fmt"

func main() {
   var a int = 20
   //else的位置只能这样，不能换行
   if a > 18 {
      fmt.Println("大于18...")
   } else {
      fmt.Println("不大于18")
   }
}
```

- 多分支条件语句

```Go
package main

import "fmt"

func main() {
   var a int = 20
   //多分支判断
   if a == 100 {
      fmt.Println("哈哈")
   } else if score > 80 && score == 99 {
      fmt.Println("呵呵")
   } else if score >= 60 && score <= 80 {
      fmt.Println("嘿嘿")
   } else {
      fmt.Println("嗯嗯")
   }
}
```

- 嵌套条件语句

```Go
package main

import "fmt"

func main() {
   var a int = 5

   if a <= 8 {
      var b int = 10
      if b == 10 {
         fmt.Println("哈哈")
      } else {
         fmt.Println("嗯嗯")
      }
   } else {
      fmt.Println("嘿嘿")
   }
}
```

### 条件语句switch

switch 语句用于基于不同条件执行不同动作，每一个 case 分支都是唯一的，从上直下逐一测试，直到匹配为止。特点：switch 分支表达式可以是任意类型，不限于常量。可省略 break，默认自动终止

细节：

1、switch分支不需要break，匹配到执行代码块，执行完退出switch

2、case后面可以有多个表达式，用逗号隔开

3、后面接的表达式可以是常量，变量，带返回值的函数等

4、case后的各个表达式的值的数据类型要与switch后的表达式的数据类型一致

5、case后面表达式如果是常量值，则要求不能重复

6、default语句不是必须的

7、switch后也可以不带表达式，类似if---else分支来使用

8、case中可以对范围进行判断

9、switch后也可以直接声明/定义一个变量，分号结束，不推荐

10、switch穿透 - fallthrough，如果在case语句块后增加fallthrough，则会继续执行下一个case，也叫switch穿透

11、Type Switch：switch语句还可以被用于type-switch来判断某个interface变量中实际指向的变量类型

```Go
package main

import "fmt"

func main() {
   // 基本用法
   var age int = 10
   switch {
      case age == 10:
         fmt.Println("age==10")
      case age == 20:
         fmt.Println("age==20")
      default:
         fmt.Println("没有匹配到")
   }

   //8、case中可以对范围进行判断
   var score int = 90
   switch {
      case score > 90:
         fmt.Println("成绩优秀")
      case score >= 70 && score <= 90:
         fmt.Println("成绩优良")
      case score >= 60 && score < 70:
         fmt.Println("成绩及格")
      default:
         fmt.Println("不及格")
   }

   //9、switch后也可以直接声明/定义一个变量，分号结束，不推荐
   switch grade := 90; {
      case grade > 90:
         fmt.Println("成绩优秀")
      case grade >= 70 && grade <= 90:
         fmt.Println("成绩优良")
      case grade >= 60 && grade < 70:
         fmt.Println("成绩及格")
      default:
         fmt.Println("不及格")
   }

   //10、switch穿透 - fallthrough，如果在case语句块后增加fallthrough，则会继续执行下一个case，也叫switch穿透
   var num int = 10
      switch num {
      case 10:
         fmt.Println("ok1") // 执行
         fallthrough //默认只能穿透一层
      case 20:
         fmt.Println("ok2") // 执行
      case 30:
         fmt.Println("ok3")
      default:
         fmt.Println("没有匹配到")

   }
   //11、Type Switch：switch语句还可以被用于type-switch来判断某个interface变量中实际指向的变量类型
   var x interface{}
   var y = 10.0
   x = y
   switch i := x.(type) {
      case nil:
         fmt.Printf("x的类型%T\n", i)
      case int:
         fmt.Println("x是int型")
      case float64:
         fmt.Println("x是float64型")
      case func(int) float64:
         fmt.Println("x是func(int)型")
      case bool, string:
         fmt.Println("x是bool或string型")
      default:
         fmt.Printf("未知型")
   }
}
```

### 条件语句select

### 循环语句for

for循环是一个循环控制结构，可以执行指定次数的循环。

语法：

Go语言的For循环有3种形式，只有其中的一种使用分号。

```Plain
三种形式：
for init; condition; post { }
for condition { }
for { }

init： 一般为赋值表达式，给控制变量赋初值；
condition： 关系表达式或逻辑表达式，循环控制条件；
post： 一般为赋值表达式，给控制变量增量或减量。
for语句执行过程如下：
①先对表达式 init 赋初值；
②判别赋值表达式 init 是否满足给定 condition 条件，若其值为真，满足循环条件，则执行循环体内语句，然后执行 post，进入第二次循环，再判别 condition；否则判断 condition 的值为假，不满足条件，就终止for循环，执行循环体外语句。
package main

import "fmt"

func main() {
   // 第一种形式
   for i := 0; i < 10 ; i++ {
      fmt.Println(i)
   }

   // 第二种形式
   // 类似于while循环，go中没有while和do-while
   var i int = 0
   for i < 10 {
      fmt.Println(i)
      i++
   }

   // 第三种形式
   // 死循环
   for true {
      fmt.Println("死循环")
      break
   }

   // 循环嵌套
   for i := 0; i < 5 ; i++ {
      for j := 0; j < 5; j++ {
         fmt.Println("i=", i, "j=", j)
      }
   }
}
```

### 循环语句range

Golang range类似迭代器操作，返回 (索引, 值) 或 (键, 值)。

for 循环的 range 格式可以对 slice、map、数组、字符串等进行迭代循环。格式如下：

```Go
for key, value := range oldMap {
    newMap[key] = value
}
package main

func main() {
   s := "abc"
   // 忽略 2nd value，支持 string/array/slice/map。
   for i := range s {
      println(s[i])
   }
   // 忽略 index。
   for _, c := range s {
      println(c)
   }
   // 忽略全部返回值，仅迭代。
   for range s {

   }

   m := map[string]int{"a": 1, "b": 2}
   // 返回 (key, value)。
   for k, v := range m {
      println(k, v)
   }
}
```

### 循环控制语句goto、break、continue、return

循环控制语句可以控制循环体内语句的执行过程。

- goto 语句：通过`标签`进行代码间的无条件跳转，同时 goto 语句在快速跳出循环、避免重复退出上也有一定的帮助，使用 goto 语句能简化一些代码的实现过程。
- break 语句：可以结束 for、switch 和 select 的代码块，另外 break 语句还可以在语句后面添加`标签`，表示退出某个标签对应的代码块，`标签`要求必须定义在对应的 `for`、`switch` 和 `select `的代码块上。
- continue 语句：可以结束当前循环，开始下一次的循环迭代过程，仅限在 for 循环内使用，在 continue 语句后添加`标签`时，表示开始`标签对应的循环`
- return语句：结束当前函数

```Go
package main

import "fmt"

func main() {
   var count int = 5;
   for i := 0; i < 10; i++ {
      // i等于count时，使用break退出该循环
      if i == count {
         fmt.Println("退出for循环")
         break
      }
   }

   // break语句出现在多层嵌套的语句块中时，可以通过标签指明要终止的是哪一层语句块
   // break默认会跳出最近的for循环
   // break后面可以指定标签，跳出标签对应的for循环
label2:
   for i := 0; i < 4; i++ {
      // label1: //设置一个标签
      for j := 0; j < 10; j++ {
         if j == 2 { // j==2的时，跳出标签label2指示的循环
            break label2
         }
         fmt.Println("j=", j)
      }
   }

   // continue使用
   for i := 1; i <= 10; i++ {
      // i为偶数时直接跳过，进入下一次循环
      if i % 2 == 0{
         continue
      }
      fmt.Println("奇数是", i)
   }

   // goto和return
   goto label3
   fmt.Println("ok1") // 不执行
label3:
   fmt.Println("ok3") // 执行

   //return使用在方法或者函数中，表示跳出所在方法或函数
   //如果return是在普通的函数，则表示跳出该函数，即不再执行函数中return后面代码，也可以理解成终止函数
   //如果return是在main函数，表示终止main函数，也就是说终止程序
   return
   fmt.Println("re1") // 不执行
}
```

## 函数

特点：

```Plaintext
无需声明原型。
支持不定变参。
支持多返回值。
支持命名返回参数。
支持匿名函数和闭包。
函数也是一种类型，一个函数可以赋值给变量。
不支持 嵌套 (nested) 一个包不能有两个名字一样的函数。
不支持 重载 (overload)
不支持 默认参数 (default parameter)。
当两个或多个连续的函数命名参数是同一类型，则除了最后一个类型之外，其他都可以省略
使用关键字 func 定义函数，左大括号依旧不能另起一行。
```

### 函数定义和使用

语法：

```Go
func function_name( [parameter list] ) [return_types] {
   函数体
}

说明：
    func：函数由 func 开始声明
    function_name：函数名称，函数名和参数列表一起构成了函数签名。
    parameter list：参数列表，参数就像一个占位符，当函数被调用时，你可以将值传递给参数，这个值被称为实际参数。参数列表指定的是参数类型、顺序、及参数个数。参数是可选的，也就是说函数也可以不包含参数。
    return_types：返回类型，函数返回一列值。return_types 是该列值的数据类型。有些功能不需要返回值，这种情况下 return_types 不是必须的。
    函数体：函数定义的代码集合。
package main

import "fmt"

func test(a, b int) (int,int) {
   fmt.Println(a, b)
   return a, b
}
func main() {
   test(1,2)

   // 函数也可以作为一种数据类型
   var swap func(a , b int) (int, int)
   swap = func(a, b int) (int, int) {
      return b, a
   }
   fmt.Println(swap(10,20))
}
```

### 函数参数和返回值

- 形参和实参

形参：函数定义时指出，函数定义时有参数，该变量可称为函数的形参。形参是定义在函数体内的局部变量

实参：当调用函数，传递过来的变量就是函数的实参

- 函数参数传递方式

函数可以通过两种方式来传递参数：值传递和引用传递

值传递：指在调用函数时将实际参数复制一份传递到函数中，这样在函数中如果对参数进行修改，将不会影响到实际参数。

引用传递：是指在调用函数时将实际参数的地址传递到函数中，那么在函数中对参数所进行的修改，将影响到实际参数。

在默认情况下，Go 语言使用的是值传递，即在调用过程中不会影响到实际参数。

注意1：无论是值传递，还是引用传递，传递给函数的都是变量的副本，不过，值传递是值的拷贝。引用传递是地址的拷贝，一般来说，地址拷贝更为高效。而值拷贝取决于拷贝的对象大小，对象越大，则性能越低。

注意2：map、slice、chan、指针、interface默认以引用的方式传递。

值类型：基本数据类型 int系列、float系列、bool、string、数组和结构体struct

引用类型：指针、slice切片、map、管道chan、interface等都是引用类型

- 不定参数

不定参数传值就是函数的参数不是固定的，后面的类型是固定的。（可变参数）

Golang 可变参数本质上就是 slice。只能有一个，且必须是最后一个。

在参数赋值时可以不用一个一个的赋值，可以直接传递一个数组或者切片，特别注意的是在参数后加上“…”即可。

任意类型的不定参数： 就是函数的参数和每个参数的类型都不是固定的。

用interface{}传递任意类型数据是Go语言的惯例用法，而且interface{}是类型安全的。

```Go
package main

import "fmt"

func test(a string, b ... int) {
   fmt.Println(b[0]) // 1
   fmt.Println(a, b)
   for _, v := range b {
      fmt.Println(v)
   }
}
func test2(a interface{}){
   fmt.Println(a)
}
func main() {
   test("aaa", 1, 2)

   // 使用 slice 对象做变参时，必须展开。（slice...）
   s := []int{1, 2, 3}
   test("bbb", s...)    // slice... 展开slice

   test2(5.21)
}
```

- 支持命名返回参数

```Go
package main

import "fmt"

/*
为了简化数据类型定义，Go支持自定义数据类型
基本语法：type 自定义数据类型名 数据类型
*/
type myFunType func(int, int) (int, int)

func test(a, b int) (sum int){
   sum = a + b
   return  //因为已经给返回值命名了，所以按照返回值列表的顺序进行返回，不用再指定
}

func main() {
   fmt.Println(test(1,2))

   var swap myFunType
   swap = func(a int, b int) (int, int) {
      return b, a
   }
   fmt.Println(swap(10,20))
}
```

### init函数

每一个源文件都可以包含一个init函数，该函数会在main函数执行前，被Go运行框架调用，也就是说init会在main函数前调用

执行的流程全局变量定义->init函数->main函数

```Go
package main

import "fmt"

//每一个源文件都可以包含一个init函数，该函数会在main函数执行前，被Go运行框架调用，也就是说init会在main函数前调用

//1如果一个文件同时包含全局变量定义，init函数和main函数，则执行的流程全局变量定义->init函数->main函数
var age = test()

//为了看到全局变量是先被初始化的，我们这里先写函数
func test() int {
   fmt.Println("test()")
   return 90
}

//2init函数通常可以在init函数中完成初始化工作
//3main.go和utils.go都含有变量定义、init函数时，执行的流程是先执行调用的包里面的变量定义和init函数
func init() {
   fmt.Println("init...")
}
func main() {
   fmt.Println("main...age=", age)
}
```

### 匿名函数

匿名函数由一个不带函数名的函数声明和函数体组成。匿名函数的优越性在于可以直接使用函数内的变量，不必申明。

如果某个函数只是希望使用一次，可以考虑使用匿名函数，匿名函数也可以实现多次调用

```Go
package main

import "fmt"

func main() {
   res := func(a int) int {
      fmt.Println(a, "匿名函数")
      return 2
   }(2)
   fmt.Println(res) // 2

   // 可以对匿名函数命名，然后后续进行使用
   swap := func(a, b int) (int,int) {
      return b, a
   }
   fmt.Println(swap(10,20)) // 20 10
}
```

### 闭包

闭包是由函数及其相关引用环境组合而成的实体(即：闭包=函数+引用环境)。

“官方”的解释是：所谓“闭包”，指的是一个拥有许多变量和绑定了这些变量的环境的表达式（通常是一个函数），因而这些变量也是该表达式的一部分。

闭包复制的是原对象指针，故重复调用闭包可以改变闭包中的变量

- 基本用法

```Go
package main

import (
   "fmt"
)

func a() func() int {
   i := 0
   b := func() int {
      i++
      fmt.Println(i)
      return i
   }
   return b
}

func main() {
   // 此时c引用了一个环境，此时环境里的变量具有持久性
   c := a()
   c()
   c()
   c()

   a() //不会输出i
   // 输出 1 2 3
}
```

- 外部引用函数参数局部变量

```Go
package main

import "fmt"

// 外部引用函数参数局部变量
func add(base int) func(int) int {
   return func(i int) int {
      base += i
      return base
   }
}

func main() {
   // 此时base会以10进行加
   tmp1 := add(10)
   fmt.Println(tmp1(1), tmp1(2)) // 11 13
   // 此时tmp1和tmp2不是一个实体了，引用的不用的环境
   // 此时base会以100进行加
   tmp2 := add(100)
   fmt.Println(tmp2(1), tmp2(2)) // 101 103
}
```

- 返回2个闭包

```Go
package main

import "fmt"

// 返回2个函数类型的返回值
func test01(base int) (func(int) int, func(int) int) {
   // 定义2个函数，并返回
   // 相加
   add := func(i int) int {
      base += i
      return base
   }
   // 相减
   sub := func(i int) int {
      base -= i
      return base
   }
   // 返回
   return add, sub
}

func main() {
   // 引用的环境一直没有改变
   f1, f2 := test01(10)
   // base一直是没有消
   fmt.Println(f1(1), f2(2)) // 11 9
   // 此时base是9
   fmt.Println(f1(3), f2(4)) // 12 8
}
```

### 递归

递归，就是在运行的过程中调用自己。 一个函数调用自己，就叫做递归函数。

构成递归需具备的条件：

```Plaintext
1.子问题须与原始问题为同样的事，且更为简单。
2.不能无限制地调用本身，须有个出口，化简为非递归状况处理。
```

斐波拉契数列

```Go
package main

import "fmt"

func fibonaci(i int) int {
   if i == 0 {
      return 0
   }
   if i == 1 {
      return 1
   }
   return fibonaci(i-1) + fibonaci(i-2)
}

func main() {
   var i int
   for i = 0; i < 10; i++ {
      fmt.Printf("%d\n", fibonaci(i))
   }
}
```

### 延迟调用defer

`defer`是go语言中，一个特殊的关键字，用于`延迟调用`。

延迟调用：让函数或方法（跟在defer后的函数，我们一般称之为延迟函数）在当前函数执行完毕后但在`return`或者`panic之前`执行。

特点：

```Plain
1、当执行defer时，暂时不执行，会将defer后面的语句压入到独立的栈(defer栈)
当函数执行完毕后，再从defer栈，按照先进后出的方式出栈，执行
2、defer语句中的变量，在defer声明时就决定了。
```

用途：资源释放

```Plain
1. 关闭文件句柄
2. 锁资源释放
3. 数据库连接释放
```

与闭包使用的问题：

闭包有一个独立的环境，但是此时的闭包都同时引用的i，即使是不同的环境，i的改变，都会引起不同闭包的改变，最后循环结束，i为4，所以此时5个闭包输出都是4

```Go
package main

import "fmt"

func main() {
   var whatever [5]struct{}
   for i := range whatever {
      // 此时5个闭包都引用的同一个i，故循环结束后i为4
      defer func(){
         fmt.Println(i)
      }()
   }
   // 输出： 4 4 4 4 4
}
```

解决：将i复制一份，再传给闭包

```Go
package main

import "fmt"

func main() {
   var whatever [5]struct{}
   for i := range whatever {
      temp := i
      defer func(){
         fmt.Println(temp)
      }()
   }
   // 输出： 4 3 2 1 0
}
```

# 结构体

# 接口

# 并发

# 错误

# defer和time

# IO

# 网络编程

# 包

# Context

# 测试