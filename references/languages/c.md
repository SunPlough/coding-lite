# C：BoringSSL 接口与资源管理

[BoringSSL 风格指南](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/STYLE.md) · [构建要求](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/BUILDING.md)。以下是 C 源码和 C 兼容接口的要点，不是所有 C 项目的通则。维护其他库时，保留它的 ABI、分配器和返回值约定。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 声明与长度

- 变量在首次使用处附近声明。用 `goto err` 集中清理时，确保每条失败路径上的资源都已初始化，或处于可以安全清理的空状态。
- 指针写作 `uint8_t *data`；注释用 `//`；分支和循环即使只有一条语句也加大括号。新增一组取值连续的常量时优先用枚举；扩展既有宏组时沿用 `#define`。
- 字节用 `uint8_t`，协议字段按位宽选整数，长度与容量用 `size_t`。检查中间运算是否溢出；若为节省结构体空间而缩窄长度字段，写入前先检查范围。除非平台接口要求，不用 `ssize_t` 兼作长度和错误码。

### 从签名读出调用约定

```c
OPENSSL_EXPORT int CBS_get_u16(CBS *cbs, uint16_t *out);
```

这里 `cbs` 是上下文，`out` 接收结果；返回 `1` 表示成功，`0` 表示失败，读到的整数不是状态码。

- 新接口按**上下文、输出、输入**排列；兼容旧签名时不调序。输出参数用 `out` 或 `out_`；单字节元素的数量用 `_len`，其他元素的个数用 `num_`。
- 公开函数用 `MODULE_function_name`；类型名用 `TYPE_NAME`，结构体标签用 `struct type_name_st`，枚举标签用 `enum name_t`。超过两种状态时定义枚举；只有一个对象指针结果时，可直接返回指针，以 `NULL` 表示失败。
- 库负责分配时成对提供 `TYPE_NAME_new` / `TYPE_NAME_free`，后者接受 `NULL`；调用方提供存储时用 `TYPE_NAME_init` / `TYPE_NAME_cleanup`。头文件注释须写清谁释放对象，以及数据必须存活多久。

### 库内约定

- `libcrypto`、`libssl` 用 `OPENSSL_malloc` / `OPENSSL_free`，检查分配失败；该释放函数会先覆盖内存。零长度缓冲区的指针可能为 `NULL` 时，按库约定使用 `OPENSSL_memcpy`、`OPENSSL_memcmp` 等封装。
- 调试断言用 `assert`；发布版也必须执行的内部检查用 `BSSL_CHECK`。不要用调试断言替代可能失败的接口检查。
- 公开头文件如 `include/openssl/evp.h`，保护宏为 `OPENSSL_HEADER_EVP_H`。公开符号在头文件说明，首句以符号名开头；内部接口写在 `internal.h`，静态函数写在定义处。平台差异尽量留在源码中，避免每个下游构建系统重复同一逻辑。

## 规则详解

### 指针和长度要一起读

`const uint8_t *in, size_t in_len` 接收的是字节缓冲区；`const uint32_t *points, size_t num_points` 接收的是若干个 32 位元素。两个长度都可以是 `size_t`，但单位不同。审查复制或分配时，检查乘以元素大小后是否仍能表示，不能只检查最终赋给字段时的范围。内部 C++ 函数可以用 `bssl::Span` 把指针与范围绑在一起；对外的 C 头文件不能因此改成 C++ 接口。参见[整数](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/STYLE.md?plain=1#L118)、[命名与长度单位](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/STYLE.md?plain=1#L141)。

### 状态、断言和兼容性不可混用

处理可能失败的分配时，先检查返回指针，再使用内存；不要用 `assert(ptr)` 代替失败路径。`OPENSSL_malloc` 和 `OPENSSL_free` 是库内配套的分配接口，这不等于禁止其他 C 标准库函数。缓冲区可能以空指针表示零长度时，库内可用 `OPENSSL_memchr`、`OPENSSL_memcmp`、`OPENSSL_memcpy`、`OPENSSL_memmove`、`OPENSSL_memset`；它们约定的是零长度情形，不是说非零长度也能传空指针。

新接口把整数结果放在输出参数里，调用者看状态决定能否读取结果。维护旧接口时先读文档：某些历史函数成功返回长度、出错返回 `-1`，用 `if (!result)` 检错会漏掉这个错误。不要悄悄更改已发布的返回约定；把反常行为写在头文件，设计替代接口时再按新约定。模块原有的命名可以保留，但不能以“周围都是这样写”为由在新接口里继续混用整数和状态。参见[返回值](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/STYLE.md?plain=1#L192)、[文档](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/STYLE.md?plain=1#L224)。

### 头文件和下游构建

公开头文件的保护宏来自公开路径；`crypto/ec/internal.h` 对应的内部宏则是 `OPENSSL_HEADER_CRYPTO_EC_INTERNAL_H`。文档写给调用者：首句以符号名开始，之后提及其他符号和参数用反引号，说明成功、失败和对象寿命，不承诺未定义的失败输出。静态函数没有单独声明时在定义处说明。

固定版本的构建要求是 **C11、C++17 或更高**；这是构建 BoringSSL 的要求，不是其他 C 项目的最低标准。对多个构建系统共有的源文件，优先在源码内用 `#ifdef` 限定平台，不要求每个下游计算自己的文件清单。独立 CMake 构建能生成的汇编或数据文件，下游按工程的生成脚本预生成。参见[构建逻辑](https://github.com/google/boringssl/blob/e9c7cc6aa4d3b755410958b2b9432b3e1e770956/STYLE.md?plain=1#L261)。
