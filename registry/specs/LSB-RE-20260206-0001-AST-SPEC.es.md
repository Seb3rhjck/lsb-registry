---
Registry-ID: LSB-RE-20260206-0001-AST-SPEC
Version: REV1-FROZEN
Date: 2026-02-06T14:32:00Z
Author: Sebastian Ordoñez (Balthier) <soadj118@gmail.com>
Owner: Sebastian Ordoñez (Autor Moral y Titular de Derechos)
Alias: Balthier
Status: FROZEN-DESIGN
Scope: Modelo Semántico AST para LayerStylesBase (.lyc → .lsb) - LÍNEA BASE DE DISEÑO
Languages: es, en, zh
Canonical-Lang: en
Hash-Algo: SHA3-256
Hash-Value: [PENDIENTE: generar post-congelación]
Prev-Hash: 0000000000000000000000000000000000000000000000000000000000000000
Legal-Framework: LSB-PRIVATE-1.0
Legal-Documents:
  en: registry/legal/LSB-PRIVATE-1.0.md
  es: registry/legal/LSB-PRIVATE-1.0.es.md
  zh: registry/legal/LSB-PRIVATE-1.0.zh.md
Copyright: (c) 2023-2026 Sebastian Ordoñez (Balthier)
Jurisdiction: Internacional (respaldo: US-CA / EU)
Binding-Commit: [PENDIENTE: primer commit de implementación]
Classification: RESTRICTED
Audit-Trail: registry/audit/LSB-RE-20260206-0001-AST-SPEC.chain.json
Bindings: registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json
Contact: soadj118@gmail.com
GitHub: @Seb3rhjck
---

# LSB-RE-20260206-0001-AST-SPEC
## Modelo Semántico Abstracto (ASM) para Layer Styles Base

**Resumen Ejecutivo**  
Especificación del Árbol de Sintaxis Abstracta que transforma código fuente trilingüe (es/en/zh) en formato binario canónico `.lsb`. Esta revisión establece la **línea base de diseño** para la implementación. Prioridad absoluta: determinismo, auditabilidad, tiempo de ejecución cero.

---

## 1. COPYRIGHT Y ATRIBUCIÓN

Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier)
Todos los derechos reservados.

Perfil del Creador:
- Nombre Legal: Sebastian Ordoñez
- Alias Profesional: Balthier
- Perfil Técnico: Programador amateur, autodidacta. Creador de [LayerCSS] .lyc 
  [LayerStyleBasic] .lsb, soporte WordPress + Elementor, Angular TS, CLI + Firebase, 
  Cordova básico, CMD Linux.
- Filosofía: Enfoque científico-nihilista y empático. Máxima objetividad, 
  cero suposiciones.
- Contacto: soadj118@gmail.com
- GitHub: @Seb3rhjck

Para confirmación de atribución, contactar vía email o GitHub.

---

## 2. HISTORIAL DE REVISIONES Y TRAZA DE AUDITORÍA

| Versión | Registry-ID | Fecha | Estado | Autor | Hash-Previo |
|---------|-------------|-------|--------|-------|-------------|
| **GÉNESIS** | — | — | Concepto | Balthier | 0000...0000 |
| **REV1-FROZEN** | **LSB-RE-20260206-0001-AST-SPEC** | **2026-02-06** | **Diseño congelado** | **Sebastian Ordoñez (Balthier)** | **0000...0000** |

**Nota:** Esta es la **revisión GÉNESIS** del registro LSB. Todas las versiones posteriores referencian esta línea base inmutable.

---

## 3. CAMBIOS DESDE GÉNESIS (Registro de Auditoría)

| ID | Cambio | Descripción | Estado |
|----|--------|-------------|--------|
| **INIT-001** | Creación del Registro | Especificación inicial de primitivas AST, tipos de valor y formato binario | FROZEN |
| **INIT-002** | Diseño Multi-idioma | Arquitectura de lexer trilingüe (es/en/zh) con tabla hash estática | FROZEN |
| **INIT-003** | Reglas de Resolución | R1-R7 definidas para compilación determinista | FROZEN |
| **INIT-004** | Contrato de Formato Binario | Cabecera 4 bytes, nodos 6 bytes, tabla de strings al final | FROZEN |

---

## 4. PRIMITIVAS AST (7 Nodos)

Todas las construcciones `.lyc` se reducen a estas primitivas. Sin excepciones.

| Código | Primitiva | Parámetros | Semántica |
|--------|-----------|------------|-----------|
| `0x10` | `LYC_LAYER` | `name: str, children: [Node]` | Contenedor lógico. Sin efecto cascada. |
| `0x11` | `LYC_ENDLAYER` | — | Marcador de cierre opcional (debug) |
| `0x20` | `LYC_RULE` | `prop_type: u8, name_id: u16, value: u24` | Propiedad con valor resuelto |
| `0x30` | `LYC_LOOP` | `count: u16, iterator: str, body: [Node]` | Bucle desenrollable en tiempo de compilación |
| `0x31` | `LYC_ENDLOOP` | — | Marcador de fin de bucle |
| `0x40` | `LYC_VAR` | `name_id: u16, value: Value` | Variable estática (ámbito raíz) |
| `0x50` | `LYC_CAL` | `expr: str, result: u24` | Expresión aritmética resuelta |

**Nota:** `LYC_ANIMATE` y `LYC_KEY` se modelan como `LYC_LOOP` + reglas temporales (fase 2).

---

## 5. TIPOS DE VALOR (`Value`)

Todos los valores se resuelven a **uint24** (3 bytes) en el nodo binario `.lsb`.

| Tipo AST | Representación Intermedia | Binario `.lsb` | Ejemplo Fuente |
|----------|---------------------------|----------------|----------------|
| `Color` | `uint32_t` RGBA LE | `uint24` (sin alfa) o `uint32` (con alfa) | `#3498db` → `0xDB9834` |
| `Length` | `(i32 val, u8 unit)` | `uint24` codificado: `[val:20][unit:4]` | `16px` → `0x010010` |
| `Angle` | `f32` grados | `uint24`: grados × 100 (punto fijo) | `45.5°` → `0x00011C3` |
| `Percent` | `f32` 0.0–1.0 | `uint24`: valor × 16777215 | `50%` → `0x7FFFFF` |
| `Keyword` | `u8` enum | `uint24`: código directo | `auto` → `0x000001` |
| `VarRef` | `str` nombre | — | Resuelto en tiempo de compilación (R1) |
| `CalExpr` | AST de Expresión | `uint24`: resultado evaluado | `cal(16*2)` → `0x000020` |

---

## 6. REGLAS DE RESOLUCIÓN (R1–R7)

| Regla | Nombre | Descripción | Objetivo de Verificación |
|-------|--------|-------------|--------------------------|
| **R1** | Variables Estáticas | `var(--x)` resuelto en tiempo de compilación. Error si no declarado. | `eval.c` líneas 1-180 |
| **R2** | Sin Cascada | Sin especificidad. Gana la última regla. | `emit.c` líneas 1-50 |
| **R3** | Unidades Normalizadas | `1em = 16px`. `%` y `vw` permanecen simbólicos. | `eval.c` líneas 50-100 |
| **R4** | Color como Entero | Sin strings en tiempo de ejecución. RGBA LE. | `emit.c` líneas 50-100 |
| **R5** | Bucles Desenrollados | `LYC_LOOP` → N nodos planos en `.lsb` | `unroll.c` líneas 1-120 |
| **R6** | Anidamiento → Plano | Capas anidadas se aplanan a secuencia. | `unroll.c` líneas 50-120 |
| **R7** | Tabla de Strings Inmutable | Deduplicada, solo append, al final del archivo. | `emit.c` líneas 100-150 |

---

## 7. FORMATO BINARIO `.lsb` (Contrato Inmutable)

### 7.1 Cabecera (4 bytes)

Offset 0: 0x4C ('L')
Offset 1: 0x53 ('S')
Offset 2: 0x42 ('B')
Offset 3: 0x01 (versión 1)

### 7.2 Nodo (exactamente 6 bytes)

Byte 0:   [TTTTVVVV]  T = tipo (4 bits), V = variante (4 bits)
Bytes 1–2: uint16_t name_id (little-endian)
Bytes 3–5: uint24_t value (little-endian, 3 bytes)

**Empaquetado en C:**

typedef struct __attribute__((packed)) {
    uint8_t  type_var;
    uint16_t name_id;
    uint8_t  value[3];  // uint24 manual
} LSB_Node;

### 7.3 Tabla de Strings (Final del Archivo)

uint16_t count                    // número de strings
uint16_t offset[count]            // offsets desde el final de count
uint8_t  data[...]                // strings UTF-8 terminados en null

---

## 8. MULTI-IDIOMA (es / en / zh)

El AST es agnóstico al idioma. El lexer normaliza lexemas trilingües a tokens únicos.

| Token | Inglés | Español | Chino | Código |
|-------|--------|---------|-------|--------|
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

Tabla completa: `src/lexer_hash.h` (generado por `bootstrap/gen_lex_hash.c`)

---

## 9. RESTRICCIONES DE IMPLEMENTACIÓN

| Límite | Valor | Justificación |
|--------|-------|---------------|
| Nodos máximos | 4096 | `Node pool[4096]` estático |
| Memoria total | ≤ 64 KB | Pool + tabla de strings + pila |
| Profundidad de anidamiento | 32 | Pila recursiva fija |
| Longitud de identificador | 63 chars | `uint8_t` longitud en tabla de strings |
| Iteraciones máximas de bucle | 256 | Previene explosión combinatoria |
| Uso de heap | — | `malloc` prohibido |

---

## 10. EJEMPLO: Transformación Completa

### Entrada (Español)

capa root {
  regla color: #FF0000;
  bucle 3 {
    capa item {
      regla rotate: cal(120 * idx());
    }
  }
}

### AST (Intermedio)

LYC_LAYER "root"
  LYC_RULE COLOR "color" #FF0000
  LYC_LOOP 3 "i"
    LYC_LAYER "item"
      LYC_RULE ANGLE "rotate" cal(120*idx())

### Binario `.lsb` (Hexdump - Formato REV1)

4C 53 42 01                    # cabecera (4 bytes)
12 00 00 FF 00 00              # LAYER "root", name_id=0
22 21 01 FF 00 00              # RULE COLOR "color", value=0xFF0000
30 03 00 00 00 00              # LOOP 3, iterator_id=0
12 02 00 00 00 00              # LAYER "item", name_id=2
22 23 03 00 00 00              # RULE ANGLE "rotate", 120*0=0
... (repetido 3 veces con idx = 1, 2)
[tabla-de-strings al final]

---

## 11. VINCULACIÓN DE IMPLEMENTACIÓN (PLANEADO)

| Componente | Archivo | Estado | Reglas | Líneas (Est.) |
|--------------|---------|--------|--------|---------------|
| Lexer | `src/lexer.c` | 🔄 PLANEADO | Multi-idioma | ~150 |
| AST Pool | `src/ast.c` | 🔄 PLANEADO | Sin heap | ~100 |
| Parser | `src/parser.c` | 🔄 PLANEADO | R1–R2 | ~250 |
| Unroll | `src/unroll.c` | 🔄 PLANEADO | R5–R6 | ~120 |
| Eval | `src/eval.c` | 🔄 PLANEADO | R3–R4 | ~180 |
| Emit | `src/emit.c` | 🔄 PLANEADO | R7 | ~150 |

**Total Est.:** ~1,100 líneas C99

Bindings JSON: `registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json` (por generar)

---

## 12. CADENA DE REVISIONES

| Versión | Registry-ID | Fecha | Estado | Hash-Previo |
|---------|-------------|-------|--------|-------------|
| **REV1-FROZEN** | **LSB-RE-20260206-0001-AST-SPEC** | **2026-02-06** | **Diseño congelado** | **0000...0000** |
| REV2-COMPLETED | LSB-RE-20260217-0002-AST-SPEC | 2026-02-17 | Implementación | [SHA3-256 de REV1] |
| REV3-LOADER | — | — | Loader Angular/TS | — |

Génesis: `0000000000000000000000000000000000000000000000000000000000000000`

---

## 13. REFERENCIAS

- **Licencia (EN):** `registry/legal/LSB-PRIVATE-1.0.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Licencia (ES):** `registry/legal/LSB-PRIVATE-1.0.es.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Licencia (ZH):** `registry/legal/LSB-PRIVATE-1.0.zh.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Traza de Auditoría:** `registry/audit/LSB-RE-20260206-0001-AST-SPEC.chain.json` (por generar)
- **Bindings:** `registry/bindings/LSB-RE-20260206-0001-AST-SPEC.bindings.json` (por generar)
- **Implementación:** `lsb/src/` (por implementar)
- **Especificación binaria:** Este documento
- **Siguiente Versión:** `LSB-RE-20260217-0002-AST-SPEC` (REV2-COMPLETED)

---

## 14. NOTA FILOSÓFICA

> *"Ang hindi marunong lumingon sa pinanggalingan, hindi makararating sa paroroonan."*
> 
> *(Quien no sabe mirar hacia atrás, no llegará a su destino.)*
> 
> La fundación está establecida. El camino hacia adelante requiere mirar hacia atrás
> a esta línea base cuando surjan desafíos de implementación.

**Máxima objetividad. Cero suposiciones.**

---

## 📋 Checklist Pre-Hash (Ejecutar Antes de Congelar)

Antes de generar `Hash-Value` final:

- [ ] Eliminar esta sección de checklist completamente (líneas ## 14 al final)
- [ ] Eliminar línea: `Hash-Value: [PENDIENTE: generar post-congelación]`
- [ ] Eliminar línea: `Binding-Commit: [PENDIENTE: primer commit de implementación]`
- [ ] Asegurar finales de línea Unix (LF)
- [ ] Asegurar codificación UTF-8 sin BOM
- [ ] Asegurar exactamente una nueva línea al final del archivo
- [ ] Sin espacios en blanco al final de línea
- [ ] Ejecutar `sha3sum -a 256 LSB-RE-20260206-0001-AST-SPEC.es.md` para generar hash
- [ ] Insertar hash en campo `Hash-Value:`
- [ ] Actualizar `Binding-Commit:` con hash del primer commit cuando esté disponible
- [ ] Ejecutar: `git tag -a rev1-frozen-es -m "LSB REV1-FROZEN design baseline (ES)"`

---

**Fin de Especificación LSB-RE-20260206-0001-AST-SPEC**
**Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier). Todos los Derechos Reservados.**
