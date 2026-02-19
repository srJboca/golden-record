# 🥇 OmniTech Global: Master Data Management (MDM) & Golden Record



¡Bienvenido al repositorio del laboratorio de **Master Data Management (MDM)** y creación del **Golden Record**! 

Este proyecto es un laboratorio práctico (estilo caso de estudio) diseñado para enseñar cómo resolver problemas complejos de fragmentación de datos corporativos utilizando **PySpark**, **Databricks** y **Delta Lake**.

## 📖 Contexto del Negocio (El Caso OmniTech Global)
OmniTech Global es una empresa SaaS B2B en hipercrecimiento que sufre una grave "crisis de confianza en los datos". La información de sus clientes está fragmentada en tres silos incompatibles:
1. **Salesforce (Ventas):** Datos manuales, apurados y con omisiones.
2. **HubSpot (Marketing):** Datos automatizados de formularios web con múltiples formatos.
3. **Oracle (Finanzas):** Nombres legales estrictos exigidos para facturación y auditoría.

**El objetivo de este proyecto** es construir un pipeline de datos que ingeste esta información caótica, aplique reglas de calidad, identifique entidades duplicadas mediante algoritmos de coincidencia (*Matching*) y genere una única fuente de la verdad: el **Golden Data Set**.

## 🏗️ Arquitectura y Flujo de Trabajo (Pipeline)

El proyecto sigue la arquitectura Medallón (Medallion Architecture) de Databricks:

1. **Capa Bronce (Ingestión y Generación de Datos):** - Creación masiva de datos sintéticos (+3,000 registros).
   - Inyección intencional de "ruido" y datos tóxicos para simular errores humanos.
   - Materialización en formato Delta (`omnitech_bronze_customers`).
2. **Calidad de Datos (Cuarentena):** - Filtrado de registros inválidos (sin nombre, teléfonos incompletos) y desvío a una tabla de cuarentena.
3. **Capa Plata (Limpieza y Matching):**
   - Estandarización de texto y formatos.
   - **Matching Determinista:** Creación de llaves maestras exactas basadas en dominios web y teléfonos limpios.
   - **Matching Difuso (Fuzzy):** Exploración de similitudes usando *Levenshtein*, *Soundex* y *Jaro-Winkler*.
4. **Capa Oro (Golden Record):**
   - Aplicación de **Reglas de Supervivencia (Survivorship Rules)** para resolver conflictos entre sistemas.
   - Generación del linaje de datos (`source_ids`) para auditoría (GDPR/CCPA).

## 🗂️ Estructura del Repositorio

El laboratorio está dividido en documentos lógicos y scripts ejecutables:

```text
├── src/
│   ├── Paso 1_ Generación de datos aleatorios.ipynb     # Script PySpark para generar y guardar la Capa Bronce.
│   └── Paso 2_ Generacion del Golden Record.ipynb      # Script principal: Cuarentena, Plata (Matching) y Oro (Supervivencia).
|   └── Soluciones a los retos.ipynb # En caso que requieras ayuda con los retos, aquí están las soluciones
└── README.md                       # Este archivo.
