# Bloque 004 — Estadística Descriptiva Aplicada: Cuando el Promedio Miente (30 min)

> **Lectura recomendada de apoyo:** *Naked Statistics* (Charles Wheelan) — Capítulos 1 y 2.  
> **Objetivo:** Dominar cuándo usar **Media**, **Mediana**, **Percentiles (P25/P50/P75/P90)**, **IQR** y **Desvío Estándar** para no sacar conclusiones erróneas frente a gerencia.

---

## 1. Conceptos Clave (Aprender — 12 min)

### A. Media (Promedio) vs. Mediana
- **Media:** suma de todos los valores dividido la cantidad. Es **muy sensible a valores extremos (outliers)**.
- **Mediana (Percentil 50 / P50):** el valor que queda exactamente en el medio cuando ordenás los datos de menor a mayor. Es **robusta ante outliers**.

**Ejemplo de fútbol (imposible de olvidar):**
Imaginá el sueldo mensual de 11 jugadores de un equipo (en miles de USD):
`[10, 12, 12, 15, 15, 16, 18, 20, 22, 25, 450]` (el último es la estrella del plantel).
- **Media:** `605 / 11 = 55k USD` → ¡Falso! 10 de los 11 jugadores ganan menos de la mitad de eso.
- **Mediana:** `16k USD` → Refleja al jugador típico del plantel.

**Regla de oro para Data Analysts:**
- Si los datos son **simétricos** (sin extremos locos, ej. altura de personas): Media ≈ Mediana.
- Si los datos son **asimétricos** (sueldos, montos de compras, tiempos de respuesta, valor de mercado de jugadores): **reportá siempre la Mediana** (o ambas: Media y Mediana). Si Media > Mediana, hay cola larga hacia valores altos (asimetría positiva).

### B. Dispersión: Desvío Estándar vs. Rango Intercuartílico (IQR)
Dos grupos pueden tener exactamente el **mismo promedio** y comportarse totalmente distinto:
- **Desvío Estándar (SD):** mide cuánto se alejan en promedio los datos respecto de la media. Útil para medir **volatilidad / consistencia**.
- **Percentiles (P25, P50, P75, P90, P95):**
  - **P90 = 48 horas** en envíos significa: *"el 90% de los pedidos llega en 48 horas o menos; el 10% peor tarda más de 48 horas"*.
  - En operaciones, tecnología y SLA de clientes, **P90 y P95** valen oro porque muestran la experiencia de tus peores casos.
- **IQR (Rango Intercuartílico) = P75 - P25:** es el rango donde vive el **50% central** de los datos.
  - Regla clásica de detección de outliers (Tukey): cualquier valor mayor a `P75 + 1.5 * IQR` o menor a `P25 - 1.5 * IQR` es un **outlier candidato** a investigar.

---

## 2. Práctica Aplicada (10 min)

Resolvé estos **3 mini-casos** (podés usar calculadora o Excel, no hace falta código):

### Caso 1 — E-commerce (Asimetría)
Tenés los tickets de compra (en USD) de 9 clientes hoy:  
`15, 18, 20, 22, 25, 28, 30, 32, 530`
1. Calculá la **Media** y la **Mediana**.
2. El gerente de marketing quiere lanzar una promo diciendo *"nuestro ticket típico es de USD 80"*. ¿Qué le responderías como Data Analyst?

### Caso 2 — Fútbol / Scouting (Consistencia)
Dos delanteros jugaron 5 partidos y ambos tienen una **media de 1 gol por partido**:
- **Jugador A (goles por partido):** `1, 1, 1, 1, 1`
- **Jugador B (goles por partido):** `0, 0, 0, 0, 5`
1. ¿Cuál tiene mayor **desvío estándar**?
2. Si sos el DT jugando un torneo largo donde necesitás regularidad partido a partido, ¿qué te ocultaba mirar solo la media?

### Caso 3 — Operaciones / SLA (Percentiles)
En una mesa de soporte técnico (como provisión/incidencias), el tiempo de resolución tiene:
- Media: `4 horas` | Mediana (P50): `2 horas` | P90: `18 horas`
1. ¿Qué significa en lenguaje de negocio que el **P90 sea 18 horas**?
2. ¿Por qué la media (`4h`) es el doble que la mediana (`2h`)?

---

## 3. Implementar y Reforzar en tu Repo (8 min)

1. Creá el archivo `cheatsheets/estadistica_descriptiva.md` y escribí con **tus propias palabras** (sin copiar/pegar) un resumen corto de máximo 10 líneas con:
   - Cuándo usar Media vs. Mediana.
   - Para qué sirve el P90/P95 en negocio.
   - Cómo detectar un outlier con IQR.
2. Guardalo y subilo a tu repo (ya practicando el flujo natural de Git):
   ```powershell
   cd C:\Users\Gasti\.gemini\antigravity\scratch\data-analyst-portfolio
   git add cheatsheets/estadistica_descriptiva.md PROGRESO_BLOQUES.md
   git commit -m "docs: agregar cheatsheet de estadistica descriptiva"
   git push
   ```

---

## 4. Verificación al cerrar el bloque
Cuando termines los 30 minutos, avisame por el chat con:
1. Tus respuestas a los **Casos 1, 2 y 3**.
2. Confirmación de que ya hiciste el `commit` y `push` de `cheatsheets/estadistica_descriptiva.md`.
