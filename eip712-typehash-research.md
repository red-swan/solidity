# EIP-712 `type(Struct).typehash` — Implementation Research

**Issue:** [argotorg/solidity#14157](https://github.com/argotorg/solidity/issues/14157) — native compile-time EIP-712 struct typehash.
**Date compiled:** 2026-05-29
**Status of feature:** ~95% implemented across two open PRs; blocked on a design decision, not on missing code.

## The requested feature

```solidity
struct State { uint256 nonce; uint256 totalSpent; uint256 totalRefunded; }
bytes32 constant public STATE_TYPEHASH = type(State).typehash;
// replaces hand-written keccak256("State(uint256 nonce,uint256 totalSpent,uint256 totalRefunded)")
```

`type(StructName).typehash` → a compile-time `bytes32` constant = `keccak256(eip712EncodeType(struct))`.
Requestor: k06a. Board status: "Consider to Promote" (not yet accepted).

## The two open PRs (both by k06a)

| | #14167 `feature/eip712-typehash` | #16203 `feature/eip712-typehash-new` |
|---|---|---|
| State | OPEN, not draft, **CONFLICTING** | OPEN, not draft, **CONFLICTING** |
| Size | +513 / −22, 40 commits | +745 / −22, 44 commits |
| Reviews | none | none |
| Relationship | original; **on the dev team's radar** | k06a's own successor; strict superset |

Same author, sibling branches. **#16203 = #14167 + bug fixes + more tests.** No ownership conflict to consolidate.

### The substantive delta — one function in `libsolidity/ast/AST.cpp`

**#14167 (naive recursion):**
```cpp
subtypes.insert(structDef->eip712EncodeTypeWithoutSubtypes());
structDef->insertEip712EncodedSubtypes(subtypes);   // no cycle guard, no root exclusion
```

**#16203 (`collectEip712SubtypesWithCycleTracking(..., rootStruct)`):**
```cpp
if (processedStructs.count(this)) return;            // 1. cycle guard
processedStructs.insert(this);
...
if (structDef != rootStruct) { ... }                 // 2. exclude primary type
```

#16203 fixes two real bugs in #14167:

1. **Recursive structs infinite-loop.** `struct T { T[] kids; }` (self-reference via dynamic array — legal Solidity, and EIP-712 explicitly supports recursive types) makes #14167 recurse forever / blow the stack. #16203's `processedStructs` guard stops it. **Headline fix.**
2. **Primary type leaks into its own referenced-type set.** EIP-712 requires referenced types to exclude the primary type. #14167's naive recursion can re-insert the root on a cycle; #16203's `rootStruct` check prevents it.

**Extra test coverage in #16203 only:** `recursive_array`, `recursive_double_array`, `recursive_more_array`, `import_alias`, `same_name_different_contracts`, `enum_conversion`, `enum_different_contracts`, `permit_example`.

> The version the team is tracking (#14167) has a hang bug on recursive structs. #16203 is what should actually land.

## Implementation map (identical structure in both PRs)

| Layer | File | What it does |
|---|---|---|
| Encoding core | `libsolidity/ast/AST.cpp` / `AST.h` | `StructDefinition::eip712EncodeType()`, `eip712EncodeTypeWithoutSubtypes()`, `typehash()`, recursive subtype collection |
| Per-type names | `libsolidity/ast/Types.cpp` / `Types.h` | virtual `eip712TypeName()` (array→`T[]`/`bytes`/`string`, enum→`uint8`, struct→bare name, UDVT→underlying) + `isEIP712AllowedStructMemberType()` gate |
| Meta member | `libsolidity/ast/Types.cpp`, `TypeProvider.cpp` | allow `Struct` arg to `type()`; expose `typehash` member as `bytes32` |
| Validation | `libsolidity/analysis/TypeChecker.cpp` | error **9518** rejects disallowed member types (mapping / function / fixed-point); accept struct arg to `type()` |
| Pure-ness | `libsolidity/analysis/ViewPureChecker.cpp` | mark `typehash` as pure |
| Codegen (legacy) | `libsolidity/codegen/ExpressionCompiler.cpp` | push `struct_.typehash()` constant |
| Codegen (IR) | `libsolidity/codegen/ir/IRGeneratorForStatements.cpp` | `define(...) << "0x" << typehash` |
| SMT | `libsolidity/formal/SMTEncoder.cpp` | define expr as the constant |
| Docs | `docs/cheatsheet.rst`, `docs/units-and-global-variables.rst`, `Changelog.md` | documented |

### Encoding correctness (verified by PR tests)

Nested example produces, correctly:
```
S2(uint256 x,S1 y)S1(uint256 z,S3[] w)S3(address a,uint24 b)
```
(primary type first, referenced types appended sorted). Matches EIP-712.

## What is actually left to do

The mechanics are done. Remaining work:

1. **Merge conflict.** Both PRs are `CONFLICTING` vs `develop` — need rebase. Likely context drift over 40+ commits, not logic.

2. **OPEN DESIGN DECISION — struct name collisions (the promotion blocker).**
   EIP-712 keys types by bare `name()`, not canonical name (required for interop — every off-chain tool, ethers/viem/MetaMask, hashes the bare name; qualifying it would break signature verification). PR's `same_name_different_contracts` test deliberately encodes `B.S` containing `A.S` as `"S(S nested,uint256 y)S(uint256 x)"` — two *distinct* structs both rendered `S`, which is ambiguous under EIP-712's own model. Almost certainly why the issue sits at "Consider to Promote."

   Important framing for the team discussion:
   - The collision is **intrinsic to EIP-712**, not a JSON quirk. EIP-712 resolves a referenced type (`S nested`) only by its bare name; two definitions for `S` are unresolvable in *any* encoding. The JSON `types` dict being keyed by name (can't hold two `S` entries) is just one symptom.
   - This does **not** constrain the Solidity language — you can still define any number of same-named structs. The only question is whether `type(S).typehash` *specifically* refuses when `S`'s transitive type-closure contains a name collision. It is an opt-in, EIP-712-purpose operator.
   - A colliding typehash is deterministic but **unverifiable**: no standard wallet/library can reconstruct it, so signatures over it silently fail in production.

   **Team must rule — three live positions:**
   - **Error on collision** — if `.typehash` means "EIP-712-interoperable typehash, full stop." Rare case, almost always unintentional, so low cost. Also makes the ordering question (item 3) moot.
   - **Warn on collision** — if `.typehash` is just convenience for `keccak256(encodeType)` and we trust the user (e.g. fully-on-chain flows with no wallet). Must document loudly.
   - **Accept silently** — current PR behavior; the one option to argue *against* either way, since it ships the footgun with no diagnostic.

   → *Deferred to Solidity dev team.*

3. **Sort key / tiebreak (a symptom of item 2, not a separate decision).**
   `eip712EncodeType` sorts referenced types by full encoded string via `std::set<std::string>`, primary type always first (it seeds the `accumulate`). EIP-712 says sort by *name*.
   - With **unique names** this is equivalent and benign: the name is a prefix of the encoding, and `(` (0x28) sorts below any letter/digit, so the prefix relationship is preserved. Worth a confirming comment in the code.
   - With **colliding names** sort-by-name is a tie EIP-712 never resolves; the PR breaks it lexicographically on the member list — i.e. effectively the first differing field's type name decides order. Deterministic within solc, but **semantically arbitrary** and not spec-defined.
   - This is **not** an independent open question: if the team errors on collision (item 2) the tie can never arise; if they accept verbatim, `std::set` already pins the order — the only debt is a documented caveat. Raise it to the team as "note this also fixes referenced-type ordering," not as a second decision.

4. **Code-quality rough edges a reviewer will flag:**
   - placeholder message `"Invalid type ..."` in `Type::eip712TypeName()`
   - ~12 `solAssert(false, ...)` one-liner overrides with no `return` → verify no compiler warning under project `-Werror`
   - ugly `public / private / public` re-section in `AST.h`
   - `else { solAssert(false) }` after early returns

5. **Verification not yet done by anyone.** No review, CI state unknown. Need full `soltest` + `isoltest` (semantic + syntax + SMT) run.

## Recommended path

Because both PRs are k06a's and #16203 only bug-fixes #14167, the cheapest path that respects the team's existing attention on #14167:

1. Rebase #14167 onto `develop`.
2. Port #16203's `collectEip712SubtypesWithCycleTracking` change + the recursion / alias / collision tests into #14167.
3. Harden the rough edges (item 4) and add the sort-by-name comment (item 3).
4. Raise the name-collision semantics (item 2) on the issue before promotion.

This lands the recursion fix where reviewers already are, instead of opening a third front.

> **Decision pending:** awaiting dev-team guidance on how to proceed (which PR to drive, collision semantics).

## Reference links

- Issue: https://github.com/argotorg/solidity/issues/14157
- PR #14167: https://github.com/argotorg/solidity/pull/14167
- PR #16203: https://github.com/argotorg/solidity/pull/16203
- EIP-712: https://eips.ethereum.org/EIPS/eip-712
