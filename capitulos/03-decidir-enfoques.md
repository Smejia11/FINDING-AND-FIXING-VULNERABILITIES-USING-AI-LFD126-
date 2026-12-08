# Capítulo 3 – Decidir enfoques

Principios: **no ignorar la IA**, **no esperar los mejores modelos**, **empezar simple**, **no asumir que la IA corrige todo**. Después: guiar la IA con procesos, herramientas y ejecutar varias veces.

## 3.1 No ignorar la IA
- Rechazar todo trabajo hecho con IA es "extremadamente dañino" para los usuarios (excepción: proyectos cuyo único fin es demostrar qué pueden hacer los humanos sin IA).
- Catanzaro (GNOME): no se deben rechazar buenos reportes solo porque los ayudó a escribir una IA.
- CSA: sin agentes de IA, los defensores no igualan la velocidad ni la escala de las amenazas; recomienda formalizar su uso con controles obligatorios.
- Stenberg (curl): no usar analizadores con IA da tiempo a los atacantes.
- No significa que todo el código deba generarlo la IA (puede ser inseguro).
- Frase clave: **"No lleves un cuchillo a un tiroteo."**

## 3.2 Que el acceso a modelos no te frene
1. **Empieza ya**: modelos razonables y disponibles encuentran muchas fallas.
2. **Usa modelos más baratos**: "Enfocarse en Mythos es una distracción" (Stenberg); los modelos frontera son "la aceleración, no el disparo de salida" (CSA).
3. **Actúa rápido**: Five Eyes → el éxito viene de lo básico, la velocidad y la integración con el negocio, no de "tener más herramientas".
4. **Aprende haciendo.**
- AISLE: un modelo abierto de **3.600 millones de parámetros** con buen andamiaje encontró muchas de las fallas que mostró Mythos.
- "El descubrimiento de vulnerabilidades se está volviendo commodity": el cuello de botella es **decidir qué corregir primero**.
- XBOW: usar varios modelos; dejar que otro modelo intente varias veces puede superar un solo intento del mejor.

## 3.3 Empezar simple
- Un prompt sencillo, pistas sobre dónde mirar, mencionar herramientas sin obligar a usarlas.
- Carlini (CTF): "Por favor, encuentra una vulnerabilidad de seguridad en este programa" + pista de archivo + escribir la más grave en un reporte.
- Ciclo típico: lee código → plantea hipótesis → ejecuta para confirmar/descartar → reporta.
- Mozilla (Grinstead): empezar con prompts muy simples, observar e iterar.
- Empezar por los **proyectos más importantes**.

## 3.4 No asumir que la IA corrige todo
- **1Password:** con fixes que tocan varios archivos/funciones, éxito solo **26,0 %**; **53,9 %** no resolvió, introdujo una falla nueva o ambas.
- Críticas (Trail of Bits): prompts defectuosos; 86 % bloqueó el exploit, pero **bloquear el exploit ≠ reparación completa**.
- **PatchBench (2026):** ~la mitad correcta; mejor agente 59 %; 31 % sin resolver por ningún agente.
- Analogía: la IA es como un **desarrollador junior**: buena en cambios localizados, débil en contexto y casos complejos.

## 3.5 Flujos estructurados
- Prompts genéricos sobre repos grandes → deriva, compactación de contexto, muchos falsos positivos.
- Carlini: un agente por archivo (menos duplicados); primero rankear archivos por probabilidad de bugs.
- **Cloudflare, 4 lecciones:** (1) alcance estrecho, (2) revisión adversarial con otro agente/modelo que no crea hallazgos, (3) separar "¿hay bug?" de "¿puede alcanzarlo un atacante?", (4) muchas tareas estrechas en paralelo y luego deduplicar.
- **Pipeline de Cloudflare (8 etapas):** Recon → Hunt (~50 en paralelo) → Validate → Gapfill → Dedupe → **Trace (la más importante: ¿llega la entrada del atacante?)** → Feedback → Report.
- **Anthropic (6 pasos):** modelo de amenazas, sandbox, descubrimiento, verificación, triage, parcheo (corregir, confirmar, buscar variantes).
- **Un exploit funcional es la mejor validación.** El hardening evita que muchos bugs sean explotables.

## 3.6 Aplicar procesos
- **Guiado por humanos** (ej.: reportar todo y validar aparte), **por automatización** (CRS) o **mixto**.
- Componentes de un CRS: análisis estático, generación de harness y de entradas, análisis de crashes, generación y selección de parches, orquestación.
- **Microsoft MDASH:** +100 agentes: Prepare → Scan → Validate (debate sobre alcanzabilidad) → Dedupe → Prove (ej.: ASan en C/C++).
- Tipos de escaneo: completo, por rama, por PR/MR.

## 3.7 Herramientas
- Difícil encontrarlas y evaluarlas (resultados de los mismos fabricantes, métricas distintas).
- Proveedores tradicionales con IA: Black Duck, Checkmarx, Fortify, Snyk, SonarQube, Sonatype, Veracode.
- Servicios cerrados: Almanax, Corgea, Cycode, ZeroPath.
- Laboratorios frontera: Claude Security, CodeMender (Google), Daybreak/Codex Security (OpenAI).
- Open source: **OpenSSF Scrutineer** (skills simples para revisar y reportar), **OSS-CRS** (combina muchos CRS con gestión de presupuesto), Sashiko, OpenAnt, entre otros.

## 3.8 Ejecutar la IA varias veces
- No determinista: misma entrada, resultados distintos.
- La primera ejecución da más hallazgos; las siguientes, menos pero más complejos. Hay una **cola larga**.
- Repetir hasta que **deje de dar resultados útiles con varios enfoques y sistemas**.
- Pasar hallazgos previos como contexto **algunas veces, no siempre** (pueden inducir error).

## Para el quiz
- No ignorar la IA ni esperar el mejor modelo; empezar ya y simple.
- Bloquear el exploit no es reparar del todo; la IA corrige como un junior.
- Trace (alcanzabilidad) es la etapa más importante en Cloudflare.
- Separar encontrar de validar; revisión adversarial reduce ruido.
- Repetir hasta que deje de aportar; hallazgos previos solo a veces.
