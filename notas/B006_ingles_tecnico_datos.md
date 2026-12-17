# Bloque 006 — Inglés Técnico para Data Analysts: Negocio, Datos y Documentación (30 min)

> **Tipo de bloque:** `[A] Aprender + [P] Practicar`  
> **Objetivo:** Dominar el vocabulario en inglés que aparece todos los días en documentación de SQL/Python/Power BI, requerimientos de negocio y entrevistas técnicas, y redactar tu presentación profesional de 3 líneas en inglés.

---

## 1. Glosario Activo — Los 30 Términos que Más Salen en Trabajo y Entrevistas (10 min)

Leé esta tabla en voz alta (o mentalmente) asociando cada término con tu trabajo real:

### A. Calidad de Datos y ETL (tu terreno fuerte)
| Término en inglés | Significado en contexto de datos |
| :--- | :--- |
| **Raw data** | Datos crudos, tal cual salen del origen (sin limpiar). |
| **Data cleansing / cleaning** | Limpieza de datos (nulos, formatos, duplicados). |
| **Missing values / Nulls** | Valores faltantes o nulos. |
| **Data lineage** | Linaje: trazabilidad de dónde viene un dato y qué transformaciones sufrió. |
| **End-to-end (E2E) reconciliation** | Conciliación punta a punta entre origen y destino. |
| **Discrepancy / Mismatch** | Diferencia o inconsistencia entre dos fuentes. |
| **Primary key / Foreign key** | Clave primaria (identificador único) / Clave foránea (relación con otra tabla). |
| **Grain / Granularity** | Granularidad: qué representa exactamente una fila de la tabla (ej. 1 fila = 1 pedido). |
| **Data freshness** | Frescura: qué tan actualizados están los datos. |
| **Upstream / Downstream** | Sistemas previos (origen) / Sistemas posteriores (reportes que consumen tus datos). |

### B. Análisis, Métricas y Negocio
| Término en inglés | Significado en contexto de datos |
| :--- | :--- |
| **Stakeholder** | Interesado de negocio (gerente, cliente interno, Product Owner). |
| **KPI (Key Performance Indicator)** | Indicador clave de desempeño. |
| **Actionable insight** | Hallazgo que dispara una decisión concreta (no solo un número curioso). |
| **Skewed distribution** | Distribución asimétrica (donde la media y la mediana se separan). |
| **Outlier** | Valor atípico / extremo. |
| **Baseline** | Línea base o punto de referencia para comparar mejoras. |
| **MoM / YoY** | Month-over-Month (mes contra mes anterior) / Year-over-Year (interanual). |
| **Churn rate** | Tasa de abandono de clientes. |
| **Retention / Cohort** | Retención / Cohorte (grupo de usuarios que comparten fecha de inicio). |
| **Conversion funnel** | Embudo de conversión (pasos desde visita hasta compra). |

### C. Herramientas, SQL y BI
| Término en inglés | Significado en contexto de datos |
| :--- | :--- |
| **Query** | Consulta a una base de datos. |
| **Aggregate / Aggregation** | Agrupar y resumir valores (`SUM`, `COUNT`, `AVG`). |
| **Star schema** | Esquema en estrella (tabla de hechos + dimensiones). |
| **Fact table / Dimension table** | Tabla de hechos (eventos/métricas) / Tabla de dimensiones (catálogos: cliente, producto, fecha). |
| **Row-Level Security (RLS)** | Seguridad a nivel de fila (cada usuario ve solo los datos de su región/área). |
| **Scope creep** | Crecimiento descontrolado del alcance de un pedido (cuando el cliente suma requisitos sin parar). |
| **Trade-off** | Compromiso: lo que ganás vs. lo que cedés al elegir una opción. |
| **Bottleneck** | Cuello de botella en un proceso o pipeline. |
| **Reproducible** | Que otra persona pueda correr tu análisis y obtener exactamente el mismo resultado. |
| **Pull Request (PR)** | Pedido formal en GitHub para revisar y fusionar tu rama en `main`. |

---

## 2. Práctica de Lectura Real: Requerimiento de Negocio en Inglés (10 min)

Leé este ticket real simulado de un *Stakeholder* en inglés (sin usar traductor primero):

> **Ticket #412 — Monthly Revenue Mismatch Investigation**  
> *"Hi team, our Q3 executive dashboard shows a 12% MoM drop in average order value (AOV), but Finance says total revenue remained flat. Before our Friday review with stakeholders, please run an E2E reconciliation between the raw orders table and the reporting layer. Check for duplicate primary keys, missing values in the discount column, or any upstream ETL bottleneck that impacted data freshness. Deliver 3 actionable insights."*

**Respondé en español con tus palabras (no hace falta traducir literal, sino demostrar que entendiste el pedido):**
1. ¿Cuál es el conflicto entre el dashboard ejecutivo y lo que dice Finanzas?
2. ¿Qué **3 chequeos técnicos** te pidió hacer antes del viernes?
3. ¿Qué tenés que entregar al final?

---

## 3. Implementar: Tu Perfil Corto en Inglés + Cheatsheet en Git (10 min)

1. Creá el archivo `cheatsheets/ingles_tecnico_datos.md` con:
   - Los **10 términos** de la tabla anterior que menos conocías (con su significado en tus palabras).
   - Tu **presentación corta de 3 líneas en inglés** (para entrevistas y LinkedIn) siguiendo esta estructura y completándola con tu perfil real:
     > *"Hi, I'm Gastón, a Data Analyst with hands-on experience in ETL processes, Control-M orchestration, and end-to-end data reconciliation. I'm currently studying Business Administration (UBA) and building my analytics stack in SQL, Python, and Power BI. My focus is turning raw data into reliable, actionable insights for business stakeholders."*
2. Practicá el comando que ajustamos recién (crear rama y pasarte en un paso, hacer commit y merge a `main`):
   ```powershell
   cd C:\Users\Gasti\.gemini\antigravity\scratch\data-analyst-portfolio
   git switch -c docs/ingles-tecnico
   git add cheatsheets/ingles_tecnico_datos.md notas/B006_ingles_tecnico_datos.md PROGRESO_BLOQUES.md
   git commit -m "docs: agregar glosario de ingles tecnico y bio profesional"
   git switch main
   git merge docs/ingles-tecnico
   git branch -d docs/ingles-tecnico
   git push
   ```

---

## 4. Verificación al cerrar el bloque
Avisame por el chat con:
1. Tus 3 respuestas sobre el **Ticket #412**.
2. La versión final de tu **presentación de 3 líneas en inglés** (si querés ajustarle algo a tu historia).
3. Confirmación de que salió limpio el flujo `git switch -c` → `commit` → `merge` → `push`.
