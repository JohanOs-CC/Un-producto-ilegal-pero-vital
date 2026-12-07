# Abandono Estatal y Expansión de Cultivos de Coca en Colombia: Un Análisis Territorial, Estadístico y Matemático

Este repositorio contiene el desarrollo integral de un proyecto de **ciencia de datos y modelado matemático** implementado en **Google Colab**. A partir del procesamiento, depuración y cruce relacional de bases de datos oficiales del Estado colombiano, este estudio demuestra cuantitativamente cómo la ausencia o insuficiencia de intervención institucional —evaluada mediante las dinámicas de erradicación frente a la densidad de cultivos— influye directamente en el incremento, la resiembra y la consolidación territorial de los cultivos ilícitos de coca en los municipios más vulnerables del país.

---

## 📑 Tabla de Contenidos

1. [Planteamiento del Problema y Tesis Central](#1-planteamiento-del-problema-y-tesis-central)
2. [Marco Conceptual y Contexto Socio-Territorial en Colombia](#2-marco-conceptual-y-contexto-socio-territorial-en-colombia)
3. [Fuentes Oficiales y Diccionario de Datos](#3-fuentes-oficiales-y-diccionario-de-datos)
4. [Arquitectura del Repositorio](#4-arquitectura-del-repositorio)
5. [Pipeline Técnico Detallado del Cuaderno en Google Colab](#5-pipeline-técnico-detallado-del-cuaderno-en-google-colab)
6. [Hallazgos Principales e Interpretación Crítica](#6-hallazgos-principales-e-interpretación-crítica)
7. [Limitaciones Metodológicas y Trabajo Futuro](#7-limitaciones-metodológicas-y-trabajo-futuro)
8. [Guía de Ejecución y Reproducibilidad](#8-guía-de-ejecución-y-reproducibilidad)
9. [Referencias Institucionales](#9-referencias-institucionales)

---

## 1. Planteamiento del Problema y Tesis Central

Históricamente, el abordaje institucional de los cultivos de uso ilícito en Colombia ha privilegiado estrategias reactivas centradas en la reducción forzada o manual del área sembrada, dejando en segundo plano las condiciones estructurales que empujan al campesinado hacia esta economía. En las regiones periféricas del país, la hoja de coca no surge únicamente por la presión de actores armados o redes de narcotráfico, sino como una **respuesta económica racional ante el abandono estatal**.

* **Objetivo General:** Demostrar, mediante el análisis empírico y el modelado matemático de las bases oficiales de **densidad de cultivos de coca** y **erradicación**, cómo la baja, intermitente o decreciente presencia del Estado incentiva que las comunidades rurales cultiven y expandan la producción de coca como mecanismo de subsistencia.
* **Hipótesis Central:** En los municipios donde la intervención operativa e institucional del Estado (medida a través de las hectáreas erradicadas) disminuye o resulta desproporcionadamente baja frente a la magnitud territorial del fenómeno, la densidad de los cultivos de coca experimenta un crecimiento sostenido y no lineal. Este comportamiento confirma que el vacío estatal actúa como catalizador directo de la expansión y persistencia del cultivo.

---

## 2. Marco Conceptual y Contexto Socio-Territorial en Colombia

Para interpretar correctamente los datos procesados en el cuaderno, el análisis parte de cuatro categorías fundamentales documentadas en la literatura sobre desarrollo rural y monitoreo de drogas en Colombia:

1. **¿Qué representa el "Abandono Estatal" en los datos?**
   El abandono estatal se manifiesta en dos dimensiones complementarias: una **dimensión estructural** (ausencia de vías terciarias, falta de acceso a créditos agrarios, carencia de bienes públicos, salud y educación) y una **dimensión operativa** (disminución o intermitencia de la presencia institucional en el territorio). En este proyecto, las series históricas de erradicación funcionan como un indicador directo de la presencia operativa del Estado en las zonas afectadas.
2. **Racionalidad Económica en Zonas Aisladas:**
   En municipios con alta ruralidad dispersa y desconexión vial, transportar productos agrícolas lícitos (como plátano, cacao, yuca o café) hacia los centros de consumo resulta financieramente inviable debido a los costos de flete. En contraste, la pasta base de coca posee una alta relación valor-peso, demanda garantizada en la misma finca y liquidez inmediata, convirtiéndose en el único sustento capaz de cubrir las necesidades básicas de las familias aisladas.
3. **Densidad del Cultivo ($\text{ha/km}^2$) vs. Área Total Sembrada ($\text{ha}$):**
   Mientras el área total indica la extensión bruta de coca, la **densidad de cultivo** mide la concentración espacial del fenómeno por kilómetro cuadrado. Una alta densidad revela la formación de **enclaves productivos consolidados**, donde toda la dinámica económica, social y territorial gira alrededor del cultivo ilícito ante la inexistencia de una economía legal alternativa.
4. **El "Efecto Globo" y la Resiembra:**
   Cuando el Estado realiza operativos esporádicos de erradicación sin acompañar el territorio con inversión social ni presencia permanente, los cultivos se desplazan hacia zonas más profundas (deforestación y frontera agrícola) o son resembrados en pocos meses, anulando el efecto de la intervención inicial.

---

## 3. Fuentes Oficiales y Diccionario de Datos

Los conjuntos de datos utilizados en este repositorio provienen del **Portal Nacional de Datos Abiertos de Colombia (`datos.gov.co`)**, consolidados a partir de los reportes oficiales del **Observatorio de Drogas de Colombia (ODC)** del Ministerio de Justicia y del Derecho, el **Sistema Integrado de Monitoreo de Cultivos Ilícitos (SIMCI)** de la Oficina de las Naciones Unidas contra la Droga y el Delito (**UNODC**), y el **Ministerio de Defensa Nacional** (Fuerza Pública y Policía Antinarcóticos).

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
| `HECTAREAS_ERRADICADAS` | `float` | Hectáreas ($\text{ha}$) | Variable independiente ($x$). Mide la magnitud de la intervención estatal operativa en el territorio. |
| `DENSIDAD_COCA` / `AREA_COCA` | `float` | $\text{ha/km}^2$ o $\text{ha}$ | Variable dependiente ($y$). Mide la intensidad y expansión del cultivo de coca en el municipio. |

---

## 4. Arquitectura del Repositorio

El repositorio está estructurado bajo principios de reproducibilidad científica en la nube. Los archivos CSV están alojados directamente en el directorio del proyecto para que el cuaderno de Google Colab pueda consumirlos mediante peticiones HTTP (`raw.githubusercontent.com`), eliminando la dependencia de rutas locales o cargas manuales:

```text
├── data/
│   ├── Densidad_de_Cultivos_de_Coca.csv       # Datos censales de concentración de cultivos (SIMCI / ODC)
│   ├── Erradicacion_de_Cultivos_Ilicitos.csv  # Registros operativos de erradicación estatal (MinDefensa)
│   ├── Deteccion_de_Cultivos_de_Coca.csv      # Serie histórica de detección municipal
│   └── Destruccion_de_Infraestructura.csv     # Datos complementarios de interdicción e infraestructura
├── notebooks/
│   └── Analisis_Cultivos_Coca.ipynb           # Cuaderno principal con ETL, EDA, cruces y modelado matemático
└── README.md                                  # Documentación completa del proyecto
