# JavaScript：模块、运行时行为与 JSDoc

[Google JavaScript 指南（固定版本）](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md)已停止更新。本页供维护 JavaScript 项目时查阅；TypeScript 代码另看[TypeScript 规范](typescript.md)。先确认项目用的是 ES 模块还是 Closure，不为套用旧指南而更换模块系统。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 模块与导出

- ES 模块用 `import` / `export` 明示依赖和接口。按本指南新增导出时使用具名导出，让调用方沿用相同名字；第三方库只有默认导出时可以默认导入。不要导出可被模块重新赋值的变量，需要读取变化中的值时提供函数。
- 维护 Closure 模块时，`goog.module` 声明模块，`goog.require` 引入运行时依赖，`goog.requireType` 只引入类型。不要因为代码注释提到了某个类型，就引入整份运行时代码。

### 值、函数与控制流

- 一次声明一个变量，默认用 `const`，需要重新赋值才用 `let`，不用 `var`。`const` 固定的是绑定，不会冻结对象；普通局部 `const` 仍用 `lowerCamelCase`。
- 数组和对象分别用 `[]`、`{}` 创建。遍历数组元素用 `for...of` 或数组方法；`for...in` 枚举的是属性名，不是元素值。不要把数组当作带字符串键的字典。
- 默认用 `===` / `!==`。有意同时匹配 `null` 和 `undefined` 时，允许 `value == null`；它不会把 `0`、`false` 或空串判为缺失。
- 普通字符串用单引号，插值或多行文本用模板字符串。用剩余参数 `...args` 代替 `arguments`；嵌套回调适合用箭头函数，但需要调用方提供 `this` 的方法不能随手改成箭头函数。
- 抛出 `Error` 或其子类，不抛字符串。捕获后要处理、传播或说明为什么可忽略。不要用 `eval`、`Function` 构造器或修改内建原型来实现普通业务逻辑。

### 排版、命名与文档

- Google 基线为 UTF-8、块缩进 2 个空格、通常不超过 80 列；长模块声明等有例外。语句显式加分号，不靠自动分号插入。尤其不要把 `return` 与返回表达式分到两行。
- 类名用 `UpperCamelCase`，函数、方法和普通变量用 `lowerCamelCase`，真正的常量用 `CONSTANT_CASE`。类用 `class` / `extends` 声明，不手工拼接原型继承链。
- 公开 API 用 `/** ... */` 写 JSDoc，说明可选参数、返回值和副作用。使用 Closure 类型检查的项目，要区分非空、可空和可选参数；例如 `?string` 可为 `null`，`string=` 表示参数可省略。不要把普通实现注释误写成类型声明。

## 规则详解

### 先认出文件的模块系统

维护 ES 模块时用静态 `import` 声明依赖，具名导出对外提供的声明。不要把导出对象当作可随手增加属性的全局命名空间。Closure 文件中 `goog.module('…')` 建立的是 Closure 模块 ID，不是文件系统路径；`goog.requireType` 只能满足类型引用，用它引入的名字不能充当运行时构造器。只有测试使用的模块可标记 `goog.setTestOnly()`。已有 ES/Closure 互操作有专门规则，不要把两套语法机械互换。参见[ES 模块](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L295)、[Closure 依赖](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L686)。

### 数据对象、字典与数组

对象字面量有两类不同用法。固定形状的数据对象用点号和普通字段名；动态字典用字符串键和方括号。Closure 编译器可能重命名普通属性，因此同一对象上不要一边写 `item.total`，另一边用 `item['total']` 假定名字永远不变。与外部 JSON 交换字段时，把类型和动态键的边界写清楚。

数组遍历元素用 `for...of`；`for...in` 给出可枚举的属性名，还可能看到原型链上的属性。数组中间不要用多余的逗号制造空槽；一行排不下的数组或对象可按元素换行。解构适合让名字更清楚，不适合靠数逗号跳过好几个位置。复制数组可用扩展语法；这是浅复制，共享的元素对象不会被复制。参见[数组字面量](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L1590)、[对象字面量](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L1734)。

### 函数、类与 `this`

- 需要词法 `this` 的回调用箭头函数，不用 `const self = this` 一路传递。依赖接收者的方法不能被当作无接收者函数随意传出；在事件系统中需要移除监听器时，保留注册时使用的函数引用，而不是届时新建一个箭头函数。
- 不为一个仅在构造函数内使用的临时值新增实例字段。能作为模块内函数的私有工具，不必为它增加类的静态方法。静态方法不依赖子类的动态 `this` 分派。
- **旧 JavaScript 指南**通常不用属性 getter / setter，改用普通方法。数据绑定框架或不可调整的外部 API 确实要求访问器时有例外，getter 仍不得改变可观察状态。这与 TypeScript 指南的允许条件不同。参见[类与访问器](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L2195)、[函数](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L2387)。

### 异常、分支与文本

用 `throw new Error(message)`，拒绝 Promise 时也传 `Error` 或子类，否则常会丢失有用的栈信息。`catch` 后没有操作，只在确实预期且能解释时才合理。正常输入可能是零时，`value || fallback` 会把零也替换掉；要区分缺失和值，先检查是否为 `null` / `undefined`。不要为了“统一用三个等号”把 `value == null` 改成只能识别 `null` 的表达式。参见[异常](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L2751)、[宽松相等的例外](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L2867)。

模板字符串适合插值或真的需要换行的文本。它保留源码中的换行和缩进，和两段单引号字符串拼起来未必是同一串字符。不要在 `return` 后先换行再写对象字面量；自动分号插入可能让函数返回 `undefined`。不用 `new Boolean(false)` 代替 `false`：前者是对象，在条件判断中为真。

### JSDoc 与 Closure 类型检查

`/** ... */` 是声明文档，`//` 和普通 `/* ... */` 是实现说明。类说明写用途和约束，公开方法写参数、返回值和副作用；`@override` 可以复用上级声明，但契约若有变化就要补充。类型别名用 `@typedef`，枚举用 `@enum`，不要用长篇注释掩盖名字或类型设计的问题。

读 Closure 类型要区分三个问题：能否为 `null`（如 `?string`），是否必须是非空对象（如 `!Array<string>`），以及调用者能否省略整个参数（如 `string=`）。它们不是三个“可选”的同义词；JS 文件中也不要混入 TS 的 `name?: string` 语法。编译器出现警告先查真实原因；确需抑制时限到最小作用域，并解释为何安全。生成代码优先改生成器，不把生成物改得下次又会被覆盖。参见[类型标注](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L3682)、[编译器警告](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L3932)。

### 尾逗号、空槽与分支贯穿

`['a',]` 只有一个元素；`['a', , 'b']` 中间有一个空槽。末项和闭括号不在同一行时，指南要求数组保留尾逗号，这与向数组里插入空槽不同。旧 JS 指南允许非空 `case` 有意贯穿，但要注释说明；`default` 即使什么也不做也放在最后。这两条不要直接照搬到 TypeScript：TS 指南不允许非空分支贯穿。参见[数组尾逗号](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L1594)、[分支贯穿](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/jsguide.md?plain=1#L2806)。
