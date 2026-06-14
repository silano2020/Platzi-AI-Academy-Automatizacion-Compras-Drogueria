# Sistema Automatizado de Auditoría de Costos y Compras para Droguerías 💊📊

Este repositorio contiene la solución de arquitectura técnica desarrollada para el **Proyecto 2 del Reto AI Academy de Platzi: Multiplica 10x tu impacto profesional**. El sistema trasciende la teoría de prompts e integra un flujo automatizado punta a punta en **n8n** para procesar ofertas complejas de laboratorios farmacéuticos sin intervención manual.

---

## 🛒 El Flujo que Nadie Quiere Hacer en la Distribución Farmacéutica

En el ecosistema diario de una droguería, procesar los listados de precios que envían las farmacéuticas representa una carga operativa crítica:
1. **Formatos Heterogéneos y Desordenados:** Los proveedores no usan un estándar. Un laboratorio envía la cotización nativa en USD, otro en moneda local ocultando la tasa de cambio en el encabezado, y las celdas de costos varían de posición constantemente.
2. **Estructuras de Descuentos en Cascadas:** Las ofertas incluyen descuentos sucesivos complejos (Descuento base + pronto pago + volumen + bonificaciones promocionales tipo 10+1). Hallar el **Costo Neto Real** manual consume horas de análisis.
3. **Riesgo de Sobre-Stock Financiero:** Evaluar si un principio activo (ej. Acetaminofén) ya cuenta con demasiada variedad o marcas duplicadas activas en almacén frente a su rotabilidad real diaria.

---

## 🏗️ Arquitectura de la Solución (Ecosistema Integrado en n8n)

Para resolver este dolor de negocio de raíz, se diseñó e implementó un flujo automatizado dividido en 4 grandes fases lógicas e interconectadas:

```text
 [1. Recepción y Configuración] ➔ [2. Filtros y Extracción] ➔ [3. Análisis Financiero] ➔ [4. Registro y Alertas]
