# Instrucciones para Agentes de IA

## Proyecto: ITIL 4 - Kit de Plantillas y Guía de Estudio

### Contexto
Este repositorio contiene material educativo y plantillas prácticas sobre **ITIL 4** en español. Los archivos en `CONTENIDO/` son plantillas diseñadas para completarse con datos de organizaciones reales. La `GUIA_DE_ESTUDIO.md` es material de preparación para exámenes de certificación ITIL 4.

### Convenciones
- **Idioma:** Todo el contenido debe redactarse en **español**.
- **Archivos:** Los nombres siguen el patrón `NN_Nombre_Descriptivo.md`.
- **Formato:** Markdown estándar con separadores `---`.
- **Citas ITIL:** Usar formato *cursiva* para contexto explicativo al inicio de cada documento.

### Reglas para Agentes
1. **No modifiques** los templates de `CONTENIDO/` sin instrucción explícita del usuario.
2. **GUIA_DE_ESTUDIO.md** puede actualizarse con nuevas preguntas, tarjetas o resúmenes.
3. Si el usuario solicita un nuevo documento, crear un archivo numerado correlativo en `CONTENIDO/`.
4. Las referencias entre documentos deben usar enlaces relativos: `[ver SLA](02_Acuerdo_Niveles_de_Servicio_SLA.md)`.
5. Mantener consistencia en la nomenclatura de IDs: `SRV-`, `INC-`, `PRB-`, `RFC-`, `CSI-`, `CI-`.

### Estructura de Plantillas
Cada plantilla en `CONTENIDO/` debe incluir:
- Título con `# NN - Nombre`
- Contexto ITIL en *cursiva*
- Separador `---`
- Secciones con `##` y campos editables entre `[Corchetes]`
