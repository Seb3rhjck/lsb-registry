---
Registry-ID: LSB-RE-20260217-0002-AST-SPEC
Version: REV2-COMPLETED
Date: 2026-02-17T14:32:00Z
Author: Sebastian Ordoñez (Balthier) <soadj118@gmail.com>
Owner: Sebastian Ordoñez (Moral Author and Title Holder)
Alias: Balthier
Status: COMPLETED-STABLE
Scope: LayerStylesBase 抽象语法树语义模型 (.lyc → .lsb) - 稳定版 v0.2
Languages: es, en, zh
Canonical-Lang: en
Hash-Algo: SHA3-256
Hash-Value: [待定: 冻结后生成]
Prev-Hash: [REV1-FROZEN 的 SHA3-256 哈希值，冻结后填入]
Legal-Framework: LSB-PRIVATE-1.0
Legal-Documents:
  en: registry/legal/LSB-PRIVATE-1.0.md
  es: registry/legal/LSB-PRIVATE-1.0.es.md
  zh: registry/legal/LSB-PRIVATE-1.0.zh.md
Copyright: (c) 2023-2026 Sebastian Ordoñez (Balthier)
Jurisdiction: 国际（备用：美国加州 / 欧盟）
Binding-Commit: [待定: 生成哈希后执行 git tag v0.2-stable]
Classification: RESTRICTED
Audit-Trail: registry/audit/LSB-RE-20260217-0002-audit.chain.json
Bindings: registry/bindings/LSB-RE-20260217-0002-bindings.json
Contact: soadj118@gmail.com
GitHub: @Seb3rhjck
---

# LSB-RE-20260217-0002-AST-SPEC
## Layer Styles Base 抽象语义模型 (ASM) v0.2

**执行摘要**  
本规范定义了将三种语言（西班牙语/英语/中文）的源代码转换为标准 `.lsb` 二进制格式的抽象语法树（AST）。本修订版记录了在 REV1 实现阶段发现并解决的**关键身份丢失、表达式解析和上下文求值错误**后的稳定实现。绝对优先：确定性、可审计性、零运行时开销。

---

## 1. 版权与署名

版权所有 (c) 2023-2026 Sebastian Ordoñez (Balthier)
保留所有权利。

创作者档案：
- 法定姓名：Sebastian Ordoñez
- 专业别名：Balthier
- 技术背景：业余程序员，自学成才。[LayerCSS] .lyc 和 [LayerStyleBasic] .lsb 
  的创造者，WordPress + Elementor 支持，Angular TS，CLI + Firebase，基础 
  Cordova，Linux 命令行。
- 哲学理念：科学虚无主义与同理心导向。最大客观性，零假设。
- 联系方式：soadj118@gmail.com
- GitHub：@Seb3rhjck

如需署名确认，请通过电子邮件或 GitHub 联系。

---

## 2. 修订历史与审计追踪

| 版本 | 注册标识 | 日期 | 状态 | 作者 | 前序哈希 |
|------|----------|------|------|------|----------|
| **创世版** | — | — | 概念 | Balthier | 0000...0000 |
| **REV1-冻结** | LSB-RE-20260206-0001-AST-SPEC | 2026-02-06 | 设计冻结 | Balthier | [REV1 的 SHA3-256] |
| **REV2-完成** | LSB-RE-20260217-0002-AST-SPEC | 2026-02-17 | 稳定实现 | Sebastian Ordoñez (Balthier) | [REV1-FROZEN 的 SHA3-256] |

**注：** REV1-FROZEN 作为设计基线保持不可变。REV2-COMPLETED 记录实现修正，不使 REV1 失效。

---

## 3. 自 REV1-FROZEN 的变更（审计日志）

### 3.1 二进制格式演进
- **REV1：** 4 字节头部（`LSB` + 版本）
- **REV2：** 6 字节头部（`LSB` + 版本 + `node_count: u16`）
- **理由：** 无需完整解析即可随机访问字符串表

### 3.2 关键错误修复（实现阶段）

| 编号 | 错误 | 症状 | 根本原因 | 解决方案 | 修改文件 |
|------|------|------|----------|----------|----------|
| **BUG-001** | 词法身份丢失 | 层命名为 `"anon"`，规则为 `"prop"` | `Token.start` 初始化为 `NULL` | 在 `lexer_next()` 中显式赋值 | `lexer.c` |
| **BUG-002** | 表达式解析失败 | 求值器中 `cal(...)` 为空 | 解析器缺乏源缓冲区访问 | 添加 `const char *source_buf` 参数，偏移计算 | `parser.c` |
| **BUG-003** | 上下文求值失败 | `idx()` 始终返回 `0` | 递归重置索引计数器 | 从父层名称执行 `extract_layer_index()` | `eval.c` |

### 3.3 联系信息更正
- **REV1：** `balthier@layer.style`（占位符）
- **REV2：** `soadj118@gmail.com`（已验证）

### 3.4 文档增补
- 第 1 节：版权与署名（新增）
- 第 2 节：修订历史与审计追踪（新增）
- 第 3 节：自 REV1-FROZEN 的变更（新增）
- 第 12 节：实证验证（新增）
- 第 14 节：哲学注记（新增）

---

## 4. AST 原语（7 个节点）【自 REV1 未变更】

所有 `.lyc` 构造均归约为这些原语。无例外。

| 代码 | 原语 | 参数 | 语义 |
|------|------|------|------|
| `0x10` | `LYC_LAYER` | `name: str, children: [Node]` | 逻辑容器。无级联效应。 |
| `0x11` | `LYC_ENDLAYER` | — | 可选闭合标记（调试） |
| `0x20` | `LYC_RULE` | `prop_type: u8, name_id: u16, value: u24` | 具有解析值的属性 |
| `0x30` | `LYC_LOOP` | `count: u16, iterator: str, body: [Node]` | 编译时可展开的循环 |
| `0x31` | `LYC_ENDLOOP` | — | 循环结束标记 |
| `0x40` | `LYC_VAR` | `name_id: u16, value: Value` | 静态变量（根作用域） |
| `0x50` | `LYC_CAL` | `expr: str, result: u24` | 算术表达式解析结果 |

**注：** `LYC_ANIMATE` 和 `LYC_KEY` 建模为 `LYC_LOOP` + 时间规则（第 2 阶段）。

---

## 5. 值类型（`Value`）【自 REV1 未变更】

所有值在 `.lsb` 二进制节点中解析为 **uint24**（3 字节）。

| AST 类型 | 中间表示 | `.lsb` 二进制 | 源示例 |
|----------|----------|---------------|--------|
| `Color` | `uint32_t` RGBA LE | `uint24`（无透明度）或 `uint32`（有透明度） | `#3498db` → `0xDB9834` |
| `Length` | `(i32 val, u8 unit)` | `uint24` 编码：`[val:20][unit:4]` | `16px` → `0x010010` |
| `Angle` | `f32` 度 | `uint24`：度 × 100（定点） | `45.5°` → `0x00011C3` |
| `Percent` | `f32` 0.0–1.0 | `uint24`：值 × 16777215 | `50%` → `0x7FFFFF` |
| `Keyword` | `u8` 枚举 | `uint24`：直接代码 | `auto` → `0x000001` |
| `VarRef` | `str` 名称 | — | 编译时解析（R1） |
| `CalExpr` | 表达式 AST | `uint24`：求值结果 | `cal(16*2)` → `0x000020` |

---

## 6. 解析规则（R1–R7）【自 REV1 未变更】

| 规则 | 名称 | 描述 | 验证 |
|------|------|------|------|
| **R1** | 静态变量 | 编译时解析 `var(--x)`。未声明时报错。 | `eval.c` 第 1–180 行 |
| **R2** | 无级联 | 无特异性。最后规则生效。 | `emit.c` 第 1–50 行 |
| **R3** | 归一化单位 | `1em = 16px`。`%` 和 `vw` 保持符号。 | `eval.c` 第 50–100 行 |
| **R4** | 颜色作为整数 | 运行时无字符串。RGBA LE。 | `emit.c` 第 50–100 行 |
| **R5** | 展开循环 | `LYC_LOOP` → `.lsb` 中 N 个扁平节点 | `unroll.c` 第 1–120 行 |
| **R6** | 嵌套 → 扁平 | 嵌套层扁平化为序列。 | `unroll.c` 第 50–120 行 |
| **R7** | 不可变字符串表 | 去重，仅追加，位于文件末尾。 | `emit.c` 第 100–150 行 |

---

## 7. `.lsb` 二进制格式（REV2 扩展）

### 7.1 头部（6 字节扩展）【自 REV1 变更】

偏移 0: 0x4C ('L')
偏移 1: 0x53 ('S')
偏移 2: 0x42 ('B')
偏移 3: 0x01（版本 1）
偏移 4–5: uint16_t node_count（小端序）  【REV2 新增】

**向后兼容性：** 期望 4 字节头部的读取器仍可通过忽略字节 4–5 进行解析，但字符串表访问需要完整文件扫描。

### 7.2 节点（恰好 6 字节）【自 REV1 未变更】

字节 0:   [TTTTVVVV]  T = 类型（4 位），V = 变体（4 位）
字节 1–2: uint16_t name_id（小端序）
字节 3–5: uint24_t value（小端序，3 字节）

**C 语言打包：**

typedef struct __attribute__((packed)) {
    uint8_t  type_var;
    uint16_t name_id;
    uint8_t  value[3];  // 手动 uint24
} LSB_Node;

### 7.3 字符串表（文件末尾）【自 REV1 未变更】

uint16_t count                    // 字符串数量
uint16_t offset[count]            // 自 count 末尾的偏移
uint8_t  data[...]                // 以 null 结尾的 UTF-8 字符串

---

## 8. 多语言（es / en / zh）【自 REV1 未变更】

AST 与语言无关。词法分析器将三语词元归一化为唯一标记。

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

完整表：`src/lexer_hash.h`（由 `bootstrap/gen_lex_hash.c` 生成）

---

## 9. 实现约束【自 REV1 未变更】

| 限制 | 值 | 理由 |
|------|-----|------|
| 最大节点数 | 4096 | `Node pool[4096]` 静态 |
| 总内存 | ≤ 64 KB | 池 + 字符串表 + 栈 |
| 嵌套深度 | 32 | 固定递归栈 |
| 标识符长度 | 63 字符 | 字符串表中的 `uint8_t` 长度 |
| 最大循环迭代 | 256 | 防止组合爆炸 |
| 堆使用 | — | 核心禁止 `malloc` |

---

## 10. 示例：完整转换【自 REV1 未变更】

### 输入（西班牙语）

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

### `.lsb` 二进制（十六进制转储）

4C 53 42 01 07 00              # 头部 + node_count=7 【REV2 格式】
12 00 00 FF 00 00              # LAYER "root", name_id=0
22 21 01 FF 00 00              # RULE COLOR "color", value=0xFF0000
30 03 00 00 00 00              # LOOP 3, iterator_id=0
12 02 00 00 00 00              # LAYER "item", name_id=2
22 23 03 00 00 00              # RULE ANGLE "rotate", 120*0=0
22 23 03 78 00 00              # RULE ANGLE "rotate", 120*1=120
22 23 03 F0 00 00              # RULE ANGLE "rotate", 120*2=240
[字符串表在末尾]

---

## 11. 实现绑定（已完成）

| 组件 | 文件 | 状态 | 规则 | 行数 |
|------|------|------|------|------|
| 词法分析器 | `src/lexer.c` | ✅ 已完成 | 多语言 | ~150 |
| AST 池 | `src/ast.c` | ✅ 已完成 | 无堆 | ~100 |
| 解析器 | `src/parser.c` | ✅ 已完成 | R1–R2 | ~250 |
| 展开器 | `src/unroll.c` | ✅ 已完成 | R5–R6 | ~120 |
| 求值器 | `src/eval.c` | ✅ 已完成 | R3–R4 | ~180 |
| 发射器 | `src/emit.c` | ✅ 已完成 | R7 | ~150 |

**总计：** ~1,100 行 C99

绑定 JSON：`registry/bindings/LSB-RE-20260217-0002-bindings.json`  
审计链：`registry/audit/LSB-RE-20260217-0002-audit.chain.json`

---

## 12. 实证验证（火测试）【REV2 新增】

**输入（`mandala.es.lyc`）：**

capa root {
  regla color: #FF0000;
  bucle 3 {
    capa item { regla rotate: cal(120 * idx()); }
  }
}

**预期 vs. 获得：**

| 迭代 | 生成层 | 表达式 | 计算 | 十六进制值 | 状态 |
|------|--------|--------|------|------------|------|
| 0 | `item` | `120 * 0` | 0 | `00 00 00` | ✅ 正常 |
| 1 | `item_1` | `120 * 1` | 120 | `78 00 00` | ✅ 正常 |
| 2 | `item_2` | `120 * 2` | 240 | `F0 00 00` | ✅ 正常 |

**十六进制转储证据：**

00000030  26 03 00 78 00 00 ...  <-- 0x78 (120) 确认
00000040  26 03 00 f0 00 00 ...  <-- 0xF0 (240) 确认

---

## 13. 修订链（已更新）

| 版本 | 注册标识 | 日期 | 状态 | 前序哈希 |
|------|----------|------|------|----------|
| REV1-冻结 | LSB-RE-20260206-0001-AST-SPEC | 2026-02-06 | 设计冻结 | [SHA3-256] |
| **REV2-完成** | **LSB-RE-20260217-0002-AST-SPEC** | **2026-02-17** | **稳定版 v0.2** | [REV1 的 SHA3-256] |
| REV3-加载器 | — | — | Angular/TS 加载器 (`lsb2css`) | — |

---

## 14. 参考

- **许可证（英文）：** `registry/legal/LSB-PRIVATE-1.0.md` | 哈希：`LSB-LEGAL-20260217-0001-PRIVATE`
- **许可证（西班牙文）：** `registry/legal/LSB-PRIVATE-1.0.es.md` | 哈希：`LSB-LEGAL-20260217-0001-PRIVATE`
- **许可证（中文）：** `registry/legal/LSB-PRIVATE-1.0.zh.md` | 哈希：`LSB-LEGAL-20260217-0001-PRIVATE`
- **审计追踪：** `registry/audit/LSB-RE-20260217-0002-audit.chain.json` | 哈希：`LSB-AUDIT-20260217-0002`
- **绑定：** `registry/bindings/LSB-RE-20260217-0002-bindings.json` | 哈希：`LSB-BINDINGS-20260217-0002-COMPILER`
- **实现：** `lsb/src/`
- **二进制规范：** 本文档
- **上一版本（不可变）：** `LSB-RE-20260206-0001-AST-SPEC`

---

## 15. 哲学注记【REV2 新增】

> *"Ang hindi marunong lumingon sa pinanggalingan, hindi makararating sa paroroonan."*
> （不懂回顾起源的人，无法到达目的地。）
> 
> 你已回顾过去，修正根基，确保道路。现在，目的地
> （生产中的最终实现）已然清晰。

**最大客观性。零假设。**

---

## 📋 冻结前检查清单（最终化前执行）

生成最终 `Hash-Value` 前：

- [ ] 完全移除此检查清单部分（第 15 节至末尾）
- [ ] 移除行：`Hash-Value: [待定: 冻结后生成]`
- [ ] 移除行：`Binding-Commit: [待定: 生成哈希后执行...]`
- [ ] 用 REV1-FROZEN 的实际 SHA3-256 更新 `Prev-Hash:`（你冻结后）
- [ ] 确保 Unix 行尾（LF）
- [ ] 确保 UTF-8 编码无 BOM
- [ ] 确保文件末尾恰好一个换行
- [ ] 任何行无尾随空格
- [ ] 验证所有交叉引用存在
- [ ] 执行 `sha3sum -a 256 LSB-RE-20260217-0002-AST-SPEC.zh.md` 生成哈希
- [ ] 在 `Hash-Value:` 字段插入哈希
- [ ] 更新 `Binding-Commit: git tag v0.2-stable`
- [ ] 执行：`git tag -a v0.2-stable -m "LSB REV2-COMPLETED v0.2"`
- [ ] 用最终哈希更新 `audit.chain.json` 第 2 项
- [ ] 重新生成 `audit.chain.json` 自哈希（第 9 项）

---

**规范 LSB-RE-20260217-0002-AST-SPEC 结束**
**版权所有 (c) 2023-2026 Sebastian Ordoñez (Balthier)。保留所有权利。**
