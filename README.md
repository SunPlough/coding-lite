# Coding Lite

![改一行，别改一屏。代码页里，只有改动的那一行被标绿。](assets/cover.svg)

给编码助手用的中文规范。写代码或审查改动时，先看项目怎么做，再翻当前语言那一篇。写 Go 时，Python 可以下班。

## 它会说什么？

| 看见什么 | 怎么审 |
| --- | --- |
| Python 函数把 `tags=[]` 当默认值，又往里 `append` | **该改。** 省略参数的两次调用会共用同一个列表。 |
| C++ 单元测试用了 `dynamic_cast` | **不因这一点报错。** 指南允许测试使用 RTTI。 |
| Rust 项目没有 `rustfmt.toml`，但 CI 跑 `cargo fmt --check` | **听 CI 的。** 不为大括号另开一场辩论。 |

## 装好就试

在项目目录里，用 [Skills CLI](https://github.com/vercel-labs/skills) 安装：

```sh
npx skills add SunPlough/coding-lite --skill coding-lite
```

然后把一个真实改动交给助手：

> 用 coding-lite 审一下这次 diff。先说会出错的地方，再说风格建议；没改的代码先别动。

## 手边的规范

[C](references/languages/c.md) · [C++](references/languages/cpp.md) · [Python](references/languages/python.md) · [Java](references/languages/java.md) · [Go](references/languages/go/guide.md) · [Rust](references/languages/rust.md) · [JavaScript](references/languages/javascript.md) · [TypeScript](references/languages/typescript.md)

每篇先列速查，再讲例外，并链接到固定版本的原文。C 篇参考 BoringSSL，不把某个库的约定当成整门语言的规矩。[技能入口与格式优先级 →](SKILL.md#格式优先级)
