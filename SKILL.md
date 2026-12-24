---
name: paper2lean
license: MIT
description: Formalize mathematics in Lean 4, from a single conjecture or proof sketch to a full research paper. Use for writing or completing proofs in Lean and checking a formalization against its source. 适用于 Lean 数学证明、整篇论文形式化、续证与复核。
---

# Paper2Lean

Work autonomously within the requested scope and verification budget. For one lemma, go straight to its statement and proof. In a read-only audit, use only permitted checks and report findings without editing the project.

## Pin down what the reader can use

Read the source definitions and standing assumptions around the claim. Write the intended Lean type independently of the existing proof. Check domains, quantifier order, uniformity, endpoints, normalizations and order of limits. Unfold definitions that could hide a premise or make the claim vacuous.

For a paper, map each requested result to a Lean declaration or an explicit gap. Include consequences asserted in prose. Track the map in existing project notes or module comments when useful across sessions. Distinguish proving a result from verifying the author's particular argument.

## Drive the proof

- Inspect the project instructions, pinned toolchain, Lake targets and existing proofs. On resumption, locate the first unresolved dependency of the target theorem. Preserve working proofs and user edits.
- Work backward from the public theorem. Search the installed library by type and inspect candidates with `#check` or `#print`. Rebuild changed imports with `lake build Module.Name` before checking the edited file with `lake env lean path/to/File.lean`.
- Separate mathematical obstacles from elaboration errors. For the latter, isolate the failing expression and inspect coercions, implicit arguments and instances. For the former, try a sharper intermediate lemma, an equivalent formulation, or a different proof. Connect any new representation back to the source definitions.
- A conditional reduction is useful progress. Keep its premises visible and prove them from the original hypotheses before claiming the result. Never move the hard step into a definition, typeclass or axiom to close a goal.
- If the claim looks false, test boundary cases and try to certify a counterexample. Preserve the original target and label any corrected version separately. Continue independent work. Ask only when a substantive ambiguity or missing input blocks progress.

## Check both the proof and its meaning

For one lemma, check the affected declaration and dependencies. For a paper, build the requested targets and confirm they include every claimed module. For central claims, try applying the imported theorem in a fresh `example` at the independently written type, using only the source assumptions. A uniform bound needs `∃ C, ∀ n, f n ≤ C`. The weaker `∀ n, ∃ C, f n ≤ C` allows `C = f n`.

A build can succeed with `sorry`. Check `#print axioms` on the results you claim. Treat `sorryAx` as a proof gap and disclose any extra axioms or trusted computations. Check the type separately for extra hypotheses. For a whole-project audit, include private helpers and files outside the default build. Use the project's verification commands and kernel replay where supported, and record their coverage.

Report what was proved, what you checked, and any gaps. Mark anything still unverified. For a paper, link source claims to declarations. Identify alternative arguments, unproved inputs and external numerical checks. If interrupted, leave the exact next goal and a way to reproduce it.
