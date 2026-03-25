---
Registry-ID: LSB-RE-20260217-0002-AST-SPEC
Version: REV2-COMPLETED
Date: 2026-02-17T14:32:00Z
Author: Sebastian Ordoñez (Balthier) <soadj118@gmail.com>
Owner: Sebastian Ordoñez (Moral Author and Title Holder)
Alias: Balthier
Status: COMPLETED-STABLE
Scope: Modelo Semántico de AST para LayerStylesBase (.lyc → .lsb) - ESTABLE v0.2
Languages: es, en, zh
Canonical-Lang: en
Hash-Algo: SHA3-256
Hash-Value: [PENDIENTE: generar post-congelamiento]
Prev-Hash: [SHA3-256 de REV1-FROZEN después de congelar]
Legal-Framework: LSB-PRIVATE-1.0
Legal-Documents:
  en: registry/legal/LSB-PRIVATE-1.0.md
  es: registry/legal/LSB-PRIVATE-1.0.es.md
  zh: registry/legal/LSB-PRIVATE-1.0.zh.md
Copyright: (c) 2023-2026 Sebastian Ordoñez (Balthier)
Jurisdiction: Internacional (respaldo: US-CA / EU)
Binding-Commit: [PENDIENTE: git tag v0.2-stable después de generar hash]
Classification: RESTRICTED
Audit-Trail: registry/audit/LSB-RE-20260217-0002-audit.chain.json
Bindings: registry/bindings/LSB-RE-20260217-0002-bindings.json
Contact: soadj118@gmail.com
GitHub: @Seb3rhjck
---

# LSB-RE-20260217-0002-AST-SPEC
## Modelo Semántico Abstracto (ASM) para Layer Styles Base v0.2

**Resumen Ejecutivo**  
Especificación del Árbol de Sintaxis Abstracta que transforma código fuente trilingüe (es/en/zh) en formato binario canónico `.lsb`. Esta revisión documenta la **implementación estable completada** que resuelve errores críticos de pérdida de identidad, análisis de expresiones y evaluación contextual identificados durante la fase de implementación de REV1. Prioridad absoluta: determinismo, auditabilidad, tiempo de ejecución cero.

---

## 1. COPYRIGHT Y ATRIBUCIÓN

Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier)
Todos los derechos reservados.

Perfil del Creador:
- Nombre Legal: Sebastian Ordoñez
- Alias Profesional: Balthier
- Perfil Técnico: Programador amateur, autodidacta. Creador de [LayerCSS] .lyc 
  [LayerStyleBasic] .lsb, soporte WordPress + Elementor, Angular TS, CLI + Firebase, 
  Cordova básico, Linux CMD.
- Filosofía: Enfoque científico-nihilista y empático. Máxima objetividad, 
  cero suposiciones.
- Contacto: soadj118@gmail.com
- GitHub: @Seb3rhjck

Para confirmación de atribución, contactar vía email o GitHub.

---

## 2. HISTORIAL DE REVISIONES Y TRAZA DE AUDITORÍA

| Versión | Registry-ID | Fecha | Estado | Autor | Hash Previo |
|---------|-------------|-------|--------|-------|-------------|
| **GÉNESIS** | — | — | Concepto | Balthier | 0000...0000 |
| **REV1-FROZEN** | LSB-RE-20260206-0001-AST-SPEC | 2026-02-06 | Diseño congelado | Balthier | [SHA3-256 de REV1] |
| **REV2-COMPLETED** | LSB-RE-20260217-0002-AST-SPEC | 2026-02-17 | Implementación estable | Sebastian Ordoñez (Balthier) | [SHA3-256 de REV1-FROZEN] |

**Nota:** REV1-FROZEN permanece inmutable como línea base de diseño. REV2-COMPLETED documenta correcciones de implementación sin invalidar REV1.

---

## 3. CAMBIOS DESDE REV1-FROZEN (Registro de Auditoría)

### 3.1 Evolución del Formato Binario
- **REV1:** Encabezado 4 bytes (`LSB` + versión)
- **REV2:** Encabezado 6 bytes (`LSB` + versión + `node_count: u16`)
- **Justificación:** Habilitar acceso aleatorio a tabla de cadenas sin parseo completo

### 3.2 Correcciones de Errores Críticos (Fase de Implementación)

| ID | Error | Síntoma | Causa Raíz | Solución | Archivos Modificados |
|----|-------|---------|------------|----------|----------------------|
| **BUG-001** | Pérdida de Identidad Léxica | Capas nombradas `"anon"`, reglas `"prop"` | `Token.start` inicializado `NULL` | Asignación explícita en `lexer_next()` | `lexer.c` |
| **BUG-002** | Fallo de Análisis de Expresiones | `cal(...)` vacío en evaluador | Parser sin acceso a buffer fuente | Agregado `const char *source_buf`, cálculo de offset | `parser.c` |
| **BUG-003** | Fallo de Evaluación Contextual | `idx()` siempre retornaba `0` | Recursión reiniciaba contador de índice | `extract_layer_index()` desde nombre de capa padre | `eval.c` |

### 3.3 Corrección de Información de Contacto
- **REV1:** `balthier@layer.style` (placeholder)
- **REV2:** `soadj118@gmail.com` (verificado)

### 3.4 Adiciones de Documentación
- Sección 1: Copyright y Atribución (nueva)
- Sección 2: Historial de Revisiones y Traza de Auditoría (nueva)
- Sección 3: Cambios desde REV1-FROZEN (nueva)
- Sección 12: Validación Empírica (nueva)
- Sección 14: Nota Filosófica (nueva)

---

## 4. PRIMITIVAS AST (7 Nodos) [SIN CAMBIOS desde REV1]

Todas las construcciones `.lyc` se reducen a estas primitivas. Sin excepciones.

| Código | Primitiva | Parámetros | Semántica |
|--------|-----------|------------|-----------|
| `0x10` | `LYC_LAYER` | `name: str, children: [Node]` | Contenedor lógico. Sin efecto cascada. |
| `0x11` | `LYC_ENDLAYER` | — | Marcador de cierre opcional (debug) |
| `0x20` | `LYC_RULE` | `prop_type: u8, name_id: u16, value: u24` | Propiedad con valor resuelto |
| `0x30` | `LYC_LOOP` | `count: u16, iterator: str, body: [Node]` | Bucle desenrollable en tiempo de compilación |
| `0x31` | `LYC_ENDLOOP` | — | Marcador de fin de bucle |
| `0x40` | `LYC_VAR` | `name_id: u16, value: Value` | Variable estática (alcance raíz) |
| `0x50` | `LYC_CAL` | `expr: str, result: u24` | Expresión aritmética resuelta |

**Nota:** `LYC_ANIMATE` y `LYC_KEY` se modelan como `LYC_LOOP` + reglas temporales (fase 2).

---

## 5. TIPOS DE VALOR (`Value`) [SIN CAMBIOS desde REV1]

Todos los valores se resuelven a **uint24** (3 bytes) en el nodo binario `.lsb`.

| Tipo AST | Representación Intermedia | Binario `.lsb` | Ejemplo Fuente |
|----------|--------------------------|----------------|----------------|
| `Color` | `uint32_t` RGBA LE | `uint24` (sin alpha) o `uint32` (con alpha) | `#3498db` → `0xDB9834` |
| `Length` | `(i32 val, u8 unit)` | `uint24` codificado: `[val:20][unit:4]` | `16px` → `0x010010` |
| `Angle` | `f32` grados | `uint24`: grados × 100 (punto fijo) | `45.5°` → `0x00011C3` |
| `Percent` | `f32` 0.0–1.0 | `uint24`: valor × 16777215 | `50%` → `0x7FFFFF` |
| `Keyword` | `u8` enum | `uint24`: código directo | `auto` → `0x000001` |
| `VarRef` | `str` nombre | — | Resuelto en tiempo de compilación (R1) |
| `CalExpr` | AST de Expresión | `uint24`: resultado evaluado | `cal(16*2)` → `0x000020` |

---

## 6. REGLAS DE RESOLUCIÓN (R1–R7) [SIN CAMBIOS desde REV1]

| Regla | Nombre | Descripción | Verificación |
|-------|--------|-------------|--------------|
| **R1** | Variables Estáticas | `var(--x)` resuelto en tiempo de compilación. Error si no declarado. | `eval.c` líneas 1–180 |
| **R2** | Sin Cascada | Sin especificidad. Gana la última regla. | `emit.c` líneas 1–50 |
| **R3** | Unidades Normalizadas | `1em = 16px`. `%` y `vw` permanecen simbólicos. | `eval.c` líneas 50–100 |
| **R4** | Color como Entero | Sin cadenas en tiempo de ejecución. RGBA LE. | `emit.c` líneas 50–100 |
| **R5** | Bucles Desenrollados | `LYC_LOOP` → N nodos planos en `.lsb` | `unroll.c` líneas 1–120 |
| **R6** | Anidamiento → Plano | Capas anidadas se aplanan a secuencia. | `unroll.c` líneas 50–120 |
| **R7** | Tabla de Cadenas Inmutable | Deduplicada, solo-apéndice, al final del archivo. | `emit.c` líneas 100–150 |

---

## 7. FORMATO BINARIO `.lsb` (REV2 EXTENDIDO)

### 7.1 Encabezado (6 bytes extendido) [CAMBIADO desde REV1]

Offset 0: 0x4C ('L')
Offset 1: 0x53 ('S')
Offset 2: 0x42 ('B')
Offset 3: 0x01 (versión 1)
Offset 4–5: uint16_t node_count (little-endian)  [NUEVO en REV2]

**Compatibilidad Retroactiva:** Lectores esperando 4 bytes pueden seguir parseando ignorando bytes 4–5, pero acceso a tabla de cadenas requiere escaneo completo.

### 7.2 Nodo (exactamente 6 bytes) [SIN CAMBIOS desde REV1]

Byte 0:   [TTTTVVVV]  T = tipo (4 bits), V = variante (4 bits)
Bytes 1–2: uint16_t name_id (little-endian)
Bytes 3–5: uint24_t value (little-endian, 3 bytes)

**Empaquetado C:**

typedef struct __attribute__((packed)) {
    uint8_t  type_var;
    uint16_t name_id;
    uint8_t  value[3];  // uint24 manual
} LSB_Node;

### 7.3 Tabla de Cadenas (Fin de Archivo) [SIN CAMBIOS desde REV1]

uint16_t count                    // número de cadenas
uint16_t offset[count]            // offsets desde fin de count
uint8_t  data[...]                // cadenas UTF-8 terminadas en null

---

## 8. MULTI-IDIOMA (es / en / zh) [SIN CAMBIOS desde REV1]

El AST es agnóstico al idioma. El lexer normaliza lexemas trilingües a tokens únicos.

| Token    | Inglés   | Español    | Chino | Código |
|----------|----------|------------|-------|--------|
| `LAYER`  | `layer`  | `capa`     | `层`   | `0x10` |
| `RULE`   | `rule`   | `regla`    | `规`   | `0x20` |
| `COLOR`  | `color`  | `color`    | `色`   | `0x21` |
| `LENGTH` | `length` | `longitud` | `长`   | `0x22` |
| `LOOP`   | `loop`   | `bucle`    | `循环`  | `0x30` |
| `CAL`    | `cal`    | `cal`      | `算`   | `0xE0` |
| `IDX`    | `idx`    | `idx`      | `序`   | `0xE1` |
| `PROGRESS` | `progress` | `progreso` | `进` | `0xE2` |
| `SIN`    | `sin`    | `sin`      | `正弦`  | `0xE3` |
| `COS`    | `cos`    | `cos`      | `余弦`  | `0xE4` |

Tabla completa: `src/lexer_hash.h` (generado por `bootstrap/gen_lex_hash.c`)

---

## 9. RESTRICCIONES DE IMPLEMENTACIÓN [SIN CAMBIOS desde REV1]

| Límite               | Valor    | Justificación                    |
| ------------------- | -------- | -------------------------------- |
| Nodos máximos       | 4096     | `Node pool[4096]` estático       |
| Memoria total       | ≤ 64 KB  | Pool + tabla de cadenas + pila   |
| Profundidad anidamiento | 32   | Pila recursiva fija              |
| Longitud identificador | 63 chars | `uint8_t` longitud en tabla de cadenas |
| Iteraciones máximas bucle | 256 | Previene explosión combinatoria |
| Uso de heap         | —        | `malloc` prohibido               |

---

## 10. EJEMPLO: Transformación Completa [SIN CAMBIOS desde REV1]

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

### Binario `.lsb` (Hexdump)

4C 53 42 01 07 00              # encabezado + node_count=7 [formato REV2]
12 00 00 FF 00 00              # LAYER "root", name_id=0
22 21 01 FF 00 00              # RULE COLOR "color", value=0xFF0000
30 03 00 00 00 00              # LOOP 3, iterator_id=0
12 02 00 00 00 00              # LAYER "item", name_id=2
22 23 03 00 00 00              # RULE ANGLE "rotate", 120*0=0
22 23 03 78 00 00              # RULE ANGLE "rotate", 120*1=120
22 23 03 F0 00 00              # RULE ANGLE "rotate", 120*2=240
[tabla-de-cadenas al final]

---

## 11. VINCULACIÓN DE IMPLEMENTACIÓN (COMPLETADA)

| Componente | Archivo | Estado | Reglas | Líneas |
|-----------|---------|--------|--------|--------|
| Lexer | `src/lexer.c` | ✅ COMPLETADO | Multi-idioma | ~150 |
| AST Pool | `src/ast.c` | ✅ COMPLETADO | Sin heap | ~100 |
| Parser | `src/parser.c` | ✅ COMPLETADO | R1–R2 | ~250 |
| Unroll | `src/unroll.c` | ✅ COMPLETADO | R5–R6 | ~120 |
| Eval | `src/eval.c` | ✅ COMPLETADO | R3–R4 | ~180 |
| Emit | `src/emit.c` | ✅ COMPLETADO | R7 | ~150 |

**Total:** ~1,100 líneas C99

Bindings JSON: `registry/bindings/LSB-RE-20260217-0002-bindings.json`  
Cadena de Auditoría: `registry/audit/LSB-RE-20260217-0002-audit.chain.json`

---

## 12. VALIDACIÓN EMPÍRICA (Prueba de Fuego) [NUEVO en REV2]

**Entrada (`mandala.es.lyc`):**

capa root {
  regla color: #FF0000;
  bucle 3 {
    capa item { regla rotate: cal(120 * idx()); }
  }
}

**Esperado vs. Obtenido:**

| Iteración | Capa Generada | Expresión | Cálculo | Valor Hex | Estado |
|-----------|---------------|-----------|---------|-----------|--------|
| 0 | `item` | `120 * 0` | 0 | `00 00 00` | ✅ OK |
| 1 | `item_1` | `120 * 1` | 120 | `78 00 00` | ✅ OK |
| 2 | `item_2` | `120 * 2` | 240 | `F0 00 00` | ✅ OK |

**Evidencia Hexdump:**

00000030  26 03 00 78 00 00 ...  <-- 0x78 (120) confirmado
00000040  26 03 00 f0 00 00 ...  <-- 0xF0 (240) confirmado

---

## 13. CADENA DE REVISIONES (ACTUALIZADA)

| Versión | Registry-ID | Fecha | Estado | Hash Previo |
|---------|-------------|-------|--------|-------------|
| REV1-FROZEN | LSB-RE-20260206-0001-AST-SPEC | 2026-02-06 | Diseño congelado | [SHA3-256] |
| **REV2-COMPLETED** | **LSB-RE-20260217-0002-AST-SPEC** | **2026-02-17** | **Estable v0.2** | [SHA3-256 de REV1] |
| REV3-LOADER | — | — | Loader Angular/TS (`lsb2css`) | — |

---

## 14. REFERENCIAS

- **Licencia (EN):** `registry/legal/LSB-PRIVATE-1.0.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Licencia (ES):** `registry/legal/LSB-PRIVATE-1.0.es.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Licencia (ZH):** `registry/legal/LSB-PRIVATE-1.0.zh.md` | Hash: `LSB-LEGAL-20260217-0001-PRIVATE`
- **Traza de Auditoría:** `registry/audit/LSB-RE-20260217-0002-audit.chain.json` | Hash: `LSB-AUDIT-20260217-0002`
- **Bindings:** `registry/bindings/LSB-RE-20260217-0002-bindings.json` | Hash: `LSB-BINDINGS-20260217-0002-COMPILER`
- **Implementación:** `lsb/src/`
- **Especificación Binaria:** Este documento
- **Versión Anterior (Inmutable):** `LSB-RE-20260206-0001-AST-SPEC`

---

## 15. NOTA FILOSÓFICA [NUEVO en REV2]

> *"Ang hindi marunong lumingon sa pinanggalingan, hindi makararating sa paroroonan."*
> 
> Has mirado hacia atrás, corregido los cimientos, y asegurado el camino. Ahora, el destino 
> (implementación final en producción) está claro.

**Máxima objetividad. Cero suposiciones.**

---

## 📋 Lista de Verificación Pre-Hash (Ejecutar Antes de Finalizar)

Antes de generar `Hash-Value` final:

- [ ] Remover esta sección de lista de verificación completamente (líneas ## 15 a fin)
- [ ] Remover línea: `Hash-Value: [PENDIENTE: generar post-congelamiento]`
- [ ] Remover línea: `Binding-Commit: [PENDIENTE: git tag v0.2-stable...]`
- [ ] Actualizar `Prev-Hash:` con SHA3-256 real de REV1-FROZEN (después de que tú lo congeles)
- [ ] Asegurar finales de línea Unix (LF)
- [ ] Asegurar codificación UTF-8 sin BOM
- [ ] Asegurar exactamente una nueva línea al final del archivo
- [ ] Sin espacios en blanco al final de líneas
- [ ] Verificar que todas las referencias cruzadas existen
- [ ] Ejecutar `sha3sum -a 256 LSB-RE-20260217-0002-AST-SPEC.es.md` para generar hash
- [ ] Insertar hash en campo `Hash-Value:`
- [ ] Actualizar `Binding-Commit: git tag v0.2-stable`
- [ ] Ejecutar: `git tag -a v0.2-stable -m "LSB REV2-COMPLETED v0.2"`
- [ ] Actualizar `audit.chain.json` entrada 2 con hash final
- [ ] Regenerar self-hash de `audit.chain.json` (entrada 9)

---

**Fin de Especificación LSB-RE-20260217-0002-AST-SPEC**
**Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier). Todos los Derechos Reservados.**
