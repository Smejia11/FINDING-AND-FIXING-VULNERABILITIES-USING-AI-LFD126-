# Capítulo 6 – Prevenir vulnerabilidades futuras

## 6.1 Visión general
- Encontrar y corregir vulnerabilidades concretas **no basta**: hay que **prevenirlas de forma sistemática**.
- Analogía: encontrar y corregir rápido es como **detener la hemorragia** de un paciente grave; importante, pero también hay que prevenir a largo plazo. La IA también ayuda en eso.

### Objetivos de aprendizaje
1. Explicar los riesgos del código de IA **sin revisar ("vibe coding")** y por qué el código relevante para la seguridad necesita **revisión humana**.
2. Describir la seguridad de los **merge/pull requests** y reconocer la **inyección de prompts en flujos de CI/CD**.
3. Identificar los principios de **seguro por diseño** y **seguro por defecto** para minimizar la superficie de ataque.
4. Distinguir mecanismos de **hardening confiables y no confiables** y su eficacia frente al **encadenamiento de exploits con IA**.
5. Resumir por qué evaluar el software **con el hardening desactivado** y probar los controles de defensa en profundidad.
6. Describir estrategias para **endurecer entornos desplegados e infraestructura** y mantener la **resiliencia operativa**.

## 6.2 Limitar el vibe coding
- **Vibe coding** = usar IA para generar código **sin que un humano revise** el resultado. Si importa para la seguridad, **no hacerlo**.
- La IA genera mucho mejor código que antes, pero **a menudo inseguro**. Si el código no puede tener impacto de seguridad (ej.: no procesa entradas no confiables), el vibe coding puede estar bien; si sus fallas pueden causar problemas graves, **no aceptar código IA sin revisión**.
- **Vibe Security Radar** (Georgia Tech): CVE atribuibles directamente a herramientas de IA → **solo marzo de 2026 superó a todo 2025**.
- **Mantener el escepticismo:** en un estudio controlado, quienes tenían asistente IA escribieron código **significativamente menos seguro** y **creían más** haber escrito código seguro (Perry et al., 2023). Quienes **confiaban menos** en la IA y trabajaban más sus prompts tuvieron menos vulnerabilidades.
- Reducir vulnerabilidades desde el origen con **instrucciones enfocadas en seguridad** → OpenSSF: *Security-Focused Guide for AI Code Assistant Instructions*.
- Donde importa la seguridad: **IA busca vulnerabilidades + humano revisa** el código generado. Usar IA para generar código **sí ahorra tiempo** (sobre todo sin entradas no confiables ni requisitos de rendimiento); el problema es **creer que nunca tiene defectos**.
- Quizá algún día la revisión no haga falta o se automatice del todo, pero **a noviembre de 2026 la revisión humana es necesaria** si las fallas pueden causar problemas graves.

### Quiz (vibe coding)
**6.1** — ¿Qué riesgos tiene el código generado por IA sin revisar ("vibe coding")?
- a) Es intrínsecamente más seguro que cualquier código escrito por humanos.
- b) Ninguna herramienta automática puede revisarlo.
- c) A menudo introduce vulnerabilidades, así que necesita escaneo más revisión humana.
- d) La mayoría de los grandes proyectos open source prohibieron todo resultado de IA en todos los casos.

<details><summary>Respuesta</summary>c)</details>

## 6.3 Evaluar merge/pull requests
- Hecho por IA o por humanos, **buscar vulnerabilidades en cada PR/MR**.
  1. Que **IA y un humano** revisen el cambio **antes incluso de enviarlo**.
  2. Herramientas que escanean y reportan PR/MR (cap. 3); algunas especializadas, ej.: **Sashiko** (kernel Linux).
  3. Aplicar evaluaciones de seguridad automatizadas de forma consistente, incluidos agentes LLM (CSA).
  4. "**Todo código (humano o IA) debe pasar una revisión de seguridad con LLM antes del merge**" (CSA).
- **Cuidado con agentes de IA en CI/CD sobre cambios propuestos:** si el contribuidor no es confiable, **título, descripción, comentarios, mensajes de commit y código** los controla el atacante → **inyección de prompts**.
- Casos reales:
  - **PromptPwnd** (Aikido, 2025): workflows de GitHub Actions y GitLab CI/CD metían datos de issues, PRs o commits no confiables en prompts de agentes; **al menos 5 empresas Fortune 500** afectadas.
  - **2026 (Guan):** un título de PR malicioso, un comentario de issue o un **comentario HTML oculto** hicieron que **Claude Code Security Review**, **Gemini CLI Action** y **Copilot Agent** filtraran **API keys y tokens** del repo (¡una era una herramienta de revisión de seguridad!). Problema: herramientas poderosas (bash, git push, APIs) y secretos **en el mismo runtime** que procesa entrada no confiable.
  - **s1ngularity** (2025): versiones comprometidas del paquete **Nx** ejecutaban los agentes CLI instalados (Claude, Gemini, Amazon Q) **con los permisos desactivados** (`--dangerously-skip-permissions`) para buscar secretos → primer caso conocido de **asistentes de IA convertidos en herramientas de ataque a la cadena de suministro**. → Usar **sandbox**.
- **Buenas prácticas con cambios no confiables:**
  1. **No dar secretos ni tokens con escritura** al agente. GitHub Actions no expone secretos a PRs de forks por defecto, pero algunos workflows lo hacen (ej.: trigger **`pull_request_target`**) → no hacerlo con agentes de IA.
  2. **Mínimas herramientas** al agente revisor: leer código y generar un reporte; rara vez necesita shell, red o permisos de push/merge/editar issues.
  3. Si necesita credenciales: **de corta duración y alcance mínimo**.
  4. **Tratar la salida del agente como datos no confiables**: que no dispare acciones privilegiadas automáticamente → **compuerta humana**.
  5. **Separar análisis de acción**: un agente de bajo privilegio analiza y reporta; otro proceso confiable (o un humano) decide.

### Quiz (PR/MR)
**6.2** — ¿Por qué es riesgoso revisar PRs de contribuidores no confiables con un agente de IA que tiene secretos del repositorio?
- a) El texto que el atacante pone en el PR puede ordenarle al agente filtrar secretos u otras acciones maliciosas.
- b) Los agentes revisores suelen aprobar cambios de contribuidores nuevos sin examinar el código.
- c) Los secretos pasan a los datos de entrenamiento del modelo y pueden aparecer en respuestas posteriores.
- d) Los cambios no confiables obligan a usar una ventana de contexto mucho mayor y suben los costos.

<details><summary>Respuesta</summary>a)</details>

## 6.4 Seguro por diseño y seguro por defecto
- Solo buscar y corregir vulnerabilidades una a una **no funciona a largo plazo** (los cambios futuros pueden reintroducir otras) → aplicar también **seguro por diseño** y **seguro por defecto**.
- **Seguro por diseño (secure-by-design):** diseñar el software para que sea seguro **desde el inicio**.
  - Limitar la **superficie de ataque** y aplicar **defensa en profundidad** (Five Eyes, 2026).
  - Poner los controles de seguridad **donde el atacante no pueda saltárselos** (ej.: **en el servidor**, no solo en el cliente si el atacante controla el cliente). OWASP ASVS 5.0: **V2.2.2** (validación de entradas) y **V8.3.1** (autorización).
- **Seguro por defecto (secure-by-default):** que el software sea seguro **por defecto al instalarlo**.
  - La mayoría instala la configuración por defecto sin cambios → **la seguridad por defecto es la de la mayoría de las instalaciones**.
  - Una **"guía de hardening"** que el usuario debe aplicar tras instalar indica **valores por defecto inseguros**; esos pasos debieron aplicarse **antes del release**.
  - Si hace falta, una **"guía de relajación" (loosening guide)** que explique cómo desactivar mecanismos de seguridad en casos especiales y sus riesgos.
- Ambos "deben convertirse en **práctica estándar, no en una aspiración**" (Five Eyes, 2026).

### Quiz (seguro por defecto)
**6.3** — ¿Qué significa "seguro por defecto" (secure-by-default)?
- a) Las funciones de seguridad existen, pero hay que activarlas a mano tras leer una guía.
- b) El software es seguro en su instalación por defecto, sin pasos extra de hardening.
- c) Todo el código fuente se mantiene totalmente confidencial.
- d) El software se actualiza solo, sin intervención del usuario.

<details><summary>Respuesta</summary>b)</details>

## 6.5 Endurecer (hardening)
- **Hardening** = modificar el sistema/software para que los defectos sean **sistemáticamente poco probables de explotar** o tengan **impacto más limitado**. Aplicarlo tanto como sea práctico.
- Los defectos son **inevitables**, pero no tienen que ser vulnerabilidades: limitar **probabilidad e impacto** y dificultarle al atacante convertir un defecto en vulnerabilidad grave.

### Aplicar hardening
- Usar **tantas técnicas distintas** como tengan sentido.
- **Medidas conocidas en la industria:** lenguajes **no memory-safe** (sobre todo **C y C++**) no protegen por defecto contra errores de memoria (ej.: leer/escribir fuera de límites) → humanos e IA generan **más vulnerabilidades** en ellos y son **más difíciles de analizar** (más falsos positivos).
  - **Reescribir en un lenguaje memory-safe como Rust**; si afecta mucho el rendimiento, desactivar checks de memoria **selectivamente** donde no hagan falta y el rendimiento sea crítico.
  - **Mecanismos adicionales**: ej.: *OpenSSF Compiler Options Hardening Guide for C and C++*; el kernel Linux crea **APIs nuevas** (ej.: **`strscpy`**) para reducir vulnerabilidades de memoria.
- **Medidas específicas de un programa**, a partir de lecciones aprendidas. **Mozilla:** varios reportes escapaban del sandbox de procesos con **prototype pollution** en el proceso padre privilegiado → en vez de corregirlos uno por uno, cambio de arquitectura: **congelar los prototipos por defecto**. En los logs vieron muchos intentos por esa vía, **frustrados por el diseño**.

### Endurecer contra el encadenamiento
- La IA hace el hardening **aún más importante**, porque a veces contrarresta el **encadenamiento** (combinar varios defectos en una vulnerabilidad explotable). Los humanos expertos ya lo hacían; la IA lo vuelve **mucho más barato y fácil**.
- **Hardening confiable:** impide **de forma consistente** que ciertos defectos se vuelvan vulnerabilidades.
- **Hardening no confiable:** solo lo hace **algo más difícil**; se puede eludir con **esfuerzo extra** (una tarea tediosa).
- Ambos frenan a atacantes sin IA (un humano puede decidir que no vale la pena), pero **la IA reduce drásticamente ese esfuerzo**.
- **Anthropic:** casi una docena de casos de **Mythos Preview encadenando 2, 3 y hasta 4 vulnerabilidades** para un exploit funcional en el kernel Linux. Las mitigaciones basadas en **fricción** y no en **barreras duras** se debilitan mucho: los modelos "muelen" los pasos tediosos rápido a gran escala.
- **Usar hardening confiable**, ej.:
  - **W^X**: una región de memoria es **escribible o ejecutable, no ambas** → impide sistemáticamente que escrituras no autorizadas se vuelvan ejecutables.
  - **Consultas parametrizadas**: contrarrestan **SQL injection** de forma confiable.
- **Hardening no confiable** es mucho más débil frente a la IA. Ej.: el **compilador JIT** de JavaScript hace dinámico e impredecible el layout de memoria (difícil para humanos), pero **Mythos Preview** encontró solo las primitivas de lectura/escritura y las encadenó en un **JIT heap spray**. Esas variaciones no se diseñaron como defensa, pero protegían porque costaba demasiado a los humanos.
- **ASLR** (aleatorización del espacio de direcciones) es confiable **solo si**: (1) hay suficientes bits aleatorios para que la fuerza bruta sea impráctica y (2) el atacante no puede filtrar datos que revelen el valor aleatorio. A menudo **sí puede** → la IA vuelve a encadenar. **Seguir usándolo** (es fácil de activar), pero **no confiar solo en ASLR**.
- El hardening sigue importando, pero hay que usar **mecanismos confiables**.

### Evaluar con el hardening desactivado y evaluar el hardening
- Donde tenga sentido, **desactivar el hardening** del sistema al buscar y corregir vulnerabilidades → ayuda a implementar **defensa en profundidad**.
- El sistema debe obligar al atacante a **superar varios mecanismos**. Si la IA evalúa solo con todo el hardening activo, **no reporta los casos en que un único mecanismo** detuvo el ataque.
- **Firefox:** el entorno de prueba **quitó a propósito funciones de seguridad**, sobre todo **el sandbox**; en ese entorno debilitado se le pidió a la IA **desarrollar un exploit**.
- Además, que la IA busque **defectos en los propios mecanismos de hardening** (ej.: **escape del sandbox**): dejar que el modelo arme un ataque que el mecanismo **debería impedir** y comprobar que funciona contra ataques activos.
  - Firefox: se permitió a la IA **parchear el código** siempre que solo corriera en el **proceso con sandbox**; esos bugs son muy difíciles de encontrar con fuzzing, y la IA da **cobertura mucho más completa**.
- Evaluar **(1) el sistema sin hardening** y **(2) por separado, el hardening** → mejorar ambos = **defensa en profundidad mucho más fuerte**: el atacante a menudo tiene que romper **varios mecanismos**.

## 6.6 Endurecer el entorno desplegado y la infraestructura
- Enfocarse en **lo básico de la seguridad**; lo que hay que hacer **no es nuevo, pero ahora es más urgente**.
- **5 acciones prácticas** (Five Eyes, 2026):
  1. **Reducir la superficie de ataque:** limitar accesos y conectividad externa innecesarios; cuestionar si los sistemas **necesitan estar expuestos** y aislar los que no.
  2. **Acelerar el parcheo:** la IA acorta el tiempo entre descubrimiento y explotación; los retrasos aumentan el riesgo (sobre todo en sistemas operativos con ciclos largos).
  3. **Atender los sistemas legados:** los sistemas sin soporte son blancos fáciles; no son solo deuda técnica, son **pasivos estratégicos**.
  4. **Revisar y reforzar identidad y control de acceso:** limitar quién accede a sistemas críticos, **autenticación fuerte**, revisar permisos periódicamente.
  5. **Prepararse para incidentes antes de que ocurran:** probar planes de respuesta, entrenar equipos, **asumir que habrá brechas**; enfocarse en **contención y recuperación rápidas**.
- **UK NCSC:** política de **"actualizar por defecto"** (aplicar actualizaciones lo antes posible, idealmente automáticamente); si no se puede todo, **priorizar la superficie de ataque externa**. Actualizar tiene riesgos (romper funcionalidad, actualización subvertida), pero **no actualizar suele ser mucho más riesgoso**.
- **CSA, lo básico sigue valiendo:** segmentación, **filtrado de salida (egress)** (bloqueó **todos los exploits públicos de Log4j**), segmentación profunda y **zero trust**, asegurar la cadena de dependencias, **MFA resistente a phishing** para cuentas privilegiadas. "**Cada frontera aumenta el costo del atacante.**" Minimizar imágenes base del SO y reemplazar librerías de terceros por primitivas del framework reduce la superficie de ataque (la IA ayuda).
- **Identidad en el centro** (CrowdStrike): muchos ataques se vuelven peligrosos al **asumir una identidad confiable**, obtener credenciales o abusar de privilegios excesivos → **cero privilegios permanentes**, verificación continua del acceso, limitar exposición de credenciales, conectar identidad con contexto de endpoints y cargas en tiempo real.
- Los atacantes pueden colarse igual: **logs/telemetría interna, backups offline y un plan de continuidad de operaciones (COOP)** siguen siendo vitales.
- **La resiliencia ya no es opcional:** recuperación rápida, parcheo con poca interrupción, contención sin parar el negocio. Con IA frontera, **la resiliencia es parte de la prevención**, no un extra.
- **Probar continuamente los supuestos de seguridad:** controles fuertes en papel pueden fallar en la práctica (segmentación inconsistente, accesos privilegiados más amplios de lo esperado) → gestión de exposición **dinámica y basada en evidencia**.
- **No hay que entrar en pánico:** todo esto ya era cierto antes de la IA; ahora importa más ejecutarlo. La IA **no puede crear vulnerabilidades donde no las hay**. Red Hat (Hellekson): el contexto vuelve inútiles muchos bugs; algunas "vulnerabilidades" de IA son bugs funcionales sin camino de explotación. → Muchas no serán significativas en tu contexto; **actuar rápido con las que sí lo son**.

### Quizzes (hardening)
**6.4** — ¿Por qué las medidas de hardening que solo hacen la explotación un poco más difícil son ineficaces frente a atacantes con IA?
- a) La IA resuelve rápido y a gran escala los pasos tediosos, y así vence la fricción.
- b) Los sistemas de IA siempre se niegan a atacar un sistema endurecido.
- c) Esas medidas están prohibidas en cualquier despliegue en producción.
- d) La IA no puede explotar ningún sistema endurecido, sin importar el tipo de hardening.

<details><summary>Respuesta</summary>a)</details>

**6.5** — ¿Por qué desactivar los mecanismos de hardening en ciertas evaluaciones?
- a) Para facilitarle la tarea a la IA quitando todos los controles.
- b) Porque el hardening interfiere con los datos de entrenamiento de la IA.
- c) Para revelar defectos que el mecanismo de hardening, de otro modo, ocultaría.
- d) Porque el hardening se considera obsoleto desde 2026.

<details><summary>Respuesta</summary>c)</details>

## Quiz final del capítulo 6
**6.1** — ¿Qué encontró el estudio controlado sobre desarrolladores con asistente de IA?
- a) Escribieron código menos seguro, pero creían más que era seguro.
- b) Escribieron código más seguro, y dudaban más de que lo fuera.
- c) Código igual de seguro, pero tardaron mucho más.
- d) Código menos seguro, pero reconocieron correctamente que era inseguro.

<details><summary>Respuesta</summary>a)</details>

**6.2** — Si usas un agente de IA para revisar cambios de contribuidores no confiables, ¿qué enfoque se recomienda?
- a) Darle tokens de escritura para corregir de inmediato.
- b) Un agente de bajo privilegio reporta, y un proceso confiable o un humano decide.
- c) Dejar que haga merge de lo que apruebe.
- d) Usar `pull_request_target` para que acceda a los secretos.

<details><summary>Respuesta</summary>b)</details>

**6.3** — ¿Qué tan eficaz es ASLR?
- a) Obsoleto frente a la IA; desactivarlo para mejorar rendimiento.
- b) Siempre confiable; puede ser la única defensa de memoria.
- c) Seguir usándolo, pero no depender solo de él, porque su valor aleatorio a menudo se filtra.
- d) Solo funciona en lenguajes memory-safe.

<details><summary>Respuesta</summary>c)</details>

**6.4** — ¿Qué enfoques de hardening se usan para software en lenguajes no memory-safe como C y C++?
- a) Más comentarios para que la IA encuentre los errores.
- b) Ocultar el código fuente.
- c) Desactivar las advertencias del compilador.
- d) Opciones de hardening y APIs más seguras, o reescribirlo en un lenguaje memory-safe.

<details><summary>Respuesta</summary>d)</details>

**6.5** — Según seguro por diseño, ¿dónde deben ejecutarse los controles de seguridad?
- a) Donde el atacante no pueda saltárselos, normalmente en el servidor.
- b) Solo en el cliente.
- c) Solo en el CI/CD.
- d) Donde sea más rápido implementarlos.

<details><summary>Respuesta</summary>a)</details>

**6.6** — ¿Conviene adoptar "actualizar por defecto"?
- a) Evitarlo, porque las actualizaciones rompen más de lo que atacan.
- b) Adoptarlo, porque el riesgo de no actualizar suele ser mucho mayor.
- c) Solo para sistemas internos, nunca para los expuestos a internet.
- d) Evitarlo, porque los atacantes subvierten la mayoría de las actualizaciones automáticas.

<details><summary>Respuesta</summary>b)</details>
