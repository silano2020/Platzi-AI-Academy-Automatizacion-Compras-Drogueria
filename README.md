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

🔴 1. Recepción y Configuración
Webhook Trigger: Escucha y captura de forma indiferente y automatizada la entrada de listados o correos enviados por los laboratorios comerciales.

Configurar Variables: Mapeo de parámetros globales iniciales del sistema.

🟢 2. Filtros y Extracción de Datos Heterogéneos
Validación de Datos: Filtra documentos corruptos o spam.

Read Binary File: Extrae el contenido de texto plano de archivos PDF o Excel.

Mapeo Elástico por IA: El motor de IA analiza las primeras líneas del archivo para deducir dinámicamente qué proveedor es, su moneda nativa y si incluye o no la tasa de cambio indexada, estandarizando los campos obligatorios antes de la auditoría.

🟡 3. Análisis Financiero Avanzado (Motor de Inteligencia)
Usando modelos optimizados de lenguaje (GPT-4o mini), el sistema procesa la matemática de descuentos comerciales sucesivos para calcular de forma ponderada el Costo Neto Real en USD.

Cruza dinámicamente los datos de stock y ventas mensuales del almacén para dictaminar el estatus de rotación.

🔵 4. Registro y Alertas de Margen
Google Sheets Node: Inserta de forma automática los datos homogenizados directamente en el cuadro de control de la Encargada de Compras.

Telegram Trigger / Alertas: Si el algoritmo identifica una "Oportunidad Estratégica de Margen" (ahorro superior al 10% con stock crítico), notifica de inmediato al smartphone de la gerencia para proceder con la inversión.

📥 Código Fuente y Reproducibilidad
El plano arquitectónico estructural de esta automatización se encuentra disponible en la carpeta /n8n en formato .json. Puede ser importado instantáneamente en cualquier servidor dedicado o entorno local con Docker mediante copiar y pegar en el lienzo de n8n.

Desarrollado con 💙 para el Reto AI Academy de Platzi.
