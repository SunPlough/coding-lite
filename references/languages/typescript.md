# TypeScript：让类型表达接口

[Google TS/JS 指南（固定版本）](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md)。本页侧重 `.ts` / `.tsx`；模块解析、编译目标和检查选项以项目的 `tsconfig` 及构建配置为准。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 模块边界

- 用 ES 模块和具名导出，不用 `namespace` 或只装静态方法的类来模拟模块。除非项目接口需要，不把内部辅助项导出；不要导出会被重新赋值的绑定。
- 只在类型位置使用的符号可以用 `import type`；构造实例、调用函数或做 `instanceof` 需要运行时值，必须普通导入。单纯为了执行模块初始化时写副作用导入。只转出类型时用 `export type {User};`。
- 类型、接口、枚举和类用 `UpperCamelCase`；函数、参数、属性用 `lowerCamelCase`。接口不加 `I` 前缀，不用首尾下划线表达私有性。Google 风格用 `private` 而非 `#field`；两者运行时语义不同，不能作为纯格式替换。

### 选类型，而不是绕过检查

| 场景 | 写法与理由 |
| --- | --- |
| 给对象形状命名 | 用 `interface` 描述字段；联合、元组或原始类型的别名用 `type`。若对象字面量必须满足某个接口，在声明处检查，不用 `as` 硬转。 |
| 数据形状未知 | 先接为 `unknown`，通过 `typeof`、`instanceof`、判别字段或类型守卫收窄。`any` 会让后续访问失去检查，不能代替校验。 |
| 表示集合 | 简单元素用 `User[]` 或 `readonly User[]`；复杂元素用 `Array<A \| B>` 等长写法。只读约束不等于运行时深冻结。 |
| 表示缺失 | 可省略的属性或参数用 `?`。仅在接口确实区分 `null` 和 `undefined` 时区分处理，不要让调用方靠断言消除缺失分支。 |

例如 `typeof value === 'string'` 能验证运行时输入；`value as string` 不会验证或转换任何值。非空断言 `!` 也一样：先处理空值，只有能说明不变量、而编译器无法推出时才考虑断言。

### 推断、类与文档

- 未导出的局部变量若由简单字面量初始化，可让编译器推断，不必写 `let count: number = 0`。公开返回类型影响契约、推断不直观或声明生成要求时，显式标注。
- 声明变量优先 `const`，需要重新绑定才用 `let`。成员初始化后不应改写时标 `readonly`。只在构造器内使用的参数不要提升为字段；不要把 `readonly` 当成安全边界。
- 命名函数优先用函数声明，内联回调用箭头函数；简单值用 `string`、`number`、`boolean`，不用包装对象类型。遵守项目格式化器，语句显式加分号。
- 导出的 API 用 JSDoc 说明行为、单位、错误和副作用；不要用 `@type` 或 `@param {T}` 再抄一遍 TypeScript 类型。所有文件应通过项目类型检查。不要用 `@ts-ignore` 或 `@ts-nocheck` 隐藏错误；单元测试可例外使用 `@ts-expect-error`，但它也可能掩盖同一行的其他错误。

## 规则详解

### 类型声明不是运行时校验

TypeScript 按结构判断兼容性，不要求两个对象来自同一个类。在声明带类型的变量时直接写对象字面量能在构造处发现漏填或拼错的字段；改成 `as User` 会放弃其中一些检查，`as unknown as User` 更不会把数据转换成用户对象。`JSON.parse` 的结果来自外部系统时，应在边界校验实际内容。下面的函数接受任何值，但只返回经运行时检查的字符串：

```ts
function readName(value: unknown): string | undefined
{
  return typeof value === 'string' ? value : undefined;
}
```

`as` 和非空断言 `!` 都不生成检查代码。先用控制流收窄类型；确需断言时，说明是哪条外部不变量使它成立。不要用宽泛的类型压制整个文件的报错。参见[断言](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L3052)、[未知形状与 any](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L4258)。

### 对象类型、字典与泛型

| 想表达的意思 | 类型怎么写，哪里容易弄错 |
| --- | --- |
| 任意输入，还不知道形状 | `unknown`。`{}` 不是“空对象”：非空字符串和数字也可赋给它。只接受非原始值用 `object`，不使用大写 `Object`。 |
| 运行时才知道键名 | 可用 `Map`，或用有意义的索引签名，如 `{[fileName: string]: number}`。签名里的 `fileName` 帮人理解键的含义，不检查文件是否存在。 |
| 编译时知道全部键 | `Record<'read' \| 'write', boolean>` 可以要求两个键都出现；这和无限的字符串键字典不是同一种契约。 |
| 返回几个不同的值 | 小范围、位置含义明显时可用元组；公开 API 若要用户记住“端口是第几个”，返回 `{host, port}` 比自造 `Pair` 清楚。 |
| 想让调用者指定结果类型 | 避免只在返回值出现的类型参数，如 `parse<T>(text: string): T`。调用者写下 `T` 不证明输入符合它；维护已有此类 API 时要显式传类型参数。 |

映射类型和条件类型不是禁用项。接口继承或少量重复就能说清楚时，不要让读者跨文件展开多层 `Pick`、`Partial` 和条件类型。可选属性和“值可为 `undefined` 的必填属性”也不同：前者可以不提供键，后者要求提供键。参见[索引签名](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L4132)、[映射与条件类型](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L4174)、[返回值泛型](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L4482)。

### 模块加载与导出

`export type {Config}` 不产生运行时导出；`import type {Service}` 不能用于 `new Service()` 或 `instanceof Service`。模块若必须执行注册逻辑，显式用 `import './register';`，不要靠某个类型导入“顺便”执行。需兼容快速转译和完整类型检查两条构建路径时，这一区别尤其重要。不要只为统一名字重命名每个导入；确有冲突或名字过泛再起别名。参见[导入导出类型](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L534)。

### 类、函数和对象展开

- `private` 是 TS 可见性约束，`#name` 是 JS 的运行时私有名，二者不可作为格式替换。构造器参数属性适合真正要保存的状态；只在构造器用一次的值留作参数。getter 可以用，但须是纯操作，不在访问属性时改变可观察状态；昂贵或有副作用的工作应由显式方法承担。
- 对普通数据对象可用 `{...base, enabled: true}`，靠后的字段覆盖靠前的。这只复制自有可枚举属性，不保留原型，嵌套对象也仍共享。不要用 `{...instance}` 来“克隆一个类实例”。参见[对象展开](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L887)。
- 命名函数优先声明，内联回调可用箭头函数。是否写返回类型由可读性、生成声明的要求和项目规则决定，不把“导出的都最好写”误说成语言硬约束。事件处理器要注销时，保存同一个函数引用。不要为普通函数写没有意义的 `this` 依赖。
- 此版本只允许使用框架提供的装饰器，不自行定义新装饰器。文档放在装饰器之前，使 JSDoc 绑定到被修饰的声明。参见[装饰器](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L3251)、[JSDoc 位置](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L4930)。

### 错误、比较和工具链

普通比较用 `===` / `!==`；与字面量 `null` 比较时可用 `==` / `!=` 一并判断 `undefined`，不要扩大为任意宽松比较。抛出、拒绝 Promise，以及为错误指定 `cause` 时用 `Error` 对象；处理外部异常时不能反过来假定第三方一定遵守它，先辨别实际值。`try` 只包住能处理的步骤，不能把转换、网络请求和后续回调的所有异常混成同一种失败。

TS 用类型语法，不在 JSDoc 重新声明类型。框架约束、单位、返回值代表什么、可能修改哪些对象，则应写在文档中。强制校验以项目实际类型检查命令为准，不把“已经生成 JavaScript”当作“类型检查已通过”。参见[控制流](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L2546)、[编译器要求](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L4520)。

### 穷举分支与接受新变体

这版指南要求 `switch` 最后有 `default`（可以为空），非空分支**不得贯穿**。多个连续的空 `case` 共用实现则可以。若联合类型的所有变体都应得到处理，可在 `default` 把剩余值交给接收 `never` 的函数。以后新增变体时，遗漏就会是类型错误，而不是悄悄落进空分支。参见[switch 规则](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/tsguide.md?plain=1#L2960)。
