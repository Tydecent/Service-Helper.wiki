# `utils.cpp/.h` 设计文档

`utils.cpp/.h` 是Service Helper项目的工具模块，主要包含了一些辅助函数。

## 函数设计
### `bool is_root()`
**用途：** 判断当前用户是否为root用户（由于权限问题，只有root用户才能创建服务）。

**参数：** 无。

**返回值：** `bool` `true`表示当前用户为root用户，`false`表示当前用户不是root用户。

**实现：** 调用`getuid()`函数获取当前用户的用户ID，如果用户ID为0，则表示当前用户为root用户，否则不是。

### `std::string Inquire_once(std::string question)`
**用途：** 询问一次信息。

**参数：**
- `std::string question`：需要询问的信息。

**返回值：** `std::string` 用户输入的字符串。

**实现：** 调用`std::cin`获取用户输入，并返回。

### `std::vector<std::string> Inquire()`
**用途：** 将`Inquire_once()串联，询问信息。

**参数：** 无。

**返回值：** `std::vector<std::string>` 包含三个元素的`std::vector`，分别为可执行文件位置、服务名称、服务描述。

**实现：** 调用`Inquire_once()`函数三次，分别询问可执行文件位置、服务名称、服务描述，并将结果组成`std::vector`返回。

### `bool write_file(std::string content, std::string path)`
**用途：** 写入文件。

**参数：**
- `std::string content`：待写入的文件内容。
- `std::string path`：文件路径。

**返回值：** `bool` `true`表示写入成功，`false`表示写入失败。

**实现：** 调用`std::ofstream`写入文件，并返回写入结果。

### `int system_call(std::string command)`
**用途：** 执行系统命令。

**参数：**
- `std::string command`：需要执行的系统命令。

**返回值：** `int` 系统命令的返回值。

**实现：** 调用`std::system()`函数执行系统命令，并返回执行结果。

### `bool add_executable_to_path(std::string exec_path)`
**用途：** 为用户指定的运行程序添加可执行权限。

**参数：**
- `std::string exec_path`：用户指定的运行程序路径。

**返回值：** `bool` `true`表示添加成功，`false`表示添加失败。

**实现：** 使用`system_call()`调用`chmod`命令为用户指定的运行程序添加可执行权限，并返回执行结果。

### `bool check_shebang(std::string exec_path)`
**用途：** 检查文件是否有shebang。

**参数：**
- `std::string exec_path`：用户指定的运行程序路径。

**返回值：** `bool` `true`表示存在shebang，`false`表示不存在shebang。

**实现：** 通过检查文件前2字符是否为`#!`来判断。
