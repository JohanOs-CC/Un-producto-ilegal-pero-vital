# 🌿 ¿Alcanza la erradicación? Dinámica entre cultivos de coca y erradicación en Colombia (ReadMe hecho con IA)

**Laboratorio Computacional — Cálculo Diferencial (2026-II)**  
**Universidad Nacional de Colombia — Sede Manizales**  
**Profesor:** Carlos Manuel Orrego Franco | **Monitor:** Juan Miguel Galeano  

---

## 🎯 Pregunta de investigación
> **[Escribe aquí su pregunta afinada — Ej.: ¿A partir de cuántas hectáreas erradicadas anualmente / por municipio la tasa de cambio de los cultivos de coca detectados comienza a reducirse (o cruza el umbral de X hectáreas)?]**

---

## 📊 Datos y variables
* **Fenómeno estudiado:** Relación entre la intervención estatal (erradicación) y la persistencia/expansión de cultivos ilícitos de coca en los municipios de mayor afectación en Colombia (enfoque principal en nodos críticos como Tumaco, Puerto Asís y el Top 20 nacional).
* **Variable independiente ($x$):** Hectáreas erradicadas de cultivos de coca ($\text{ha}$). *(Si usaron tiempo, cambiar a: Tiempo $t$ en años).*
* **Variable dependiente ($y$):** Hectáreas de cultivos de coca detectadas ($\text{ha}$).
* **Fuente primaria:** Registros oficiales de detección y erradicación de cultivos ilícitos (ver trazabilidad completa y reglas de limpieza en [`datos/FUENTES.md`](datos/FUENTES.md)).
* **Archivo congelado:** [`datos/coca_erradicacion_congelado.csv`](datos/coca_erradicacion_congelado.csv)

---

## 📈 Modelo matemático y tasa de cambio
Para describir el comportamiento de los datos se ajustaron y compararon dos familias de funciones mediante mínimos cuadrados (`scipy.optimize.curve_fit` / `numpy.polyfit`):

| Familia candidata | Ecuación ajustada | RMSE ($\text{ha}$) | Estado |
| :--- | :--- | :---: | :---: |
| **Exponencial** | $f(x) = [a] \cdot e^{[b]x}$ | `[Valor RMSE]` | **[Elegida / Descartada]** |
| **Polinómica (Grado 2)** | $g(x) = [c_2]x^2 + [c_1]x + [c_0]$ | `[Valor RMSE]` | **[Elegida / Descartada]** |

* **Criterio de elección:** Se seleccionó el modelo **[Exponencial / Cuadrático]** por combinar un menor error cuadrático medio con una interpretación coherente sobre la dinámica territorial del fenómeno.
* **Intervalo de validez:** $x \in [x_{\min}, x_{\max}]\text{ ha}$ (fuera de este rango el modelo pierde sentido físico/territorial).
* **Tasa de cambio instantánea ($f'(x)$):** Verificada analíticamente a mano, simbólicamente con `SymPy` y numéricamente mediante cocientes incrementales ($h \to 0$). En el punto de interés $a = [valor]$, la tasa es $f'(a) = [valor]\text{ ha detectadas / ha erradicada}$.

---

## 💡 Respuesta y conclusión principal
* **Hallazgo desde el cálculo:** **[Escribe aquí la respuesta numérica exacta obtenida en la Pieza P5 — Ej.: El modelo indica que al superar las X hectáreas erradicadas, la curva alcanza un punto crítico / cruza el umbral de Y hectáreas detectadas].**
* **Límites del modelo:** Cuando $x \to \infty$, el modelo predice **[comportamiento al infinito]**, lo cual confirma que el fenómeno real está acotado por variables socioeconómicas y geográficas no incluidas en la función.
