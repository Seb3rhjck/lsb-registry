---
Registry-ID: LSB-RE-20260206-0001-AST-SPEC
Version: REV1-FROZEN
Date: 2026-02-06T14:32:00Z
Author: Sebastian Ordoñez (Balthier) <soadj118@gmail.com>
Owner: Sebastian Ordoñez (Moral Author and Title Holder)
Alias: Balthier
Status: FROZEN-DESIGN
Scope: AST Semantic Model for LayerStylesBase (.lyc → .lsb) - DESIGN BASELINE
Languages: es, en, zh
Canonical-Lang: en
Hash-Algo: SHA3-256
Hash-Value: [PENDING: generate post-freeze]
Prev-Hash: 0000000000000000000000000000000000000000000000000000000000000000
Legal-Framework: LSB-PRIVATE-1.0
Legal-Documents:
  en: registry/legal/LSB-PRIVATE-1.0.md
  es: registry/legal/LSB-PRIVATE-1.0.es.md
  zh: registry/legal/LSB-PRIVATE-1.0.zh.md
Copyright: (c) 2023-2026 Sebastian Ordoñez (Balthier)
Jurisdiction: International (fallback: US-CA / EU)
Binding-Commit: [PENDING: first implementation commit]
Classification: RESTRICTED
Audit-Trail: registry/audit/LSB-RE-20260206-0001-AST-SPEC.chain.json
Bindings: registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json
Contact: soadj118@gmail.com
GitHub: @Seb3rhjck
---

# LSB-RE-20260206-0001-AST-SPEC
## Abstract Semantic Model (ASM) for Layer Styles Base

**Executive Summary**  
Specification of the Abstract Syntax Tree that transforms trilingual source code (es/en/zh) into canonical `.lsb` binary format. This revision establishes the **design baseline** for implementation. Absolute priority: determinism, auditability, zero runtime.

---

## 1. COPYRIGHT AND ATTRIBUTION


Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier)
All rights reserved.

Creator Profile:
- Legal Name: Sebastian Ordoñez
- Professional Alias: Balthier
- Technical Profile: Amateur programmer, autodidact. Creator of [LayerCSS] .lyc 
  [LayerStyleBasic] .lsb, WordPress + Elementor support, Angular TS, CLI + Firebase, 
  basic Cordova, Linux CMD.
- Philosophy: Nihilist-scientific and empathetic focus. Maximum objectivity, 
  zero assumptions.
- Contact: soadj118@gmail.com
- GitHub: @Seb3rhjck

For attribution confirmation, contact via email or GitHub.


---

## 2. REVISION HISTORY AND AUDIT TRAIL

| Version | Registry-ID | Date | Status | Author | Prev-Hash |
|---------|-------------|------|--------|--------|-----------|
| **GENESIS** | — | — | Concept | Balthier | 0000...0000 |
| **REV1-FROZEN** | **LSB-RE-20260206-0001-AST-SPEC** | **2026-02-06** | **Design frozen** | **Sebastian Ordoñez (Balthier)** | **0000...0000** |

**Note:** This is the **GENESIS revision** of the LSB registry. All subsequent versions reference this immutable baseline.

---

## 3. CHANGES FROM GENESIS (Audit Log)

| ID | Change | Description | Status |
|----|--------|-------------|--------|
| **INIT-001** | Registry Creation | Initial specification of AST primitives, value types, and binary format | FROZEN |
| **INIT-002** | Multi-language Design | Trilingual lexer architecture (es/en/zh) with static hash table | FROZEN |
| **INIT-003** | Resolution Rules | R1-R7 defined for deterministic compilation | FROZEN |
| **INIT-004** | Binary Format Contract | 4-byte header, 6-byte nodes, string table at EOF | FROZEN |

---

## 4. AST PRIMITIVES (7 Nodes)

All `.lyc` constructions reduce to these primitives. No exceptions.

| Code | Primitive | Parameters | Semantics |
|------|-----------|------------|-----------|
| `0x10` | `LYC_LAYER` | `name: str, children: [Node]` | Logical container. No cascade effect. |
| `0x11` | `LYC_ENDLAYER` | — | Optional closure marker (debug) |
| `0x20` | `LYC_RULE` | `prop_type: u8, name_id: u16, value: u24` | Property with resolved value |
| `0x30` | `LYC_LOOP` | `count: u16, iterator: str, body: [Node]` | Unrollable loop at compile time |
| `0x31` | `LYC_ENDLOOP` | — | Loop end marker |
| `0x40` | `LYC_VAR` | `name_id: u16, value: Value` | Static variable (root scope) |
| `0x50` | `LYC_CAL` | `expr: str, result: u24` | Arithmetic expression resolved |

**Note:** `LYC_ANIMATE` and `LYC_KEY` are modeled as `LYC_LOOP` + temporal rules (phase 2).

---

## 5. VALUE TYPES (`Value`)

All values resolve to **uint24** (3 bytes) in the `.lsb` binary node.

| AST Type | Intermediate Representation | `.lsb` Binary | Source Example |
|----------|----------------------------|---------------|----------------|
| `Color` | `uint32_t` RGBA LE | `uint24` (no alpha) or `uint32` (with alpha) | `#3498db` → `0xDB9834` |
| `Length` | `(i32 val, u8 unit)` | `uint24` encoded: `[val:20][unit:4]` | `16px` → `0x010010` |
| `Angle` | `f32` degrees | `uint24`: degrees × 100 (fixed point) | `45.5°` → `0x00011C3` |
| `Percent` | `f32` 0.0–1.0 | `uint24`: value × 16777215 | `50%` → `0x7FFFFF` |
| `Keyword` | `u8` enum | `uint24`: direct code | `auto` → `0x000001` |
| `VarRef` | `str` name | — | Resolved at compile time (R1) |
| `CalExpr` | Expression AST | `uint24`: evaluated result | `cal(16*2)` → `0x000020` |

---

## 6. RESOLUTION RULES (R1–R7)

| Rule | Name | Description | Verification Target |
|------|------|-------------|---------------------|
| **R1** | Static Variables | `var(--x)` resolved at compile time. Error if undeclared. | `eval.c` lines 1-180 |
| **R2** | No Cascade | No specificity. Last rule wins. | `emit.c` lines 1-50 |
| **R3** | Normalized Units | `1em = 16px`. `%` and `vw` remain symbolic. | `eval.c` lines 50-100 |
| **R4** | Color as Integer | No strings at runtime. RGBA LE. | `emit.c` lines 50-100 |
| **R5** | Unrolled Loops | `LYC_LOOP` → N flat nodes in `.lsb` | `unroll.c` lines 1-120 |
| **R6** | Nesting → Flat | Nested layers flatten to sequence. | `unroll.c` lines 50-120 |
| **R7** | Immutable String-Table | Deduplicated, append-only, at end of file. | `emit.c` lines 100-150 |

---

## 7. `.lsb` BINARY FORMAT (Immutable Contract)

### 7.1 Header (4 bytes)


Offset 0: 0x4C ('L')
Offset 1: 0x53 ('S')
Offset 2: 0x42 ('B')
Offset 3: 0x01 (version 1)


### 7.2 Node (exactly 6 bytes)


Byte 0:   [TTTTVVVV]  T = type (4 bits), V = variant (4 bits)
Bytes 1–2: uint16_t name_id (little-endian)
Bytes 3–5: uint24_t value (little-endian, 3 bytes)


**C Packing:**

typedef struct __attribute__((packed)) {
    uint8_t  type_var;
    uint16_t name_id;
    uint8_t  value[3];  // manual uint24
} LSB_Node;


### 7.3 String Table (End of File)


uint16_t count                    // number of strings
uint16_t offset[count]            // offsets from end of count
uint8_t  data[...]                // null-terminated UTF-8 strings


---

## 8. MULTI-LANGUAGE (es / en / zh)

The AST is language-agnostic. The lexer normalizes trilingual lexemes to unique tokens.

| Token | English | Spanish | Chinese | Code |
|-------|---------|---------|---------|------|
| `LAYER` | `layer` | `capa` | `层` | `0x10` |
| `RULE` | `rule` | `regla` | `规` | `0x20` |
| `COLOR` | `color` | `color` | `色` | `0x21` |
| `LENGTH` | `length` | `longitud` | `长` | `0x22` |
| `LOOP` | `loop` | `bucle` | `循环` | `0x30` |
| `CAL` | `cal` | `cal` | `算` | `0xE0` |
| `IDX` | `idx` | `idx` | `序` | `0xE1` |
| `PROGRESS` | `progress` | `progreso` | `进` | `0xE2` |
| `SIN` | `sin` | `sin` | `正弦` | `0xE3` |
| `COS` | `cos` | `cos` | `余弦` | `0xE4` |

Complete table: `src/lexer_hash.h` (generated by `bootstrap/gen_lex_hash.c`)

---

## 9. IMPLEMENTATION CONSTRAINTS

| Limit | Value | Justification |
|-------|-------|---------------|
| Max nodes | 4096 | `Node pool[4096]` static |
| Total memory | ≤ 64 KB | Pool + string table + stack |
| Nesting depth | 32 | Fixed recursive stack |
| Identifier length | 63 chars | `uint8_t` length in string table |
| Max loop iterations | 256 | Prevents combinatorial explosion |
| Heap usage | — | `malloc` prohibited |

---

## 10. EXAMPLE: Complete Transformation

### Input (Spanish)


capa root {
  regla color: #FF0000;
  bucle 3 {
    capa item {
      regla rotate: cal(120 * idx());
    }
  }
}


### AST (Intermediate)


LYC_LAYER "root"
  LYC_RULE COLOR "color" #FF0000
  LYC_LOOP 3 "i"
    LYC_LAYER "item"
      LYC_RULE ANGLE "rotate" cal(120*idx())


### `.lsb` Binary (Hexdump - REV1 Format)

4C 53 42 01                    # header (4 bytes)
12 00 00 FF 00 00              # LAYER "root", name_id=0
22 21 01 FF 00 00              # RULE COLOR "color", value=0xFF0000
30 03 00 00 00 00              # LOOP 3, iterator_id=0
12 02 00 00 00 00              # LAYER "item", name_id=2
22 23 03 00 00 00              # RULE ANGLE "rotate", 120*0=0
... (repeated 3 times with idx = 1, 2)
[string-table at end]

---

## 11. IMPLEMENTATION BINDING (PLANNED)

| Component | File | Status | Rules | Lines (Est.) |
|-----------|------|--------|-------|--------------|
| Lexer | `src/lexer.c` | 🔄 PLANNED | Multi-language | ~150 |
| AST Pool | `src/ast.c` | 🔄 PLANNED | No heap | ~100 |
| Parser | `src/parser.c` | 🔄 PLANNED | R1–R2 | ~250 |
| Unroll | `src/unroll.c` | 🔄 PLANNED | R5–R6 | ~120 |
| Eval | `src/eval.c` | 🔄 PLANNED | R3–R4 | ~180 |
| Emit | `src/emit.c` | 🔄 PLANNED | R7 | ~150 |

**Total Est.:** ~1,100 lines C99

Bindings JSON: `registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json` (to be generated)

---

## 12. REVISION CHAIN

| Version | Registry-ID | Date | Status | Prev-Hash |
|---------|-------------|------|--------|-----------|
| **REV1-FROZEN** | **LSB-RE-20260206-0001-AST-SPEC** | **2026-02-06** | **Design frozen** | **0000...0000** |
| REV2-COMPLETED | LSB-RE-20260217-0002-AST-SPEC | 2026-02-17 | Implementation | [SHA3-256 of REV1] |
| REV3-LOADER | — | — | Angular/TS loader | — |

Genesis: `0000000000000000000000000000000000000000000000000000000000000000`

---

## 13. REFERENCES

- **License (EN):** `registry/legal/LSB-PRIVATE-1.0.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **License (ES):** `registry/legal/LSB-PRIVATE-1.0.es.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **License (ZH):** `registry/legal/LSB-PRIVATE-1.0.zh.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Audit Trail:** `registry/audit/LSB-RE-20260206-0001-AST-SPEC.chain.json` (to be generated)
- **Bindings:** `registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json` (to be generated)
- **Implementation:** `lsb/src/` (to be implemented)
- **Binary specification:** This document
- **Next Version:** `LSB-RE-20260217-0002-AST-SPEC` (REV2-COMPLETED)

---

## 📋 Pre-Hash Checklist (Execute Before Freezing)

Before generating final `Hash-Value`:

- [ ] Remove this checklist section entirely (lines ## 14 to end)
- [ ] Remove line: `Hash-Value: [PENDING: generate post-freeze]`
- [ ] Remove line: `Binding-Commit: [PENDING: first implementation commit]`
- [ ] Ensure Unix line endings (LF)
- [ ] Ensure UTF-8 encoding without BOM
- [ ] Ensure exactly one newline at end of file
- [ ] No trailing whitespace on any line
- [ ] Run `sha3sum -a 256 LSB-RE-20260206-0001-AST-SPEC.md` to generate hash
- [ ] Insert hash in `Hash-Value:` field
- [ ] Update `Binding-Commit:` with first commit hash when available
- [ ] Execute: `git tag -a rev1-frozen -m "LSB REV1-FROZEN design baseline"`

---

**End of Specification LSB-RE-20260206-0001-AST-SPEC**
**Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier). All Rights Reserved.**
