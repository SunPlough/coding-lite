# Go：风格决策

[Google Go 风格决策（固定版本）](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md)。本篇补充[总则](guide.md)，用于判断命名、导入、错误、并发和测试中的具体写法。

[速查](#速查) · [规则详解](#规则详解)

## 速查

### 包、声明与文档

- 导入通常分两组：标准库在前，其他包在后，中间空一行。包名不冲突就不改名。不用点导入把依赖的名称混入当前作用域；确需靠初始化副作用注册组件时才空白导入 `import _`，让读者知道原因。
- 常量也用 `MixedCaps`，不用全大写加下划线。接收者名简短、能对应类型，同一类型保持一致；不要叫 `this` 或 `self`。不要复制已使用的 `sync.Mutex` 或含这类字段的结构体；其方法通常用指针接收者。
- 包文档用 `Package 包名` 开头，导出项文档以标识符开头。说明零值是否可用、失败如何报告、谁可以并发调用；命名返回值用来消除同类型结果的歧义，而不是为了省写 `return` 的操作数。
- 空切片通常写 `var items []Item`，无需先分配；`len`、`range` 和 `append` 都能处理 `nil` 切片。协议区分 JSON 的 `null` 和 `[]` 时按契约选用，不要为了统一风格改动序列化结果。

### 错误与正常路径

- 可能失败的操作返回 `error`，通常放在最后一项。先检查 `err != nil` 并返回，让成功路径留在外层。不要用 `_` 丢掉可能需要处理的错误，也不要用 `panic` 表示普通失败。
- 错误消息要能接在上层说明后面。英文一般用小写开头，不加句末标点；专有名词、缩写等保留原样。调用方需要判断错误时，用 `errors.Is` / `errors.As`，不要解析 `err.Error()` 文本。何时暴露底层错误见[最佳实践](best-practices.md)。

### 并发与上下文

- 优先提供同步函数，由调用方决定是否加 `go`。确需启动 goroutine 时，写清谁负责让它退出、谁等待结束；如果接收方提前停止，发送方不能永远阻塞在 channel 上。
- 请求的取消和截止时间通过 `context.Context` 沿调用链传递。通常作为第一个参数 `ctx`；不要把上下文存入长寿命结构体，或用 `context.Value` 偷传本应显式声明的可选参数。

### 可诊断的测试

- 失败信息写清**调用、输入、实际值、期望值**，按 `got`、`want` 顺序展示。不要只输出布尔值；比较错误语义而非整段错误文案，除非文案本身就是契约。
- 共享逻辑、只换输入输出时用表驱动测试；给子测试起能定位场景的名字。辅助函数要报告调用方位置时用 `t.Helper()`。不要用自制通用断言库把输入和差异都藏起来。

## 规则详解

### 命名、导入与文档示例

方法名要放回调用处看。普通取值方法不加 `Get` 前缀，比如 `job.Owner()`；一组有相关语义的方法不必为了对称而伪装成 getter。短生命周期的接收者可叫 `s`、`c`，但同一类型不要一处叫 `s`、另一处叫 `srv`。缩略词按整体处理，如 `URL`、`serveHTTP`，不把常量名写成 `MAX_RETRIES`。

包注释紧挨 `package`，中间不留空行；导出项注释以名字起句，是为了生成文档后仍读得通，而不是机械重复名称。需要展示组合用法时，可在 `_test.go` 写 `Example...`，由 `go test` 校验有 `Output:` 的示例。不要把可执行示例和普通注释里的伪代码混为一谈。空白导入是为了初始化副作用，点导入则把导出名引入当前作用域，两者不能互换。参见[取值方法](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L272)、[示例](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L704)、[导入](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L879)。

### 返回错误，而非把错误塞进普通值

找不到记录时返回 `-1` 或空串，要求调用者记住一个特殊值，还可能与有效数据冲突。只有“存在／不存在”需要区别时返回 `(value, ok)`；需要解释失败原因时返回 `(value, err)`。调用者先判状态，再使用正常结果。`(nil, nil)` 只有在 API 已明确规定其含义时才不会令人困惑。不要用 `panic` 表示用户输错，也不要在库内部用 `log.Fatal` 把调用者的整个进程结束。`MustXxx` 适合启动时解析开发者写死的配置，不适合解析用户输入。参见[带内错误](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L1173)、[Must 辅助函数](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2148)。

```go
value, ok := limits[name]
if !ok {
	return fmt.Errorf("缺少 %q 的配额", name)
}
return applyLimit(value)
```

这里 `value == 0` 仍然是有效配置。`%q` 给文本加引号并转义，看得出名字为空、有空格还是包含换行；已是多行、按原文展示的数据则不必一律转义。

### 值、指针、接口与接收者

- 不为“少拷贝几个字节”传 `*string` 或 `*io.Reader`。接口值本身就可以传递；需要修改调用者持有的状态、复制成本高或值不能安全复制时，再用指针。方法接收者还决定接口由 `T`、`*T` 中的哪一个实现，并非单纯的性能选择。
- 切片按值传递只复制描述信息，仍可能共享底层数组；复制带 map 或切片的结构体也不是深拷贝。若修改副本不能影响原对象，需要按契约复制底层数据。已用过的同步原语不能随结构体按值复制。
- `type CustomerID string` 定义新类型，`type CustomerID = string` 只是别名。别名常用于包迁移中保持兼容，不承担防混用的职责。Go 1.18+ 新代码用 `any` 表达空接口，并不因此获得静态类型检查以外的校验。
- 泛型用于多个类型确实共用同一算法的场合；只需要调用一个行为时，小接口比给整条调用链加类型参数更合适。Go 的 `switch` 默认不贯穿，普通 `case` 末尾无需 `break`；嵌在循环里时，`break` 默认退出最近的 `switch` 或循环，不一定退出外层循环。参见[复制](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2059)、[按值传参](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2444)、[类型别名](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2696)。

### 请求边界与 goroutine 寿命

不要丢弃上游 `ctx` 后另起 `context.Background()` 去做同一请求。若取消应当终止本层工作，就把 `ctx` 传给下游，并在可能无限等待的地方响应取消。若使用 `context.WithCancel` 等创建派生上下文，确保相应取消函数会执行。`context.Value` 用于跨 API 边界传递请求范围内的元数据，不是通用依赖注入或函数的“额外选项包”。

启动 goroutine 时要能回答：“工作方正常完成、调用者提前返回或下游不再读取时，它分别怎么退出？”垃圾回收不会让阻塞在 channel 上的 goroutine 自动消失。能把并发留给调用方就提供同步接口；有意创建常驻 goroutine 时，把寿命写进包文档或类型契约。需要不可预测的密钥时用 `crypto/rand`，不能用 `math/rand` 或时间种子替代。Google 内部 `flag`、日志库的特性不应当作开源标准库的行为。参见[goroutine 寿命](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2239)、[上下文](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2839)、[随机源](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L2966)。

### 失败输出和测试包的选择

比较稳定的行为，不把当前时间、map 打印顺序或内部错误措辞固化成契约。结构体有多个相关字段时，完整值的差异比连续几个“预期为真”更有用；但别比较调用者看不到且允许变化的细节。普通消息先报 `got` 再报 `want`；若差异工具约定 `-want +got`，直接标出方向。错误类别用 `errors.Is` / `As` 检查；若只承诺“失败”，只测 `err != nil`。

同包测试可以访问未导出项；外部测试包 `foo_test` 验证仅凭公开 API 能做什么，也可协助打破测试导入环。选能表达意图的形式，不硬性要求所有测试都走黑盒。表驱动测试共享的是断言和流程，不是为每个完全不同的场景发明一整套配置语言。参见[有效的失败信息](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L3002)、[测试包](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L3920)。

### 哪些选择不应当作审查错误？

这版决策没有规定局部零值一定写 `var n int` 还是 `n := 0`；`&File{}` 与 `new(File)`、无格式参数时的 `errors.New` 与 `fmt.Errorf`，也不必为了偏好来回改。`cmp.Diff` 的实参顺序同样没有统一结论，要求的是本地一致、失败信息标明哪边是实际值。不要把最佳实践里用于解释意图的建议升级为禁令。参见[未作统一规定的写法](https://github.com/google/styleguide/blob/8bdadbb0732b387aaa26f553dd9033484d1a2071/go/decisions.md?plain=1#L4027)。
