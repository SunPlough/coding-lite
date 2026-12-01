# Python：模块、函数与异常

[Google Python 指南（固定版本）](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md)。先确认项目支持的 Python 版本，再选择类型标注语法；沿用项目的 formatter、lint 和类型检查配置。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 模块与排版

- 导入通常放在模块文档字符串之后，依次为 `__future__`、标准库、第三方库、项目模块，组间留空行。使用完整包路径，通常导入模块而非零散函数；用于类型检查的 `typing`、`collections.abc` 符号则直接导入。不用 `import *`。
- 缩进用 4 个空格，通常每行最多 80 个字符。长表达式在圆括号、方括号或花括号内换行，不用反斜杠续行。长 URL、导入等有例外，不要为凑列数拆坏它们。
- 模块、函数和变量用 `snake_case`，类用 `CapWords`，模块级常量用 `UPPER_SNAKE_CASE`；内部名称用单个前导下划线。不要给普通名称自造双下划线协议。
- 模块被导入时不应顺手执行命令行任务。入口逻辑放进 `main()`，由 `if __name__ == '__main__':` 调用。避免可变全局状态，尤其不要让测试依赖执行顺序。

### 函数和数据

- 默认实参在函数定义时求值，不是每次调用都新建。需要独立列表时，用 `None` 作哨兵，在函数内创建；若 `None` 本身有业务含义，则另选哨兵。
- 判空序列用 `if not items:`。区分“没传值”和“值为零”时用 `if limit is None:`，否则合法的 `0` 也会走默认分支。
- 一次映射或筛选适合用推导式；需要多个 `for` 或多个筛选子句时，改写成普通循环。只需逐项消费且不必存下全部结果时，可用生成器。
- 类型标注描述调用契约，而非偶然的实现：只读序列可接受 `Sequence[T]`，确需修改列表才要求 `list[T]`。参数允许 `None` 时显式标注；局部变量类型已清楚时不必重复。
- 打开文件、连接等需要关闭的资源时，优先用 `with`；资源不支持上下文管理时，用 `try` / `finally` 确保释放。日志格式化把模板和参数分开传，如 `logger.info('已处理 %d 项', count)`。

### 异常与文档字符串

- `try` 只包住预计会失败的操作，捕获能处理的具体异常。不要裸写 `except:` 或捕获 `Exception` 后继续运行；需要重新抛出，或在任务边界记录未处理异常时才考虑宽捕获。
- 无效输入和外部故障要显式处理。`assert` 只检查程序内部应当成立的条件，不能作为对外参数校验，因为优化模式可移除断言。
- 模块、类和公开函数的文档字符串先用一句话说明用途；按需用 `Args:`、`Returns:`（生成器用 `Yields:`）、`Raises:` 说明约束、结果及调用者可处理的异常。不要把签名里已有的类型抄一遍。

## 规则详解

### 推导式、生成器与资源寿命

原指南对推导式的限制比“太长就拆”更具体：单个 `for` 可以带一个筛选条件，不叠加多个 `for` 或多个筛选子句。`[normalize(row) for row in rows if row.enabled]` 的输入、筛选和变换一眼可辨；若还要遍历每行的单元格，用普通循环。遍历字典的键用 `for key in mapping`，需要键值对用 `.items()`，不为遍历先建一份列表。参见[推导式](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L575)、[默认迭代器](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L675)。

含 `yield` 的函数返回生成器，调用时不会立即执行完整函数体。调用方可能只取第一项；如果生成器持有文件或锁，提前结束遍历时也要能确定何时释放。最清楚的一种设计是让调用者用 `with` 持有文件，再把打开的文件作为迭代源传入。生成器的文档用 `Yields:` 描述**每项**，不是说函数一次返回整张列表。参见[生成器的清理](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L744)。

### 默认实参、闭包和属性

```python
def add_tag(tag: str, tags: list[str] | None = None) -> list[str]:
    if tags is None:
        tags = []
    tags.append(tag)
    return tags
```

此例使用 Python 3.10+ 标注。调用者传入的空列表仍是结果被写入的对象；写成 `tags = tags or []` 会悄悄丢掉它。用 `[]` 作默认值则有另一个错误：不同调用共用同一列表。键值存在、值为零和没有值是不同状态时，也不要只凭真假判断。

闭包捕获外层**名字**，不是定义时的值。循环中创建回调，日后执行时可能全部读到同一个循环变量。嵌套函数有助于封装局部实现，但只为缩短函数而引入隐式依赖并不划算。`lambda` 适合排序键等短表达式；有多个判断、需要命名或调试时用 `def`。读取简单的公开数据不必写一对 Java 式访问器；以后确需计算或校验，可以改成 `@property`，但别把昂贵 I/O 藏在看似普通的属性读取里。参见[默认参数](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L929)、[词法作用域](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L1186)、[属性](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L1016)。

### 导入时执行什么？多个线程共享什么？

导入模块会执行顶层语句，装饰器也在定义对象时执行。装饰器不能假定此时就能访问数据库或套接字；给装饰器单独写测试，文档说明它改变了什么。只有确实需要延迟执行的入口才放在 `main`，不要把所有定义也缩进启动分支。

不要依赖字典更新等内建操作“看起来是原子的”。自定义 `__hash__`、`__eq__` 等都可能运行用户代码；一次读取、一次修改合在一起更不是原子事务。线程间传工作优先用 `queue.Queue`；共享状态则用同一把锁保护完整不变量。元类、自定义导入钩子等高级机制没有直接收益时不引入。参见[装饰器](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L1269)、[线程](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L1362)。

### 异常、类型和检查工具

- 只捕获当前步骤能解释的异常。例如仅在 `int(text)` 周围捕获 `ValueError`，后续业务函数若也抛 `ValueError`，不能顺带把它当作输入解析失败。清理用 `finally` 或上下文管理器；仅记录异常后重新传播时用 `raise` 保留原始异常信息。
- 给完整类型填上元素参数：`Sequence[str]` 比裸 `Sequence` 更能帮助检查器。只标注实际允许的 `None`，不要把“有默认值”理解为“一定可空”。复杂类型多次出现时可起别名，但别名不负责验证运行时数据。
- `typing` 和 `collections.abc` 中供类型检查使用的符号直接导入；一般模块的“导入模块而非函数”规则在这里有明确例外。`if TYPE_CHECKING:` 只用于必须避免运行时导入的特殊情况；先看能否调整模块依赖。忽略诊断时尽量带具体检查码，缩到必要的一行并说明原因，不在文件级关闭类型检查。参见[类型导入](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L3907)、[条件导入](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L3965)。
- 运行项目使用的 lint 工具，遇到真实问题改实现。确属误报或有意偏离时，只禁用相应规则。性价比不再合适的临时代码可写 `TODO(问题编号或链接): ...`，留下可追踪的背景，而不是只写“以后优化”。

### 注释说明调用者看不到的事

文档字符串是模块、类或函数体里的**第一条语句**。多行文档先给单行摘要，再空一行写约束。公开 API 若会修改传入的集合、关闭传入的资源或抛出特定异常，这些都是调用者需要的信息；不需要把 `self` 列进 `Args:`，也不必把内部偶发错误都写成公共承诺。区分返回值和副作用，例如上例既返回列表，也可能修改调用者给的列表。

格式上，一行一条语句，不用分号拼接；顶层函数和类用两个空行分隔，类中方法通常用一个空行。字符串插值、简单连接与日志有不同成本：循环累积片段可先收集再 `''.join(parts)`；日志传模板和参数，避免日志级别关闭时仍做格式化。参见[文档字符串](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L2092)、[日志格式化](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L2712)。

### 覆写方法的文档能否省略？

显式标为 `@override`，且行为没有比基类契约多出信息时，原文允许不重复文档字符串。若子类新增副作用、缩小输入范围或改变调用者要处理的异常，就要说明差异，不能只写“见父类”。`typing.override` 是否可用取决于项目支持的 Python 版本。参见[覆写方法](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/pyguide.md?plain=1#L2380)。
