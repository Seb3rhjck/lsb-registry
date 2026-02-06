# Decisión: Modelo AST para LSB (2026-02-06-REV1)

## Identificador  
`LSB-RE-20260206-0001-AST-SPEC`

## Motivación  
Garantizar:
1. Coincidencia bit-for-bit entre `.lyc` (web) y `.lsc` (nativo).
2. Formato binario canónico ≤6 bytes/nodo, sin heap.
3. Soporte tri-idioma (es/en/zh) en fuente, convergiendo a AST idéntico.
4. Resolución completa en compilación: bucles desenrollados, `cal()`, `idx()`, `progress()`, `sin/cos` → uint24.

## Alternativas descartadas  
- **JSON intermedio**: overhead alto, requiere heap.  
- **Punteros dinámicos**: incompatible con nolibc.  
- **Anidamiento preservado**: viola regla R2 (sin cascade).  
- **Animaciones runtime**: fractales deben resolverse en compilación.

## Especificación clave  
- Nodo binario: 6 bytes exactos (tipo, nombre-id, valor uint24).  
- String-table deduplicada al final del archivo.  
- Pool estático de 4096 nodos (sin malloc).  
- Pipeline: `.lyc` → lexer → parser → unroll → eval → emit → `.lsb`.

## Reglas R1–R7  
R1: Variables estáticas  
R2: Sin cascade  
R3: Unidades normalizadas  
R4: Color como uint24 RGBA LE  
R5: Bucles desenrollados  
R6: Anidamiento → capas planas  
R7: String-table inmutable

## Impacto medible  
- Tamaño nodo: 6 B  
- Runtime `lyc2lsb`: ≤ 50 KB  
- Tiempo compilación: < 10 ms (1000 nodos)  
- Validación: O(n), una pasada

## Conclusión  
Este modelo es el mínimo necesario para expresar estilos complejos en `.lyc` y compilar a `.lsb` determinista, portable y auditado.  
**Prioridad absoluta: .lsb correcto. .lyc es azúcar sintáctica descartable.**