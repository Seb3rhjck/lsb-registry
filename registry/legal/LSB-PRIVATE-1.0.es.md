---

# LICENCIA PRIVADA LSB 1.0

**Licencia Propietaria Layer Styles Base (LSB) / LayerCSS (.lyc)**

---

## 1. PREÁMBULO

Este documento constituye los términos y condiciones legalmente vinculantes para el uso,
modificación y distribución del compilador Layer Styles Base, su toolchain asociada,
formatos binarios (.lsb), especificaciones y documentación (colectivamente, "el Software").

**ID de Registro:** LSB-RE-20260217-0002-AST-SPEC  
**Versión:** REV2-COMPLETED v0.2  
**Fecha de Vigencia:** 2026-02-17  
**Jurisdicción:** Internacional (respaldo: Estados Unidos / Unión Europea)

---

## 2. DEFINICIONES

- **"Autor"**: Sebastian Ordoñez (alias "Balthier") <soadj118@gmail.com>
- **"Software"**: Código fuente, binarios, especificaciones y documentación
  contenidos en el repositorio y registro LSB
- **"Usuario"**: Cualquier individuo o entidad que accede, usa o distribuye el
  Software
- **"Uso Comercial"**: Cualquier actividad que genere ingresos directos o indirectos,
  incluyendo pero no limitado a: SaaS, integración de productos, consultoría,
  capacitación o productos derivados
- **"Uso Personal"**: Estudio individual, investigación o experimentación no comercial
- **"Uso Educativo"**: Enseñanza en instituciones acreditadas con atribución apropiada
- **"Formato Binario"**: La especificación de archivo .lsb y el bytecode emitido

---

## 3. CONCESIÓN DE DERECHOS

### 3.1 Uso Personal y Educativo (Permitido)

Sujeto a la Sección 6 (Atribución), el Autor concede a los Usuarios una licencia no exclusiva,
no transferible, libre de regalías para:

- Usar el Software para proyectos personales no comerciales
- Modificar el Software para fines educativos en instituciones acreditadas
- Compilar archivos fuente .lyc a binarios .lsb para uso personal
- Compartir código fuente sin modificar para discusión educativa

### 3.2 Uso Comercial (Restringido)

**CUALQUIER Uso Comercial requiere autorización escrita explícita del Autor.**
El uso comercial no autorizado constituye incumplimiento material y termina todos
los derechos concedidos bajo esta Licencia.

Para solicitar licencia comercial, contactar: soadj118@gmail.com

### 3.3 Redistribución Binaria (Condicional)

La redistribución de binarios compilados (.lsb) está permitida ÚNICAMENTE si:

1. Generados desde código fuente del compilador sin modificar, O
2. Generados desde modificaciones explícitamente aprobadas por el Autor, Y
3. Acompañados de este archivo de Licencia, Y
4. No se reclama propiedad sobre el formato binario

---

## 4. RESTRICCIONES

Los Usuarios NO DEBEN:

1. **Sublicenciar** el Software bajo términos diferentes sin consentimiento escrito
2. **Remover o alterar** avisos de copyright, IDs de registro o hashes de auditoría
3. **Usar el Software** en aplicaciones militares, de vigilancia o que violen
   derechos humanos (ver Sección 8: Uso Ético)
4. **Crear registros competidores** o especificaciones LSB alternativas sin
   hacer fork bajo esta misma Licencia
5. **Patentar** cualquier parte del Software o sus algoritmos (ver Sección 7)
6. **Distribuir** versiones modificadas sin marcado prominente "MODIFICADO" y
   changelog que referencie el ID de Registro original

---

## 5. DISPONIBILIDAD DEL CÓDIGO FUENTE

El Autor proporciona el código fuente bajo esta Licencia como medida de transparencia.
Esto NO constituye "Código Abierto" según la definición de OSI. El Software es
**Source-Available, Propietario**.

### 5.1 Derechos de Modificación

Los Usuarios pueden modificar el Software para:

- Uso personal (sin redistribución de modificaciones)
- Uso educativo (con atribución y esta Licencia intacta)
- Uso comercial **ÚNICAMENTE** con licencia comercial (Sección 3.2)

Todas las modificaciones deben:
- Preservar este archivo de Licencia sin modificaciones
- Agregar prefijo "MODIFICADO" a las cadenas de versión
- Documentar cambios en MODIFICATIONS.md
- Referenciar el ID de Registro original: LSB-RE-20260217-0002-AST-SPEC

---

## 6. REQUISITOS DE ATRIBUCIÓN

Todos los usos permitidos requieren atribución prominente:

```
Desarrollado con Layer Styles Base (LSB)
Registro: LSB-RE-20260217-0002-AST-SPEC
Copyright (c) 2023-2026 Sebastian Ordoñez (Balthier)
Licenciado bajo LSB-PRIVATE-1.0
```

**Ubicación:**
- Archivos fuente: Comentarios de encabezado
- Binarios: Metadatos o README adjunto
- UI/Documentación: Sección de créditos o diálogo "acerca de"
- Papers académicos: Nota al pie en metodología

---

## 7. PATENTES Y PROPIEDAD INTELECTUAL

### 7.1 No Afirmación de Patentes

El Autor renuncia explícitamente a cualquier derecho de patente sobre algoritmos
implementados en el Software. Sin embargo, los Usuarios:

- NO DEBEN registrar patentes sobre el Software o sus métodos
- NO DEBEN usar el Software para desarrollar derivados patentables sin
  consentimiento previo escrito del Autor
- Conceden al Autor licencia perpetua, libre de regalías sobre cualquier patente
  que los Usuarios obtengan relacionada con el Software

### 7.2 Marca Registrada

"Layer Styles Base", "LayerCSS", ".lyc", ".lsb", e IDs de registro asociados
son marcas registradas del Autor. Su uso requiere permiso escrito.

---

## 8. CLÁUSULA DE USO ÉTICO

El uso del Software para lo siguiente está ESTRICTAMENTE PROHIBIDO y anula
automáticamente todas las licencias:

- Desarrollo de armas o sistemas militares
- Vigilancia masiva o recolección masiva de datos
- Algoritmos discriminatorios (raza, género, religión, etc.)
- Destrucción ambiental o extracción de recursos sin remediación
- Cualquier actividad que viole la Declaración Universal de Derechos Humanos

La violación puede resultar en terminación de licencia y acción legal.

---

## 9. RENUNCIA DE GARANTÍA

EL SOFTWARE SE PROPORCIONA "TAL CUAL", SIN GARANTÍA DE NINGÚN TIPO, EXPRESA O
IMPLÍCITA, INCLUYENDO PERO NO LIMITADO A GARANTÍAS DE COMERCIABILIDAD,
IDONEIDAD PARA UN PROPÓSITO PARTICULAR Y NO INFRACCIÓN.

EL AUTOR NO SERÁ RESPONSABLE POR NINGUNA RECLAMACIÓN, DAÑOS U OTRA RESPONSABILIDAD,
YA SEA EN UNA ACCIÓN DE CONTRATO, AGRAVIO O DE OTRO TIPO, QUE SURJA DE, FUERA DE
O EN CONEXIÓN CON EL SOFTWARE O EL USO U OTROS TRATOS EN EL SOFTWARE.

---

## 10. TERMINACIÓN

Esta Licencia termina automáticamente si el Usuario:

- Viola cualquier término de las Secciones 4, 7 u 8
- Inicia litigio contra el Autor respecto al Software
- No cura el incumplimiento dentro de 30 días de notificación escrita

Al terminar:
- Todos los derechos cesan inmediatamente
- El Usuario debe destruir todas las copias del Software
- Los binarios .lsb existentes pueden conservarse pero no redistribuirse

Disposiciones que sobreviven: 7 (Patentes), 9 (Renuncia), 11 (Ley Aplicable)

---

## 11. LEY APLICABLE Y DISPUTAS

### 11.1 Jurisdicción

Esta Licencia se regirá e interpretará de acuerdo con las leyes de
Estados Unidos (Estado de California) y la Unión Europea (respaldo),
sin considerar principios de conflicto de leyes.

### 11.2 Resolución de Disputas

Cualquier disputa primero someterse a mediación. Si no se resuelve, arbitraje
vinculante bajo reglas de CCI en Ginebra, Suiza. Cada parte asume sus propios costos.

### 11.3 Divisibilidad

Si alguna disposición no es exigible, las restantes continúan en vigor.

---

## 12. VERSIONAMIENTO Y ACTUALIZACIONES

- **Esta Versión**: LSB-PRIVATE-1.0 (2026-02-17)
- **Mecanismo de Actualización**: Nuevas versiones publicadas en `registry/legal/`
- **Continuidad**: Proyectos iniciados bajo v1.0 pueden continuar bajo términos v1.0
  incluso si se libera v2.0+, a menos que el Usuario opte por versión nueva

---

## 13. CONTACTO Y LICENCIAMIENTO COMERCIAL

**Autor:** Sebastian Ordoñez (Balthier)  
**Email:** soadj118@gmail.com  
**GitHub:** @Seb3rhjck  

Para licenciamiento comercial, términos personalizados o verificación de licencia:
Contactar con asunto: "[LSB-COMMERCIAL] Consulta"

---

## 14. RECONOCIMIENTO

Al usar, compilar o distribuir el Software, el Usuario reconoce haber
leído, entendido y acordado estar vinculado por esta Licencia.

**Copyright (c) 2023-2026 Sebastian Ordoñez. Todos los Derechos Reservados.**

---

*Este documento es parte del Registro LSB-RE-20260217-0002-AST-SPEC*  
*Hash de Continuidad: LSB-LEGAL-20260217-0001-PRIVATE*
