# 07 - Registro de Mejora Continua (Continual Improvement Register - CIR)

* **Contexto ITIL:** "La Mejora Continua es responsabilidad de todos". En lugar de esperar grandes transformaciones cada 5 años, TI debe recoger ideas de mejora a diario. El Registro de Mejora Continua (CIR) es una base de datos de ideas, sugerencias y quejas convertidas en oportunidades.*

---

## 🚀 1. Identificación de la Iniciativa
- **ID de Mejora:** [Ej. CSI-2026-015]
- **Título de la Propuesta:** [Ej. Automatizar reinicio de claves por auto-servicio/Whatsapp]
- **Fecha de Registro:** [DD/MM/AAAA]
- **Registrador/Solicitante:** [Ej. Equipo de Service Desk / Mesa de Ayuda]
- **Estado Actual:** [ Idea Nueva / En Análisis / Aprobada - En Ejecución / Desestimada / Implementada Exitosamente ]

## 🔍 2. Justificación (¿Cuál es la visión?)
- **Problema / Oportunidad Actual:** [Encontramos mediante los reportes que el 40% de los incidentes mensuales (aprox. 300 tickets) son pura y exclusivamente usuarios olvidando su contraseña corporativa. Esto nos quita tiempo valioso, y genera frustración de hasta 3 horas al usuario por algo simple.]
- **¿Qué queremos lograr? (Medible):** [Reducir los tickets por reinicio de contraseña en un 80% (240 menos al mes), bajando el tiempo de respuesta del usuario a menos de 1 minuto 24/7.]

## 📐 3. Plan de Acción (El ciclo de mejora)
*Basado en el Modelo de Mejora Continua de ITIL:*
- **¿Dónde estamos ahora? (Línea Base):** 300 tickets/mes de reseteo manual de claves, 4 minutos de esfuerzo de analista por cada ticket (Gasto oculto: 20 horas de equipo/mes).
- **¿Cómo llegaremos ahí? (Plan propuesto):** Pagar licencia de un bot integrado entre Active Directory e Intranet/Whatsapp que permita resetear contraseña validando identidad por SMS u OTP.
- **¿Qué recursos necesitamos? (Presupuesto/Tiempo):** Presupuesto mensual USD 50. Implementación: 2 semanas por el equipo de seguridad.

## 📈 4. Revisión y Confirmación de Valor
- **Métricas a Evaluar tras implementar:** [% de Tickets de Password Reset respecto al total del mes].
- **Evaluador Designado para medir éxito:** [Nombre del Director de Mesa de Ayuda].
- **¿Se logró el objetivo?:** [ ] En pendiente (Cargar después) / [ ] Sí, tickets bajaron a solo 10 mensuales en soporte humano.
- **Lecciones aprendidas:** [La adopción del sistema requiere una fuerte campaña de comunicación por parte de Recursos Humanos].
