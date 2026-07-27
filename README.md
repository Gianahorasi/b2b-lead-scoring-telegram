# 🚀 B2B Lead Scoring & Automated RevOps Engine

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-RandomForest-orange.svg)](https://scikit-learn.org/)
[![Telegram API](https://img.shields.io/badge/Telegram-Bot%20API-2CA5E0.svg)](https://core.telegram.org/bots/api)

Motor end-to-end de **Lead Scoring con Machine Learning** y **notificación automatizada** diseñado para optimizar las operaciones de ingresos (*RevOps*) en empresas B2B.

---

## 🎯 Problema de Negocio

En la mayoría de las empresas B2B, los equipos comerciales pierden hasta un **30% a 40% de su tiempo** contactando prospectos (*leads*) poco calificados o atendiendo solicitudes por orden de llegada. Esto causa:
* **Ineficiencia comercial:** Vendedores atendiendo contactos con baja intención de compra.
* **Procesos lentos:** Los *leads* de alto valor (CEO, presupuestos altos) se enfrían esperando respuesta.
* **Distribución desigual:** Falta de un algoritmo transparente para asignar clientes a la fuerza de ventas.

---

## 💡 La Solución

Este proyecto automatiza todo el ciclo de calificación y distribución mediante un pipeline en Python:

1. **Modelado Predictivo de Conversión:** Un algoritmo `RandomForestClassifier` evalúa características clave como *cargo*, *presupuesto*, *interacción web*, *descargas* y *solicitudes de demo* para predecir la probabilidad de cierre ($0-100\%$).
2. **Asignación Equitativa (Round-Robin):** Filtra los clientes prioritarios ($\ge 50\%$ de probabilidad) y los distribuye de forma rotativa entre los ejecutivos de cuenta activos.
3. **Notificaciones Push en Tiempo Real:** Se integra con la **API HTTP de Telegram** para enviar a cada vendedor su resumen matutino consolidado con sus **Top 3 Leads Prioritarios**.

---

## 🏗️ Arquitectura del Pipeline

```text
[ Datos de Leads (CRM / Web) ]
              │
              ▼
[ Feature Engineering & One-Hot Encoding ]
              │
              ▼
[ Modelo ML: RandomForestClassifier ] ──► (Calcula % de probabilidad)
              │
              ▼
[ Filtro de Calidad (Score >= 50%) ]
              │
              ▼
[ Algoritmo Round-Robin ] ──► (Asigna vendedor_asignado)
              │
              ▼
[ Bot API de Telegram ] ──► (Alerta instantánea al móvil del vendedor)
