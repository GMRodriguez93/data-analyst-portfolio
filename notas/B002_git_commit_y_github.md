# Bloque 002 — Commits Profesionales, Ramas y Primer Push a GitHub (30 min)

> **Conexión con tu lectura:** El libro y el video de Brais Moure (*MoureDev*) son excelentes. Usalos como material de consulta a demanda (no hace falta mirar las 5 horas de corrido): hoy aplicamos en vivo el ciclo completo **Working Directory → Staging → Commit → Branch/Merge → Push**.

---

## 1. Conceptos Clave (Aprender — 7 min)

En Git el trabajo pasa por **4 estaciones**:
1. **Working Directory:** tus archivos reales en la carpeta de Windows.
2. **Staging Area (`git add`):** la "caja de envío" donde elegís *exactamente* qué cambios entran en la próxima foto.
3. **Local Repository (`git commit`):** la foto guardada en tu historial local con un mensaje claro.
4. **Remote Repository (`git push`):** la copia en la nube (GitHub) visible para reclutadores y respaldo.

**Convención profesional de commits (Conventional Commits):**
En vez de escribir `"cambios"` o `"subo cosas"`, en equipos de datos se usa un prefijo corto en infinitivo:
- `chore:` configuración, carpetas, `.gitignore`, mantenimiento.
- `docs:` documentación, `README.md`, notas, roadmap.
- `feat:` un análisis nuevo, script, query o dashboard.
- `fix:` corrección de un error en una query o script.

---

## 2. Práctica e Implementación (18 min)

### Paso A: Preparar carpetas vacías y hacer tu primer commit
*(Ya copié tu roadmap original en `docs/ROADMAP_VIVO.md`, así que `docs/` ya tiene contenido).*
Agregá `.gitkeep` a las 3 carpetas que siguen vacías para que Git las registre (sin comillas innecesarias):

```powershell
cd C:\Users\Gasti\.gemini\antigravity\scratch\data-analyst-portfolio
New-Item -ItemType File -Force proyectos\.gitkeep, web\.gitkeep, cheatsheets\.gitkeep
git status
```

Ahora pasá todo al *Staging Area* y creá tu primer commit:

```powershell
git add .
git status
git commit -m "chore: inicializar estructura del portfolio y roadmap vivo"
git log --oneline
```

### Paso B: Practicar una rama real (flujo profesional)
En un trabajo real rara vez se edita directo sobre `main`. Vamos a practicar crear una rama, hacer un cambio y fusionarlo:

1. Creá y pasate a una nueva rama:
   ```powershell
   git switch -c docs/actualizar-readme
   ```
2. Abrí `README.md` y agregá una línea en la sección de documentación enlazando tu roadmap:
   ```markdown
   - [Roadmap Vivo de Carrera](docs/ROADMAP_VIVO.md)
   ```
3. Guardá el archivo y commiteá en esta rama:
   ```powershell
   git add README.md
   git commit -m "docs: enlazar roadmap vivo en README"
   ```
4. Volvé a `main`, fusioná la rama y borrala (buena práctica para mantener limpio el repo):
   ```powershell
   git switch main
   git merge docs/actualizar-readme
   git branch -d docs/actualizar-readme
   git log --oneline
   ```

### Paso C: Conectar y subir a GitHub
1. Entrá a [github.com/new](https://github.com/new) con tu cuenta (`GMRodriguez93`).
2. Creá un repositorio **Público** llamado `data-analyst-portfolio`.
   - ⚠️ **Importante:** dejá **destildadas** las opciones *Add a README*, *.gitignore* y *license* (porque ya los creaste en local).
3. Conectá tu repo local con GitHub y subí `main`:
   ```powershell
   git remote add origin https://github.com/GMRodriguez93/data-analyst-portfolio.git
   git push -u origin main
   ```
4. Recargá la página en GitHub y verificá que tu `README.md` y tus carpetas se vean online.

---

## 3. Verificación y Refuerzo (5 min)
Cuando termines, avisame por el chat y respondé estas **3 preguntas en frío** (sin buscar):
1. ¿Cuál es la diferencia práctica entre `git add` y `git commit`?
2. ¿Para qué sirve trabajar en una rama (`git switch -c ...`) y después hacer `merge` a `main`, en vez de hacer todo directo en `main`?
3. Pegame la salida de `git log --oneline` (y confirmame si ya ves el repo online en GitHub).
