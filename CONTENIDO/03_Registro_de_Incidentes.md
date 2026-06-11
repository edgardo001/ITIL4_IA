# 03 - Plantilla de Registro de Incidentes (Ticket Form)

* **Contexto ITIL:** La Gestión de Incidentes busca **restaurar la operación normal del servicio lo más pronto posible** minimizando el impacto en el negocio. Un incidente "no planificado" no es un cambio ni una duda; arreglamos algo que se rompió (ej. Reiniciar sistema, arreglar bug temporal, cambiar mouse).*

---

## 🎫 1. Datos Generales del Ticket
- **ID de Incidente:** [Ej. INC-10542]
- **Fecha y Hora de Apertura:** [DD/MM/AAAA - HH:MM]
- **Canal de Reporte:** [ ] Teléfono  /  [ ] Portal Web  /  [ ] Email  /  [ ] Monitoreo Automático
- **Estado Actual:** [Nuevo / En Progreso / En Espera (Por Usuario o Proveedor) / Resuelto / Cerrado]

## 👤 2. Datos del Informante / Afectado
- **Nombre de Usuario:** [Nombre Apellido]
- **Departamento / Rol:** [Ej. Área Financiera / Contador]
- **Datos de Contacto:** [Email, Extensión, Teléfono Móvil]

## ✍️ 3. Clasificación y Matriz de Severidad
- **Categoría:** [Ej. Hardware / Redes / Software / Cuentas] -> [Subcategoría: Ej. VPN]
- **Impacto (Tamaño del daño):** [ ] Alto (Toda la empresa) / [ ] Medio (Un departamento) / [ ] Bajo (Un usuario)
- **Urgencia (Prisa por resolver):** [ ] Alta (Proceso crítico frenado) / [ ] Media / [ ] Baja (Puede esperar)
- **➡ Prioridad Calculada:** [Ej. P2 - Alta] (Determina qué SLA aplica. Ver documento 02)

## 📋 4. Detalles del Incidente
- **Título/Asunto:** [Breve. Ej. "Error de conexión al portal ERP al emitir facturas"]
- **Descripción Detallada:** [¿Qué intentaba hacer el usuario? ¿Qué mensaje de error salió? ¿Desde cuándo pasa?]
- **Elemento de Configuración Afectado (CI):** [Ej. PC-FIN-01 o Servidor-ERP-01 (Debe enlazar a la CMDB, ver documento 06)]

## 🛠️ 5. Log de Resolución / Bitácora
*Aquí el analista documenta sus acciones formales.*
- **[DD/MM HH:MM - Analista 1]:** Revisión de la base de datos, servicio interrumpido. Se levanta el servicio manualmente.
- **Acción Correctiva (Workaround de Resolución):** Se reinició el servicio Tomcat de forma manual. Queda funcionando.
- **Código de Cierre:** [ ] Éxito / [ ] Éxito con Workaround Temporal / [ ] Falsa Alarma
- **Solución temporal:** ¿Requiere investigar la Causa Raíz? [ X ] Sí (Derivar a *Gestor de Problemas*)
