# Bloque 005 — Refuerzo en Frío (Git + Estadística) y Fórmulas en Excel/Sheets (30 min)

> **Tipo de bloque:** `[R] Reforzar + [P] Practicar`  
> **Objetivo:** Fijar lo aprendido en los bloques B001–B004 sin mirar apuntes, y llevar Media, Mediana, Percentiles e IQR a una planilla real (Excel o Google Sheets) como puente hacia Power Query y el Proyecto 1.

---

## 1. Desafío en Frío — Sin Mirar Apuntes (10 min)

Respondé mentalmente o anotá tus respuestas para pasármelas al final:

1. **Estadística / SLA:** Un equipo de logística te dice que el **P95** de tiempo de entrega es **72 horas**. ¿Cómo se lo explicás en una sola oración clara a un director no técnico?
2. **Outliers (Regla de Tukey):** Tenés una serie de ventas diarias donde `P25 = 100` y `P75 = 200`.
   - ¿Cuánto vale el **IQR**?
   - Según la regla `P75 + 1.5 * IQR`, ¿a partir de qué monto un día se considera un **outlier superior**?
3. **Git práctico 1:** Modificaste 3 archivos (`queries.sql`, `README.md` y `borrador.txt`), pero querés hacer un commit **solo** con `queries.sql`. ¿Qué dos comandos exactos ejecutás?
4. **Git práctico 2:** Estás parado en `main` y vas a empezar a trabajar en una sección nueva de tu web. ¿Qué comando usás para crear y pasarte a la rama `feat/seccion-futbol` en un solo paso?

---

## 2. Práctica en Excel o Google Sheets (14 min)

Abrí el archivo `notas/datos_practica_b005.csv` en **Excel** o **Google Sheets** (son 15 pedidos con `tiempo_entrega_hs` y `monto_usd`).

Calculá con **fórmulas** para ambas columnas (`tiempo_entrega_hs` en columna C y `monto_usd` en columna D):

| Métrica | Fórmula en Excel (ES) / Sheets (ES) | Fórmula en Excel (EN) / Sheets (EN) |
| :--- | :--- | :--- |
| Media | `=PROMEDIO(C2:C16)` | `=AVERAGE(C2:C16)` |
| Mediana | `=MEDIANA(C2:C16)` | `=MEDIAN(C2:C16)` |
| Desvío Estándar | `=DESVEST.M(C2:C16)` | `=STDEV.S(C2:C16)` |
| Percentil 25 (P25) | `=PERCENTIL.INC(C2:C16; 0,25)` | `=PERCENTILE.INC(C2:C16, 0.25)` |
| Percentil 75 (P75) | `=PERCENTIL.INC(C2:C16; 0,75)` | `=PERCENTILE.INC(C2:C16, 0.75)` |
| Percentil 90 (P90) | `=PERCENTIL.INC(C2:C16; 0,90)` | `=PERCENTILE.INC(C2:C16, 0.90)` |
| IQR | `= P75 - P25` | `= P75 - P25` |
| Límite Outlier Superior | `= P75 + 1,5 * IQR` | `= P75 + 1.5 * IQR` |

*(Si tu Excel usa coma en lugar de punto y coma para separar argumentos, ajustá `;` por `,` y `0,25` por `0.25`).*

**Respondé mirando tus resultados:**
- ¿Qué `pedido_id` supera el límite de outlier superior en **tiempo de entrega**?
- ¿Qué `pedido_id` supera el límite de outlier superior en **monto_usd**?
- Si tuvieras que reportar el tiempo típico de entrega a Operaciones, ¿darías la Media o la Mediana? ¿Por qué?

---

## 3. Higiene de Repositorio — Dejar el Working Tree Limpio (6 min)

En tu `git status` anterior quedaron archivos sin trackear en `notas/`. Vamos a sumarlos todos en un commit ordenado y subirlos a GitHub:

```powershell
cd C:\Users\Gasti\.gemini\antigravity\scratch\data-analyst-portfolio
git add notas/ PROGRESO_BLOQUES.md
git commit -m "docs: agregar guias y practica de bloques B003 a B005"
git push
git status
```

Verificá que al final `git status` diga: `nothing to commit, working tree clean`.

---

## 4. Verificación al cerrar el bloque
Avisame por el chat con:
1. Tus respuestas a las **4 preguntas del Desafío en Frío**.
2. Los resultados de la **práctica en Excel/Sheets** (Media, Mediana, Límite Outlier Superior y los dos `pedido_id` detectados).
3. Confirmación de que `git status` quedó limpio (`working tree clean`).
