# 06 - Elemento de Configuración (CMDB - Configuration Item)

* **Contexto ITIL:** La Gestión de la Configuración se lleva a cabo en la CMDB (Base de Datos de Gestión de la Configuración). Un CI (Elemento de Configuración) representa "todo lo que necesitamos gestionar para dar un servicio". No es solo un inventario de activo fijo, sino un registro de relaciones (Ej. Si se apaga "Servidor X", ¿Qué Servicios se caen?).*

---

## 🗄️ 1. Identificador de Elemento (CI)
- **ID Único de CI:** [Ej. SRV-WIN-BD001]
- **Tipo / Clase de Elemento:** [ ] Servidor Físico / [ ] Máquina Virtual / [ ] Switch de Red / [ ] Aplicación de Software / [ ] Base de Datos / [ ] Documentación / [ ] Licencia
- **Nombre Técnico:** [Ej. DB_PROD_FINANZAS]
- **Estado Vital:** [ ] Adquirido / [ ] En Pruebas / [X] En Producción / [ ] En Mantenimiento / [ ] Retirado del Servicio

## 📋 2. Atributos Técnicos
*Estos variarán dependiendo del Tipo de CI. Ejemplo para un Servidor DataBase.*
- **Ubicación Física/Lógica:** [Ej. Datacenter Secundario - Rack 4 // o AWS us-east-1]
- **Sistema Operativo / Versión:** [Ej. Windows Server 2022 Datacenter]
- **Dirección IP / MAC:** [Ej. 192.168.10.45]
- **Responsable Técnico / Custodio:** [Ej. DBAs Senior - Juan Ruiz]
- **Criticidad de Negocio:** [ Nivel 1 - Muy Alta ]

## 🔗 3. Relaciones y Dependencias (EL CORAZÓN DE LA CMDB)
*¿Cómo se conecta este bloque con el resto de nuestra empresa?*
- **Soporta al Servicio/Aplicación (Hacia arriba):** [Soporta al Catálogo de Servicios: SRV-004 ERP Finanzas y SRV-002 Nóminas]
- **Depende de (Hacia abajo):** [Depende de Almacenamiento SAN (CI: SAN-STORAGE-01) y del Switch Principal (CI: NW-SW-CORE01)]
- **Relaciones de Redundancia:** [Está clonado con (CI: SRV-WIN-BD002 - Clúster Secundario)]

## 📖 4. Historial Operativo (Conexión cruzada con ITIL)
- **Incidentes Recientes Asociados:** [INC-10542 - Lentitud reportada]
- **Problemas Asociados:** [PRB-0083 - Memory Leak en Java]
- **Cambios RFC Asociados (Última actualización):** [RFC-3004 - Se instaló parche XYZ el día 15/Ago]

*(Nota: En empresas reales, la CMDB no se lleva en documentos como este, sino en sistemas de ITSM automáticos como Jira Service Management, ServiceNow o GLPI que generan mapas visuales de estas conexiones y auto-descubren componentes en la red).*
