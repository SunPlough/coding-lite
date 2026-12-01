# Rust：借用、错误与安全边界

[Google Rust 指南（固定版本）](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md)。排版按[格式优先级](../../SKILL.md#格式优先级)：即使没有 `rustfmt.toml`，也不要把 `cargo fmt` 的输出手工改成 Allman。原文中标注 Chrome、Fuchsia 等名称的规则只针对相应代码库。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 接口先说明谁拥有数据

- 只读参数尽量借用：文本接收 `&str` 而不是 `&String`，连续元素接收 `&[T]` 而不是 `&Vec<T>`。返回新建的文本或集合时，直接返回 `String`、`Vec<T>` 等拥有数据的类型，不返回对局部数据的引用。
- 不要为了消除借用检查错误就深拷贝或引入 `Rc` / `Arc`。先看能否移动值或借用；确实需要多个所有者时才用引用计数。`Arc` 共享所有权，本身不保证内部可变数据可并发修改。
- 调用处看不出 `true` 表示哪种模式时，用有意义的枚举代替 `bool`。不同单位或标识符需要防止混用时，用新类型，如 `struct OrderId(u64);`；`type OrderId = u64` 不会产生独立类型。
- 多个同类型字段优先用字段名表达含义。选项结构有合理默认值时实现 `Default`；可以派生的标准 trait 用 `#[derive(...)]`，不要手写等效实现。

### 错误、匹配与 `unsafe`

- 调用方能处理的失败返回 `Result<T, E>`；缺值或匹配失败等原因明显、无需额外说明时可用 `Option<T>`。不要把文件不存在或输入无效当作内部不变量被破坏而 `panic!`。
- 检查后需要取值时，用 `if let` 或 `match` 一次完成，不要先 `is_some()` 再 `unwrap()`。若逻辑确实保证有值，优先 `expect(...)`，消息写清**为什么**一定有值。
- 能用安全 Rust 表达的操作不用 `unsafe`。确需使用时，把它封装在尽可能小的安全接口后；用 `SAFETY:` 注释逐项说明前提如何满足，并说明为什么安全实现不适用。以性能为理由时提供基准数据。
- 供其他团队使用的公开枚举，以及含公开字段的公开结构体，默认加 `#[non_exhaustive]`。取值或字段固定、库方承诺同步迁移调用者，或结构体需要让调用者使用 `..Default::default()` 更新语法时可例外。匹配可扩展枚举时尽量列出关心的已知变体，再用通配分支兜底。

### 模块、命名与文档

- 类型和 trait 用 `UpperCamelCase`，模块、函数和方法用 `snake_case`。借用视图用 `as_…`，产生新值且可能有成本用 `to_…`，消耗自身做转换用 `into_…`。访问器通常叫 `name()` 而不是 `get_name()`。
- `use` 写出实际用到的项，不用通配导入把模块的名字全部带入；测试模块可按原文例外使用 `use super::*;`。顶层函数通常保留模块前缀，类型通常直接导入。普通泛型与 `dyn Trait` 的取舍取决于是否需要动态分派，不要为每个类型预先设计一个 trait。
- `//!` 说明 crate 或模块，`///` 说明它后面的公开项；写出错误条件、可能的 panic 和调用者要满足的安全条件。实现细节用普通注释，不塞进 API 文档。
- 并发与测试沿用目标代码库的设施。例如 Chromium 对 `async` / `.await` 和启动线程有专门限制，Fuchsia 有自己的互斥锁；不要推广为所有 Rust 项目的禁令。

## 规则详解

### 不要让返回类型强迫调用者分配

返回借用还是拥有的数据，和返回迭代器还是集合，是两次不同的决定。通用库若逐项生成结果，可返回 `impl Iterator<Item = T>`，调用者能取第一项、串接处理或自行 `collect()`；实现已经有一个 `Vec<T>`、调用方通常需要随机索引，或函数的目的就是创建集合，则直接返回向量。不能返回借用局部向量的迭代器。输入也类似：需要连续存储或索引时用切片；只遍历一次且要接受多种来源时考虑迭代器。参见[返回集合的例外](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L571)。

库若接收多种可转换的类型，且调用便利性非常重要，可以用 `impl Into<T>`。普通应用里直接接收具体类型通常更清楚，也不会平白增加泛型实例化。库的参数一般优先用 `impl Trait` 或 `T: Trait` 静态分派；要在一个集合容纳不同实现，或代码体积比内联更重要时，再评估 `dyn Trait`。不是每个 trait 都支持动态分派。参见[输入转换](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L629)、[分派选择](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L790)。

### 哪些能力应当成为公开契约？

- 数据本身有自然的方法时先用固有 `impl`；表达多种类型共享的能力，或需要多个实现时再抽出 trait。为别的 crate 的类型补方法可以定义扩展 trait，通常以 `Ext` 结尾；一般由原类型的维护团队负责，基础框架等有例外。
- 现成的标准 trait 能描述语义时不要造同义方法。免费且可预期的借用、转换、格式化，应分别考虑合适的标准 trait。重要的 `From` 实现若也是主要构造方式，可同时提供容易发现的显式构造方法；可能失败的转换不应伪装成 `From`。
- 仅在以后还能维持按位复制语义时实现 `Copy`。表示外部资源的类型不应机械派生 `Clone`。`PartialEq` 不承诺自反性，`Eq` 承诺；`Ord` 承诺全序，不能只为让比较符能用就实现。打算用作散列表键时，要确保 `Hash` 和 `Eq` 一致。
- 暴露成 `pub const fn` 后，再去掉 `const` 会破坏调用者的常量表达式。只有预计能长期保证，或愿意帮助调用者迁移时才这样公开。不要依赖其他 crate 标为 `#[doc(hidden)]` 的实现细节。参见[标准 trait 的契约](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L901)、[公开常量函数](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L1334)。

### 忽略返回值，操作是否就白做了？

对纯计算函数或丢弃结果即误用的接口，使用 `#[must_use]`。若**类型本身**已经标注，例如 `Result`，无须在每个返回它的函数上重复标注。一个延迟任务类型需要被轮询、执行或消费才生效，则可以在类型上标注，让所有构造路径都获得同样的诊断。

```rust
#[must_use]
fn clamped_score(score: u32) -> u32 {
    score.min(100)
}
```

`clamped_score(score);` 没有修改 `score`；应使用返回值。这里的属性用于提示误用，不会替调用者执行操作。参见[函数标注](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L1414)、[类型标注](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L1429)。

### 模块、宏与格式工具

叶模块按核心类型或功能命名；上层模块用来组织和重新导出，不要让调用者在一堆入口文件里寻找实现。`use` 尽量按来源模块分开，只有少数函数用到的 trait 可在局部引入。通配导入的例外包括内联子模块的 `use super::*`、以某个枚举为主的函数内导入其变体，以及父模块统一重新导出子模块；这不是普通模块任意使用 `*` 的许可。

宏会影响诊断和查找定义。能用函数、类型或 trait 清楚表达时，不用宏隐藏控制流。若自动格式化会破坏刻意排布的数据表，可只在必要项上 `#[rustfmt::skip]`；不要因此关闭整个文件的格式化。Chromium 的小 crate、扁平 `rust_library` 布局和导入机制属于其构建环境。参见[模块组织](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L170)、[格式化例外](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L474)。

### 错误、并发与断言

不要把互斥锁中毒（poisoning）译成“锁失效后可直接恢复”：此指南要求**不要取出中毒锁里的值继续使用**，因为另一个线程可能在更新不变量的中途 panic。第一方代码也不把 `panic::catch_unwind` 当作错误处理机制；它在 `panic=abort` 下根本不能恢复。原文仅允许在支持 unwind 且正确性完全不依赖捕获的情况下作为额外防护。可预期失败仍用 `Result`。

断言消息写清哪条不变量不成立，必要时带关键值。能用 `match`、`if let`、`let ... else` 拆出值时，不先检查再 `unwrap()`。上下文已复杂到要反复推敲迭代器链时，直接写循环；取字符串结果用 `format!`，写入现有缓冲区用 `write!`。测试框架跟随目标代码库，不能把 Chromium 的集成框架当作所有 Rust 项目的要求。参见[锁中毒](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L964)、[捕获 panic 的边界](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L1748)。

### 访问器的名字也表达所有权

`name()` 可返回 `&T` 或按值返回 `Copy` 类型；`name_mut()` 返回可变借用；`take_name()` 取走旧值，并把原处置为 `None` 等默认状态；`replace_name(new)` 替换并返回旧值。它们都可能被直译成“获取名称”，但调用后的对象状态并不一样。若 API 依赖锁保护的临时借用，可让 `with_name` 在闭包内提供引用，不让引用活得比保护它的对象更久。参见[访问器](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/rustguide.md?plain=1#L1251)。
