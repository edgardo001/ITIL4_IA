# 05 - Solicitud de Cambio (RFC - Request for Change)

* **Contexto ITIL:** La Gestión/Habilitación de Cambios garantiza que todo intento de modificar los sistemas de TI se haga de forma controlada, minimizando los riesgos de caída de servicios. Un RFC se llena cada vez que alguien quiere alterar infraestructura, aplicaciones o configuraciones en el entorno de "producción" activo.*

---

## 📝 1. Información General del Cambio
- **ID de la Solicitud (RFC):** [Ej. RFC-3004]
- **Fecha de Solicitud:** [DD/MM/AAAA]
- **Solicitante (Sponsor):** [Ej. Equipo de Problemas, tras un RCA]
- **Categoría del Cambio:**
  - [ ] **Estándar:** Bajo riesgo, pre-aprobado y repetitivo (Ej. Ampliar disco de una máquina pre-acordada).
  - [X] **Normal:** Requiere evaluación, planificación y aprobación formal.
  - [ ] **Emergencia:** Riesgo inminente, no hay tiempo para flujo normal (Ej. Parche de seguridad "Día Cero").

## 🎯 2. Detalles de la Solicitud
- **Título del Cambio:** [Ej. Actualización de plataforma ERP a V12.4]
- **Razón / Justificación del Cambio:** [Ej. Instalar parche para erradicar fuga de memoria definida en PRB-0083]
- **Servicios Afectados:** [Catálogo SRV-004 ERP Finanzas]
- **Elementos de Configuración Afectados (CI):** [Servidor ERP Principal y Backup]

## ⚠️ 3. Evaluación de Riesgos
- **Riesgo:** [ ] Alto / [X] Medio / [ ] Bajo
- **Impacto si el cambio Falla:** [Caída total del módulo de facturación hasta restaurar desde backups. Tiempo de restauración: 4 horas].
- **Impacto si el cambio NO se hace:** [Continuarán los incidentes semanales y cortes intermitentes].

## 📅 4. Cronograma y Plan de Implementación (Ventana de Cambio)
- **Fecha y Hora de Inicio:** [Ej. Domingo 15/Ago - 01:00 AM]
- **Fecha y Hora de Fin:** [Ej. Domingo 15/Ago - 06:00 AM]
- **Equipo/Persona Ejecutor:** [Ej. Equipo de Sistemas Base]
- **Plan de Pruebas Post-Implementación:** [El equipo probará emitir 5 facturas en ambiente de desarrollo, y luego 5 en producción usando cuentas "dummy"].

## 🔄 5. Plan de Marcha Atrás (Rollback Plan) - MUY IMPORTANTE EN ITIL
- **¿Qué haremos si el cambio falla a medio camino o presenta errores imprevistos?:** [Ej. Se tomará un "Snapshot" del servidor virtual a las 00:30 AM. Si para las 04:30 AM las pruebas fallan, se aplicará el rollback al Snapshot anterior. Tiempo de Rollback: 30 minutos.]

## ✅ 6. Aprobación CAB (Change Advisory Board)
*El CAB es la junta/reunión que revisa y aprueba estos riesgos, suele formarse por líderes de TI y del negocio.*
- **Estado de Aprobación:** [ ] Rechazado / [X] Aprobado
- **Revisor / Aprobador:** [Firma / ID del CAB]
