# Java：源文件、命名与 Javadoc

[Google Java 指南（固定版本）](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md)。以下是日常编写和审查时最常用的条款；语法示例是否可用，由项目的 Java 版本决定。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 文件与导入

- 源文件用 UTF-8。普通 `.java` 文件只放一个顶级类型，文件名与类型名一致。顺序为已有版权说明、`package`、`import`、顶级类型，各部分之间空一行；`module-info.java` 按模块声明组织。
- 不用通配符导入，包括 `import static ...*`。静态导入在前，普通导入在后，两组之间空一行；组内按导入名的 ASCII 顺序排列。不要用静态导入引入嵌套类型。
- 同名重载放在一起，构造器也一样。其他成员按读者理解类的顺序安排，没有适用于所有类的固定排列。

### 命名与常量

- 包名全小写，不以 `_` 拆词；类型用 `UpperCamelCase`，方法、参数和普通字段用 `lowerCamelCase`。类型参数可用 `T` 等单个大写字母，或用以 `T` 结尾的描述性名称。
- 常量名用 `UPPER_SNAKE_CASE`。`static final` 只能保证引用不重新赋值：如字段指向内容可变的列表，它就不因这两个修饰符而成为常量。常量对象须深度不可变，相关方法不能产生可观察的副作用。

### 格式与控制流

- 块缩进 2 个空格，续行比原行至少多缩进 4 个空格；一行一条语句，通常最多 100 列。包声明、导入和无法合理拆开的 URL 等可例外。不要为对齐相邻字段而堆空格。
- `if`、`else`、`for`、`do`、`while` 的语句体即使为空或只有一条语句，也使用大括号。大括号放在哪一行，按[格式优先级](../../SKILL.md#格式优先级)判断。
- `switch` 要覆盖所有可能的输入；穷尽枚举时不必机械地加 `default`。旧式 `case:` 中，非空分支若有意贯穿到下一组，写注释说明；箭头形式 `case ... ->` 不会贯穿。

### 覆写、异常与 API 文档

- 合法时使用 `@Override`，包括实现接口方法；父方法已标记 `@Deprecated` 时，原指南允许省略。静态成员需要限定名时，通过声明它的类型访问，不通过实例访问。
- 不吞异常。确实可以忽略时，说明为什么以及随后如何处理；测试中专门捕获预期异常有例外。不覆写 `finalize()` 来管理资源。
- 对可见的类型、成员和记录组件写 Javadoc。首句概括契约，必要时用 `@param`、`@return`、`@throws` 补充约束。含义确实自明的访问器可省略；覆写后契约未变可沿用父级文档，新增限制则写清楚。

## 规则详解

### 导入、模块与源码字符

`import static` 适用于静态成员，不用于嵌套类型。包声明与导入各占一行，不为满足 100 列而折行；此版本也不用 `import module ...` 批量引入模块内的包。这与 `module-info.java` 声明依赖是两件事。模块指令按 `requires`、`exports`、`opens`、`uses`、`provides` 分组，非空组之间留一行。参见[导入规则](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L176)、[模块指令](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L271)。

不要把“UTF-8”误解为“非 ASCII 字符都得转义”：字面量里选读者看得懂的写法；换行、制表等有专用转义的字符用 `\n`、`\t` 等，不用难认的数字转义。标识符按指南的 ASCII 命名规则。`long` 字面量后缀写大写 `L`，避免与数字 `1` 混淆。

### 换行和变量声明

换行优先选语法层次高的边界。非赋值运算符通常跟下一行，赋值运算符通常留在上一行；方法名和左括号不分开，逗号留在前一个参数后面。续行至少多缩进 4 个空格，不把“看起来列对齐了”当成必须对齐所有后续行的规则。表达式的结合关系不直观时加括号，别让读者背运算符优先级表。

变量尽量在首次使用前才声明；普通声明一次一个，`for` 循环头可以有多个变量。数组写 `String[] names`，不写 `String names[]`。文本块的起止 `"""` 各在新行且相互对齐，内容的额外缩进可能成为字符串中的实际空格；文本内容本身可超出列宽。参见[在哪里换行](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L459)、[文本块](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L1046)。

### `switch`：穷尽和贯穿是两个检查

穷尽性问的是“是否处理了全部可能值”，即使 Java 接受一个不完整的语句，Google 风格也要求它穷尽。贯穿问的是“处理了这个分支后，还会不会执行下一组”。箭头形式不贯穿；在旧式冒号分支中，非空组到下一组若没有 `break`、`return` 或 `throw`，必须让读者知道这是有意的。连续的空标签共享一段处理代码，不需要给每个标签加贯穿说明。参见[switch 的两种语法](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L750)。

例如，`enum Side { LEFT, RIGHT }` 已由 `case LEFT -> ...` 和 `case RIGHT -> ...` 覆盖时，不必再写一个吞掉未来新增枚举值的 `default`。如果无法穷尽，仍须处理其余值。不要把“总要穷尽”译成“总要写 default”。

### 不变性、注解与异常

`static final List<String> NAMES = new ArrayList<>();` 的引用不变，内容却可增删；按该指南字段应叫 `names` 而不是 `NAMES`。反过来，代表固定值、且自身和可达状态都不会变化的字段才用常量命名。局部 `final` 变量不因禁止重新赋值就要大写。缩写进驼峰时当作单词处理，如 `XmlParser`，不是 `XMLParser`。参见[常量名](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L1126)、[驼峰拼写](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L1215)。

类型注解紧挨着所修饰的类型；声明注解放在声明上，不要因排版移动注解而让它修饰不同对象。重写方法标 `@Override`，实现接口方法也算。捕获异常后没有行动时，要给出业务理由，比如输入不是数字后还要尝试文本格式；仅写“忽略错误”没有说明理由。测试确实预期异常时有例外，不能推广成生产代码允许空 `catch`。参见[注解](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L859)、[异常处理](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L1292)。

### Javadoc 是契约，不是实现注释

首句是摘要片段，单独显示在文档索引中也应当说得通，不以“本方法是一个用来……”开头。需要块标签时按 `@param`、`@return`、`@throws`、`@deprecated` 排列；每项给出真正的说明，不留空标签。方法继承的契约可复用，若已经有文档，不要在每个覆写处抄一遍。同一个看似简单的 getter 若可能返回 `null`、有单位或有副作用，就不属于“没有额外信息”的豁免情形。参见[摘要片段](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L1407)、[可省略的情形](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/javaguide.md?plain=1#L1426)。
