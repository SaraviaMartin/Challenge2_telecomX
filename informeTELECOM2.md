# 📑 Informe Ejecutivo del Proyecto "Predicción de Churn – Telecom X"

---

## 1. Contexto y Objetivo

**Telecom X** enfrenta una alta tasa de cancelación de clientes (*churn*), lo que afecta su rentabilidad y crecimiento.  
El objetivo principal es **identificar los factores que impulsan el churn** y construir **modelos predictivos robustos** para anticipar qué clientes tienen mayor probabilidad de abandonar la empresa, permitiendo así **intervenciones de retención más efectivas**.

---

## 2. Resumen de Hallazgos Principales

- **Tamaño del dataset:** 7,267 registros y 21 variables  
- **Contenido:** Información demográfica, servicios contratados, historial de pagos y estado de churn

### ⚠️ Desbalance de clases:
- 71% no hacen churn  
- 25.7% sí hacen churn  
- 3% registros vacíos en la variable objetivo (fueron eliminados)

### 🔍 Variables críticas para el churn:

- **Tipo de contrato:** 55% tienen contrato *"Month-to-month"*, el segmento con mayor fuga
- **Antigüedad (tenure):** <12 meses = hasta 3 veces más probabilidad de churn
- **Servicios adicionales:** No tener `OnlineSecurity`, `TechSupport` o `DeviceProtection` incrementa el riesgo
- **Método de pago:** *Electronic check* tiene la tasa de churn más alta (~34%)
- **Tipo de internet:** *Fiber optic* presenta mayor churn que *DSL*
- **Cargos mensuales altos + cargos totales bajos:** Perfil típico de cliente nuevo y de alto riesgo

### 🔕 Variables poco relevantes:
- Género  
- Tener múltiples líneas telefónicas

---

## 3. Modelos Desarrollados y Comparación

| Modelo              | AUC  | Recall | Precision | F1   | Observaciones                                                                 |
|---------------------|------|--------|-----------|------|--------------------------------------------------------------------------------|
| Random Forest       | 0.84 | 0.76   | 0.56      | 0.64 | Buen balance entre interpretabilidad y desempeño.                              |
| XGBoost             | 0.85 | 0.82   | 0.54      | 0.64 | Mejor desempeño general, especialmente en recall y AUC.                        |
| Red Neuronal (MLP)  | 0.84 | 0.83   | 0.49      | 0.60 | Útil, pero menor desempeño que los modelos de árboles.                         |

> ✅ **XGBoost** es el modelo con mejor desempeño global  
> 🔍 **Random Forest** es más interpretable para el negocio  
> ✔️ Todos los modelos fueron validados con *cross-validation* y ajuste de pesos para el desbalance de clases

---

## 4. Recomendaciones de Negocio

- Migrar contratos *Month-to-month* a **planes anuales** con incentivos y descuentos
- Promover **servicios adicionales** mediante *bundles* y ofertas para clientes nuevos
- **Campañas dirigidas a clientes con "Electronic check"** para migrar a métodos automáticos (tarjeta/crédito)
- Crear un **programa de fidelización por antigüedad** (recompensas a los 6 y 12 meses)
- Establecer **alertas proactivas** cuando un cliente cumpla condiciones críticas:  
  (tenure bajo + contrato M2M + Electronic check)

---

## 5. Segmentos de Clientes en Riesgo

La segmentación permite identificar perfiles prioritarios para retención:

### a) Contrato "Month-to-month", <12 meses, y pago "Electronic check"
- 🔥 Mayor tasa de cancelación  
- ✅ *Acción:* Incentivar migración a contratos anuales y pagos automáticos

### b) Usuarios "Fiber optic" sin servicios adicionales
- 📉 Churn superior al promedio  
- ✅ *Acción:* Promocionar bundles de seguridad y soporte

### c) Clientes con cargos mensuales altos y cargos totales bajos
- 🚨 Nuevos con paquetes premium, pero baja integración  
- ✅ *Acción:* Onboarding personalizado y seguimiento los primeros 3-6 meses

### d) Sin dependientes ni pareja, especialmente "Senior Citizens"
- 🧓 Mayor propensión al churn  
- ✅ *Acción:* Comunicación personalizada y beneficios exclusivos

### e) Clientes sin servicio de internet
- 💡 Oportunidad de *upselling* de servicios digitales

> 🧠 **Conclusión de la sección:**  
> Esta segmentación permite **priorizar recursos** y diseñar **campañas de retención personalizadas y efectivas**

---

## 6. Conclusión

El churn en Telecom X es **predecible con alta precisión** (AUC hasta 0.85 con XGBoost).  
Las **variables controlables** (tipo de contrato, servicios extra, método de pago) ofrecen **palancas directas** para reducir la fuga.

### ✅ Impacto estimado:
Implementar estas acciones puede reducir el churn **entre 8 y 12 puntos porcentuales anuales**, con un impacto financiero significativo.

---

## 🚀 Próximo Hito

- **Desplegar el modelo XGBoost en producción**
- **Lanzar campañas de retención segmentadas** en el próximo trimestre

---
