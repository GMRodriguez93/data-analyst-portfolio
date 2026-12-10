# Bloque 003 — Refuerzo Git (`add` vs `commit` + rama) y Web Portfolio v0 en GitHub Pages (30 min)

## 1. Refuerzo Rápido: `git add` vs. `git commit` vs. `git push` (5 min)

Pensalo como preparar un **envío por correo**:
- **`git add archivo`** → **Metés el archivo adentro de la caja** (Staging Area). Podés meter solo 1 archivo aunque hayas editado 5. Todavía no está guardado en el historial.
- **`git commit -m "..."`** → **Cerrás la caja con cinta y le pegás una etiqueta** (mensaje). Recién acá queda guardada una versión fija en tu historial local (`git log`).
- **`git push`** → **Mandás las cajas cerradas a GitHub** (la nube).

---

## 2. Práctica e Implementación: README + Web Portfolio v0 en una rama (20 min)

Vamos a crear una rama nueva para construir **dos cosas** en dos commits separados (así practicás `add` selectivo vs. `commit`):

### Paso A: Crear la rama de trabajo
```powershell
cd C:\Users\Gasti\.gemini\antigravity\scratch\data-analyst-portfolio
git switch -c feat/readme-y-web-v0
```

### Paso B: Completar `README.md` y hacer un commit SOLO de ese archivo
Abrí `README.md` en tu editor, pegá esta plantilla, completá tu nombre y tu LinkedIn, y guardá (`Ctrl + S`):

```markdown
# Portfolio de Data Analytics — Gastón Rodríguez

Analista de Datos en formación continua, con experiencia real desde 2021 en **procesos ETL (PowerCenter), orquestación (Control-M) y conciliación de datos punta a punta (E2E)**, combinada con formación en **Administración (UBA)**.

## Stack & Herramientas
- **Análisis y Consultas:** SQL, Python (Pandas, NumPy), Excel Avanzado (Power Query)
- **Visualización y BI:** Power BI (Modelado en Estrella, DAX)
- **Ingeniería y Calidad:** ETL/ELT, Conciliación E2E, Git/GitHub, GCP

## Documentación y Seguimiento
- [Roadmap Vivo de Carrera](docs/ROADMAP_VIVO.md)
- [Registro de Progreso por Bloques](PROGRESO_BLOQUES.md)

## Proyectos
1. *En construcción:* Auditoría Comercial & Diagnóstico E2E (Excel Power Query + SQL)

## Contacto
- Web Portfolio: https://gmrodriguez93.github.io/data-analyst-portfolio/
- LinkedIn: [Pegá acá tu URL de LinkedIn]
```

Ahora meté **solo** `README.md` en la caja (`add`) y cerrá la caja (`commit`):
```powershell
git add README.md
git status
git commit -m "docs: completar README principal del portfolio"
```

### Paso C: Crear la primera versión de tu Web Personal (`docs/index.html`)
GitHub Pages permite publicar gratis directamente desde la carpeta `docs/` de tu repositorio.
Creá un archivo nuevo llamado `index.html` **adentro de la carpeta `docs`** (`docs/index.html`) con este contenido limpio y moderno:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gastón Rodríguez — Data Analyst Portfolio</title>
  <style>
    :root { --bg: #0f172a; --card: #1e293b; --text: #f8fafc; --muted: #94a3b8; --accent: #38bdf8; }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; padding: 2rem 1rem; }
    .container { max-width: 860px; margin: 0 auto; }
    header { margin-bottom: 2.5rem; border-bottom: 1px solid #334155; padding-bottom: 1.5rem; }
    h1 { font-size: 2rem; margin-bottom: 0.4rem; }
    .subtitle { color: var(--accent); font-weight: 600; margin-bottom: 0.8rem; }
    .bio { color: var(--muted); max-width: 680px; }
    h2 { font-size: 1.3rem; margin: 2rem 0 1rem; }
    .tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 1.5rem; }
    .tag { background: var(--card); border: 1px solid #334155; padding: 0.3rem 0.75rem; border-radius: 999px; font-size: 0.85rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; }
    .card { background: var(--card); border: 1px solid #334155; border-radius: 12px; padding: 1.25rem; }
    .card h3 { font-size: 1.05rem; margin-bottom: 0.5rem; color: var(--accent); }
    .card p { font-size: 0.92rem; color: var(--muted); }
    .badge { display: inline-block; margin-top: 0.75rem; font-size: 0.78rem; color: #facc15; }
    footer { margin-top: 3rem; padding-top: 1.2rem; border-top: 1px solid #334155; color: var(--muted); font-size: 0.9rem; }
    a { color: var(--accent); text-decoration: none; }
    a:hover { text-decoration: underline; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Gastón Rodríguez</h1>
      <p class="subtitle">Data Analyst | ETL &amp; Conciliación E2E | SQL · Python · Power BI</p>
      <p class="bio">
        Analista con experiencia real en procesos ETL, control de calidad y conciliación de datos punta a punta,
        en formación continua en analítica de datos y Administración (UBA).
      </p>
    </header>

    <section>
      <h2>Stack Técnico</h2>
      <div class="tags">
        <span class="tag">SQL</span>
        <span class="tag">Python (Pandas)</span>
        <span class="tag">Power BI &amp; DAX</span>
        <span class="tag">Excel Power Query</span>
        <span class="tag">ETL &amp; Calidad E2E</span>
        <span class="tag">Git &amp; GitHub</span>
      </div>
    </section>

    <section>
      <h2>Proyectos de Portfolio</h2>
      <div class="grid">
        <article class="card">
          <h3>01. Auditoría Comercial &amp; Diagnóstico E2E</h3>
          <p>Limpieza con Power Query, validación de consistencia y 25 consultas SQL de negocio (CTEs, Window Functions y Cohortes).</p>
          <span class="badge">En construcción — Sprint 1</span>
        </article>
        <article class="card">
          <h3>02. EDA Multi-Fuente en Python (INDEC / BCRA)</h3>
          <p>Ingesta desde API REST y planillas, análisis exploratorio reproducible y detección de anomalías.</p>
          <span class="badge">Próximamente — Nivel 2</span>
        </article>
      </div>
    </section>

    <footer>
      <p>
        <a href="https://github.com/GMRodriguez93/data-analyst-portfolio" target="_blank">GitHub</a> ·
        <a href="https://www.linkedin.com/" target="_blank">LinkedIn</a>
      </p>
    </footer>
  </div>
</body>
</html>
```

*(Reemplazá el link de LinkedIn en el `<footer>` por el tuyo).*

Ahora commiteá la web, pasá todo a `main`, borrá la rama y subí a GitHub:
```powershell
git add docs/index.html
git commit -m "feat: crear web personal portfolio v0 en docs/index.html"
git switch main
git merge feat/readme-y-web-v0
git branch -d feat/readme-y-web-v0
git push
```

### Paso D: Activar GitHub Pages (2 min)
1. Entrá a tu repo en GitHub → pestaña **Settings** → menú izquierdo **Pages**.
2. En **Build and deployment → Source**, dejá `Deploy from a branch`.
3. En **Branch**, elegí `main` y la carpeta `/docs`, y tocá **Save**.
4. En 1 a 2 minutos tu web va a estar online en:  
   `https://gmrodriguez93.github.io/data-analyst-portfolio/`

---

## 3. Verificación y Refuerzo (5 min)
Al terminar el bloque, avisame con:
1. La salida de `git log --oneline` (ahora tendrías que ver **3 commits**).
2. Explicame con **tus propias palabras** (en 2 líneas) la diferencia entre `git add`, `git commit` y `git push`.
3. Confirmame si ya abre tu web en `https://gmrodriguez93.github.io/data-analyst-portfolio/`.
