<img width="1294" height="732" alt="dashboard_pagina2" src="https://github.com/user-attachments/assets/c458424b-032f-4c1d-b877-b0cdf10b6780" />
<img width="1289" height="736" alt="dashboard_pagina1" src="https://github.com/user-attachments/assets/d1b7a3f6-8c68-426c-8314-7bc06782f0c4" />
# olist-ecommerce-bi-analysis
Análisis comercial y logístico de +96.000 órdenes de Olist E-Commerce mediante Python, Power BI y metodología PACE: Pareto de ventas, cumplimiento de entregas, correlación de Spearman y costos de flete.

# Análisis Comercial y Logístico — Olist E-Commerce (PACE + Python + Power BI)

Diagnóstico integral de más de **96.000 órdenes** del marketplace brasileño **Olist** (período 2016–2018), estructurado bajo la metodología **PACE (Plan, Analyze, Construct, Execute)** para evaluar la evolución comercial, el cumplimiento logístico, la satisfacción del cliente y la incidencia de los costos de envío.

---

## Metodología de Trabajo (PACE)

1. **Plan (Planificación):** Definición de alcance, reglas de negocio y estructuración del modelo relacional en tres bloques funcionales (tríadas: *Comercial*, *Logística/Geográfica* y *Satisfacción*) para evitar productos cartesianos y duplicidades por granularidad.
2. **Analyze (Análisis Exploratorio y Estadístico):** Auditoría y limpieza en **Python**, análisis de Pareto (80/20), evolución mensual (MoM), cálculo de tiempos de entrega y pruebas estadísticas de correlación de Spearman.
3. **Construct (Modelado y Visualización):** Diseño de un **Esquema Estrella** (`Fact_Ventas_Items`, `Dim_Calendario`, `Dim_Clientes`, `Dim_Productos`) y construcción de un tablero ejecutivo interactivo de 2 páginas en **Power BI** con medidas **DAX** sin sesgo por órdenes multi-ítem.
4. **Execute (Conclusiones y Recomendaciones):** Síntesis de hallazgos críticos y propuestas accionables documentadas en un informe ejecutivo formal en **LaTeX**.

---

## Hallazgos Clave

* **Alta Concentración Comercial (Pareto):** El 80% de la facturación total (**R$ 13,22 millones**) se concentra en apenas **16 de las más de 70 categorías** del catálogo (lideradas por *Salud y Belleza*, *Relojes y Regalos* y *Cama, Mesa y Baño*), alcanzando un pico histórico de **R$ 987.765,37** en noviembre de 2017 (*Black Friday*).
* **La Satisfacción Depende Críticamente del Cumplimiento Logístico:** Aunque la tasa global de atraso es del **6,61%**, las órdenes entregadas fuera de plazo sufren una caída de **4,29 a 2,27 estrellas** en su calificación promedio ($\rho = -0,402$, $p < 0,001$ en pedidos atrasados), demostrando que el principal detractor de experiencia es el retraso en la entrega y no la calidad del producto.
* **Doble Penalización en las Regiones Norte y Nordeste:** Estados como **Alagoas (21,41% de atraso)** y **Maranhão (17,43%)** duplican y triplican el promedio nacional de demoras mientras soportan costos medianos de envío entre el **33% y 41%** del precio del producto. Asimismo, categorías masivas como *Electrónicos* (**62,70%**) y *Telefonía* (**43,29%**) enfrentan una carga logística desproporcionada.

---

## Dashboard Interactivo (Power BI)

### Vista 1: Resumen Ejecutivo Comercial y Satisfacción
![Resumen Comercial](dashboard_pagina1.png)

### Vista 2: Diagnóstico Logístico y Costo de Envío
![Diagnóstico Logístico](dashboard_pagina2.png)

---

## Estructura del Repositorio

* `notebook_olist_pace.ipynb` — Limpieza de datos, análisis estadístico y exportación del esquema estrella en Python.
* `dashboard_olist.pbix` — Archivo fuente de Power BI con modelo dimensional y medidas DAX.
* `informe_ejecutivo_olist.pdf` — Reporte técnico y ejecutivo completo redactado en LaTeX.
* `dashboard_pagina1.png` / `dashboard_pagina2.png` — Capturas de las vistas del tablero.

---

## Tecnologías Utilizadas
* **Lenguajes y Librerías:** Python (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`), DAX, LaTeX.
* **Herramientas BI:** Power BI Desktop, Power Query.
