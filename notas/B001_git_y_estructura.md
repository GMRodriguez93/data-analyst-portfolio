# Bloque 001 — Estructura Profesional de Portfolio y Git Inicial (30 min)

## 1. Conceptos Clave (Aprender — 8 min)
Un reclutador técnico o líder de datos tarda **menos de 45 segundos** en decidir si sigue mirando tu GitHub o lo cierra.
Tres reglas de oro de un repositorio de Data Analyst profesional:
1. **Separación estricta de capas:** Nunca mezclar datos crudos (`raw`, inmutables y fuera de Git si pesan o son sensibles) con código (`sql/`, `src/`, `notebooks/`) y entregables de negocio (`reports/`, `dashboards/`).
2. **`.gitignore` desde el minuto cero:** Jamás subir credenciales (`.env`, claves JSON de GCP), archivos temporales de Excel (`~$*.xlsx`), entornos virtuales (`venv/`) ni datasets pesados (`*.csv` grandes, `*.parquet`).
3. **`README.md` orientado a impacto de negocio:** No empezar diciendo *"Hola, estoy aprendiendo SQL"*, sino posicionando tu valor: **Analista de Datos con experiencia en procesos ETL, conciliación punta a punta (E2E) y visión de negocio**.

---

## 2. Práctica e Implementación (17 min)

### Paso A: Abrí tu terminal (PowerShell o la terminal del editor) en esta carpeta
Ejecutá uno por uno estos comandos y observá qué responden:

```powershell
cd "C:\Users\Gasti\.gemini\antigravity\scratch\data-analyst-portfolio"
git init -b main
git status
```

### Paso B: Creá las carpetas base de tu ecosistema
Ejecutá en la terminal:

```powershell
mkdir proyectos, web, cheatsheets, docs
```

### Paso C: Creá tu archivo `.gitignore` profesional
Creá un archivo llamado `.gitignore` en la raíz del proyecto con este contenido:

```gitignore
# Credenciales y variables de entorno (NUNCA subir)
.env
*.pem
*credentials*.json

# Archivos temporales de Excel y sistema
~$*.xlsx
~$*.xls
Thumbs.db
.DS_Store

# Datos crudos pesados (se documenta cómo descargarlos)
data/raw/*.csv
data/raw/*.parquet
data/raw/*.zip

# Entornos y caché de Python
.venv/
venv/
__pycache__/
.ipynb_checkpoints/
```

### Paso D: Creá tu `README.md` raíz (Versión 0.1)
Creá `README.md` en la raíz de `data-analyst-portfolio` redactando con tus palabras (podés usar esta estructura base y completarla con tus datos reales):

```markdown
# Portfolio de Data Analytics — [Tu Nombre]

Analista de Datos en formación continua, con experiencia real en **integración de datos (ETL), automatización de procesos y conciliación de información punta a punta (E2E)**, combinada con formación en **Administración (UBA)**.

## Stack & Herramientas en Desarrollo
- **Análisis y Consultas:** SQL, Python (Pandas, NumPy), Excel Avanzado (Power Query)
- **Visualización y BI:** Power BI (DAX, Modelado en Estrella)
- **Ingeniería y Calidad de Datos:** Procesos ETL/ELT, Conciliación E2E, Git/GitHub, GCP

## Proyectos en Construcción
1. Próximamente: *Auditoría Comercial & Diagnóstico E2E (Excel Power Query + SQL)*

## Contacto
- LinkedIn: [Tu link]
- Web Portfolio: *(Se despliega en el Bloque 003)*
```

---

## 3. Verificación y Refuerzo (5 min)
Antes de dar por terminado el bloque, ejecutá `git status` y respondeme en el chat estas **3 preguntas cortas de refuerzo** (sin buscar en internet):
1. ¿Por qué incluimos `~$*.xlsx` y `data/raw/*.csv` en el `.gitignore`?
2. Si tenés una clave de conexión a Google Cloud (`gcp_credentials.json`) en tu carpeta y hacés `git status`, ¿debería aparecer para subirse o ser ignorada con la configuración que pusimos? ¿Por qué?
3. ¿Qué salida te mostró `git status` al terminar los pasos?
