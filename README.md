# Un producto ilegal pero vital

# Integrantes:
1. Johan Andres Ospina Ospina
2. Paulina Giraldo Ramirez
3. Angela Fernanda Ordóñez Cerón


## Análisis de Detección y Erradicación de Cultivos de Coca en Colombia (2007–2024)

> **Nota sobre la evolución del proyecto:** El planteamiento inicial (*"Abandono estatal y expansión de cultivos de coca en Colombia"*) fue descartado debido a que la pregunta orientadora requería una respuesta cuantificable (un número, una fecha o un lugar específico). Por ello, el estudio se replanteó hacia un análisis comparativo entre las hectáreas detectadas y las erradicadas a nivel nacional y municipal.

---

## 📑 Tabla de Contenidos

1. [Planteamiento del Problema y Evolución del Proyecto](#1-planteamiento-del-problema-y-evolución-del-proyecto)
2. [Estructura del Repositorio](#2-estructura-del-repositorio)
3. [Metodología Aplicada](#3-metodología-aplicada)
4. [Fuentes Oficiales y Diccionario de Datos](#4-fuentes-oficiales-y-diccionario-de-datos)
5. [Alcance, Limitaciones y Autocrítica](#5-alcance-limitaciones-y-autocrítica)

---

## 1. Planteamiento del Problema y Evolución del Proyecto

### Planteamiento Inicial (Descartado)
Originalmente, el proyecto buscaba responder a la pregunta: **¿Cómo influye el abandono estatal en Colombia en la siembra de coca como alternativa económica?** Bajo esta premisa, la propuesta contemplaba explorar los datos históricos, identificar los 20 municipios con mayor y menor registro de cultivos, focalizar el análisis en los dos casos más críticos (**Tumaco** y **Puerto Asís**) y cruzar sus series de detección y erradicación.

### Replanteamiento Final
Al verificar los requisitos de la guía —que exigían una pregunta con respuesta puntual basada en cifras, fechas o lugares—, reformulamos la pregunta principal a:

> **¿Cómo cambia la cantidad de hectáreas erradicadas en función de las hectáreas detectadas?**

Aunque la reestructuración se realizó en la etapa final del desarrollo, los cuadernos documentan tanto la exploración inicial a escala nacional y municipal (con énfasis en Tumaco y Puerto Asís) como los intentos de ajustar los modelos y gráficas a la nueva pregunta.

---

## 2. Estructura del Repositorio

El repositorio contiene tres cuadernos de Google Colab que reflejan la evolución del trabajo:

* **`Cuaderno_Master.ipynb`:** Contiene la consolidación principal de limpieza de datos, exploración general y análisis comparativo hasta el punto en que se identificó la necesidad de replantear la pregunta.
* **`Cuaderno_Enfoque_1.ipynb` / `Cuaderno_Enfoque_2.ipynb`:** Cuadernos complementarios donde se adaptó el procesamiento, las gráficas de cruce y las conclusiones a la pregunta final sobre la relación entre detección y erradicación.

---

## 3. Metodología Aplicada

El flujo de trabajo desarrollado en los cuadernos comprende las siguientes etapas:

1. **Ingesta y limpieza de datos:** Carga de bases oficiales, estandarización de tipos de datos, filtrado por cultivo (`COCA`) y consolidación de series anuales.
2. **Formulación de hipótesis:** Planteamiento de predicciones iniciales sobre el comportamiento histórico y territorial de los cultivos.
3. **Análisis nacional:** Cruce histórico entre hectáreas detectadas y erradicadas a lo largo del periodo de estudio.
4. **Análisis territorial y casos de estudio:** Identificación de los municipios con mayor y menor afectación, profundizando en el comportamiento de **Tumaco (Nariño)** y **Puerto Asís (Putumayo)**.
5. **Síntesis y conclusiones:** Evaluación de la relación entre detección y erradicación a partir de las métricas y visualizaciones obtenidas.

---

## 4. Fuentes Oficiales y Diccionario de Datos

Los conjuntos de datos utilizados provienen del **Portal Nacional de Datos Abiertos de Colombia (`datos.gov.co`)**, consolidados a partir de reportes del **Observatorio de Drogas de Colombia (ODC)** del Ministerio de Justicia y del Derecho, el **Sistema Integrado de Monitoreo de Cultivos Ilícitos (SIMCI)** de **UNODC**, y el **Ministerio de Defensa Nacional**.

### Conjuntos de Datos Integrados

| Archivo CSV en el Repositorio | Entidad Fuente | Rol en el Estudio | Descripción |
| :--- | :--- | :--- | :--- |
| `Densidad_de_Cultivos_de_Coca.csv` | MinJusticia / ODC / UNODC-SIMCI | **Base Principal ($y$)** | Registros censales y cartográficos de la concentración y extensión de cultivos de coca por municipio. |
| `Erradicacion_de_Cultivos_Ilicitos.csv` | Ministerio de Defensa Nacional | **Base Principal ($x$)** | Reportes históricos de hectáreas erradicadas manualmente por la Fuerza Pública y Grupos Móviles de Erradicación (GME). |
| `Deteccion_de_Cultivos_de_Coca.csv` | ODC / UNODC-SIMCI | **Base de Respaldo** | Series históricas municipales de hectáreas detectadas mediante monitoreo satelital y verificación en campo. |
| `Destruccion_de_Infraestructura.csv` | Ministerio de Defensa Nacional | **Base Complementaria** | Registros de desmantelamiento de laboratorios y cristalizadores asociados a la cadena de producción. |

### Diccionario de Variables Clave

| Variable | Tipo de Dato | Estándar / Unidad | Descripción Técnica |
| :--- | :--- | :--- | :--- |
| `COD_MUNI` | `string` / `int` | Código DIVIPOLA (DANE) | Identificador único de 5 dígitos para cada municipio colombiano (2 dígitos de departamento + 3 de municipio). |
| `DEPARTAMENTO` | `string` | Texto estandarizado | Nombre de la entidad territorial departamental (ej. Norte de Santander, Nariño, Cauca, Putumayo). |
| `MUNICIPIO` | `string` | Texto estandarizado | Nombre oficial del municipio analizado. |
| `ANIO` | `int` | Año calendario (`YYYY`) | Periodo anual de corte censal o reporte operativo (serie histórica analizada entre 2007 y 2024). |
| `TIPO DE CULTIVO` | `string` | Categoría nominal | Clasificación del cultivo ilícito intervenido (`COCA`, `AMAPOLA`, `MARIHUANA`). Filtrado exclusivamente a `COCA`. |
| `HECTAREAS_ERRADICADAS` | `float` | Hectáreas ($\text{ha}$) | Mide la magnitud de la intervención estatal operativa en el territorio. |
| `DENSIDAD_COCA` / `AREA_COCA` | `float` | $\text{ha/km}^2$ o $\text{ha}$ | Mide la intensidad y expansión del cultivo de coca en el municipio. |

---

## 5. Alcance, Limitaciones y Autocrítica

* **Desviación respecto a la guía:** Reconocemos con transparencia que el desarrollo del proyecto se inclinó hacia un análisis exploratorio descriptivo (centrado en visualizar el panorama nacional y los casos de Tumaco y Puerto Asís) más que en responder estrictamente a la estructura esperada inicialmente.
* **Varianza en los datos:** En ciertos periodos se observa una alta dispersión entre las hectáreas detectadas y las erradicadas, lo que limita el ajuste de algunos modelos y exige cautela al interpretar las gráficas.
* **Balance del trabajo:** Si bien el procesamiento, limpieza y visualización de las bases oficiales representa un esfuerzo técnico significativo, asumimos que el enfoque se desvió del objetivo original al priorizar la exploración general de datos sobre la pregunta específica solicitada.
