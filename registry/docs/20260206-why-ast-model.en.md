# Decision: LSB AST Model (2026-02-06-REV1)

## Identifier  
`LSB-RE-20260206-0001-AST-SPEC`

## Motivation  
Ensure:
1. Bit-for-bit equivalence between `.lyc` (web DSL) and `.lsc` (native C runtime).
2. Canonical binary format ≤6 bytes/node, zero heap usage.
3. Tri-language source (en/es/zh) converging to identical AST.
4. Full compile-time resolution: loop unrolling, `cal()`, `idx()`, `progress()`, `sin/cos` → uint24.

## Rejected alternatives  
- **Intermediate JSON**: high overhead, requires heap.  
- **Dynamic pointers**: incompatible with nolibc environments.  
- **Preserved nesting**: violates R2 (no cascade).  
- **Runtime animations**: fractals must be resolved at compile time.

## Key specification  
- Binary node: exactly 6 bytes (type, name-id, uint24 value).  
- Deduplicated string-table at file tail.  
- Static pool of 4096 nodes (no malloc).  
- Pipeline: `.lyc` → lexer → parser → unroll → eval → emit → `.lsb`.

## Rules R1–R7  
R1: Static variables  
R2: No cascade  
R3: Normalized units  
R4: Color as uint24 RGBA LE  
R5: Loops unrolled  
R6: Nesting → flat layers  
R7: Immutable string-table

## Measurable impact  
- Node size: 6 B  
- `lyc2lsb` runtime: ≤ 50 KB  
- Compile time: < 10 ms (1000 nodes)  
- Validation: O(n), single pass

## Conclusion  
This model is the minimal sufficient foundation to express complex styles in `.lyc` and compile to a deterministic, portable, auditable `.lsb`.  
**Absolute priority: correct .lsb. .lyc is disposable syntactic sugar.**