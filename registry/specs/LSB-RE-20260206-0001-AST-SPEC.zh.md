---
Registry-ID: LSB-RE-20260206-0001-AST-SPEC
Version: REV1-FROZEN
Date: 2026-02-06T14:32:00Z
Author: Sebastian Ordoñez (Balthier) <soadj118@gmail.com>
Owner: Sebastian Ordoñez (道德作者及权利持有人)
Alias: Balthier
Status: FROZEN-DESIGN
Scope: LayerStylesBase (.lyc → .lsb) 抽象语义模型 - 设计基线
Languages: es, en, zh
Canonical-Lang: en
Hash-Algo: SHA3-256
Hash-Value: [待定: 冻结后生成]
Prev-Hash: 0000000000000000000000000000000000000000000000000000000000000000
Legal-Framework: LSB-PRIVATE-1.0
Legal-Documents:
  en: registry/legal/LSB-PRIVATE-1.0.md
  es: registry/legal/LSB-PRIVATE-1.0.es.md
  zh: registry/legal/LSB-PRIVATE-1.0.zh.md
Copyright: (c) 2023-2026 Sebastian Ordoñez (Balthier)
Jurisdiction: 国际（备用: 美国-加州 / 欧盟）
Binding-Commit: [待定: 首次实现提交]
Classification: RESTRICTED
Audit-Trail: registry/audit/LSB-RE-20260206-0001-AST-SPEC.chain.json
Bindings: registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json
Contact: soadj118@gmail.com
GitHub: @Seb3rhjck
---

# LSB-RE-20260206-0001-AST-SPEC
## Layer Styles Base 抽象语义模型 (ASM)

**执行摘要**  
将三语源代码（西/英/中）转换为规范 `.lsb` 二进制格式的抽象语法树规范。本修订版建立实施的**设计基线**。绝对优先：确定性、可审计性、零运行时。

---

## 1. 版权及归属

版权所有 (c) 2023-2026 Sebastian Ordoñez (Balthier)
保留所有权利。

创作者简介:
- 法定姓名: Sebastian Ordoñez
- 专业别名: Balthier
- 技术简介: 业余程序员，自学成才。[LayerCSS] .lyc 
  [LayerStyleBasic] .lsb、WordPress + Elementor 支持、Angular TS、
  CLI + Firebase、基础 Cordova、Linux 命令行的创造者。
- 哲学: 科学虚无主义及共情导向。最大客观性，零假设。
- 联系方式: soadj118@gmail.com
- GitHub: @Seb3rhjck

如需归属确认，请通过电子邮件或 GitHub 联系。

---

## 2. 修订历史及审计追踪

| 版本 | Registry-ID | 日期 | 状态 | 作者 | 前序哈希 |
|------|-------------|------|------|------|----------|
| **创世纪** | — | — | 概念 | Balthier | 0000...0000 |
| **REV1-FROZEN** | **LSB-RE-20260206-0001-AST-SPEC** | **2026-02-06** | **设计冻结** | **Sebastian Ordoñez (Balthier)** | **0000...0000** |

**注:** 这是 LSB 注册表的**创世纪修订版**。所有后续版本均引用此不可变基线。

---

## 3. 创世纪以来的变更（审计日志）

| ID | 变更 | 描述 | 状态 |
|----|------|------|------|
| **INIT-001** | 注册表创建 | AST 基元、值类型及二进制格式的初始规范 | FROZEN |
| **INIT-002** | 多语言设计 | 带静态哈希表的三语词法分析器架构（西/英/中） | FROZEN |
| **INIT-003** | 解析规则 | 确定性编译的 R1-R7 定义 | FROZEN |
| **INIT-004** | 二进制格式契约 | 4 字节头部、6 字节节点、文件末尾字符串表 | FROZEN |

---

## 4. AST 基元（7 个节点）

所有 `.lyc` 构造均归约为这些基元。无例外。

| 代码 | 基元 | 参数 | 语义 |
|------|------|------|------|
| `0x10` | `LYC_LAYER` | `name: str, children: [Node]` | 逻辑容器。无级联效应。 |
| `0x11` | `LYC_ENDLAYER` | — | 可选闭包标记（调试） |
| `0x20` | `LYC_RULE` | `prop_type: u8, name_id: u16, value: u24` | 具有解析值的属性 |
| `0x30` | `LYC_LOOP` | `count: u16, iterator: str, body: [Node]` | 编译时可展开的循环 |
| `0x31` | `LYC_ENDLOOP` | — | 循环结束标记 |
| `0x40` | `LYC_VAR` | `name_id: u16, value: Value` | 静态变量（根作用域） |
| `0x50` | `LYC_CAL` | `expr: str, result: u24` | 已解析的算术表达式 |

**注:** `LYC_ANIMATE` 和 `LYC_KEY` 建模为 `LYC_LOOP` + 时间规则（第 2 阶段）。

---

## 5. 值类型 (`Value`)

所有值在 `.lsb` 二进制节点中解析为 **uint24**（3 字节）。

| AST 类型 | 中间表示 | `.lsb` 二进制 | 源示例 |
|----------|----------|---------------|--------|
| `Color` | `uint32_t` RGBA LE | `uint24`（无 Alpha）或 `uint32`（有 Alpha） | `#3498db` → `0xDB9834` |
| `Length` | `(i32 val, u8 unit)` | `uint24` 编码: `[val:20][unit:4]` | `16px` → `0x010010` |
| `Angle` | `f32` 度 | `uint24`: 度 × 100（定点） | `45.5°` → `0x00011C3` |
| `Percent` | `f32` 0.0–1.0 | `uint24`: 值 × 16777215 | `50%` → `0x7FFFFF` |
| `Keyword` | `u8` 枚举 | `uint24`: 直接代码 | `auto` → `0x000001` |
| `VarRef` | `str` 名称 | — | 编译时解析 (R1) |
| `CalExpr` | 表达式 AST | `uint24`: 求值结果 | `cal(16*2)` → `0x000020` |

---

## 6. 解析规则 (R1–R7)

| 规则 | 名称 | 描述 | 验证目标 |
|------|------|------|----------|
| **R1** | 静态变量 | `var(--x)` 编译时解析。未声明则报错。 | `eval.c` 第 1-180 行 |
| **R2** | 无级联 | 无特异性。最后规则胜出。 | `emit.c` 第 1-50 行 |
| **R3** | 归一化单位 | `1em = 16px`。`%` 和 `vw` 保持符号。 | `eval.c` 第 50-100 行 |
| **R4** | 颜色作为整数 | 运行时无字符串。RGBA LE。 | `emit.c` 第 50-100 行 |
| **R5** | 展开循环 | `LYC_LOOP` → `.lsb` 中 N 个扁平节点 | `unroll.c` 第 1-120 行 |
| **R6** | 嵌套 → 扁平 | 嵌套层扁平化为序列。 | `unroll.c` 第 50-120 行 |
| **R7** | 不可变字符串表 | 去重，仅追加，文件末尾。 | `emit.c` 第 100-150 行 |

---

## 7. `.lsb` 二进制格式（不可变契约）

### 7.1 头部（4 字节）

偏移 0: 0x4C ('L')
偏移 1: 0x53 ('S')
偏移 2: 0x42 ('B')
偏移 3: 0x01 (版本 1)

### 7.2 节点（正好 6 字节）

字节 0:   [TTTTVVVV]  T = 类型 (4 位), V = 变体 (4 位)
字节 1–2: uint16_t name_id (小端序)
字节 3–5: uint24_t value (小端序, 3 字节)

**C 语言打包:**

typedef struct __attribute__((packed)) {
    uint8_t  type_var;
    uint16_t name_id;
    uint8_t  value[3];  // 手动 uint24
} LSB_Node;

### 7.3 字符串表（文件末尾）

uint16_t count                    // 字符串数量
uint16_t offset[count]            // 从 count 末尾开始的偏移
uint8_t  data[...]                // 以 null 结尾的 UTF-8 字符串

---

## 8. 多语言（西 / 英 / 中）

AST 与语言无关。词法分析器将三语词法单元规范化为唯一标记。

| 标记 | 英语 | 西班牙语 | 中文 | 代码 |
|------|------|----------|------|------|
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

完整表: `src/lexer_hash.h`（由 `bootstrap/gen_lex_hash.c` 生成）

---

## 9. 实现约束

| 限制 | 值 | 理由 |
|------|-----|------|
| 最大节点数 | 4096 | 静态 `Node pool[4096]` |
| 总内存 | ≤ 64 KB | 池 + 字符串表 + 栈 |
| 嵌套深度 | 32 | 固定递归栈 |
| 标识符长度 | 63 字符 | 字符串表中的 `uint8_t` 长度 |
| 最大循环迭代 | 256 | 防止组合爆炸 |
| 堆使用 | — | 禁止 `malloc` |

---

## 10. 示例: 完整转换

### 输入（西班牙语示例）

capa root {
  regla color: #FF0000;
  bucle 3 {
    capa item {
      regla rotate: cal(120 * idx());
    }
  }
}

### AST（中间表示）

LYC_LAYER "root"
  LYC_RULE COLOR "color" #FF0000
  LYC_LOOP 3 "i"
    LYC_LAYER "item"
      LYC_RULE ANGLE "rotate" cal(120*idx())

### `.lsb` 二进制（十六进制转储 - REV1 格式）

4C 53 42 01                    # 头部 (4 字节)
12 00 00 FF 00 00              # LAYER "root", name_id=0
22 21 01 FF 00 00              # RULE COLOR "color", value=0xFF0000
30 03 00 00 00 00              # LOOP 3, iterator_id=0
12 02 00 00 00 00              # LAYER "item", name_id=2
22 23 03 00 00 00              # RULE ANGLE "rotate", 120*0=0
... (重复 3 次，idx = 1, 2)
[字符串表在末尾]

---

## 11. 实现绑定（计划中）

| 组件 | 文件 | 状态 | 规则 | 行数（估计） |
|------|------|------|------|--------------|
| 词法分析器 | `src/lexer.c` | 🔄 计划中 | 多语言 | ~150 |
| AST 池 | `src/ast.c` | 🔄 计划中 | 无堆 | ~100 |
| 解析器 | `src/parser.c` | 🔄 计划中 | R1–R2 | ~250 |
| 展开器 | `src/unroll.c` | 🔄 计划中 | R5–R6 | ~120 |
| 求值器 | `src/eval.c` | 🔄 计划中 | R3–R4 | ~180 |
| 发射器 | `src/emit.c` | 🔄 计划中 | R7 | ~150 |

**估计总计:** ~1,100 行 C99

Bindings JSON: `registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json`（待生成）

---

## 12. 修订链

| 版本 | Registry-ID | 日期 | 状态 | 前序哈希 |
|------|-------------|------|------|----------|
| **REV1-FROZEN** | **LSB-RE-20260206-0001-AST-SPEC** | **2026-02-06** | **设计冻结** | **0000...0000** |
| REV2-COMPLETED | LSB-RE-20260217-0002-AST-SPEC | 2026-02-17 | 实现 | [REV1 的 SHA3-256] |
| REV3-LOADER | — | — | Angular/TS 加载器 | — |

创世纪: `0000000000000000000000000000000000000000000000000000000000000000`

---

## 13. 参考

- **许可证 (EN):** `registry/legal/LSB-PRIVATE-1.0.md` | 哈希: `LSB-LEGAL-20260217-0001-PRIVATE`
- **许可证 (ES):** `registry/legal/LSB-PRIVATE-1.0.es.md` | 哈希: `LSB-LEGAL-20260217-0001-PRIVATE`
- **许可证 (ZH):** `registry/legal/LSB-PRIVATE-1.0.zh.md` | 哈希: `LSB-LEGAL-20260217-0001-PRIVATE`
- **审计追踪:** `registry/audit/LSB-RE-20260206-0001-AST-SPEC.chain.json`（待生成）
- **绑定:** `registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json`（待生成）
- **实现:** `lsb/src/`（待实现）
- **二进制规范:** 本文档
- **下一版本:** `LSB-RE-20260217-0002-AST-SPEC` (REV2-COMPLETED)

---

## 14. 哲学注记

> *"Ang hindi marunong lumingon sa pinanggalingan, hindi makararating sa paroroonan."*
> 
> *(不懂回顾过去的人，无法到达目的地。)*
> 
> 基础已奠定。前进的道路需要在实施挑战出现时回顾此基线。

**最大客观性。零假设。**

---

## 📋 冻结前检查清单

生成最终 `Hash-Value` 前:

- [ ] 完全删除此检查清单部分（第 ## 14 行至末尾）
- [ ] 删除行: `Hash-Value: [待定: 冻结后生成]`
- [ ] 删除行: `Binding-Commit: [待定: 首次实现提交]`
- [ ] 确保 Unix 行尾 (LF)
- [ ] 确保 UTF-8 编码无 BOM
- [ ] 确保文件末尾正好一个新行
- [ ] 行尾无尾随空格
- [ ] 执行 `sha3sum -a 256 LSB-RE-20260206-0001-AST-SPEC.zh.md` 生成哈希
- [ ] 在 `Hash-Value:` 字段插入哈希
- [ ] 有首个提交哈希时更新 `Binding-Commit:`
- [ ] 执行: `git tag -a rev1-frozen-zh -m "LSB REV1-FROZEN design baseline (ZH)"`

---

**规范结束 LSB-RE-20260206-0001-AST-SPEC**
**版权所有 (c) 2023-2026 Sebastian Ordoñez (Balthier)。保留所有权利。**
