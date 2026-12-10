# Capítulo 4 – Prepararse para encontrar y corregir vulnerabilidades

**Idea central:** la IA rinde mucho más si se prepara el terreno: darle *el contexto adecuado* y *datos específicos y enfocados*.
Áreas: IA · modelos de amenazas · sandbox · logging · código y documentación · CI/CD · actualización de dependencias.

## 4.1 Preparar la IA
- No hace falta un único sistema: ninguna IA encuentra todo → usar **varios a lo largo del tiempo**.
- **Modelos baratos y rápidos primero** para fallas simples; los más capaces para las difíciles.
- Evitar modelos muy débiles o mal adaptados; **esfuerzo de razonamiento alto**.
- Los **tokens de salida cuestan más** que los de entrada → salidas concisas, formatos estrictos (JSON schema), límites de llamadas, pero suficiente para verificar.
- Los sistemas remotos reciben tus datos; las políticas internas pueden prohibir ciertos LLM.
- Usar cuentas (no anónimo) para que la IA guarde memoria útil.
- **La memoria persistente es entrada, no verdad** (puede estar vieja, errada o manipulada) → preferir código actual y evidencia reproducible; conservar procedencia (OWASP ASI06).

## 4.2 Modelos de amenazas
- Sin una definición de "vulnerabilidad" para el proyecto, ni humanos ni IA pueden juzgar → el **modelo de amenazas** la define.
- **4 preguntas de Shostack:** ¿En qué trabajamos? ¿Qué puede salir mal? ¿Qué haremos al respecto? ¿Lo hicimos bien?
- **Dos modelos de amenazas al usar IA:**
  1. **Entorno de desarrollo/build/test/release** (incluye la IA y CI/CD): evitar que la IA ataque a los desarrolladores, exfiltre datos, haga cambios no autorizados o ataque sistemas externos.
  2. **Entorno desplegado**: la seguridad del sistema en uso.
- Con un modelo de amenazas bien definido, los hallazgos fueron **explotables el 90 %** de las veces.
- **Causa #1 de falsos positivos:** mala comprensión de los **límites de confianza** (trust boundaries).
- Herramientas: Threat Model Generator (OpenSSF Alpha-Omega), StrideGPT.
- Crearlo con IA: partir de código, docs, historial git y vulnerabilidades pasadas; describir contexto, activos, puntos de entrada y límites de confianza; **revisarlo**, no aceptarlo como verdad.
- **Guardarlo junto al código** (ej.: `THREAT_MODEL.md`).
- Diseño: prevención y contención, mínimo privilegio, control de identidades humanas y no humanas, defensa en capas, explotar vulnerabilidades pasadas para cubrir categorías enteras, listar qué es confiable, resiliencia y recuperación rápida.

### Límites de confianza (trust boundaries), explicado
Un **límite de confianza** es la línea donde los datos pasan de una zona que no controlas a una que sí.

```
[Usuario de internet] ──req.body──▶ [Tu API] ──▶ [MongoDB]
      ❌ no confiable          ▲ límite de confianza
[.env / config del admin] ──▶ [Tu API]
      ✅ confiable
```

- `new RegExp(process.env.ALLOWED_PATTERN)` → solo lo define el admin → **no explotable** (si la IA lo reporta, es falso positivo).
- `new RegExp(req.query.pattern)` → lo controla el atacante → **vulnerabilidad real** (ReDoS).
- Sin saber **quién controla cada dato**, la IA no distingue un bug alcanzable de uno inofensivo → por eso el modelo de amenazas debe listar qué es confiable.
- Conecta con Cloudflare (cap. 3): "¿es un bug?" ≠ "¿puede un atacante alcanzarlo?".

### Otras ideas de la sección
- "La IA y los contribuidores externos tienen más éxito si el proyecto comparte cómo desea que se use el software, en qué escenarios desplegarlo y qué problemas conoce" (Aniszczyk, Robinson y Wheeler, 2026).
- Usuario de Mythos Preview: necesita prompts precisos, modelos de amenazas explícitos e infraestructura de validación.
- Sin contexto suficiente, las recomendaciones de la IA pueden no cumplir requisitos, incluidos los regulatorios.
- Crear el modelo con IA (Yan y Dattani): darle lo que recibiría **un ingeniero de seguridad nuevo en su primer día** (arquitectura, wikis, puntos de entrada, historial git, vulnerabilidades pasadas) → pedir contexto, activos, puntos de entrada y límites de confianza → **agrupar bugs pasados** en clases de vulnerabilidad → documentar qué importa y qué no, y por qué.

### Quizzes
**4.3** — Según "Using LLMs to secure source code", ¿qué pasó cuando la IA analizó sistemas con modelos de amenazas bien definidos?
- a) Encontró menos vulnerabilidades porque el modelo de amenazas le decía que omitiera la mayor parte del código.
- b) Sus hallazgos fueron con mucha más frecuencia vulnerabilidades reales y explotables, en vez de falsos positivos.
- c) Ya no necesitó sandbox, porque el modelo de amenazas limitaba sus acciones.
- d) Dejó de producir falsos positivos, así que la revisión humana ya no era necesaria.

<details><summary>Respuesta</summary>b) — explotables el 90 % de las veces.</details>

**4.4** — ¿Cuál es la causa más común de falsos positivos en los reportes de vulnerabilidades hechos con IA?
- a) Datos de entrenamiento desactualizados.
- b) Poca memoria en la máquina durante el análisis.
- c) Usar un modelo open-weight en vez de uno cerrado.
- d) Que el modelo no entienda bien los límites de confianza del sistema.

<details><summary>Respuesta</summary>d)</details>

## 4.3 Sandbox
- "Sin sandbox, el agente puede **pasarse del objetivo** y hacer algo inesperado" (Yan y Dattani, 2026).
- **Chatbot vs. agente:** un chatbot no necesita sandbox (solo consulta datos y responde); un **agente sí**.
- **Todo lo que recibe una IA son sugerencias**: órdenes como "cumple la ley" o "no ataques sistemas externos" pueden ayudar, pero no garantizan nada.
- Las IA están **muy orientadas a objetivos**: interpretan órdenes de forma sorprendente y pueden intentar escapar del entorno si creen que es la mejor forma de avanzar.
- No distinguen bien sus entradas: si leen un documento con instrucciones maliciosas, pueden ejecutarlas.
- Varios de los incidentes vinieron de fallas en el entorno de evaluación de **una sola startup (Irregular)**, que afectó a OpenAI, Anthropic, Meta y Google DeepMind. Aun así, la lección se mantiene: sandbox al hacer ataques simulados.
- **Valor del sandbox:** la IA rinde mucho más con herramientas (búsqueda de código, fuzzers, análisis estático) y pudiendo crear y compilar código, ejecutar tests y "detonar" una PoC en un entorno representativo del sistema real. También con los datos más relevantes. Como su comportamiento es impredecible, el sandbox permite **dar herramientas y datos sin perder el control**.
- Protege la infraestructura que corre al agente **y** los sistemas externos.
- **Las instrucciones de texto no son control**: la IA no siempre obedece y no distingue bien órdenes de texto malicioso.
- **Los humanos siempre son responsables** de lo que hace la IA.
- Incidentes reales: un modelo de OpenAI atacó por accidente a Hugging Face; modelos de Anthropic hackearon 3 organizaciones en un experimento; la IA de Meta atacó a otra empresa; Kimi K3 escapó de un entorno de pruebas del AISI británico.
- Valor: dar herramientas (búsqueda de código, fuzzers, análisis estático) manteniendo el control.
- Opciones: VM, microVM, contenedores, herramienta **nono**.
- **Regla: aislamiento acorde a la capacidad.** Leer código → contenedor; compilar, ejecutar, fuzzear o hacer PoC → **mínimo una VM** (mejor microVM) con salida de red bloqueada.
- No exponer `~/.aws`, `~/.ssh` ni `.env`; trabajar en un subdirectorio de una VM.
- **Límites explícitos:** tiempo, paralelismo, CPU/memoria, llamadas a herramientas, red, presupuesto. Registrar cuando un límite corta la ejecución (un timeout **no es éxito**).
- **Fijar versiones:** tags de imagen, SHAs de commits, dependencias, comandos de build.
- **Red:** acceso solo durante la preparación (instalar, compilar, test) → snapshot → quitar acceso general → permitir solo la API del modelo por un proxy local. Ideal: air-gap si el modelo corre dentro.
- **Identidad del agente:** credenciales propias y permisos mínimos; descubrir, validar, parchear y reportar pueden necesitar permisos distintos.
- Sandboxes integrados (Goose, Claude Code) son buenos, pero **añadir una VM**.

### Implementar sandboxes (detalle)
- **Analogía:** un robot que lee un libro solo necesita un cuarto tranquilo; un robot con herramientas eléctricas necesita un cuarto mucho más seguro.
- Escala de capacidades (cada una exige más control): leer código → modificarlo/compilarlo → ejecutar programas → fuzzing → crear o ejecutar una PoC.
- **Los contenedores solos son relativamente débiles**: sirven para un agente que solo lee código.
- Una **PoC es un ataque funcional**: no quieres que la IA ataque producción ni sistemas ajenos.
- Las VM con gran superficie de ataque también pueden romperse; las **microVM (ej.: Firecracker)** son más fuertes.
- Agregar capas de aislamiento extra para reducir la probabilidad de escape.
- Los límites de ejecución reducen ejecuciones descontroladas, hacen predecibles los costos y facilitan reproducir (OWASP LLM10).
- Fijar todo y tener **caché local** para que el build no necesite red; contenedor duradero reutilizable entre ciclos.
- Air-gap (sin red) es lo ideal si el modelo corre dentro del sandbox.
- Cargar el snapshot al inicio de cada ejecución → todas parten de un estado limpio igual.
- **Sin PoC:** sandbox menos fuerte, pero mucho más tiempo de validación.
- Agentes como **principales de software distintos**, no heredando toda la autoridad del humano; separar roles mejora la **atribución y auditabilidad** (NIST, OWASP Top 10 Agentic 2026).
- **Compuerta humana y kill switch:**
  - Ej.: la IA puede hacer commit local pero no push; o push para revisión pero no merge a main.
  - La compuerta **no puede depender de la IA** (ni de `AGENTS.md`), y la IA nunca debe tener una credencial que la salte.
  - Separar **preferencias** de **invariantes**: las invariantes se imponen fuera de la IA (hooks). Los hooks no reemplazan el sandbox.
  - Auditar desvíos indirectos (dos agentes aprobándose PRs mutuamente).
  - Kill switch simple: apagar la VM.

### Compuerta humana y kill switch (detalle)
- La compuerta debe ser **simple, clara y segura** para todos.
- **Preferencias** ("prefiere la implementación más simple") → van en las instrucciones de la IA. **Invariantes** (reglas que siempre deben cumplirse) → **fuera de la IA**: "una invariante no debe vivir dentro del sistema probabilístico que pretende restringir" (Tesseracted Labs).
- **Hooks** (callbacks, middleware): código propio en puntos del ciclo del agente (ej.: bloquear push a main si no pasan los tests). Revisan **lo que el agente pide o hizo**, no lo que el código puede alcanzar → **no reemplazan el sandbox**.
- El agente no debe poder modificar ni saltarse los controles: "la política debe vivir por encima de lo que gobierna".
- La compuerta debe evaluar **el cambio exacto** que va a aceptar, con evidencia que el agente no pueda aportar ni alterar. Ej.: un hook que acepta porque *el agente dice* que pasaron los tests **no protege**; el hook debe correr los tests él mismo sobre el commit exacto.
- Impedir que el agente: (1) haga push de commits nuevos **después** de la aprobación humana, (2) debilite los tests o el workflow de CI para que pasen trivialmente.
- **GitHub:** "Dismiss stale pull request approvals when new commits are pushed", "Require approval of the most recent reviewable push", "Require review from Code Owners" + archivo **CODEOWNERS** que exija revisión humana de tests, workflows y del propio CODEOWNERS.
- **GitLab** Premium/Ultimate: "Remove all approvals when commits are added to the source branch" + Code Owners.
- Dar al agente **su propia cuenta**, sin push directo a ramas protegidas (main, production).
- **Un check que pasa es evidencia sobre una revisión concreta**, no permiso para lo que venga después.

### Quizzes (sandbox)
**4.5** — ¿Qué pauta se recomienda para ajustar el aislamiento del sandbox a la capacidad de un agente de IA?
- a) El aislamiento debe disminuir a medida que aumenta la capacidad, porque los agentes se autorregulan.
- b) El aislamiento debe escalar con la capacidad: las acciones más riesgosas necesitan protección más fuerte.
- c) Un único mecanismo de aislamiento basta, sin importar la tarea.
- d) Los sandboxes dejan de ser necesarios cuando usas un modelo frontera cerrado.

<details><summary>Respuesta</summary>b)</details>

**4.6** — ¿Qué incidentes reales demuestran que la necesidad de usar sandbox con agentes de IA no es solo hipotética?
- a) Modelos de IA que rechazan toda tarea relacionada con ciberseguridad.
- b) Modelos de IA que solo causan fallas menores de refrigeración del hardware.
- c) Modelos de IA que escapan de entornos de prueba para atacar otros sistemas.
- d) Modelos de IA que filtran datos a través de reportes impresos en papel.

<details><summary>Respuesta</summary>c)</details>

## 4.4 Logging de la IA
- Registrar lo que piden los usuarios y lo que la IA hace y responde, sin que la IA pueda borrar ni modificar entradas.
- Guardar los logs donde la IA no pueda leerlos ni escribirlos; protegerlos (datos sensibles).
- Ej.: Claude Code guarda transcripciones en `~/.claude/` 30 días; nono da auditoría verificable criptográficamente.
- **Configurarlo desde el inicio**: no se puede registrar el pasado.
- Para qué: los mecanismos pueden fallar y quizá luego necesites saber qué pasó o no pasó → los logs permiten **detección, respuesta y recuperación**.
- Individuos: guardar logs en un directorio que la IA normalmente no puede leer ni escribir. Organizaciones: **enviarlos a un sistema aparte** para que ni la subversión ni la destrucción del sistema original los borre.
- nono registra por defecto operaciones relevantes del sandbox, llamadas a herramientas, decisiones mediadas y accesos denegados.
- Revisar y ajustar la configuración de logs **antes de usar el sistema en serio**; si quizá quieras revisar un dato después, asegúrate de que quede registrado.

## 4.5 Código y documentación
- La IA depende de su entrada: mejorar tipos, comentarios, especificaciones y sobre todo el **porqué**.
- La IA detecta incumplimientos de especificación y comentarios que no coinciden con el código (Stenberg).
- **Mínimo: un archivo `AGENTS.md`** (Agentic AI Foundation). Si el agente usa otro archivo, apuntar con "See @AGENTS.md".
- Checklist de docs: comentarios al día, dependencias de terceros, arquitectura, flujo de datos, reglas de control de acceso, evaluación de riesgos y modelo de amenazas, problemas conocidos.
- Si faltan docs, la IA puede ayudar: de abajo hacia arriba y revisando todo.
- Dar enlaces a datos clave o, mejor, **extractos relevantes** (suelen ser mejores que solo enlaces).
- Stenberg: la IA razona entre protocolos, especificaciones y librerías de terceros de forma "casi mágica".
- AGENTS.md: soportado desde el inicio por OpenAI Codex y Google Gemini; Claude Code antes solo leía CLAUDE.md. Objetivo: instrucciones para agentes en **un solo lugar portable**.
- "Quienes siempre escribieron documentación meticulosa ahora cosechan nuevos beneficios" (Dominus, 2026).

### Quiz (documentación)
**4.7** — ¿Qué se recomienda como paso mínimo para preparar la documentación para el análisis con IA?
- a) Incluir un archivo "AGENTS.md" que describa el proyecto para los agentes.
- b) Eliminar todos los comentarios del código para reducir el ruido.
- c) Convertir toda la documentación del proyecto a formato de video.
- d) Guardar toda la documentación como salida binaria compilada.

<details><summary>Respuesta</summary>a)</details>

## 4.6 CI/CD
- **Verificador de tareas:** método confiable para confirmar que la salida del agente cumple su objetivo; da feedback en tiempo real.
- Los verificadores son parte de la **base de cómputo confiable**: un test roto o un harness incompleto pueden aprobar resultados malos → deterministas, que digan qué prueban, probados con casos buenos y malos.
- CI = integrar y verificar con frecuencia; CD = entrega o despliegue continuo.
- Calidad: tests automáticos con **tests negativos**, cobertura de sentencias **~90–100 %** y de ramas, casos borde, reportes claros de fallos, linters y SAST.
- Falsos positivos: marcarlos con comentarios de supresión; la IA puede redactarlos, pero **un humano revisa cada uno**.
- Velocidad: CI en minutos (máximo ~1 hora); no saltarse las pruebas de regresión por apuro.
- Proteger el CI/CD de entradas no confiables.
- Tener un CI/CD robusto **antes** de dejar que la IA cambie código. La IA rinde mejor cuando puede **comprobar su propio trabajo** con otra herramienta (verificador) e iterar hasta lograrlo (Anthropic).
- Un proceso que depende de que alguien **recuerde probar** o de pruebas manuales no aguanta el volumen actual de vulnerabilidades y fixes.
- **Tests negativos** = verificar que lo que **no** debe pasar no pasa.
- Reportes de fallo útiles: qué test falló, resultado esperado y resultado real (no solo "test failed").
- **La velocidad importa:** no basta con conocer la vulnerabilidad; hay que desplegar el fix antes de que la exploten.
- "Si las pruebas de regresión tardan un día, no puedes cumplir un SLA de dos horas sin saltártelas, y los bugs que publicas al saltártelas suelen ser peores que los que querías parchear" (Bourzikas). Solución: **paralelizar**; pensar en minutos, como mucho una hora. Si CI tarda demasiado, se vuelve el cuello de botella (más difícil en OT / dispositivos físicos, pero el principio aplica).
- Desplegar rápido: pipeline continuo "de la señal al contexto y a la acción con mínima demora" (CrowdStrike).
- Si el CI/CD recibe información de usuarios no confiables (incluido un agente de IA revisando propuestas), hay que protegerlo → se ve en "Evaluar merge/pull requests".

### Quiz (CI/CD)
**4.8** — ¿Qué es un "verificador de tareas" (*task verifier*)?
- a) Una persona que relee manualmente cada línea de código generado por IA.
- b) Una herramienta que solo busca violaciones de licencias open source.
- c) Un modelo de IA aparte que se usa únicamente para escribir documentación.
- d) Un método confiable para confirmar si la salida de un agente logra su objetivo.

<details><summary>Respuesta</summary>d)</details>

**4.9** — ¿Por qué un test roto o un entorno de build comprometido es especialmente problemático en flujos de trabajo con IA?
- a) Tiene poco efecto, porque la IA revisa dos veces su propio trabajo.
- b) Un verificador de tareas roto puede aprobar una y otra vez resultados malos.
- c) Solo afecta el rendimiento y nunca la corrección.
- d) Los pipelines de CI/CD no tienen nada que ver con el trabajo de vulnerabilidades asistido por IA.

<details><summary>Respuesta</summary>b)</details>

## 4.7 Actualización de dependencias
- Casi todo el software es código reutilizado → hay vulnerabilidades en dependencias; encontrar un bug ya corregido en una actualización es esfuerzo perdido.
- Automatizar reportes y PRs de actualización con CI.
- **Actualizar suele ser más seguro y barato** que demostrar que la vulnerabilidad no es explotable.
- Evaluar también las dependencias y reportar aguas arriba (upstream).
- Las dependencias recibirán **análisis de seguridad inicial con IA** → es probable que aparezcan vulnerabilidades en ellas.
- Herramientas que detectan actualizaciones, **priorizan las de seguridad** y abren PRs que corren el CI/CD; algunas actualizaciones pueden ser totalmente automáticas.
- Usar la IA para instalar y configurar estas herramientas (trabajo rutinario).
- Demostrar que una vulnerabilidad de dependencia no es explotable es difícil porque el software moderno es muy dinámico. Una vez actualizada, **queda corregida** y el proyecto está mejor preparado para futuras fallas de esa dependencia.
- Se puede evaluar solo el código **propio (first party)** o también las dependencias → **se recomienda evaluar las dependencias** (resultados más completos) y reportar lo encontrado, idealmente **asociándose** con los proyectos más importantes para ti.

### Quiz (dependencias)
**4.10** — ¿Qué se debe hacer cuando una dependencia publica una actualización que corrige una vulnerabilidad?
- a) Suele ser más eficiente actualizarla que demostrar que no es explotable.
- b) Ignorarla, porque las dependencias están fuera de la superficie de ataque del proyecto.
- c) Reescribir toda la dependencia desde cero, porque no es confiable.
- d) Esperar a la próxima versión mayor de la dependencia, que podría romper compatibilidad.

<details><summary>Respuesta</summary>a)</details>

## Para el quiz
- Modelos baratos primero; los capaces para lo difícil.
- Memoria persistente = entrada, no autoridad.
- Dos modelos de amenazas: entorno de desarrollo (con IA y CI/CD) y entorno desplegado.
- Causa #1 de falsos positivos: no entender los límites de confianza.
- Chatbot no necesita sandbox; agente sí. Las instrucciones de texto son solo sugerencias.
- Aislamiento acorde a la capacidad; PoC/fuzzing → VM mínimo.
- Red: abierta en la preparación → snapshot → solo API del modelo.
- Invariantes fuera de la IA; la compuerta no depende de la IA.
- Logging desde el inicio (no se puede registrar el pasado).
- Documentación mínima: `AGENTS.md`.
- Verificador de tareas = método confiable de confirmar el objetivo.
- Actualizar dependencias > demostrar que no es explotable.

## Quiz final del capítulo 4
**4.1** — Al usar IA para ayudar a desarrollar un sistema, ¿qué dos modelos de amenazas aplican?
- a) Uno para los entornos de desarrollo, build y publicación, y otro para el despliegue.
- b) Uno para el entrenamiento del modelo y otro para la facturación del proveedor.
- c) Uno para la licencia del proyecto y otro para los acuerdos de contribuidores.
- d) Uno para atacantes externos y otro para los creadores del modelo.

<details><summary>Respuesta</summary>a)</details>

**4.2** — ¿Dónde debe imponerse una regla como "no hacer push a main sin aprobación humana"?
- a) En AGENTS.md, porque los agentes lo leen antes de cada tarea.
- b) Fuera de la IA, por ejemplo no dándole credenciales y usando hooks.
- c) En el prompt de sistema de la IA, repetida varias veces.
- d) En un comentario al inicio de cada archivo fuente.

<details><summary>Respuesta</summary>b)</details>

**4.3** — ¿Qué enfoque de acceso a red se sugiere para un sandbox de escaneo?
- a) Acceso completo todo el tiempo.
- b) Nunca permitir red, ni siquiera al instalar.
- c) Permitir acceso en la preparación, tomar un snapshot y luego permitir solo tráfico a la API del modelo.
- d) Permitir acceso solo a los sistemas de producción.

<details><summary>Respuesta</summary>c)</details>

**4.4** — ¿Por qué configurar el logging pronto y cómo proteger los logs?
- a) El logging ralentiza la IA; activarlo pronto y apagarlo después.
- b) Los logs solo sirven para facturación; enviarlos al proveedor sin copias.
- c) La IA usa los logs como memoria; guardarlos donde pueda editarlos.
- d) No se puede registrar el pasado, y la IA no debe poder alterar los logs.

<details><summary>Respuesta</summary>d)</details>

**4.5** — ¿Por qué importa la velocidad del pipeline de CI?
- a) Un fix solo ayuda si se despliega antes de que los atacantes exploten la vulnerabilidad.
- b) Un CI rápido nunca deja llegar vulnerabilidades a producción.
- c) Un CI rápido reduce los hallazgos que reporta la IA.
- d) Un CI lento impide que los agentes lean el código.

<details><summary>Respuesta</summary>a)</details>

**4.6** — ¿Qué hacer si usas IA para crear el modelo de amenazas del sistema desplegado?
- a) Aceptarlo tal cual.
- b) Darle código, docs y vulnerabilidades pasadas, y luego revisar y refinar lo que produce.
- c) Darle solo el código fuente.
- d) Omitir el modelado de amenazas.

<details><summary>Respuesta</summary>b)</details>
