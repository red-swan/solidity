---
eip: XXXX
title: Clarifications to EIP-712 Structured Data Hashing for Enums, User-Defined Value Types, and Recursive Structs
description: Extends EIP-712 encodeType rules to cover enum members, user-defined value types, recursive/mutually-recursive struct references, and import aliases.
author: TBD
discussions-to: https://ethereum-magicians.org/
status: Draft
type: Standards Track
category: ERC
created: 2026-06-10
requires: 712
---

## Abstract

EIP-712 defines `encodeType` for Solidity structs but is silent on several type categories present in modern Solidity: enums, user-defined value types (UDVTs), recursive struct references, and import-aliased type names. This EIP specifies deterministic, unambiguous rules for each case, enabling compiler implementations and off-chain tooling to agree on a canonical `encodeType` string.

## Motivation

EIP-712's `encodeType` grammar covers only the atomic types (`uintN`, `intN`, `bytesN`, `bool`, `address`) and struct/array compositions of them. The following patterns appear in production Solidity code but have no specified behavior:

1. **Enum members** — Enums ABI-encode as `uint8` but EIP-712 does not name them. Off-chain SDKs (ethers.js, viem) today require users to manually specify `uint8`; a compiler generating a different string breaks signature verification.

2. **User-defined value types (UDVTs)** — `type MyUint is uint256` wraps a primitive. The question is whether the EIP-712 type name should be the wrapper name (`MyUint`) or the underlying name (`uint256`). Wrappers have no on-chain ABI footprint; off-chain tools have no way to resolve a wrapper name to a concrete type without a separate type registry.

3. **Recursive and mutually recursive structs** — EIP-712 says "collect referenced struct types." For `struct Node { Node[] children; }`, `Node` is its own referenced type, creating a conceptual loop. For mutual recursion (`Left`↔`Right`), both are referenced types of each other. The primary-type-exclusion rule is implied by the spec text ("referenced struct types") but not stated explicitly.

4. **Import aliases** — `import {S as T} from "A.sol"` introduces `T` as an alias for the struct whose declaration name is `S`. EIP-712 says types are identified by name; it does not say whether the alias name or the declaration name is canonical.

5. **Name collisions** — Two structurally distinct structs from different scopes may share a bare declaration name. EIP-712's referenced-type set is logically keyed by name (the spec sorts by name; implementations typically use `std::set<string>` over encoded strings). A collision makes the `encodeType` string ambiguous: off-chain tooling cannot reconstruct the full type tree from the name-keyed set.

## Specification

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are to be interpreted as described in RFC 2119.

### Definitions (unchanged from EIP-712)

- **Primary type**: the struct for which `encodeType` is being computed.
- **Referenced types**: the set of all distinct struct types reachable transitively from the primary type's member list, excluding the primary type itself. Each type appears at most once.
- **`encodeType(S)`**: the canonical encoding string for struct `S`, equal to `typeString(S) ‖ ∏ typeString(R)` where `R` ranges over the referenced types sorted lexicographically by type name.
- **`typeString(S)`**: `name(S) ‖ "(" ‖ memberList(S) ‖ ")"`.

### Rule 1 — Enum members

When a struct member's Solidity type is an enum, the EIP-712 type name for that member MUST be `uint8`.

**Rationale**: Solidity enums are restricted to at most 256 members and ABI-encode identically to `uint8`. Off-chain signing tools that reconstruct the message type from the `encodeType` string have no way to resolve a named enum type without a separate registry. Using `uint8` matches the ABI encoding type and requires no additional information.

```
// Solidity definition
enum Status { Pending, Active, Closed }
struct Order { address buyer; Status status; }

// encodeType(Order) = "Order(address buyer,uint8 status)"
```

### Rule 2 — User-defined value types

When a struct member's Solidity type is a user-defined value type (UDVT, `type X is T`), the EIP-712 type name for that member MUST be the canonical name of the underlying primitive type `T` (e.g., `uint256`, `bytes32`).

**Rationale**: A UDVT has identical ABI encoding to its underlying type; it exists only as a Solidity type-safety wrapper. Off-chain tools cannot resolve a UDVT name to a primitive without access to the source. Using the underlying type name makes the `encodeType` string self-contained and verifiable by any EIP-712-compatible tool.

```
// Solidity definition
type Amount is uint256;
struct Transfer { address to; Amount value; }

// encodeType(Transfer) = "Transfer(address to,uint256 value)"
```

### Rule 3 — Recursive and mutually recursive structs

#### 3a. Self-referential structs

When the primary type `S` contains a direct or indirect reference to itself (via a member of type `S` or `S[]`, `S[][]`, etc.), `S` MUST NOT appear in the referenced-type set. The `encodeType` string includes `S` exactly once (as the primary type).

```
// Solidity definition
struct Node { uint256 value; Node[] children; }

// Referenced types = {} (empty; Node references only itself)
// encodeType(Node) = "Node(uint256 value,Node[] children)"
```

#### 3b. Mutually recursive structs

When structs form a mutual-recursion cycle, each struct in the cycle that is not the primary type MUST appear in the referenced-type set of the primary type. The primary type itself MUST NOT appear in its own referenced-type set.

The primary type is always the first element of `encodeType`. All referenced types are appended in lexicographic order of their type names, each appearing exactly once regardless of how many times they are transitively referenced.

```
// Solidity definition
struct Left  { Right[] right; }
struct Right { Left    left;  }

// encodeType(Left)  = "Left(Right[] right)Right(Left left)"
// encodeType(Right) = "Right(Left left)Left(Right[] right)"
```

#### 3c. Referenced-type sort order

When all type names in a struct's transitive closure are unique (no collisions per Rule 5), sorting the referenced types lexicographically by their full `typeString` value is equivalent to sorting by name alone, because `"("` (U+0028) sorts before any alphanumeric character. Implementations MAY use `typeString` as the sort key; when all names are unique this produces the same result as sorting by name.

### Rule 4 — Import aliases and type name resolution

The EIP-712 type name for any struct MUST be the struct's **declaration name** — the identifier used in the `struct` keyword's definition — regardless of what aliases or import names exist in the using scope.

```
// A.sol
struct S { uint256 x; }

// B.sol
import {S as T} from "A.sol";
// type(T).typehash uses name "S", not "T"
// encodeType(T) = "S(uint256 x)"
```

If a struct `S` contains a member whose type is imported under an alias `T`, the type name in the member encoding MUST be the declaration name of the underlying struct, not the alias.

```
// B.sol (continued)
struct B { T t; uint256 y; }
// encodeType(B) = "B(S t,uint256 y)S(uint256 x)"
```

**Rationale**: The EIP-712 type name is a cross-tool identifier. Aliases are a source-code scoping convenience with no ABI-level significance. Anchoring to the declaration name ensures that two tools operating on the same contract reach the same `encodeType` string independently of which import alias either tool happens to see.

### Rule 5 — Struct name collisions

When `type(S).typehash` is requested and the transitive closure of `S`'s referenced types contains two or more **structurally distinct** structs with the same declaration name, the implementation MUST produce a compile-time error.

Two structs are structurally distinct if they differ in at least one of: the number of members, any member's type (by `encodeType`), or any member's name.

Two structs with the same declaration name and the same structural definition MUST produce the same `typeString` and are treated as the same referenced type (deduplicated to one entry in the referenced-type set). This is the only case where same-named structs are not an error.

**Rationale**: EIP-712's referenced-type grammar keys types by name. A verifier receiving an `encodeType` string containing `"S(...,uint256 x)S(...,uint256 y)"` cannot determine which `S` applies to which struct reference; neither can any standard wallet or SDK. A collision therefore produces a typehash that cannot be independently verified by off-chain tooling. Because the collision is almost always unintentional (two separate library structs that happen to share a name), a hard error is the appropriate response. It has no cost: code that does not call `.typehash` is unaffected.

```
// Error example
// A.sol: struct S { uint256 x; }
// B.sol: import "A.sol"; struct S { A.S nested; uint256 y; }
// type(S).typehash  ← compile error: name collision for "S" in transitive closure
```

## Rationale

### Why prohibit collisions rather than warn or allow?

A colliding typehash is deterministic (solc always produces the same bytes) but **unverifiable**: no standard EIP-712 library can reproduce it from the `encodeType` string alone. Signatures produced over it will silently fail in any production integration involving a wallet or SDK. The collision is detectable at compile time with zero false positives — the only collisions that trigger are between structurally distinct same-named structs in the same typehash's transitive closure. A warning would leave a footgun armed; silent acceptance ships broken signatures.

### Why use `uint8` for enums rather than the enum name?

Interoperability. Every existing EIP-712-compatible off-chain tool (ethers.js `TypedDataEncoder`, viem, MetaMask, WalletConnect) uses concrete ABI types in the `types` map. None of them understand Solidity-specific named enums. A Solidity compiler emitting `"Status"` as a type name would produce a typehash that no existing tool can verify. Using `uint8` matches the ABI and requires no tooling changes.

### Why use the underlying type for UDVTs?

Same interoperability argument as enums. UDVTs are an abstraction at the Solidity level; they have no ABI-level representation and are invisible to off-chain tools. Encoding a UDVT by its underlying type makes the `encodeType` string ABI-derivable.

### Why anchor to the declaration name rather than the alias?

Because the alias is a property of the import site, not of the struct. Two contracts importing the same struct under different aliases would compute different typehashes for the same logical type if aliases were used. The declaration name is the stable, source-of-truth identifier.

### Why exclude the primary type from its own referenced-type set?

EIP-712's sentence "the set of *referenced* struct types" grammatically excludes the type being defined. For non-recursive structs this is trivially satisfied. For recursive structs the exclusion must be explicit: including the primary type would mean it appears twice in `encodeType` (once as the leading string, once in the sorted set), which changes the hash and creates a string that no current tool parses correctly.

## Backwards Compatibility

This EIP adds no new opcodes or network changes. Its rules affect only the compile-time computation of `type(S).typehash`.

- **Enums (Rule 1)**: Any existing hand-coded `keccak256(...)` literal that already uses `uint8` for enum fields will match the compiler-generated value. Code that incorrectly used a named enum type was already non-interoperable.
- **UDVTs (Rule 2)**: Same argument. Existing correct code already uses the underlying type name in hand-coded strings.
- **Recursive types (Rule 3)**: `type(S).typehash` did not exist before this feature; no backwards-compatibility concern.
- **Aliases (Rule 4)**: Same as Rule 3.
- **Name collisions (Rule 5)**: Code that called `.typehash` on a struct with a collision was already producing an unverifiable hash; making it a hard error removes a silent footgun.

## Test Cases

### Enum (Rule 1)

```solidity
enum E { A, B, C }
struct S { address to; E status; }
// type(S).typehash == keccak256("S(address to,uint8 status)")
```

### UDVT (Rule 2)

```solidity
type Nonce is uint256;
struct S { address owner; Nonce nonce; }
// type(S).typehash == keccak256("S(address owner,uint256 nonce)")
```

### Self-recursive (Rule 3a)

```solidity
struct Node { uint256 value; Node[] children; }
// type(Node).typehash == keccak256("Node(uint256 value,Node[] children)")
```

### Mutual recursion (Rule 3b)

```solidity
struct Left  { Right[] right; }
struct Right { Left    left;  }
// type(Left).typehash  == keccak256("Left(Right[] right)Right(Left left)")
// type(Right).typehash == keccak256("Right(Left left)Left(Right[] right)")
```

### Import alias (Rule 4)

```solidity
// A.sol: struct S { uint256 x; }
// B.sol: import {S as T} from "A.sol";
// type(T).typehash == keccak256("S(uint256 x)")
```

### Same name, same structure — allowed (Rule 5, positive case)

```solidity
// Two structs named S with identical fields in different scopes:
// both contribute "S(uint256 x)" → deduplicated, no error
```

### Name collision — error (Rule 5, negative case)

```solidity
// A.sol: struct S { uint256 x; }
// B.sol: import "A.sol"; struct S { A.S nested; uint256 y; }
// type(S).typehash  → compile error
```

## Security Considerations

### Collision silently accepted in earlier implementations

Compilers that implement the `typehash` feature without Rule 5 will silently produce a hash that cannot be verified by standard tools. Any signature produced over such a hash will fail verification in production integrations. Adopting Rule 5 turns a silent data-integrity failure into a compile-time error.

### Alias-based typehash divergence

Without Rule 4, two contracts using the same struct under different import aliases would compute different typehashes for logically identical types. This would allow a signer to produce a valid signature under one alias-derived hash that does not verify under another, creating a potential for cross-contract signature confusion. Rule 4 eliminates this by anchoring to a single canonical name.

### Enum bit-width

Rule 1 specifies `uint8` for all enums. Solidity currently restricts enums to at most 256 members, making `uint8` always correct. If a future Solidity version extends enums beyond 256 members, the encoding rule must be revisited. Implementations SHOULD emit an error if `type(S).typehash` is used with a struct containing an enum member whose value range exceeds `uint8`.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
