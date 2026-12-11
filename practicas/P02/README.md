Práctica 2 – Acuerdo de Nivel de Servicio (SLA) y Diseño de SLOs

**Asignatura:** Sistemas Distribuidos · Grupo 7CV1  
**Semestre:** 27/1  
**Alumno(s):** Peña Reyes Oscar Yishaq, Santos Garduño Hugo, Angel Perez Alejandro 
**Proyecto:** Tienda Online Simple (API de productos, carrito y pedidos)  
**Proveedor de nube:** Amazon Web Services (AWS)  
**Fecha de entrega:** 

---

## 1. Descripción del proyecto y arquitectura

El sistema es una API REST de una tienda online simple que permite consultar productos, gestionar un carrito y crear pedidos.

### Arquitectura preliminar
Internet
↓
Route 53 (DNS)
↓
Application Load Balancer (ALB)
↓
EC2 (aplicación)
↓
Amazon RDS (PostgreSQL o MySQL)     ← base de datos de productos y pedidos
+
Amazon S3                           ← almacenamiento de imágenes de productos



**Estimación de costos aproximada:** $40 – $65 USD / mes.

---

## 2. Tabla 1 – Anatomía de los SLA

### Amazon EC2
- **URL:** [https://aws.amazon.com/compute/sla/](https://aws.amazon.com/compute/sla/) (Consultado: 26/10/2026)
- **Compromiso:**  
  - Región (2+ AZ): **99.99%**  
  - Instancia individual: **99.5%**
- **Definición de inactividad:** Sin conectividad externa
- **Exclusiones:** Fuerza mayor, acciones del cliente, software/hardware del cliente, suspensión por contrato
- **Créditos:** 10% / 30% / 100%
- **Reclamación:** Caso en Support Center + logs (antes del 2º ciclo)
- **Minutos permitidos:** 99.99% → 4.32 min | 99.5% → **216 min**

### Amazon RDS
- **URL:** [https://aws.amazon.com/rds/sla/](https://aws.amazon.com/rds/sla/) (Consultado: 26/10/2026)
- **Compromiso:**  
  - Multi-AZ: **99.95%**  
  - Single-AZ: **99.5%**
- **Definición de inactividad:** Todas las conexiones fallan durante 1 minuto
- **Exclusiones:** Fuerza mayor, acciones del cliente, sobrecarga de instancias micro, no seguir mejores prácticas
- **Créditos:** 10% / 25% / 100%
- **Reclamación:** Caso en Support Center + logs
- **Minutos permitidos:** Multi-AZ → 21.6 min | Single-AZ → **216 min**

### Amazon S3
- **URL:** [https://aws.amazon.com/s3/sla/](https://aws.amazon.com/s3/sla/) (Consultado: 26/10/2026)
- **Compromiso:** **99.9%** (Standard)
- **Definición de inactividad:** Error Rate alto (InternalError o ServiceUnavailable)
- **Exclusiones:** Fuerza mayor, acciones del cliente, software del cliente
- **Créditos:** 10% / 25% / 100%
- **Reclamación:** Caso en Support Center + logs
- **Minutos permitidos:** **43.2 min**

### Application Load Balancer (ALB)
- **URL:** [https://aws.amazon.com/elasticloadbalancing/sla/](https://aws.amazon.com/elasticloadbalancing/sla/)
- **Compromiso:** **99.99%**
- **Minutos permitidos:** **4.32 min**

> Las capturas de las páginas oficiales se encuentran en la carpeta `evidencias/P02/`.

---

## 3. Tabla 2 – Disponibilidad compuesta

| Componente              | SLA Individual     | Con Redundancia          | Costo extra aproximado |
|-------------------------|--------------------|---------------------------|------------------------|
| DNS (Route 53)          | 100%               | 100%                      | $0                     |
| Balanceador (ALB)       | 99.99%             | 99.99%                    | Incluido               |
| Cómputo (EC2)           | 99.5%              | ≈ 99.9999% (2 AZ)         | +$10–15 / mes          |
| Base de datos (RDS)     | 99.5% (Single)     | 99.95% (Multi-AZ)         | +$15–25 / mes          |
| Almacenamiento (S3)     | 99.9%              | 99.9%                     | $0                     |
| **Compuesto total**     | **≈ 98.90%**       | **≈ 99.84%**              | +$25–40 / mes          |
| **Minutos de falla/mes**| **≈ 475 min**      | **≈ 69 min**              | —                      |

**Eslabón más débil:** EC2 instancia única y RDS Single-AZ (ambos con 99.5%).

**Diagrama de arquitectura:** `docs/arquitectura/diagrama-arquitectura.png`

---

## 4. Tabla 3 – SLOs del proyecto

| SLO                  | Objetivo | Presupuesto de error | Ventana   | Herramienta principal      |
|----------------------|----------|----------------------|-----------|----------------------------|
| Disponibilidad       | **99.5%**| 216 minutos          | 30 días   | CloudWatch + UptimeRobot   |
| Latencia p95         | **99%**  | 432 minutos          | 30 días   | CloudWatch                 |
| Éxito de pedidos     | **99.0%**| 432 minutos          | 30 días   | CloudWatch Logs            |

**Detalle de cada SLO:**

- **Disponibilidad:** Proporción de peticiones sin error 5xx (medida en el ALB).
- **Latencia p95:** Proporción de peticiones con respuesta ≤ 800 ms.
- **Éxito de pedidos:** Proporción de `POST /orders` que terminan correctamente.

El detalle completo está en [`docs/slo.md`](../../docs/slo.md).

---

## 5. Cláusula de SLA del proyecto

El sistema **Tienda Online Simple** ofrece un compromiso de disponibilidad mensual del **99.0%**.

Se considera el servicio “no disponible” cuando el endpoint principal de la API no responde con códigos 2xx o 3xx durante períodos continuos de al menos un minuto (medido desde el ALB).

**Exclusiones:**
- Mantenimiento programado (máximo 2 horas semanales, avisado con 48 h de anticipación)
- Fallas causadas por el cliente (errores 4xx, mala configuración, etc.)
- Fuerza mayor
- Fallas de dependencias externas

**Créditos:**
- Entre 99.0% y 95.0% → 10% de crédito
- Menos de 95.0% → 25% de crédito

El SLO interno del proyecto es de **99.5%** (más exigente que este SLA) para tener margen de maniobra en despliegues y correcciones.

---

## 6. Respuestas a las preguntas de análisis

### Pregunta 1
El SLA de EC2 solo considera “Unavailable” cuando la instancia pierde conectividad externa. Una falla típica que dejaría la aplicación caída sin contar como downtime del proveedor es un **bug en el código** o una mala configuración del Security Group. Esta falla es responsabilidad del cliente. El SLI de errores 5xx medido en el ALB la detectaría.

### Pregunta 2
Con una factura estimada de $50 USD, una caída de 8 horas generaría aproximadamente **$5 USD** de crédito (10%). Si en esas 8 horas se perdieran $200 USD en ventas, la pérdida real sería mucho mayor. El SLA no es un seguro porque solo devuelve un porcentaje de lo pagado al proveedor, no cubre pérdidas de negocio.

### Pregunta 3
Google Cloud en la región de México (Querétaro) ofrece 99.95% en multizona (frente a 99.99% en otras regiones). Para lograr 99.99% residiendo en México se necesitaría arquitectura multi-región, lo que eleva bastante el costo.

### Pregunta 4
El SLO no puede ser mayor que la disponibilidad compuesta porque el sistema no puede ser más confiable que su eslabón más débil.  
Mejoras posibles:
1. Usar 2 instancias EC2 en distintas AZ (+$10–15/mes)
2. Cambiar RDS a Multi-AZ (+$15–25/mes)

### Pregunta 5
En el incidente de AWS us-east-1 de octubre 2025, el SLI de disponibilidad (errores 5xx) habría detectado la caída rápidamente. Con un presupuesto de solo 216 minutos, una caída larga habría agotado completamente el presupuesto de error del mes.

### Pregunta 6
Si ya se consumió el 80% del presupuesto de error en la primera semana, **no se despliega** la nueva función. Según la política definida, se congelan los cambios de funcionalidad hasta recuperar al menos el 25% del presupuesto.

---

## 7. Lista de verificación

- [x] Tabla 1 completa con URLs y fechas
- [x] Tabla 2 con cálculo de disponibilidad compuesta
- [x] Diagrama de arquitectura
- [x] docs/slo.md con 3 SLOs
- [x] Cláusula de SLA del proyecto
- [x] Respuestas a las 6 preguntas
- [x] Capturas de las páginas de SLA
- [x] Monitor sintético (bonus)
- [x] Bitácora del día

---

## 8. Conclusiones

Esta práctica permitió entender la diferencia real entre un SLA de proveedor y un SLO interno. La disponibilidad se degrada al poner servicios en serie, por lo que es fundamental conocer el eslabón más débil. Definir un presupuesto de error y una política clara de congelamiento de despliegues es una buena práctica de ingeniería de confiabilidad.

---

## 9. Referencias

- Amazon Compute SLA: https://aws.amazon.com/compute/sla/
- Amazon RDS SLA: https://aws.amazon.com/rds/sla/
- Amazon S3 SLA: https://aws.amazon.com/s3/sla/
- Elastic Load Balancing SLA: https://aws.amazon.com/elasticloadbalancing/sla/
- Beyer et al. (2016). Site Reliability Engineering. O’Reilly.

---

## 10. Uso de IA generativa

Se utilizó Grok (xAI) como apoyo para organizar el documento, verificar cálculos y redactar borradores. Todo el contenido fue revisado y comprendido por el alumno.

---

## 11. Tabla de contribución

| Actividad                              | Responsable      |
|----------------------------------------|------------------|
| Análisis de SLA de EC2, RDS y S3       |PEÑA REYES YISHAQ |
| Cálculo de disponibilidad compuesta    |PEÑA REYES YISHAQ |
| Definición de SLIs y SLOs              |PEÑA REYES YISHAQ |
| Redacción de cláusula de SLA           |PEÑA REYES YISHAQ |
| Respuestas a preguntas de análisis     |PEÑA REYES YISHAQ |
| Elaboración del documento              |PEÑA REYES YISHAQ |


