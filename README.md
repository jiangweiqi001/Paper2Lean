# Paper2Lean

**From mathematical papers to machine-checked proofs.**

[Install](#install) · [Example](#one-constant-or-many) · [Prompts](#prompts) · [中文](#中文) · [SKILL.md](./SKILL.md) · [MIT License](./LICENSE)

Paper2Lean is a single-file skill for coding agents working with Lean 4. Give the agent a lemma, a paper, or an unfinished Lean project. It works backward from the mathematical claims, builds the proofs, and reports which results a reader can actually use.

The skill grew out of formalizing a mathematical physics paper. One question kept coming up during review. **Could a reader use the Lean theorem with exactly the assumptions in the paper?**

## Install

The entire skill is [`SKILL.md`](./SKILL.md). You need a coding agent that supports skills and a working Lean 4 toolchain with Lake. Use the project's existing Mathlib version if it depends on Mathlib.

For [Codex](https://learn.chatgpt.com/docs/build-skills), run this in the environment where your agent discovers skills. The command works in a POSIX shell or PowerShell.

```sh
git clone https://github.com/jiangweiqi001/Paper2Lean.git "$HOME/.agents/skills/paper2lean"
```

For a single project, you can instead copy just `SKILL.md` to `.agents/skills/paper2lean/SKILL.md` in that repository. For other compatible agents, use their skills directory.

Open your Lean project and try a small request.

```text
$paper2lean Prove that n(n + 1) is even for every natural number n.
Put the proof in Parity.lean using only Lean's standard library.
```

## One constant or many?

A paper says *one constant bounds the entire sequence*. Here is a perfectly valid Lean theorem.

```lean
theorem pointwise (f : Nat → Nat) : ∀ n : Nat, ∃ C : Nat, f n ≤ C :=
  fun n => ⟨f n, Nat.le_refl (f n)⟩
```

It even works for the unbounded sequence `f n = n`. The proof picks a new constant at every index. The paper needs a single constant chosen **before** the index.

```lean
def UniformlyBounded (f : Nat → Nat) : Prop :=
  ∃ C : Nat, ∀ n : Nat, f n ≤ C
```

Paper2Lean asks the agent to write the expected type directly from the source, then try to apply the exported theorem at that type in a fresh Lean `example`. Here, `pointwise f` cannot supply a proof of `UniformlyBounded f`. The same technique can expose a missing endpoint, a stronger hypothesis, or a change in the order of limits.

## Prompts

### Formalize a paper

```text
$paper2lean Formalize the mathematical results of paper.tex in lean/.
Start with the main theorem and work through its dependencies. You may
use a different proof. Map each claim to a Lean declaration or an open gap.
```

### Resume a proof

```text
$paper2lean Continue the existing formalization. Find the first unresolved
dependency of the main theorem. Preserve the public statement and working
proofs. Keep going through the downstream results.
```

### Audit an existing result

```text
$paper2lean Compare Theorem 3 in paper.tex with the exported Lean theorem.
Check endpoints, uniformity of constants, and hidden assumptions. Report
what you can establish without editing the project.
```

If you want to check the author's argument itself, ask the agent to follow the original proof and flag every departure. An independent proof can establish the conclusion while leaving a disputed step unresolved.

## What counts as verified?

| Question | Evidence to look for |
| --- | --- |
| Does the statement match? | The definitions and theorem type agree with the paper. The result applies under the original hypotheses. |
| Is the proof complete? | The relevant modules build. `#print axioms` shows no `sorryAx`, and any additional axioms or trusted computations are disclosed. |
| How much of the paper is covered? | A map links claims to declarations, identifies gaps, and states which modules were actually checked. |
| What about numerical results? | A proof using an externally computed interval establishes a deduction from that interval. The interval itself needs separate evidence. |

For one lemma, the declaration and a record of the checks usually suffice. For a paper, ask for the correspondence and any remaining assumptions. A successful build alone can miss an unimported file or a proof containing `sorry`.

---

## 中文

**Paper2Lean 是一个单文件技能，帮助编程智能体用 Lean 4 证明数学命题、形式化整篇论文、接着完成已有证明或做只读复核。**

它来自一次数学物理论文的形式化实践。复核时，我们经常会问，**读者只用论文里给出的假设，能直接用上这条 Lean 定理吗？**

比如，“存在一个与体积无关的常数”写成 Lean 时，量词的顺序就决定了结论的强弱。

- `∀ n, ∃ C, f n ≤ C` 允许对每个规模重新取 `C = f n`，连无界序列也满足。
- `∃ C, ∀ n, f n ≤ C` 要求同一个常数控制所有规模。

一个实用的复核办法是先按原文独立写出期望的类型，再在新的 Lean `example` 中尝试调用已有定理。[上面的例子](#one-constant-or-many)展示了这个区别。

### 安装

准备好 Lean 4 和 Lake，已有项目沿用原来的工具链和依赖。使用 Codex 时，运行[安装命令](#install)即可。若只想在一个项目里使用，把 [`SKILL.md`](./SKILL.md) 放到该仓库的 `.agents/skills/paper2lean/SKILL.md`。两种方式选一种。

### 使用示例

**证明一条引理**

```text
$paper2lean 在 Parity.lean 中证明对每个自然数 n，n(n+1) 都是偶数。只用标准库。
```

**形式化整篇论文**

```text
$paper2lean 把 paper.tex 的数学结果形式化到 lean/。从主定理向前梳理依赖，
能独立推进的部分直接做。允许换证明，但请标出改动。最后列出原文编号、
对应的 Lean 声明和剩余缺口。
```

**接着上次的工作做**

```text
$paper2lean 保留主定理的陈述和已有证明，找出第一个尚未解决的依赖。
证明后继续推进，直到下游结论也能直接调用。
```

**只读复核**

```text
$paper2lean 对照原文复核定理 3，重点检查临界端点、常数是否与体积无关，
以及有没有把待证结论变成额外假设。只报告发现，不修改项目。
```

### 怎样读验证结果

- **看陈述。** 定理类型说明调用者还需要提供哪些假设。检查定义、量词和适用范围是否和原文一致。
- **看依赖。** 构建成功仍可能含有 `sorry`。用 `#print axioms` 检查关键定理的证明链，并确认实际检查过哪些模块。
- **看覆盖范围。** 替代证明可以确认结论成立。如果关心原作者的论证是否严密，请明确要求沿原证明复核，逐项列出没有重现的步骤。
- **看外部输入。** Lean 可以从给定误差区间推出舍入结果。区间的计算、原始测量和统计假设需要各自的证据。

本项目采用 [MIT 许可证](./LICENSE)。
