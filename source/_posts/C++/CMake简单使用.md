---
title: CMake
date: 2024-08-09 23:39:07
desc: CMake
katex: true
locate: 武汉
leftend: 好好学习
rightend: 天天向上
rightbtn: hello
rightbtnlink: https://familycode.gitee.io
recommend: true
tags: 构建工具
categories: 构建工具
cover: /img/CMake/CMake.jpg #https://s1.imagehub.cc/images/2024/04/15/20f14bf26a642f346575be86a56dc8ac.jpeg #/img/C++八股文/c++.jpg
---
# CMake是什么

​	CMake是Cross Platform Make的缩写，CMake是一个跨平台的安装（编译）工具，可以用简单的语句来描述所有平台的安装(编译过程)。他并不能直接生成最终的应用程序，而是产生标准的建构档。CMake使用更高级的工程组织工具，可以避免直接编写底层的makefile文件，使得工程构建和编译变得更加方便快捷。

  CMake是通过CMakeLists.txt文件进行工程构建的，只需要编写CMakeLists.txt文件，对编译构成进行配置。同时一个路径下只能有一个CMakeLists.txt文件，因为CMake工具在进行工程构建的过程中，会自动在执行路径中进行CMakeLists.txt文件的查找。

​	下载链接https://cmake.org/download/

# 怎么做

在目录下编写CMakeLists.txt，根据CMake语法对源码进行编排依赖，生成Makefile，编译生成可执行文件

# 基本语法

## cmake_minimum_required

作用：设置所需cmake的最低版本

语法：

```cmake
cmake_minimum_required(VERSION <min>[...<max>] [FATAL_ERROR])

cmake_minimum_required(VERSION 3.1)
```

## project

作用：用于指定cmake工程的名称，实际上，还可以指定cmake工程的版本号（`VERSION`关键字）、简短的描述（`DESCRIPTION`关键字）、主页URL（`HOMEPAGE_URL`关键字）和编译工程使用的语言（`LANGUAGES`关键字）

语法：

```cmake
project(<PROJECT-NAME>
              [VERSION <major>[.<minor>[.<patch>[.<tweak>]]]]
              [DESCRIPTION <project-description-string>]
              [HOMEPAGE_URL <url-string>]
              [LANGUAGES <language-name>...])
              
project (mytest VERSION 1.2.3.4 LANGUAGES “CXX”)
```

## aux_source_directory

作用：收集指定路径下所有源文件的文件名，并将这些文件名存储在指定的变量中。配合add_executable使用

语法：

```cmake
aux_source_directory(<dir> <variable>)

aux_source_directory(. SOURCES)
add_executable(main ${SOURCES})
```

## file

作用：用于对文件和目录进行操作，可以满足各种不同的需求，这里只记录与aux_source_directory类似的功能，其余的功能查看官网内容

语法：

```cmake
file(GLOB/GLOB_RECURSE 变量名 要搜索的文件路径或文件类型)
GLOB和GLOB_RECURSE来查找符合指定模式的文件和目录；GLOB选项值匹配当前目录下的文件或目录，而GLOB_RECURSE选项则递归查找所有子目录中的文件和目录。
第二个参数是将搜索的结果赋值给变量
第三个参数是指定文件路径或文件后缀类型

file(GLOB SOURCES ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp)
add_executable(main SOURCES)
```



## add_executable

作用：用于创建可执行文件目标的命令。它指定了可执行文件的名称及其所需的源文件

语法：

```cmake
add_executable(<name> [WIN32] [MACOSX_BUNDLE]
                  [EXCLUDE_FROM_ALL]
                  [source1] [source2 ...])

add_executable(main main.cpp test.cpp)
```

## aux_source_directory

作用：查找在某个路径下的所有源文件，避免add_executable添加很多源文件

语法：

```cmake
aux_source_directory(<dir> <variable>)

# 查找当前目录下的所有源文件，并将名称保存到变量SOURCES中
aux_source_directory(. SOURCES)
add_executable(main ${SOURCES})
```

## add_compile_options

作用：用于为整个项目的所有源文件添加编译选项。这些编译选项将应用于所有源文件，无论它们是否属于同一个目标（如库或可执行文件）

语法：

```cmake
add_compile_options(<options>...)

# 生成调试信息
add_compile_options(-g)
# 设置C++标准
add_compile_options(-std=c++17)
```

## include_directories

作用：用于向编译器添加头文件搜索路径。当你的项目中包含的头文件不在编译器默认搜索的路径中时，你就需要使用这个命令来指明额外的头文件位置

语法：

```cmake
include_directories([AFTER|BEFORE] [SYSTEM] dir1 [dir2 ...])
AFTER 或 BEFORE：可选参数，用来指定添加的路径应该放在其他已包括路径的前面还是后面。如果不指定，默认是 AFTER。
SYSTEM：可选参数，标记添加的路径为系统包含路径，这主要影响警告的处理方式。通常，编译器不会对系统头文件中的警告进行报告。
dir1 [dir2 ...]：要添加的头文件搜索路径列表。

# ${PROJECT_SOURCE_DIR}/include会被添加到其他已包含路径的前面，并且被标记为系统路径
include_directories(BEFORE SYSTEM ${PROJECT_SOURCE_DIR}/include)
```

## target_include_directories 

作用：用于向特定目标（如可执行文件或库）添加包含目录，以便编译器能够找到特定目标所需的头文件。提供更好的依赖管理和封装性。

语法：

```cmake
target_include_directories([AFTER|BEFORE] [SYSTEM] dir1 [dir2 ...])
target_name：目标名称，可以是通过 add_executable 或 add_library 定义的可执行文件或库的名称。
SYSTEM：可选参数，用于将指定的目录标记为系统包含目录，避免编译器产生警告。
BEFORE：可选参数，将指定的目录添加到已有的包含目录前面。
directory1, directory2, …：要添加到目标的包含目录列表。这些可以是绝对路径或相对于CMakeLists.txt 文件的相对路径。


add_executable(main main.cpp test.cpp)
target_include_directories(main ${PROJECT_SOURCE_DIR}/include)
```

## add_library 

作用：用于向项目添加一个库文件，并定义其类型（静态库或共享库）。这个命令是管理库文件的主要方法之一，用于指定源文件、依赖项和其他相关设置。

语法：

```cmake
add_library(target_name [STATIC | SHARED | MODULE] [EXCLUDE_FROM_ALL] source1[source2 ...])
target_name: 库文件的名称，通常是不带扩展名的名字，如 my_library。
[STATIC | SHARED | MODULE]: 指定库文件的类型，可选参数。默认为 STATIC 静态库。
STATIC: 静态库，会被链接到其他目标的可执行文件中。
SHARED: 共享库（动态库），在运行时动态加载到内存中。
MODULE: 在某些平台上的插件库类型。
[EXCLUDE_FROM_ALL]: 可选参数，如果设置，则将该库文件排除在 make all 或 build 目标之外。
source1, source2, …: 库文件的源文件列表，可以是源文件的路径或变量。

# 生成静态库
add_library(my_lib STATIC library.cpp test.cpp)

# 生成动态库
add_library(my_lib SHARED library.cpp test.cpp)
# 设置动态库的版本号，VERSION 表示库的版本，SOVERSION 表示库的主版本号。
set_target_properties(my_lib PROPERTIES VERSION 1.2.3 SOVERSION 1)

```

## **target_link_directories** 

作用：用于在构建目标时链接库文件，配合target_link_libary

语法：

```cmake
target_link_directories(<target> [BEFORE]
  <INTERFACE|PUBLIC|PRIVATE> [items1...]
  [<INTERFACE|PUBLIC|PRIVATE> [items2...] ...])

# 生成动态库
add_library(my_lib SHARED library.cpp)
add_executable(main main.cpp test.cpp)
target_link_directories(main ${CMAKE_CURRENT_SOURCE_DIR}/build/lib)
target_link_libraries(main my_lib)
```

## target_link_libraries

作用：用于将目标与所需的库进行链接。它用于指定一个目标（例如可执行文件或库）需要依赖的其他库，以便在构建过程中正确地链接这些库

语法：

```cmake
target_link_libraries(<target> 
<PRIVATE | PUBLIC| INTERFACE> <item> ...
[<PRIVATE | PUBLIC| INTERFACE> <item> ...])
```

在这个命令中，可以使用PUBLIC、PRIVATE和INTERFACE这三个作用域关键字来指定链接的依赖项和链接接口

1. PUBLIC表示将指定的库或目标链接到目标，并将其作为链接接口的一部分。这意味着当其他目标链接到当前目标时，也会自动链接这些PUBLIC作用域的依赖项。**这样的依赖项将被传递给依赖于当前目标的其他目标**。
2. PRIVATE表示将指定的库或目标链接到目标，但不将其作为链接接口的一部分。这意味着这些PRIVATE作用域的依赖项只会影响当前目标，而**不会传递给依赖于当前目标的其他目标**。
3. INTERFACE表示将指定的库链接到链接接口，而不进行实际的链接操作。这意味着这些INTERFACE作用域的依赖项**不会对当前目标产生影响，但会被传递给依赖于当前目标的其他目标**。这通常用于定义一组接口，以满足其他目标的特定要求。

```cmake
add_library(my_lib SHARED library.cpp)
add_executable(main main.cpp test.cpp)
target_link_directories(main ${CMAKE_CURRENT_SOURCE_DIR}/build/lib)
target_link_libraries(main PRIVATE my_lib)
```

## add_subdirectory

作用：用于向当前项目添加一个子目录，并且使得 CMake 在构建过程中进入该子目录继续处理其中的 CMakeLists.txt 文件。这个命令通常用于管理项目中的多个模块或子项目。

语法：

```cmake
add_subdirectory(source_dir [binary_dir] [EXCLUDE_FROM_ALL])
source_dir: 指定要添加的子目录的路径。
binary_dir: 指定要生成的二进制文件的路径。如果未指定，将使用默认的二进制文件目录（即在构建目录下的 source_dir 子目录）。
EXCLUDE_FROM_ALL: 可选参数，如果设置，则将该子目录排除在 make all 或 build 目标之外。

add_subdirectory(src)
```

# 案例

具体案例看如下链接

https://gitee.com/familycode/cmake-example
