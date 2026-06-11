# 04 - Plantilla de Registro de Problemas

* **Contexto ITIL:** A diferencia del Incidente (que busca apagar el incendio rápido), el Problema busca **investigar por qué comenzó el incendio y evitar que vuelva a ocurrir**. Un problema es la causa subyacente de uno o muchos incidentes.*

---

## 🔍 1. Información General del Problema
- **ID de Problema:** [Ej. PRB-0083]
- **Fecha y Hora de Registro:** [DD/MM/AAAA - HH:MM]
- **Estado Actual:** [Registrado / En Investigación / Workaround Encontrado / Error Conocido / Resuelto]
- **Asignado a (Grupo Analista):** [Ej. Equipo de Bases de Datos Nivel 3]

## 🔗 2. Incidentes Relacionados
*¿A qué cantidad de incidentes reportados corresponde este problema estructural?*
- **IDs de Incidentes:** [Ej. INC-10542, INC-10555, INC-10890]
- **Impacto General en Negocio:** [Ej. Pérdidas recurrentes de tiempo del dpto. contable todos los cierres de mes por errores de base de datos]

## 🛠️ 3. Investigación y Diagnóstico Detallado
- **Síntomas Conocidos:** [Al procesar más de 2000 sentencias, el servidor de aplicaciones satura la RAM]
- **Análisis de Causa Raíz (RCA):**
  - **Método Utilizado:** [ ] 5 Porqués  /  [ ] Diagrama de Ishikawa / [ ] Análisis de Fallas
  - **Resultados del RCA:** [Se descubrió una fuga de memoria (memory leak) en la versión de Java actual del servidor ERP]

## 🛡️ 4. Workaround (Solución Temporal / "Parche")
*Si aún no tenemos una solución definitiva (ej. porque un proveedor no ha mandado la actualización), documentamos cómo solucionarlo temporalmente rápido si vuelve a pasar.*
- **Descripción del Workaround:** Programar un script que reinicie preventivamente el servicio a las 03:00 AM todos los días. Si vuelve a pasar, ejecutar el comando `restart-erp` en Powershell.
- *(Al existir un Workaround, este problema pasa a considerarse un **Known Error (Error Conocido)** y se documenta en la Base de Conocimientos para la Mesa de Ayuda).*

## ✅ 5. Solución Definitiva y Plan de Erradicación
- **Solución Sugerida:** [Actualizar Java y migrar el sistema ERP a la versión 12.4]
- **¿Requiere Solicitud de Cambio (RFC)?:** [X] Sí [ ] No (Si es "Sí", abrir RFC, ver documento 05)
- **ID de Petición de Cambio:** [Ej. RFC-3004]
- **Evaluación post-resolución:** [¿Desaparecieron los incidentes tras aplicar la solución? Sí. Se cierra el problema.]
