# Optimización de flota BiciMAD: Predicción de demanda con Machine Learning 🚲 

> **Estrategia basada en datos para reducir costes operativos y mejorar la disponibilidad del servicio en Madrid.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange?style=flat&logo=scikit-learn)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Completado-success?style=flat)]()

## 📋 Resumen del proyecto

Este proyecto desarrolla un sistema predictivo (End-to-End) para **BiciMAD**, el servicio de bicicletas públicas de Madrid. El objetivo principal fue resolver los problemas de logística (estaciones vacías/llenas) y optimizar el mantenimiento de la flota.

Utilizando datos históricos de **Capital Bikeshare** como proxy y aplicando técnicas avanzadas de Machine Learning, logramos modelar la demanda horaria con una precisión excepcional, permitiendo una toma de decisiones proactiva en lugar de reactiva.

### 🚀 Impacto de negocio proyectado
Basado en nuestro *Executive Memo*, la implementación de este modelo generaría:

* **180.000 €** de ahorro anual estimado en costes operativos.
* **94% de precisión ($R^2$)** en la predicción de demanda horaria (Modelo Random Forest).
* **Identificación de ventanas óptimas** (0:00 - 05:00 AM) para mantenimiento sin afectar al usuario.

---

## 📂 Documentación y entregables

Aquí puedes acceder a los documentos estratégicos y técnicos del proyecto:

| Documento | Descripción | Formato |
| :--- | :--- | :---: |
| **[Ver Presentación Interactiva](https://medley-change-07495344.figma.site)** | 🎨 **Presentación Ejecutiva en Figma** (Visualización de datos y storytelling). | 🌐 Web |
| **[Memorándum Ejecutivo](./docs/BiciMAD_Memo_Ejecutivo.pdf)** | 📄 Resumen de alto nivel para directivos con KPIs y hallazgos clave. | PDF |
| **[Informe Técnico Completo](./docs/BiciMAD_Informe_Completo.docx)** | 📘 Documentación detallada de metodología, EDA y modelos. | DOCX |
| **[Presentación Estática](./docs/BiciMAD_Slides.pdf)** | 📊 Diapositivas utilizadas para la defensa del caso. | PDF |

---

## 🛠️ Stack tecnológico y metodología

El proyecto se estructura en un pipeline de datos clásico:

1.  **EDA (Análisis Exploratorio):** Identificación de patrones bimodales (picos 8AM y 5PM) y estacionalidad (+136% demanda en verano).
2.  **Preprocesamiento:** Limpieza, *Feature Engineering* (creación de variables temporales y meteorológicas).
3.  **Modelado:** Evolución progresiva de modelos para minimizar el error (RMSE).

### Comparativa de modelos

| Modelo | $R^2$ (Precisión) | Observación |
| :--- | :---: | :--- |
| Regresión Lineal | 0.24 | Baseline ineficaz. |
| Regresión Polinómica | 0.92 | Gran mejora, captura no linealidades. |
| **Random Forest** | **0.94** | **Modelo ganador. Robusto y preciso.** |

💻 **[Ver el código completo (Notebook)](./notebooks/BiciMAD_Prediction_Model.ipynb)**

---

## 👥 Equipo de trabajo

Este proyecto fue desarrollado de forma colaborativa, combinando estrategia de negocio y ciencia de datos:

* **María Luisa Ros Bolea** - *Data Strategy & Analysis*
* Pablo Martínez Seco de Herrera
* Juan Diego Valencia Marín

---

## 📬 Contacto y portfolio

Si te interesa saber más sobre cómo los datos pueden transformar estrategias de negocio, ¡conectemos!

* 💼 **LinkedIn:** [María Luisa Ros Bolea](https://www.linkedin.com/in/maría-luisa-ros-bolea-400780160/)
* 📂 **Portfolio Big Data:** [GitHub Profile](https://github.com/malurosbolea-ux)
* 🌐 **Website:** [Digital Strategy Portfolio](https://malurosbolea-ux.github.io/digital-strategy-portfolio/)

---
*Este proyecto fue realizado con fines académicos y de investigación aplicada.*
