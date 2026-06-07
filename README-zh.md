# 逆向工程 — 二进制到 C/C++ 恢复

> 🇬🇧 English | [🇨🇳 中文](README-zh.md)

一套基于 radare2/rizin 的**人类主导**二进制逆向工程工作流。LLM 辅助元数据提取、调用图构建、模式识别、骨架生成和交叉引用——但所有注释必须对照实际反汇编验证。

**版本：** 3.1.0 · **许可证：** MIT · **作者：** T老师的茶杯 🍵

---

## 快速开始

```bash
# 前置依赖
r2 -v          # radare2 >= 5.x
rizin -v       # rizin >= 0.7.x
objdump -V     # GNU binutils
gcc/clang      # 用于测试桩
gdb            # 用于动态验证
```

在 Hermes Agent 中加载技能：

```bash
# 从工作区 tarball 解压
tar xzf reverse-engineering.tgz
# 技能可通过 skill_view(name='reverse-engineering') 加载
```

---

## 文件清单

| 文件 | 用途 |
|------|------|
| [SKILL.md](SKILL.md) | 完整工作流——从侦察到覆盖率验证的 6 个阶段 |
| [references/asm-patterns.md](references/asm-patterns.md) | 汇编 → C 构造映射（第 3 阶段） |
| [references/common-patterns.md](references/common-patterns.md) | 编译后二进制中的常见 C++ 模式（第 2–3 阶段） |
| [references/r2-cheatsheet.md](references/r2-cheatsheet.md) | radare2/rizin 命令参考（第 1 阶段） |
| [references/multi-arch.md](references/multi-arch.md) | 架构相关的寄存器与调用约定 |

---

## 工作流概览

本技能定义了 **6 个阶段**的流水线：

### 阶段 1：侦察（Reconnaissance）
提取所有二进制元数据——函数列表、字符串、导入表、入口点、数据/代码区域、SEH。产出作为后续阶段基准的分析报告。

**关键步骤：** §1.2.1 [命名未知函数与变量](SKILL.md#121-naming-unknown-functions--variables)——通过汇编 + 调用链分析其作用，绝不保留泛用名称。

### 阶段 2：结构恢复（BFS）
从入口点出发，用 BFS 构建调用图。检测虚表，从 `[this+0xN]` 访问模式恢复结构体/类布局。生成带函数签名的 C++ 骨架。

### 阶段 3：函数反编译——方法论
针对**单个函数**：分析栈帧、反汇编、映射构造（if/else、循环、switch）、编写带汇编内联注释的 C++ 代码。对照 `afi` 输出自验证。

### 阶段 4：调用链补全（DFS）
以 **DFS 后序**（叶子优先）对所有函数应用阶段 3 方法论。包含分级策略：必须恢复 / 应恢复 / 仅记录 / 跳过。

### 阶段 5：测试
通过已知值测试、边界测试、往返测试和 GDB 动态验证来确认恢复代码的正确性。处理文件 I/O、网络、全局状态和 OS API 的依赖策略。

### 阶段 6：覆盖率验证
逐函数、逐指令的覆盖率检查。关键函数目标 100%；非关键函数 ≥ 95%。包含覆盖率不足时的反馈循环。

---

## 核心规则

1. 每个恢复的产物标注 RVA
2. 双向调用关系（调入 + 调出）
3. 汇编注释对照实际反汇编验证
4. **未知函数/变量 → 通过汇编 + 调用链分析 → 赋予有意义的名称**
5. 结构体/类成员标注偏移量和大小

---

## 项目结构

```
project/
├── binary/                  # 原始二进制
├── analysis/                # 阶段 1 输出
├── structs/                 # 阶段 2 输出
├── src/                     # 阶段 3–4 输出
├── tests/                   # 阶段 5 输出
└── report/                  # 最终报告
```

---

## 适用场景

- ✅ 逆向剥离/部分剥离的二进制文件
- ✅ 从编译后的可执行文件恢复丢失的源代码
- ✅ 分析恶意软件、CTF 挑战或遗留软件
- ✅ 理解私有协议实现

**不适用：** 简单字符串提取、.NET/Java 字节码、纯动态分析。

---

## 许可证

MIT
