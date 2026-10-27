# SLOs del proyecto – Tienda Online Simple

## SLO 1 — Disponibilidad de la API

- **Servicio:** api-tienda (endpoint público detrás del ALB)
- **SLI (definición):** proporción de peticiones válidas respondidas sin error 5xx
- **SLI (implementación):** `(RequestCount − HTTPCode_Target_5XX_Count) / RequestCount`  
  Medido en el Application Load Balancer (CloudWatch). Se excluyen health checks y errores 4xx del cliente.
- **Ventana:** 30 días móviles
- **Objetivo (SLO):** 99.5 %
- **Presupuesto de error:** 0.5 % × 43 200 min = **216 minutos** por ventana
- **Alertas:**
  - Aviso al consumir el 50 % del presupuesto (108 min)
  - Crítica al consumir el 100 % (216 min)
- **Política:** Al agotarse el presupuesto se congelan los despliegues de funciones nuevas hasta recuperar al menos el 25 % del presupuesto. Decide el responsable del proyecto.
- **Verificación externa:** Monitor sintético cada 5 minutos sobre `GET /health`
- **Responsable:** PEÑA REYES YISHAQ 
- **Revisión:** Cada cierre parcial

---

## SLO 2 — Latencia p95 de la API

- **Servicio:** api-tienda
- **SLI:** proporción de peticiones válidas con latencia ≤ 800 ms (percentil 95)
- **Punto de medición:** Application Load Balancer (CloudWatch – TargetResponseTime)
- **Ventana:** 30 días móviles
- **Objetivo:** 99 %
- **Presupuesto de error:** 1 % × 43 200 min ≈ **432 minutos**
- **Alertas:** 50 % (216 min) y 100 % (432 min)
- **Política:** Misma que el SLO 1
- **Responsable:** [Tu Nombre]

---

## SLO 3 — Éxito en creación de pedidos (Dominio)

- **SLI:** proporción de peticiones `POST /orders` que terminan en estado “created” o “confirmed”
- **Punto de medición:** Logs de la aplicación + métricas personalizadas
- **Ventana:** 30 días móviles
- **Objetivo:** 99.0 %
- **Presupuesto de error:** **432 minutos**
- **Alertas:** 50 % y 100 % del presupuesto
- **Política:** Misma que el SLO 1
- **Responsable:** PEÑA REYES YISHAQ 
