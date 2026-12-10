# Roadmap Data Analyst

Documento vivo: se amplía con cada postulación nueva, solo sumando contenido (sin eliminar nada) y omitiendo o reescribiendo lo repetido.

## 1. Objetivo y cómo usar este roadmap

Llegar a trabajar como Data Analyst con un perfil sólido en SQL, Python, BI, modelado de datos y comunicación con negocio. Cada fase tiene cuatro frentes: **estudiar** (conceptos), **practicar** (ejercicios), **leer** (libros) y **ver** (videos/cursos). Todo lo que se aprende termina como evidencia en el repositorio de proyectos (sección 12).

Orden recomendado: avanzar fase por fase, pero sin esperar a terminar una para empezar un mini-proyecto con lo aprendido. Regla práctica: por cada fase, al menos un entregable publicado en el repositorio.

## 2. Punto de partida

Nivel de partida: conocimientos básicos en SQL, Linux, Python y GCP, y familiaridad con procesos ETL en PowerCenter y Control-M, usados sobre todo para mantener sistemas legados y dar soporte a la conciliación de datos de punta a punta. No hay práctica avanzada ni liderazgo en proyectos cloud, así que el roadmap parte desde cero en SQL y Python y reserva más tiempo para ellos. Lo que hay que reforzar para el rol de analista es sobre todo: SQL avanzado, Python para análisis, estadística aplicada, visualización/BI, storytelling con datos, definición de métricas de negocio y un portfolio público que demuestre todo eso.

## 3. Fase 0 — Cimientos transversales

**Estudiar**

- Inglés técnico (lectura de documentación, entrevistas y presentaciones); es requisito excluyente o deseable en la mayoría de los puestos.
- Excel / Google Sheets a nivel avanzado: tablas dinámicas, BUSCARX, fórmulas matriciales, Power Query.
- Git y GitHub: commits, ramas, pull requests, README bien escrito.
- Estadística descriptiva básica: media, mediana, desvío, percentiles, distribuciones.

**Practicar**

- Limpiar y analizar un dataset real solo con Excel y presentar 5 conclusiones.
- Subir todo a un repositorio con README claro desde el primer día.

**Leer:** *Naked Statistics* (Charles Wheelan).

**Ver:** freeCodeCamp (cursos largos de Excel y Git), Alex the Analyst (introducción al rol).

## 4. Fase 1 — SQL a nivel analista avanzado

**Estudiar**

- Joins, agregaciones, subconsultas, CTEs, CASE.
- Funciones de ventana (ROW\_NUMBER, RANK, LAG/LEAD, sumas acumuladas, medias móviles).
- T-SQL (SQL Server) y también dialectos PostgreSQL y BigQuery SQL.
- Optimización: planes de ejecución, índices, particiones, anti-patrones.
- Análisis de cohortes, retención, funnels, sesionización.

**Practicar**

- LeetCode (SQL), StrataScratch, HackerRank, Mode SQL Tutorial, SQLBolt.
- 30 consultas de negocio propias sobre un dataset (ventas, telecom, logística).

**Leer:** *Learning SQL* (Alan Beaulieu); *SQL Cookbook* (Anthony Molinaro); *T-SQL Fundamentals* (Itzik Ben-Gan).

**Ver:** Kudvenkat (SQL Server), Mode y Khan Academy (SQL), canales de Itzik Ben-Gan para funciones de ventana.

## 5. Fase 2 — Python para análisis de datos

**Estudiar**

- pandas (limpieza, merges, groupby, pivot, series de tiempo), NumPy.
- Visualización: matplotlib, seaborn, plotly.
- Lectura desde CSV, Excel, APIs REST (JSON) y bases SQL (SQLAlchemy).
- Notebooks reproducibles (Jupyter) y scripts parametrizables.
- Introducción a PySpark para volúmenes grandes.

**Practicar**

- Análisis exploratorio completo (EDA) de 3 datasets distintos.
- Script que consuma una API pública, limpie y cargue a una base.

**Leer:** *Python for Data Analysis* (Wes McKinney); *Python Data Science Handbook* (Jake VanderPlas).

**Ver:** Corey Schafer (Python y pandas), Keith Galli (pandas), Kaggle Learn (Pandas, Data Visualization).

## 6. Fase 3 — Estadística aplicada y experimentación

**Estudiar**

- Probabilidad, distribuciones, intervalos de confianza, tests de hipótesis, p-valor, tamaño de muestra.
- Correlación vs. causalidad, sesgos comunes, paradoja de Simpson.
- Regresión lineal y logística como herramientas de análisis.
- A/B testing: diseño, métricas, significancia, errores tipo I y II.

**Practicar**

- Analizar un A/B test simulado y redactar la recomendación de negocio.
- Detección de outliers y anomalías en una serie temporal.

**Leer:** *Practical Statistics for Data Scientists* (Bruce & Bruce); *Trustworthy Online Controlled Experiments* (Kohavi, Tang, Xu).

**Ver:** StatQuest con Josh Starmer (YouTube), Khan Academy (Estadística).

## 7. Fase 4 — BI y visualización

**Estudiar**

- Power BI: Power Query, modelado en estrella, relaciones, DAX (medidas, contexto de filtro, time intelligence), seguridad a nivel de fila (RLS), Power BI Service y gateways.
- Tableau (nivel intermedio), Looker Studio y nociones de Looker y Qlik.
- Principios de diseño de dashboards: jerarquía visual, elección de gráficos, accesibilidad.
- Diseño de arquitectura de reporting: modelos semánticos, certificación de datasets, gobierno de reportes.
- Capacitar a otros usuarios en BI (documentar, dar talleres internos), útil para roles de instructor o referente.

**Practicar**

- 3 dashboards completos con objetivo de negocio claro (ventas, operaciones/logística, finanzas o pagos).
- Reconstruir un dashboard real publicado y mejorarlo.

**Leer:** *Storytelling with Data* (Cole Nussbaumer Knaflic); *The Definitive Guide to DAX* (Marco Russo y Alberto Ferrari); *The Big Book of Dashboards*.

**Ver:** Guy in a Cube y SQLBI (Power BI/DAX), Kevin Stratvert, preparación de la certificación Microsoft PL-300.

## 8. Fase 5 — Modelado de datos y data warehousing

**Estudiar**

- Modelado dimensional (Kimball): hechos, dimensiones, esquema en estrella/copo de nieve, dimensiones de variación lenta (SCD).
- Normalización vs. desnormalización; OLTP vs. OLAP.
- Data Warehouse, Data Lake y Lakehouse; BigQuery, Snowflake y Databricks a nivel usuario.
- dbt: modelos, tests, documentación y linaje.
- Bases NoSQL: cuándo conviene cada tipo (documento, clave-valor, columnar).

**Practicar**

- Diseñar un DWH dimensional para un negocio (ej. telecom o e-commerce) y cargarlo.
- Proyecto con dbt sobre BigQuery o PostgreSQL con tests y documentación.

**Leer:** *The Data Warehouse Toolkit* (Ralph Kimball); *Fundamentals of Data Engineering* (Reis y Housley).

**Ver:** cursos gratuitos de dbt Learn, Google Cloud Skills Boost (BigQuery), Data Engineering Zoomcamp.

## 9. Fase 6 — Pipelines, calidad y gobierno de datos

**Estudiar**

- ETL vs. ELT, orquestación (Airflow / Cloud Composer, Control-M), cargas batch e idea de streaming (Pub/Sub, Kafka).
- Automatización y parametrización de cargas reutilizables; manejo de errores y reprocesos.
- Calidad de datos: completitud, unicidad, consistencia, validez, frescura; reglas y alertas.
- Conciliación de datos de punta a punta entre sistemas origen y destino.
- Gobierno de datos: metadatos, glosarios, diccionarios de datos, linaje, permisos y seguridad de acceso, rol de Data Steward.
- Soporte y capacitación a usuarios de plataformas de datos; mejora continua del ecosistema.

**Practicar**

- Pipeline completo con Airflow (extracción, transformación, carga, controles de calidad, alertas).
- Armar un diccionario de datos y un mapa de linaje de un proyecto propio.
- Framework de conciliación origen-destino con reporte automático de diferencias.

**Leer:** *Data Quality Fundamentals* (Barr Moses y otros); *Data Governance: The Definitive Guide* (O'Reilly); *Designing Data-Intensive Applications* (Martin Kleppmann, lectura de largo plazo).

**Ver:** Data Engineering Zoomcamp, documentación de Great Expectations y Airflow, charlas de DAMA sobre gobierno de datos.

## 10. Fase 7 — Negocio, métricas y comunicación

**Estudiar**

- Definición de KPIs y árbol de métricas; métricas de producto, finanzas, operaciones y atención al cliente.
- Levantamiento y documentación de reglas de negocio; traducción de requerimientos a especificaciones técnicas.
- Historias de usuario, criterios de aceptación, User Story Mapping.
- Scrum para analistas: refinamientos, estimación, slicing, dependencias, apoyo al Product Owner.
- Data storytelling: estructurar un hallazgo como situación, hallazgo y recomendación.
- Conocimiento de dominio: pagos digitales y Cash Management, riesgo financiero (pérdida esperada, pruebas de estrés), telecomunicaciones y logística.

**Practicar**

- Redactar un documento de requerimientos y 10 historias de usuario para un dashboard.
- Presentar un análisis a un público no técnico en 5 minutos (grabarse y revisarse).

**Leer:** *Lean Analytics* (Croll y Yoskovitz); *Data Science for Business* (Provost y Fawcett); *How to Measure Anything* (Douglas Hubbard).

**Ver:** charlas de producto y analítica en YouTube (Lenny's Podcast, Mixpanel Guides), cursos de Scrum.

## 11. Fase 8 — Machine Learning e IA aplicada al análisis

**Estudiar**

- Machine Learning supervisado y no supervisado con scikit-learn (regresión, clasificación, clustering), validación y métricas.
- Feature engineering y detección de anomalías.
- LLMs y GenAI como herramienta de trabajo: asistentes para SQL y código, resúmenes, extracción de datos, buenas prácticas y límites.
- Nociones de MLOps: versionado de modelos, monitoreo, reproducibilidad.

**Practicar**

- Modelo de predicción de churn o de demanda con un notebook documentado.
- Automatizar un flujo de análisis usando un LLM por API y validar sus resultados.

**Leer:** *Hands-On Machine Learning* (Aurélien Géron); *An Introduction to Statistical Learning* (James y otros).

**Ver:** Machine Learning Specialization (Andrew Ng), Kaggle Learn (Intro to ML), StatQuest.

## 12. Repositorio de proyectos (portfolio)

**Estructura sugerida del repositorio**

- Un repositorio principal con índice y un README que presente el perfil, las tecnologías y los enlaces a cada proyecto.
- Una carpeta por proyecto con: README (problema, datos, método, resultados, aprendizajes), carpeta de datos o instrucciones para obtenerlos, notebooks/scripts, consultas SQL, capturas o enlaces a dashboards.
- Convenciones: commits claros, entorno reproducible (requirements o Docker), sin credenciales ni datos sensibles.

**Proyectos propuestos (de menor a mayor complejidad)**

1. **Análisis exploratorio con Excel y SQL:** dataset público de ventas; 20 consultas de negocio documentadas.
2. **EDA en Python:** datos abiertos argentinos (INDEC, datos.gob.ar, BCRA); conclusiones con visualizaciones.
3. **Dashboard en Power BI:** modelo en estrella, medidas DAX, RLS y página de storytelling.
4. **Dashboard en Tableau o Looker Studio** sobre otro dominio, para mostrar versatilidad.
5. **Data Warehouse dimensional con dbt:** modelos, tests y documentación con linaje.
6. **Pipeline automatizado con Airflow:** API pública hacia base de datos, con controles de calidad y alertas.
7. **Framework de conciliación y calidad de datos:** comparación origen-destino con reporte de diferencias, inspirado en la experiencia laboral.
8. **Análisis de A/B test y de cohortes** con recomendación de negocio.
9. **Modelo predictivo simple (churn o demanda)** con evaluación y límites claros.
10. **Proyecto integrador de punta a punta:** desde la ingesta hasta el dashboard y un documento de conclusiones para negocio.

**Fuentes de datos:** Kaggle, datos.gob.ar, INDEC, BCRA, Buenos Aires Data, Google Cloud Public Datasets, Our World in Data.

## 13. Certificaciones sugeridas (opcionales, por prioridad)

1. Microsoft PL-300 (Power BI Data Analyst).
2. Google Data Analytics Professional Certificate (como estructura de estudio).
3. Tableau Desktop Specialist.
4. dbt Fundamentals (gratuita).
5. Certificaciones cloud de datos (Google Cloud o Azure) según el stack de las postulaciones.

## 14. Plan de entrevistas y búsqueda

- Preparar 5 historias con formato situación-acción-resultado sobre proyectos propios y de trabajo.
- Práctica semanal de SQL con casos de entrevista y de análisis de métricas ("¿por qué bajó X?").
- Perfil de LinkedIn alineado al rol y repositorio público enlazado.
- Revisar cada postulación nueva para extraer requisitos, y volcarlos a este documento como mejoras de fases, libros o proyectos.

## 15. Cronograma orientativo

- Meses 1-2: fases 0 y 1 (cimientos y SQL), proyectos 1 y 2.
- Meses 3-4: fases 2 y 3 (Python y estadística), proyectos 2 y 8.
- Meses 5-6: fase 4 (BI), proyectos 3 y 4; examen PL-300.
- Meses 7-8: fases 5 y 6 (modelado, pipelines y gobierno), proyectos 5, 6 y 7.
- Meses 9-10: fases 7 y 8 (negocio y ML), proyectos 9 y 10.
- En paralelo y de forma continua: inglés, repositorio y práctica de entrevistas.

## 16. Fase 9 — Procesos, datos maestros y mejora continua con ERP

Esta fase responde a un perfil de Data Analyst orientado a procesos: no solo analizar datos, sino asegurar que los procesos que los generan sean consistentes y que la información esté completa, actualizada y disponible. Se apoya en la experiencia de conciliación E2E y en el trabajo con sistemas legados.

**Estudiar**

- Relevamiento y documentación de procesos: diagramas AS-IS y TO-BE, SIPOC, RACI (responsables, entradas, salidas, controles y excepciones).
- Notación BPMN básica para describir flujos de alta, modificación y baja de registros.
- Gestión de datos maestros (MDM): artículos, estructuras de producto, unidades de medida, clientes y proveedores; reglas de calidad acordadas con cada área.
- Circuitos de aprobación y control de cambios sobre datos críticos (quién carga, quién aprueba, quién revisa).
- Sistema de Gestión de Calidad (ISO 9001): procedimientos, instructivos y registros alineados con la operación.
- Mejora continua: ciclo PDCA, causa raíz (5 porqués, diagrama de Ishikawa) y nociones de Lean y Six Sigma (Yellow Belt).
- Migración y estabilización de ERP: mapeo de datos origen-destino, pruebas de aceptación de usuario (UAT), plan de cutover y criterios de salida.
- Gestión del cambio: acompañamiento a referentes, capacitación de usuarios y medición de adopción.
- Automatización e IA aplicada a procesos: validaciones automáticas, reglas de calidad por código y uso de LLMs para detectar inconsistencias y reducir tareas manuales, con control humano y validación de resultados.

**Practicar**

- Relevar y documentar un proceso real (o simulado, por ejemplo la alta de un artículo) con diagrama, responsables y excepciones.
- Definir 10 reglas de calidad para un maestro de datos (completitud, unicidad, formato, rangos) e implementarlas como consultas SQL o validaciones en Python que reporten incumplimientos.
- Construir un tablero de seguimiento de incidencias recurrentes con causa raíz, responsable, estado y fecha de cierre.
- Diseñar un plan de pruebas UAT para una migración de datos de ejemplo, con casos, criterios de aceptación y registro de resultados.
- Prototipar un control automático con IA (por ejemplo, un script que use un LLM para clasificar registros con errores probables) y documentar sus límites y falsos positivos.

**Leer:** *The Goal* (Eliyahu Goldratt); *Process Improvement Made Simple* (Ted Kovach); *Data Quality: Concepts, Methodologies and Techniques* (Batini y Scannapieco); *Leading Change* (John Kotter).

**Ver:** cursos gratuitos de BPMN y mapeo de procesos en YouTube, Six Sigma Yellow Belt en plataformas abiertas, documentación oficial de los módulos de datos maestros del ERP que se use en la empresa.

**Proyectos complementarios para el repositorio**

- Proyecto 11: catálogo de procesos y reglas de calidad de datos maestros, con diagramas, matriz RACI y tablero de incidencias.
- Proyecto 12: validador automático de calidad de datos con reporte de incumplimientos y, opcionalmente, clasificación asistida por IA.

**Indicadores sugeridos para medir la mejora**

| Indicador | Qué mide | Frecuencia |
| --- | --- | --- |
| Registros con error de datos maestros | Calidad de la carga | Semanal |
| Incidencias recurrentes abiertas | Efectividad de la resolución de causas | Quincenal |
| Tiempo de alta de un registro | Eficiencia del circuito | Mensual |
| Cumplimiento de circuitos acordados | Adopción de procesos | Mensual |
| Procesos con procedimiento vigente | Alineación con el SGC | Trimestral |

**Cronograma orientativo:** incorporar esta fase entre los meses 9 y 10, en paralelo con las fases 7 y 8.

## 17. Fase 10 — Reportería al cliente y validación de datos antes del análisis

Esta fase suma lo que pide el puesto y no está cubierto en las fases anteriores: atender requerimientos del cliente, validar la consistencia de los datos antes de analizarlos, documentar modelos y comunicar resultados.

**Cobertura de requisitos en el roadmap**

| Requisito del puesto | Dónde se cubre |
| --- | --- |
| Experiencia en SQL (consultas, joins, agregaciones) | Fase 1 |
| Dashboards en Power BI | Fase 4 |
| Python con Pandas | Fase 2 |
| Manejo avanzado de Excel | Fase 0 |
| Procesos ETL | Fases 2 y 6 |
| Capacidad analítica y resolución de problemas | Fases 3 y 7 |
| Comunicación con clientes y equipos multidisciplinarios | Fase 7 y esta fase |
| Modelado de datos (valorado) | Fase 5 |
| Grandes volúmenes de información (valorado) | Fase 2 (PySpark) y fase 5 |
| Proactividad y mejora continua (valorado) | Fase 9 |

**Estudiar**

- Levantamiento de requerimientos analíticos: entrevista al cliente, preguntas para acotar la necesidad y definición de la pregunta de negocio antes de construir nada.
- Traducción de necesidades de negocio a indicadores, dimensiones y filtros de un dashboard.
- Validación de consistencia previa al análisis: conciliación de totales entre fuente y reporte, control de nulos, duplicados, cortes de período y cambios en catálogos.
- Documentación de modelos de datos y cálculos: diccionario de datos, diagrama entidad-relación, fórmula, fuente, responsable y frecuencia de cada KPI.
- Entrega de resultados al cliente: reportes periódicos, reuniones de revisión y manejo de cambios de alcance.

**Practicar**

- Simular un requerimiento de cliente con un pedido ambiguo: documentar supuestos, entregar un dashboard y una nota de hallazgos en una semana.
- Escribir un documento de cálculo de KPIs para un proyecto del repositorio.
- Hacer una ronda de control de consistencia antes de publicar un reporte y registrar los hallazgos.

**Leer:** *Data Literacy: A User's Guide* (Jordan Morrow); *The Mom Test* (Rob Fitzpatrick), para aprender a hacer preguntas útiles a usuarios y clientes.

**Ver:** módulos de Microsoft Learn sobre modelado y documentación en Power BI; videos sobre levantamiento de requerimientos para analistas de datos en YouTube.

**Indicador sugerido:** porcentaje de reportes publicados sin diferencias en la conciliación de control, medido por mes.

## 18. Fase 11 — Gestión de proyectos, automatización y motores de datos con IA

Esta fase completa los requisitos de perfil proactivo y autónomo, gestión de proyectos, automatización de extracciones y creación de motores de datos apoyados en IA. Varias de estas habilidades ya aparecían en las fases anteriores; aquí se profundizan.

**Cobertura de requisitos en el roadmap**

| Requisito del puesto | Dónde se cubre |
| --- | --- |
| Título afín (Ingeniería Industrial, Administración, Sistemas, Economía, Ciencia de Datos) | No cumplido: la Licenciatura en Sistemas (UNGS) no se completó; en curso Licenciatura en Administración (UBA), carrera afín |
| Manejo avanzado de Excel y Power BI | Fases 0 y 4 |
| Análisis, extracción y automatización de datos | Fases 2 y 6, y esta fase |
| Relevar, analizar y optimizar procesos | Fase 9 |
| Motores de datos con IA | Fases 8 y 11 |
| Gestión y seguimiento de proyectos | Fase 7 y esta fase |
| Interactuar con equipos operativos y gerenciales | Fases 7 y 10 |
| Perfil proactivo, autónomo y adaptable | Fases 9 y 10 (práctica continua) |
| Metodologías ágiles | Fase 7 |
| Mejora continua | Fase 9 |
| Automatización de procesos | Fases 6 y 11 |
| IA aplicada a datos | Fases 8 y 11 |
| Transformar grandes volúmenes en insights accionables | Fases 2, 5 y 11 |

**Estudiar**

- Gestión de proyectos: ciclo de vida, cronograma y Gantt, plan de riesgos (registro RAID), seguimiento de avance y comunicación a stakeholders. Nociones de PMBOK o PMI para analistas.
- Herramientas de seguimiento: Jira, Trello o Azure DevOps para backlog, tareas e indicadores de avance.
- Automatización de extracciones: APIs, scraping responsable, programación de tareas (cron, Windows Task Scheduler) y flujos sin código con Power Automate o n8n.
- Motores de datos con IA: pipeline que combina extracción, transformación y un modelo de lenguaje para clasificar, resumir o extraer información de textos o documentos, con validación humana y registro de errores.
- Evaluación de salidas de IA: métricas de precisión sobre una muestra etiquetada, detección de alucinaciones y control de costos por llamada.

**Practicar**

- Planificar un proyecto de análisis de punta a punta en Jira o Trello: backlog, sprints, riesgos y tablero de avance.
- Automatizar una extracción recurrente (por ejemplo, datos públicos mensuales) con un flujo programado que actualice un dashboard de Power BI.
- Construir un motor de datos pequeño que procese reclamos o comentarios de texto con un LLM por API, medir su precisión contra una muestra etiquetada a mano y documentar sus límites.
- Relevar y optimizar un proceso manual del entorno laboral o personal: medir tiempo antes y después de automatizarlo.

**Leer:** *The Phoenix Project* (Gene Kim, Kevin Behr y George Spafford), para entender flujo de trabajo y operaciones; *Making Things Happen* (Scott Berkun), para gestión de proyectos sin burocracia; *Designing Machine Learning Systems* (Chip Huyen), para llevar modelos e IA a producción.

**Ver:** cursos gratuitos de Scrum y Jira en Atlassian University; tutoriales de n8n y Power Automate en YouTube; charlas de Chip Huyen sobre sistemas de IA en producción.

**Proyectos complementarios para el repositorio**

- Proyecto 13: motor de datos con IA que clasifica y extrae información de textos, con métricas de precisión y registro de errores.
- Proyecto 14: automatización de una extracción recurrente con actualización de dashboard y documentación del proceso.

**Indicadores sugeridos**

| Indicador | Qué mide | Frecuencia |
| --- | --- | --- |
| Horas manuales ahorradas por automatización | Impacto de la mejora | Mensual |
| Precisión del motor de IA sobre muestra etiquetada | Calidad de la salida de IA | Mensual |
| Desvío de cronograma de proyectos | Gestión de proyectos | Quincenal |
| Entregables con validación del cliente o referente | Calidad del vínculo con el negocio | Mensual |

**Cronograma orientativo:** incorporar esta fase entre los meses 9 y 10, en paralelo con las fases 8 y 10.

## 19. Fase 12 — Reporting empresarial, MicroStrategy y ETL con ODI

Esta fase cubre requisitos de un perfil de reporting empresarial: desarrollo de tableros y reportes sobre herramientas corporativas, relevamiento de datos para modelar, y herramientas ETL de integración de datos. Son tecnologías menos difundidas que Power BI, así que conviene confirmar con el puesto qué versión usan.

**Cobertura de requisitos en el roadmap**

| Requisito del puesto | Dónde se cubre |
| --- | --- |
| Estudiante o graduado de Sistemas (o Analista de Sistemas) | No cumplido: no se completó la Licenciatura en Sistemas; carreras afines en curso (Administración, UBA) |
| SQL avanzado | Fase 1 |
| Modelización de datos | Fase 5 y esta fase |
| Técnicas de relevamiento | Fases 9, 10 y esta fase |
| Reporting en MicroStrategy (indispensable) | Esta fase |
| Herramienta ETL ODI (deseable) | Esta fase, con base en fase 6 |
| Experiencia mínima de 2 años en puestos similares | A verificar: experiencia como Analista ETL (2021 a 2024) y como Analista de Provisión (desde 2024) |

**Estudiar**

- MicroStrategy: arquitectura (Intelligence Server, proyectos), objetos de esquema (atributos, jerarquías, hechos, tablas lógicas), métricas, filtros, prompts y reportes; dashboards (dossiers) y seguridad de acceso.
- Diferencias entre la versión 9.4 que pide el puesto y las versiones actuales: confirmar en la entrevista qué versión usan y si hay documentación de la instalación local.
- Oracle Data Integrator (ODI): enfoque ELT, topología, modelos y fuentes, interfaces, paquetes (packages) y escenarios, y knowledge modules.
- Modelado de datos para reporting: esquemas en estrella, granularidad de tablas de hechos y control de agregaciones.
- Relevamiento con usuarios de negocio: entrevistas, mapeo de procesos y documentación de reglas para convertirlas en métricas.

**Practicar**

- Instalar una versión de prueba de MicroStrategy (la versión actual, con licencia de evaluación) y construir un proyecto con un esquema de ventas: atributos, jerarquías, métricas y dos reportes con filtros.
- Replicar en MicroStrategy un dashboard ya hecho en Power BI del repositorio y comparar cómo se modela cada uno.
- Hacer un ejercicio de ELT con ODI o con una herramienta equivalente (por ejemplo, un proceso de carga por etapas en SQL) y documentar el flujo.
- Redactar un documento de relevamiento con entrevista simulada, reglas de negocio y modelo de datos resultante.

**Leer:** *The Data Warehouse Toolkit* (Ralph Kimball), ya en la fase 5, como base del modelado para reporting; documentación oficial de MicroStrategy y de Oracle Data Integrator.

**Ver:** tutoriales oficiales de MicroStrategy y de Oracle Data Integrator en YouTube y en las guías de la empresa; canales de cursos de modelado dimensional.

**Proyecto complementario para el repositorio**

- Proyecto 15: modelo de reporting con dos herramientas (Power BI y MicroStrategy) sobre el mismo esquema, con documento comparativo de modelado y costos de mantenimiento.

**Indicador sugerido:** cantidad de reportes entregados que el usuario de negocio aprueba en la primera revisión, medido mensualmente.

**Cronograma orientativo:** incorporar esta fase en los meses 7 y 8, junto con la fase 6, y dejar ODI como tema opcional si no se confirma en el puesto.

## 20. Fase 13 — Analítica de marketing, alertas en tiempo real y agentes de IA

Esta fase cubre un perfil de analítica de marketing y performance: métricas de conversión, auditoría de inversión, alertas en tiempo real y automatización con IA dentro de flujos de trabajo reales. Es la postulación con más peso en automatización e IA después de la fase 11, y pide un vínculo directo con áreas de negocio.

**Cobertura de requisitos en el roadmap**

| Requisito del puesto | Dónde se cubre |
| --- | --- |
| Python y/o SQL (excluyente) | Fases 1 y 2 (hoy el nivel es básico, hay que reforzar) |
| Power BI (plus) | Fase 4 |
| Título afín (Ingeniería Informática, Sistemas de la Información o afines) | No cumplido en Sistemas (no completada); Administración (UBA) en curso, a confirmar si el puesto la considera afín |
| Experiencia en marketing o áreas data-driven | Esta fase (estudio y práctica; experiencia a construir) |
| Pentaho, n8n, Power Automate, Make, Zapier | Fase 11 y esta fase (Pentaho en esta fase) |
| Integrar IA en flujos de trabajo reales | Fases 8, 11 y esta fase |
| Ownership y autonomía | Fases 9, 10 y 11 |
| Comunicación y storytelling con datos | Fases 7 y 10 |
| Visión de negocio | Fases 7, 9 y esta fase |

**Estudiar**

- Métricas de performance digital: CTR, CVR, CPA, ROAS, participación de búsqueda (search share), y cómo se calculan por mercado, canal y producto.
- Funnels de conversión y atribución (último clic, lineal, basada en datos) con sus límites.
- Auditoría de inversión: comparar inversión planificada contra ejecutada, detectar campañas sin cobertura y errores de etiquetado (UTM, nombres de campaña).
- Alertas en tiempo real: umbrales fijos y dinámicos (media móvil, desvío estándar), detección de anomalías y reducción de falsas alarmas.
- Pentaho Data Integration (Kettle): transformaciones, jobs, pasos de entrada y salida, y programación de cargas.
- Agentes de IA y automatización: flujos en n8n o Make, llamadas a modelos por API, herramientas que el agente puede usar, control humano y registro de decisiones.

**Practicar**

- Construir un dashboard de funnel con un dataset público de marketing (por ejemplo, un dataset de campañas de Kaggle) y explicar en dos párrafos qué canal conviene escalar y por qué.
- Programar una alerta en n8n o Make que avise cuando la CVR de un canal cae por debajo de un umbral dinámico, con prueba sobre datos históricos.
- Escribir un script de auditoría que compare inversión planificada contra ejecutada por campaña y genere un reporte de desvíos.
- Armar una transformación en Pentaho Data Integration que cargue datos de campañas a una base SQL y documentar el flujo.
- Diseñar un agente simple que clasifique consultas o tickets de marketing, con validación humana y métricas de precisión.

**Leer:** *Advanced Web Metrics with Google Analytics* (Brian Clifton), para métricas digitales; *Marketing Analytics: Data-Driven Techniques with Microsoft Excel* (Chris Chapman y Elea McDonnell Feit), para análisis de marketing.

**Ver:** Google Analytics Academy (cursos gratuitos de analítica digital); tutoriales oficiales de Pentaho Data Integration; tutoriales de n8n y Make sobre flujos con IA.

**Proyectos complementarios para el repositorio**

- Proyecto 16: auditoría automática de inversión y cobertura de campañas, con reporte de desvíos y tablero.
- Proyecto 17: alerta en tiempo real de conversión por canal con umbrales dinámicos, probada sobre datos históricos.

**Indicadores sugeridos**

| Indicador | Qué mide | Frecuencia |
| --- | --- | --- |
| Tiempo entre desvío detectado y alerta | Velocidad de la alerta | Mensual |
| Falsas alarmas sobre alertas emitidas | Calidad de la alerta | Mensual |
| Campañas auditadas sin error de etiquetado | Calidad de la auditoría | Mensual |
| Recomendaciones de canal adoptadas por el área de marketing | Impacto en negocio | Trimestral |

**Cronograma orientativo:** incorporar esta fase en los meses 9 y 10, junto con las fases 8 y 11, y priorizar Python y SQL antes de empezar la práctica de agentes.

## 21. Fase 14 — Consolidación de fuentes, EDA y modelos básicos de datos

Esta fase cubre un perfil de analista con foco en consolidar datos de muchas fuentes, explorarlos, construir modelos estadísticos o de machine learning básicos a intermedios (regresión, clasificación, series temporales) y dejar todo documentado y reproducible. Es un perfil de analista-científico de datos junior, y se apoya en las fases 1, 2, 3, 4 y 8.

**Cobertura de requisitos en el roadmap**

| Requisito del puesto | Dónde se cubre |
| --- | --- |
| Extraer, limpiar y consolidar datos de bases, planillas y APIs | Fases 2 y 6 |
| Consultas SQL y scripts Python para automatizar análisis | Fases 1, 2 y 11 |
| Reportes y dashboards para áreas no técnicas | Fases 4 y 10 |
| Análisis exploratorio (EDA) | Fases 2 y 14 |
| Modelos estadísticos o de ML básicos a intermedios | Fases 3 y 8, y esta fase (series temporales) |
| Documentar procesos y resultados de forma reproducible | Fases 6, 9 y 10, y esta fase |
| Trabajo con áreas de negocio (operaciones, comercial) | Fases 7, 10 y 13 |
| Mejora continua de calidad de datos y buenas prácticas | Fases 6 y 9 |
| Formación afín (Ciencia de Datos, Ingeniería, Estadística, Economía, Sistemas) | Administración (UBA) en curso; Sistemas sin completar. A confirmar si el puesto la considera afín |
| 2 a 3 años en análisis de datos, BI o afines | A verificar: Analista ETL (2021 a 2024) y Analista de Provisión (desde 2024) |

**Estudiar**

- Series temporales: estacionalidad, tendencia, descomposición, autocorrelación, pronóstico con métodos clásicos (suavizado exponencial, ARIMA) y validación con ventanas temporales.
- Regresión logística y evaluación de clasificadores: matriz de confusión, precisión, recall, AUC.
- Evaluación de regresión: error absoluto medio (MAE), RMSE y R².
- Preparación de datos para modelos: tratamiento de nulos, codificación de variables categóricas, escalado y prevención de fuga de datos (data leakage).
- Reproducibilidad: notebooks parametrizados, control de versiones de datos y código, entornos fijos (requirements o Docker) y documentación de supuestos.

**Practicar**

- EDA completo sobre tres fuentes distintas (una base SQL, una planilla y una API pública) con un informe de patrones, tendencias y anomalías.
- Pronóstico de ventas o demanda mensual con un método clásico y una comparación contra un modelo simple de referencia.
- Modelo de clasificación (por ejemplo, abandono de clientes) con validación cruzada y análisis de errores.
- Un notebook que se pueda correr de punta a punta por otra persona, con su README.

**Leer:** *Forecasting: Principles and Practice* (Rob Hyndman y George Athanasopoulos), disponible online y gratuito; *An Introduction to Statistical Learning* ya está en la fase 8, reutilizar para regresión y clasificación.

**Ver:** Kaggle Learn (Time Series); StatQuest (series temporales y regresión logística); tutoriales de statsmodels y scikit-learn para evaluación de modelos.

**Proyectos complementarios para el repositorio**

- Proyecto 18: pronóstico de demanda con serie temporal, comparación de métodos y tablero de seguimiento.
- Proyecto 19: EDA consolidado de tres fuentes con notebook reproducible y README para que otra persona lo corra.

**Indicadores sugeridos**

| Indicador | Qué mide | Frecuencia |
| --- | --- | --- |
| Error del pronóstico frente al modelo de referencia | Calidad del modelo | Mensual |
| Notebooks que corren de punta a punta sin intervención | Reproducibilidad | Mensual |
| Fuentes consolidadas sin pérdida de registros | Calidad de la consolidación | Mensual |

**Cronograma orientativo:** incorporar esta fase en los meses 3 y 4 (junto con EDA y estadística) para la parte de series temporales y evaluación, y retomar la parte de modelos en los meses 9 y 10.
