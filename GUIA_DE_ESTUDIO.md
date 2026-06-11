# Guía de Estudio ITIL 4

Guía completa para el estudio y preparación de exámenes de certificación **ITIL 4 Foundation**.

---

## 1. Resumen del Framework

**ITIL (Information Technology Infrastructure Library)** es el marco de referencia global para la Gestión de Servicios de TI (ITSM). Su propósito es alinear los servicios de TI con las necesidades del negocio para crear **valor**.

### Versiones
| Versión | Año | Característica Clave |
|---------|-----|---------------------|
| ITIL v3 | 2007 | Ciclo de vida del servicio |
| ITIL 4 | 2019 | Enfoque en co-creación de valor, Agile, DevOps, Lean |

---

## 2. Conceptos Fundamentales

### Servicio
Medio para habilitar la creación de **valor** conjunto, facilitando resultados que el cliente quiere obtener sin gestionar costos y riesgos específicos.

### Valor
- No se "entrega" — se **co-crea** entre proveedor y consumidor.
- Se compone de: **Utilidad** (funcionalidad) + **Garantía** (disponibilidad, capacidad, continuidad, seguridad).

### Producto vs Servicio
- **Producto:** Configuración de recursos de TI creados para ser entregados.
- **Servicio:** Entrega continua de valor mediante productos y recursos.

### Partes Interesadas
- **Proveedor de Servicios** (TI)
- **Consumidor** (Cliente, Usuario, Sponsor)
- **Otros stakeholders** (Reguladores, Socios)

---

## 3. Los 7 Principios Guía

| # | Principio | Significado |
|---|-----------|-------------|
| 1 | Centrarse en el valor | Todo debe traducirse en valor para el negocio |
| 2 | Empezar donde estás | Aprovechar lo existente antes de reinventar |
| 3 | Progresar iterativamente con feedback | Pequeñas mejoras continuas con retroalimentación |
| 4 | Colaborar y promover la visibilidad | Transparencia y trabajo interdepartamental |
| 5 | Pensar y trabajar de forma holística | Visión integral de personas, procesos, tecnología |
| 6 | Mantenerlo simple y práctico | Eliminar burocracia que no aporta valor |
| 7 | Optimizar y automatizar | Automatizar todo lo posible, humanizar lo necesario |

> **Tip de examen:** En preguntas sobre "¿Qué principio aplicar?", identifica palabras clave como "empezar desde cero" → empezar donde estás, "automatizar" → optimizar y automatizar, etc.

---

## 4. Las 4 Dimensiones de la Gestión de Servicios

| Dimensión | Pregunta Clave |
|-----------|---------------|
| 1. Organización y Personas | ¿Tenemos el talento y la cultura adecuados? |
| 2. Información y Tecnología | ¿Usamos las herramientas correctas? |
| 3. Socios y Proveedores | ¿Gestionamos bien nuestras dependencias externas? |
| 4. Flujos de Valor y Procesos | ¿Nuestros procesos agregan o destruyen valor? |

> **Regla de oro:** Las 4 dimensiones deben estar equilibradas. Si una falla, el servicio será deficiente.

---

## 5. El Sistema de Valor del Servicio (SVS)

El SVS describe cómo los componentes y actividades de la organización trabajan juntos para facilitar la creación de valor.

### Componentes del SVS
1. **Principios Guía** (los 7 principios)
2. **Gobernanza** (dirección y control)
3. **Cadena de Valor del Servicio** (6 actividades)
4. **Prácticas** (34 prácticas de gestión)
5. **Mejora Continua** (motor transversal)

### Las 6 Actividades de la Cadena de Valor
```
Plan → Improve → Engage → Design & Transition → Obtain/Build → Deliver & Support
```
1. **Plan:** Visión, estrategia, dirección
2. **Improve:** Mejora continua en todos los niveles
3. **Engage:** Relación con stakeholders
4. **Design & Transition:** Diseño y transición de servicios
5. **Obtain/Build:** Adquisición y construcción de componentes
6. **Deliver & Support:** Entrega y soporte de servicios

---

## 6. Prácticas ITIL 4 (Las 34)

Clasificadas en 3 grupos:

### Prácticas de Gestión General (14)
- Gestión de la Mejora Continua ✅
- Gestión de la Seguridad de la Información
- Gestión de Relaciones
- Gestión de Proveedores
- Gestión de Riesgos
- Gestión de Proyectos
- Gestión de Estrategias
- Gestión de Portafolios
- Gestión de la Innovación
- Gestión del Conocimiento
- Gestión de Procesos
- Gestión de la Configuración del Servicio
- Gestión de Cambios Organizacionales
- Gestión de la Disponibilidad y Capacidad

### Prácticas de Gestión de Servicios (17)
- **Gestión de Incidentes** ✅ → Restaurar servicio rápidamente
- **Gestión de Problemas** ✅ → Eliminar causas raíz
- **Gestión de Niveles de Servicio** ✅ → SLA, OLA, UC
- **Gestión del Catálogo de Servicios** ✅ → Lista de servicios activos
- **Gestión de Solicitudes** → Atender solicitudes predefinidas
- **Gestión de Activos de TI** → Inventario de activos
- **Gestión de la Configuración** ✅ → CMDB y CIs
- **Habilitación de Cambios** ✅ → Control de cambios
- **Gestión de Liberaciones** → Despliegues controlados
- **Gestión del Service Desk** → Punto de contacto único
- **Gestión de la Continuidad** → BCP/DRP
- **Gestión de la Capacidad** → Rendimiento y crecimiento
- **Gestión de la Disponibilidad** → Uptime y redundancia
- **Gestión de la Seguridad** → Confidencialidad, integridad, disponibilidad
- **Gestión de Validación y Pruebas** → Aseguramiento de calidad
- **Gestión del Portfolio de Servicios** → Estrategia de servicios
- **Gestión de la Demanda** → Patrones de actividad

### Prácticas de Gestión Técnica (3)
- Gestión de Despliegues
- Gestión de Infraestructura y Plataformas
- Gestión de Desarrollo de Software

✅ = Cubiertas en las plantillas de este repositorio

---

## 7. Tabla Comparativa: Incidente vs Problema vs Cambio

| Aspecto | Incidente | Problema | Cambio (RFC) |
|---------|-----------|----------|--------------|
| **Objetivo** | Restaurar servicio rápido | Encontrar causa raíz | Modificar controladamente |
| **Acción** | Workaround / Solución temporal | Análisis (RCA) | Planificar y ejecutar cambio |
| **¿Qué lo activa?** | Usuario reporta falla | Incidentes recurrentes | Problema requiere solución |
| **Prioridad** | Impacto × Urgencia | Frecuencia × Severidad | Riesgo × Beneficio |
| **Ejemplo** | "No puedo enviar correos" | "Servidor de correo falla cada 48h" | "Actualizar servidor Exchange" |

---

## 8. Flujo de Trabajo Integrado

```
Usuario reporta falla
       ↓
[Gestión de Incidentes] → Resolución rápida (temporal)
       ↓
¿Incidente recurrente?
       ↓ Sí
[Gestión de Problemas] → Análisis de Causa Raíz (RCA)
       ↓
¿Requiere cambio?
       ↓ Sí
[Habilitación de Cambios] → RFC → Plan → Aprobación → Ejecución
       ↓
[Mejora Continua] → Lecciones aprendidas → Optimización
```

---

## 9. Preguntas Frecuentes de Examen

### Pregunta 1
> **¿Cuál es el propósito de la Gestión de Incidentes?**
> Restaurar la operación normal del servicio lo más rápido posible, minimizando el impacto en el negocio.

### Pregunta 2
> **¿Qué diferencia un Incidente de un Problema?**
> Un incidente es una interrupción no planificada; un problema es la causa raíz subyacente de uno o más incidentes.

### Pregunta 3
> **¿Cuál de los 7 principios guía sugiere no empezar desde cero?**
> "Empezar donde estás" (Principio #2).

### Pregunta 4
> **¿Cuántas dimensiones tiene la gestión de servicios en ITIL 4?**
> 4 dimensiones: Organización y Personas, Información y Tecnología, Socios y Proveedores, Flujos de Valor y Procesos.

### Pregunta 5
> **¿Qué es un SLA?**
> Un Acuerdo de Nivel de Servicio (Service Level Agreement) es un documento formal entre TI y el cliente que define la calidad mínima aceptable del servicio.

### Pregunta 6
> **¿Qué es un CI en ITIL?**
> Un Elemento de Configuración (Configuration Item) es cualquier componente que necesita ser gestionado para entregar un servicio de TI.

### Pregunta 7
> **¿Cuál es la diferencia entre un Cambio Normal y un Cambio de Emergencia?**
> El cambio Normal sigue el flujo completo de evaluación y aprobación del CAB. El de Emergencia acelera el proceso debido a un riesgo inminente.

### Pregunta 8
> **¿Qué significa el principio "Optimizar y Automatizar"?**
> Que las actividades humanas deben dedicarse a tareas que requieren criterio, y todo lo repetitivo debe automatizarse.

### Pregunta 9
> **¿Qué es el Registro de Mejora Continua (CIR)?**
> Una base de datos de ideas, sugerencias y quejas convertidas en oportunidades de mejora para los servicios de TI.

### Pregunta 10
> **¿Cuál es la actividad central de la Cadena de Valor del Servicio?**
> No hay una actividad "central" — las 6 actividades trabajan de forma interconectada. Sin embargo, "Deliver & Support" es la que entrega valor directamente al usuario.

---

## 10. Glosario Rápido

| Término | Definición |
|---------|-----------|
| **CAB** | Change Advisory Board — Junta que revisa y aprueba cambios |
| **CI** | Configuration Item — Elemento gestionado en la CMDB |
| **CIR** | Continual Improvement Register — Registro de mejoras |
| **CMDB** | Configuration Management Database — Base de datos de configuración |
| **KEDB** | Known Error Database — Base de errores conocidos |
| **OLA** | Operational Level Agreement — Acuerdo entre equipos internos de TI |
| **RCA** | Root Cause Analysis — Análisis de causa raíz |
| **RFC** | Request for Change — Solicitud de cambio |
| **SLA** | Service Level Agreement — Acuerdo de nivel de servicio |
| **SVS** | Service Value System — Sistema de valor del servicio |
| **UC** | Underpinning Contract — Contrato con proveedor externo |
| **Workaround** | Solución temporal mientras se implementa la definitiva |

---

## 11. Recursos de Estudio

- [Axelos ITIL 4 Official Site](https://www.axelos.com/best-practice-solutions/itil)
- ITIL 4 Foundation Exam Syllabus
- Simuladores de examen gratuitos en línea
- Guía Resumen ITIL 4 → [CONTENIDO/00_Guia_Resumen_ITIL.md](CONTENIDO/00_Guia_Resumen_ITIL.md)

---

> **Consejo final:** Para el examen de certificación, enfócate en los 7 principios guía, las 4 dimensiones, el SVS, y la diferencia clave entre Incidente/Problema/Cambio. Las preguntas suelen ser situacionales: "Un usuario reporta X, ¿qué práctica aplica?"
