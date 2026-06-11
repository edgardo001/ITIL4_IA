# 02 - Plantilla de Acuerdo de Nivel de Servicio (SLA)

* **Contexto ITIL:** El Service Level Agreement (SLA) -o Acuerdo de Nivel de Servicio- es un documento formal (firmado/acordado) entre el departamento de TI y el cliente/negocio. Establece en números fríos cuál será la calidad mínima aceptable del servicio proporcionado. Sirve para gestionar expectativas de manera realista.*

---

## 📜 1. Información del Acuerdo
- **Nombre del Documento:** [Ej. SLA_Soporte_Usuarios_2026]
- **Servicio Asociado:** [ID del Servicio desde el Catálogo, Ej. SRV-001, SRV-002]
- **Fecha de Inicio:** [DD/MM/AAAA]
- **Fecha de Revisión Programada:** [DD/MM/AAAA (Usualmente anual)]
- **Partes Firmantes:**
    - **Por el Cliente/Negocio:** [Ej. María García, Directora Administrativa]
    - **Por TI / Proveedor:** [Ej. Carlos López, Gerente de Operaciones de TI]

## 🎯 2. Objetivos de Calidad y Disponibilidad (Targets)
*Define aquí las métricas exactas por las cuales se medirá el éxito del servicio.*

- **Disponibilidad Mensual (%):** [Ej. 99.5%]
- **Capacidad/Rendimiento:** [Ej. El sistema web debe cargar en menos de 2 segundos en el 90% de las solicitudes]
- **Mantenimiento Programado:** [Ej. Las ventanas de mantenimiento solo se pueden realizar los domingos de 02:00 a 05:00 AM, notificando con 48 hs de antelación.]

## 🚨 3. Tiempos de Resolución de Incidentes
*(La categorización Prioridad se calcula basándose en el Impacto x Urgencia).*

| Prioridad | Ejemplo de Situación | Tiempo de Respuesta Prometido | Tiempo de Resolución Prometido |
| :--- | :--- | :--- | :--- |
| **P1 - Crítica** | Caída total del sistema de ventas online. | 15 Minutos (24/7) | 4 Horas |
| **P2 - Alta** | Falla de aplicación para un departamento entero. | 1 Hora (Hábiles) | 8 Horas Hábiles |
| **P3 - Media** | Falla en PC de un usuario (no bloqueante). | 4 Horas (Hábiles) | 24 Horas Hábiles |
| **P4 - Baja** | Peticiones de información o cambios simples. | 24 Horas (Hábiles) | 5 Días Hábiles |

*NOTA ("Response vs Resolution"): El "Nivel de Respuesta" es el tiempo límite para indicar al usuario "Ya vimos el ticket y estamos en ello", el de "Resolución" es para tenerlo arreglado de forma funcional.*

## 📈 4. Multas y Excepciones
- **Exclusiones (Cuándo NO aplica este SLA):** [Ej. Casos fortuitos, caídas masivas de internet regional, o fallos en equipos propios del empleado (BYOD) que no son controlados por la empresa.]
- **Penalizaciones/Créditos:** [Ej. Si la disponibilidad baja de 99%, se descontará un 5% de la tarifa mensual del servicio en la facturación interna.]
