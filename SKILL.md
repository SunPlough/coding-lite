---
name: coding-lite
description: 使用本地简体中文编码规范编写、修改和审查 C、C++、Python、Java、Go、Rust、JavaScript 或 TypeScript 代码。
---

# Coding Lite

## 选择适用规范

1. 读取目标目录的项目指令，以及与改动相关的格式化、lint、类型检查和构建配置。用户明确选定的规范和适用的项目规则决定改动要求。排版按下节的优先级判断；其他未约定事项用对应的 Google 指南补齐。
2. 按每个文件或片段的语言查阅下方对应的本地规范。根据构建配置和调用方判断 `.h` 属于 C、C++ 或两者共享的接口。JavaScript 与 TypeScript 按各自的入口查阅。
3. 各语言页先列速查，再解释规则的适用条件、例外和示例。审查有争议的写法时，先看对应详解，再按段落链接核对固定版本的官方原文。C 页的 BoringSSL 专用约定不推广到其他项目；未覆盖的语言沿用项目约定。

## 格式优先级

对目标文件逐项判断缩进、换行和大括号位置。格式调整不能改变语法或行为；按以下顺序，前一项没有决定的细节才看下一项：

1. **项目实际执行的格式检查。** 查看覆盖该文件的 CI、项目脚本、提交钩子，以及它们使用的命令参数和配置。没有专用配置文件不代表没有规则：CI 只要运行 `cargo fmt --check`，其实际采用的 `rustfmt` 输出就是验收标准。仅安装了工具，不算项目在使用它。
2. **项目明文约定。** 对工具没管的细节，按目标目录适用的项目指令、贡献指南或格式配置执行。若文档或用户要求与现行检查相冲突，指出具体冲突；不要为通过检查擅改工具配置或忽略用户要求。
3. **现有代码惯例。** 没有工具或明文规则时，先沿用同文件、再看同目录同语言代码的一致写法。不要借一次局部修改重排整份文件。
4. **语言默认与 Allman 兜底。** 无项目依据时，Go 用 `gofmt`，Rust 用 `rustfmt`，Python 用缩进。其他使用大括号划分代码块的语言，只有走到这一步才采用本技能的 Allman 写法；其他格式细节查对应语言分册。

Allman 兜底示例：非空块的左大括号另起一行；`else`、`catch` 和 `do...while` 的 `while` 与前一个右大括号同行。

```text
if (condition)
{
    handle();
} else
{
    recover();
}
```

## 通用注释规范

所有语言先遵循 [通用代码注释规范](references/common/comment-guide.md)。处理具体语言时，再读取对应语言文件中的注释补充要求。所有代码注释必须使用中文；专有名词、标准 API 名称和必要的英文术语可保留原文，并应嵌入中文说明。

## 分语言规范：速查与详解

| 语言 | 本地 Markdown 正文 |
| --- | --- |
| C | [BoringSSL 的 C 代码约定](references/languages/c.md) |
| C++ | [编码规范](references/languages/cpp.md) |
| Python | [编码规范](references/languages/python.md) |
| Java | [编码规范](references/languages/java.md) |
| Go | [编码规范](references/languages/go/guide.md) · [风格决策](references/languages/go/decisions.md) · [最佳实践](references/languages/go/best-practices.md) |
| Rust | [编码规范](references/languages/rust.md) |
| JavaScript | [编码规范](references/languages/javascript.md) |
| TypeScript | [编码规范](references/languages/typescript.md) |


## 实现、验证与审查

- 实现或修改时，让规范作用于本次改动。整理格式时保留无关代码及既有行为，范围以用户的任务为准。
- 运行项目已有且与改动相关的格式、静态检查、类型检查或测试。工具配置与外部指南有差异时，针对任务说明实际采用的依据。
- 审查时指出具体位置、影响和适用规则。明确区分行为缺陷、项目要求的规范违反以及可选风格建议。
