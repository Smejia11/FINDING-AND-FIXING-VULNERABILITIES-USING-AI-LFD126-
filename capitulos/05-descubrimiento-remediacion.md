# Capítulo 5 – Del descubrimiento a la remediación

## 5.1 Visión general
Con la preparación lista, toca encontrar y corregir vulnerabilidades.

### Objetivos de aprendizaje
- **Identificar y manejar hallazgos** con IA y herramientas tradicionales, manteniendo el **descubrimiento separado de la validación**.
- **Deduplicar** hallazgos según la **causa raíz** y los **puntos de llamada** (call sites).
- **Validar** hallazgos con confirmación empírica, **PoC** y **revisión adversarial**.
- **Priorizar (triage)** de forma sistemática, evaluando **probabilidad e impacto**.
- **Corregir** con flujos guiados por pruebas (**test-driven**) y **análisis de causa raíz**.
- **Verificar** las correcciones con pruebas automatizadas, sondeo adversarial y revisión humana.
- **Reportar** responsablemente a proyectos externos, autoridades y usuarios.
- **Publicar y desplegar** rápido para mitigar el riesgo de **patch-diffing**.
- **Repetir** todo el ciclo de forma iterativa, porque el código cambia.

### Ciclo
Identificar → Hallazgos externos → Deduplicar → Validar → Triage → Corregir → Verificar → Reportar → Publicar y desplegar → Repetir

## 5.2 Identificar hallazgos
- Apuntar un agente genérico a un repo y pedirle "encuentra vulnerabilidades" **puede funcionar** (sobre todo si el código nunca se analizó con IA o el modelo es muy bueno), pero suele dar **poca cobertura** en código grande y hallazgos poco valiosos.
- Mejor: un **proceso más amplio alrededor de la IA** que la mantenga enfocada (muchas herramientas especializadas lo hacen), sobre todo con modelos menos capaces.
- **Contexto:** la ventana de un solo agente se llena si intenta hacer demasiado; además, el exceso de información irrelevante lo confunde → mejor **seleccionar y enfocarse repetidamente en un tema concreto**.
- **Rendimiento (throughput):** en vez de un solo agente a tope, **varios agentes en paralelo**; si no, tarda más y no profundiza en cada posible problema.
- Cobertura: **muchos agentes con preguntas acotadas + deduplicar después**, en vez de pedirle a un solo agente que sea exhaustivo (Bourzikas, Cloudflare).

### Separar la identificación de la validación
- **Hallazgo (finding)** = reporte de algo que *podría* ser vulnerabilidad; no lo es necesariamente porque no está claro si es explotable.
- Separar identificación y validación **aumenta la probabilidad de encontrar vulnerabilidades**.
- "¿Este código tiene un bug?" y "¿puede un atacante alcanzarlo desde fuera?" son **dos preguntas distintas**; el modelo responde mejor cada una por separado porque cada una es más **estrecha** (Bourzikas).
- El **descubrimiento** debe encontrar todas las posibles, incluso las improbables; la **verificación** debe excluir las no explotables. Si un agente hace ambas en el mismo paso, puede **autocensurarse** y descartar verdaderos positivos explotables (Yan y Dattani).

### Ayudar a identificar hallazgos
- **Dar herramientas:** búsqueda y lectura de código, herramientas de seguridad; preguntarle a la IA qué necesita; darle Python o similares para que **escriba sus propias herramientas**.
- **Herramientas tradicionales + IA para el triage:** análisis estático (código o binarios) y dinámico (fuzzers, escáneres web). Son rápidas y **deterministas**, pero dan falsos positivos y suele haber **backlog** de alertas.
  - Tratar cada alerta no-IA como **un hallazgo a validar**.
  - Estudio 2026: agentes LLM bajaron los FP en OWASP Benchmark de **>92 % a 6,3 %**, pero **descartaron 22,25 % de vulnerabilidades reales** (>50 % en criptografía débil) → la supresión de FP **no debe automatizarse por completo**.
  - Usar la IA para **priorizar** qué revisar primero, **no para descartar en silencio**; confirmar el FP (ej.: con un humano) antes de suprimir.
- **Priorizar código preocupante:** el que parsea entradas no confiables, aplica autenticación/autorización o es alcanzable desde internet. Firefox enfoca el escaneo en archivos/funciones según juicio humano + señales automáticas.
- **Vulnerabilidades del lenguaje/framework**, prácticas inseguras, manejo de parámetros, variables y flujo de datos.
- **Analizar y agrupar bugs pasados:** listar clases de vulnerabilidad; ver si cada fix fue completo y se aplicó en todos lados; buscar problemas similares. Un equipo halló **3 explotables en una hora**: "qué se ha explotado antes" es un atajo más fácil que "encuéntrame vulnerabilidades".
- **Listas "top":** la mayoría de fallas son **variantes de patrones conocidos**.
  - Web → **OWASP Top 10** (+ capítulos de **OWASP ASVS** como checklist).
  - Agéntica → **OWASP Top 10 for Agentic Applications 2026**.
  - Todo lo demás (incluido IoT) → **CWE Top 25**.
- **Fallas "en las costuras":** un componente confía en que otro haga algo y ningún test lo verifica (ej.: librería que no filtra headers aunque su spec lo exige).
- **Transiciones y flujos de estado:** login/reautenticación, refresh/expiración de tokens, logout/revocación, cambios de rol, reintentos, recuperación, concurrencia → pedir a la IA las **invariantes de seguridad** y buscar caminos que las violen.
- **Incluir bugs no-seguridad importantes** (crashes, fallos graves, inestabilidad): pueden ser explotables. Rogers: su política más exitosa fue "**encuentra todos los bugs, aunque no sean vulnerabilidades**". Buscar código que no se comporta como dicen docs o comentarios.
- **Desactivar algunos mecanismos de hardening** al buscar (y validar), para que el hardening sea una defensa en profundidad **adicional**.
- Incluir info de **configuración, dependencias, despliegue** y cómo se combinan los componentes: muchas fallas no son defectos obvios del código.
- **Enfocarse en archivos o funciones específicos**; muchos primero piden a la IA identificar los "más importantes".
- **Nivel de prescripción (nov 2026):** con modelos frontera, prompts muy prescriptivos (checklists largos) pueden **reducir la creatividad** y dar menos bugs nuevos (Yan y Dattani); otros no lo ven. Todos coinciden: **modelo de amenazas y herramientas son vitales**.
- **Formato de salida definido:** reporte estructurado con campos ordenados para que el razonamiento se construya (justificación, hallazgo, impacto, severidad…). Pedir mucho detalle: descripción, archivos, líneas, entrada y configuración que lo disparan, URLs.
- **PoC: pedirla si se puede, pero no es obligatoria**; reportar el hallazgo aunque no haya PoC (no prefiltrar demasiado pronto).
- **Procedencia:** revisión del código analizado, entorno y configuración, la invocación que produjo la evidencia y los supuestos del modelo de amenazas → reproducir, saber si sigue aplicando tras cambios y distinguir **evidencia observada** de **explicación generada por IA** (SARIF 2.1.0).

### Quiz (identificar hallazgos)
**5.1** — ¿Por qué es mejor separar la identificación de hallazgos de su validación, en vez de pedirle a un solo agente que haga ambas?
- a) Porque la ventana de contexto se llenaría al sostener ambas tareas, aunque combinarlas maximizaría los resultados.
- b) Porque así no se detiene el análisis demasiado pronto: un agente combinado puede filtrar antes de tiempo verdaderos positivos que un verificador aparte confirmaría.
- c) Porque separarlas facilita repartir agentes en paralelo, y esa es la razón principal de la mejora.
- d) Porque los guardrails impiden producir una PoC, así que siempre hace falta un segundo agente sin restricciones.

<details><summary>Respuesta</summary>b) — el agente combinado se autocensura.</details>

**5.2** — ¿Qué lista de vulnerabilidades se recomienda para un sistema general que no es ni web ni agéntico, como un dispositivo IoT?
- a) OWASP Top 10 (aplicaciones web)
- b) OWASP Top 10 for Agentic Applications
- c) CWE Top 25
- d) Catálogo de controles NIST SP 800-53

<details><summary>Respuesta</summary>c)</details>

## 5.3 Manejar hallazgos externos
- Los reportes externos de vulnerabilidades se tratan como **hallazgos** (pueden ser falsos, sobre todo si los generó una IA sin contexto).
- **"AI slop reports"**: reportes generados por IA sin sentido que hacen perder tiempo.
- Contramedidas:
  - Exigir que **un humano revise** el reporte propuesto por la IA.
  - Animar a los reportantes a **deduplicar entre ellos** antes de enviar (ej.: **Akrites**, se verá luego).
  - Exigir **evidencia**, en particular una **entrada de ejemplo** que demuestre la vulnerabilidad.
  - Si tienen el código: archivos y líneas específicos y, si es posible, **un fix propuesto** (aunque no sirva directamente, aclara qué creen que es el problema).
- Casos 2026:
  - **curl** terminó su bug bounty el 31/01/2026: la tasa de confirmados bajó de **>15 % a <5 %** en 2025. En marzo volvió a HackerOne **sin pagar recompensas**: reportes al doble de ritmo, casi todos con IA, y confirmados de nuevo en **~15–16 %** → el slop **se puede contrarrestar**.
  - **HackerOne** pausó su Internet Bug Bounty: cambió el balance entre hallazgos y capacidad de remediación en open source.
  - **GitHub** (mayo 2026) exige **PoC funcional con impacto de seguridad demostrado**; acepta investigación con IA, pero hay que **validar antes de enviar**.
- Lección: publicar una **política de reporte clara** (ej.: **SECURITY.md**) que diga qué evidencia se exige (entrada reproducible), que los reportes deben validarse antes de enviarse y que se aceptan reportes con IA que cumplan. Si hay recompensas, vigilar si atraen envíos de bajo esfuerzo.
- Guía: CISA, *Establishing a Coordinated Vulnerability Disclosure Program*.

**5.3** — ¿Qué debe decir la política de reporte de vulnerabilidades de un proyecto sobre los reportes asistidos por IA?
- a) Rechazar todo reporte que haya usado IA, porque casi siempre son falsos positivos.
- b) Aceptar los reportes generados por IA tal cual, porque los modelos modernos rara vez reportan vulnerabilidades falsas.
- c) Ofrecer recompensas mayores a los reportes hechos con IA, porque atraen reportes mejor validados.
- d) Exigir una entrada reproducible y validación previa por parte del reportante humano, y aceptar los reportes que cumplan ese nivel.

<details><summary>Respuesta</summary>d)</details>

## 5.4 Deduplicar
- **Deduplicación** = eliminar reportes duplicados para no duplicar esfuerzo (reportes externos y análisis interno pueden encontrar lo mismo varias veces).
- Se hace **repetidamente**: antes de validar (duplicados obvios) y otra vez después, con más información.
- Algunos la consideran parte del triage (Yan y Dattani) y otros aparte; en cualquier caso, **todo hace falta**.
- **Pensar en la causa raíz:** los escáneres marcan un bug en varios *call sites* o varios síntomas de una misma causa.
  1. Primero una pasada **barata y determinista**: mismo archivo, misma categoría, líneas a **≤10 líneas** de distancia.
  2. Luego un **modelo aplica reglas cualitativas** a lo que queda.
- **Duplicado:** misma causa raíz con otras palabras; misma vulnerabilidad en varios call sites; una protección global faltante (ej.: check de auth) reportada **por endpoint**; causa y consecuencia en el mismo camino.
- **Distinto:** clases de vulnerabilidad diferentes en el mismo archivo; variables distintas llegando a sinks distintos; dos bugs independientes en un mismo helper; el mismo check faltante en dos endpoints pero **cada uno requiere su propio fix**.
- Con PoC + parche candidato: si **el parche de uno desarma las PoC de otros**, probablemente comparten causa raíz.
- **Si no está claro que sea duplicado, validarlo por separado**; con más información será más fácil decidir.

**5.4** — ¿Cuál de estos casos debería tratarse probablemente como hallazgos distintos y no como duplicados?
- a) La misma vulnerabilidad en varios call sites que vienen de una sola causa raíz.
- b) Una protección global faltante (ej.: check de autenticación) reportada por cada endpoint afectado.
- c) Un defecto de causa raíz y una de sus consecuencias directas señalados juntos en el mismo camino.
- d) El mismo check faltante en dos endpoints distintos, donde cada uno requiere su propio fix.

<details><summary>Respuesta</summary>d)</details>

## 5.5 Validar hallazgos
- **Vulnerabilidad** = defecto que un atacante puede explotar para violar un requisito de seguridad. **Hallazgo** = solo una vulnerabilidad *potencial*; no todos los hallazgos (de IA o de humanos) son reales.
- Validar = determinar **de forma independiente** si el hallazgo es: (1) una **vulnerabilidad**, (2) un **defecto pero no vulnerabilidad**, o (3) **ninguno**.
- Aunque no sea defecto, puede sugerir mejoras futuras; aquí el foco es si es vulnerabilidad.

### Definir qué es una vulnerabilidad
- Clave para validar: **modelo de amenazas y/o requisitos de seguridad** (si no, no se sabe si algo es de seguridad) + **infraestructura de validación** (una forma de ejecutar pruebas para confirmar o refutar).
- Decisión importante: ¿desactivar o ignorar las **contramedidas de defensa en profundidad** al validar?
  - Ejemplo de contramedida: el **sandboxing de procesos del propio software** (distinto del sandbox de la IA).
  - Un mecanismo es defensa en profundidad solo si es una medida **adicional**, no una requerida.
- Desde la seguridad, es mejor **considerarlo vulnerabilidad aunque otra contramedida lo hubiera impedido**.
  - **Firefox** lo cuenta como vulnerabilidad aunque el sandbox hubiera evitado la explotación: los atacantes reales **encadenan varios exploits** para atravesar capas de mitigación.
  - Pero se **priorizan** las que sí atraviesan las contramedidas existentes.

### Definir la prueba requerida
Cada proyecto debe definir **qué nivel de prueba** exige para considerar un hallazgo como vulnerabilidad.
1. **Estándar de oro: PoC** = demostración con una entrada concreta que un adversario podría enviar y que hace que el sistema incumpla sus requisitos de seguridad.
   - Muchos proyectos aceptan como suficiente **provocar ejecución anormal** (crash, error de memoria, violación de sanitizer). **Firefox** clasifica como vulnerabilidad alta los síntomas predecibles (use-after-free, out-of-bounds reportados por **AddressSanitizer**) y asume que cualquiera puede ser explotable → menos falsos negativos y más recursos para encontrar y corregir.
   - Algunas IA tienen **guardrails que les impiden crear PoC** → inútiles para eso.
   - Si creas una PoC, **ponla en sandbox**.
2. Un proyecto puede aceptar como evidencia una **descripción general** de cómo explotarla, sin detalles.
3. A largo plazo vale la pena **corregir defectos aunque no haya PoC** (otra IA podría explotarlos); el triage prioriza primero los que se sabe que son explotables.
4. **Niveles de evidencia (de más débil a más fuerte):**
   1. Una entrada provoca **comportamiento anormal** (crash, error de sanitizer).
   2. La entrada **viola una propiedad de seguridad específica** (un test lo comprueba).
   3. Un atacante obtiene **una capacidad concreta** en un sistema desplegado realista (ejecución de código, leer/escribir archivos, saltar autenticación), quizá encadenando defectos.
   4. Lo logra **de forma confiable** → **exploit funcional**.
   - Antiproof: **proof of vulnerability** = test ejecutable con un *bug oracle* (ej.: asserts) que muestra la violación de una propiedad de seguridad **aislada**; **proof of exploitability** = test de extremo a extremo que demuestra una capacidad del atacante en un **sistema desplegado**.
   - Firefox acepta incluso el **nivel 1** como vulnerabilidad de severidad alta.
   - **Lo inverso no aplica:** "no lograr una PoC funcional **no prueba** que sea falso positivo".
- Validar suele incluir que **una IA revise los hallazgos**. Un modelo más fuerte ayuda, pero no garantiza: con Mythos Preview el juicio fue "más irregular que el descubrimiento"; rechazaba mejor los falsos positivos, pero a veces **perdía verdaderos positivos** cuando la evidencia no cumplía formalmente sus criterios.

### Consejos de validación
- No hay magia: validación **por capas** (inspección manual, pruebas en sandbox, revisión de pares, contraste con OWASP o NIST) y en **varias etapas**.
- **Verificador independiente del agente de descubrimiento**: validar es **reproducción independiente, no autorrevisión** (pedirle al mismo agente que reconsidere conserva su contexto, supuestos y errores).
- Opción A: verificador en un **contenedor nuevo, sin sistema de archivos ni historial compartidos**; darle **solo (1) la PoC o el hallazgo escrito y (2) el código**, para que busque mitigaciones que el descubridor pasó por alto (validación previa, controles de auth, restricciones de tipos, código inalcanzable).
- Opción B: darle toda la info pero pedirle que **refute**: asumir que cada hallazgo es **falso positivo** y buscar por qué está mal, con criterios claros de verdadero positivo. Importa sobre todo **cuando no hay PoC**.
- Resultados: un **verificador adversarial redujo a la mitad** los hallazgos no explotables; exigirle además **construir una PoC** llevó los falsos positivos **casi a cero**.
- Un equipo: escanear paquete → generar PoC → desplegar una **app mock** que usa el paquete y dispara la PoC. "La validación es el mayor cuello de botella y **la PoC es la validación**".
- **El acuerdo entre revisores IA no es prueba:** **10 revisores IA** aprobaron por unanimidad un *padding oracle* de Bleichenbacher **inexistente** en el módulo CMS de OpenSSL; lo descartó **una sola prueba empírica**. "Lo que cambia nuestra creencia es la **verificación empírica**, no el conteo de consenso". Con la compuerta "nada se divulga sin confirmación empírica", se descartó ~**79 % de 171** candidatos y aun así salieron **4 CVE y 8 fixes** fusionados.
- **Confirmación empírica** = ejecutar realmente el software objetivo con un test o PoC que muestre la falla en el propio objetivo.
- **La PoC debe medir el comportamiento del objetivo, no sus propios artefactos:** una PoC detectó **su propio cálculo de nonce** en vez de la fuga de la librería → confirmación falsa.
- **La PoC también se revisa y el fix debe hacerla fallar:** estudio 2026: en **20 de 30** casos el check seguía reportando la vulnerabilidad en la versión **parcheada**, y **7 de 19** controles negativos se disparaban con entrada **benigna**. "Un disparo en la versión vulnerable no es evidencia sin un **contrafactual parcheado limpio**".
- Al aceptar una PoC, confirmar que:
  1. dispara **la falla específica** declarada (no cualquier crash) en la versión vulnerable;
  2. **no** se dispara con entradas benignas;
  3. **no** se dispara una vez corregida la vulnerabilidad.
- Resumen: una **instancia aparte** intenta **refutar**; si no puede, **exigir PoC**. Como pasos separados, la IA no abandona hallazgos demasiado rápido.

### Quiz (validación)
**5.5** — ¿Por qué Firefox considera un defecto como vulnerabilidad aunque una contramedida existente (ej.: sandbox) hubiera impedido su explotación?
- a) Porque una medida de defensa en profundidad es por definición una protección adicional, no requerida; depender de ella reduce las capas que el atacante debe superar.
- b) Porque su modelo de amenazas asume que los usuarios terminarán desactivando todos los sandboxes.
- c) Porque la Cyber Resilience Act (CRA) de la UE obliga legalmente a reportar todo defecto, sea explotable o no.
- d) Porque la IA no detecta bien qué contramedidas están activas, así que trata todo defecto como máximamente grave.

<details><summary>Respuesta</summary>a)</details>

## 5.6 Triage (priorizar)
- Si no se puede corregir todo de inmediato, **priorizar** lo más importante. Mejor **después de validar**; si la validación está saturada, hacer algo de triage antes.
- Es una **decisión de riesgo**: **probabilidad × impacto**.
  - **Probabilidad:** precondiciones y qué necesita el atacante. Remota y sin autenticación > local y autenticada.
  - **Impacto:** **RCE** = impacto extremo (el atacante puede hacer casi cualquier cosa); revelar info pública o sin importancia = bajo.
- Sistemas de **severidad**: la IA **no es buena estimándola** (se pasa por arriba y por abajo) → si importa, **revisión humana**.
- Hacerlo más confiable: darle **el modelo de amenazas** y que responda preguntas concretas **antes** de asignar severidad (Yan y Dattani):
  - **Alcanzabilidad** (¿se llega desde un punto de entrada real?), **control del atacante** (¿la entrada no confiable llega intacta?), **precondiciones** (¿config no por defecto, ventana de tiempo estrecha?), **autenticación**, **lectura vs. escritura**, **radio de impacto** (¿a quién afecta?).
  - **0 precondiciones + remoto sin autenticación → crítica/alta. 1–2 precondiciones o camino autenticado → media. 3+ o solo local → baja.** Ajustar al sistema.
  - Revisar la evidencia primero evita que el modelo **se ancle en la clase de bug** ("es SQL injection, entonces crítica") e infle la severidad.
- La IA **encadena defectos**: algo que parece inexplotable puede volverse grave combinado. Priorizar lo más peligroso, pero **no ignorar** los demás defectos; corregirlos según recursos.
- **No asumir que seguirá desconocida:** muchas personas con herramientas de IA similares encuentran los mismos bugs a la vez. Equipo de seguridad del kernel Linux: aparecen "simultáneamente en varios investigadores, **a menudo el mismo día**".

### Quiz (triage)
**5.6** — ¿Qué aspecto de un reporte de vulnerabilidad suelen estimar mal los sistemas de IA, y qué se recomienda?
- a) El archivo y la línea exactos; volver a correr siempre el análisis estático.
- b) La severidad; como la IA suele sobreestimarla o subestimarla, una persona debe revisar toda estimación que importe.
- c) Si es duplicado; descartar lo que la IA no pueda deduplicar con confianza.
- d) El lenguaje de programación; volver a identificarlo a mano antes del triage.

<details><summary>Respuesta</summary>b)</details>

## 5.7 Corregir vulnerabilidades
- Encontrar vulnerabilidades **no sirve de nada** si no se corrigen; si no se corrigen con eficiencia, la carga se vuelve inmanejable.
- **Chrome:** enorme aumento de correcciones de bugs en 2026 (vs. 2024–2025) por reportes de defectos descubiertos con IA.
- **Firefox:** **423 bugs de seguridad** corregidos en las versiones de **abril 2026** (271 anunciados antes + 41 externos + 111 internos).
- Un navegador es el **peor caso** (mucha funcionalidad + interactúa con sitios maliciosos), pero muestra que la IA encuentra muchas fallas que pasarían desapercibidas → hay que estar listo para **corregir muchas más que antes**.

### Corregir puede ser necesario para reportar a organizaciones externas
- Al reportar a otra organización (sobre todo un proyecto **open source**), puede que te **exijan proponer un fix**.
- Antes: se reportaba y el proyecto corregía. Ahora, con proyectos **inundados** de reportes, solo reportar suele ayudar poco.
- Si se usó IA, muchos esperan **PoC (que demuestre que es vulnerabilidad) + fix específico propuesto**.
- "Cualquiera puede abrir un issue, presumir e irse. **Nosotros llegamos con los parches**", y además tests, harnesses de fuzzing, escaneo de seguridad en CI, herramientas de cadena de suministro, correcciones y funcionalidades pendientes.

### Asignar la corrección
- Un fix solo se desarrolla si **alguien está asignado** (tácita o explícitamente).
- En proyectos pequeños es obvio; en grandes, **hasta asignar puede ser abrumador**.
- Proyectos grandes: **asignación automática** para el "tsunami" de reportes: enrutar al **componente y dueño humano** correctos (Chrome). No hace falta que sea complejo: **una IA suele poder estimarlo**.
- Tener un **proceso de transferencia** si la asignación es errónea o la persona está saturada.

### Crear tests y confirmar el problema de raíz
- **Antes de corregir:** escribir un test que **falle con el código actual** → implementar el fix → confirmar que **el mismo test pasa** sin romper nada (= **TDD**). Sin test, el fix puede **regresar en silencio** y es difícil probar después que el bug era real.
- El error ya ocurrió una vez; un test enfocado reduce la probabilidad de que **se repita**.
- **Buscar la causa raíz:** los modelos tienden a corregir solo **un call site** → pedirles explícitamente identificar y corregir la causa raíz.
- Luego buscar **variantes en dos niveles:**
  1. **Mismo patrón:** otros call sites o copias del mismo código defectuoso.
  2. **Misma clase:** un código con una SQL injection suele tener **más** SQL injections.
- **Actualizar el modelo de amenazas** con los hallazgos validados y los parches para **cerrar el ciclo**.

### Cómo crear el fix
- Se puede usar IA para el fix candidato, pero **no tiene que ser la misma IA** que encontró la falla (muchos descubren con un modelo caro, lento o restringido).
- Otra IA puede ser mejor: no tiene los mismos problemas, puede usar la info detallada de antes y puede ser mejor en esa tarea.
- **Trade-off:** el kernel de Linux dice que los fixes escritos **en la misma sesión** que encontró el bug suelen ser **mejores y más precisos** porque se conserva el contexto de razonamiento; pero ese contexto puede incluir **suposiciones incorrectas** del descubridor.
- En cualquier caso: dar a la IA que corrige **la evidencia verificada** y **verificar el resultado**.

### Enfoque para los fixes
- **Prompt claro.** Ejemplo: identificar las **causas raíz** y enfoques para corregirlas (no solo este ejemplo); discutir opciones con pros y contras; el atacante no debe poder explotarla **por ningún camino**; **reutilizar código existente, minimizar código nuevo**; cambio **fácil de revisar**; mantener la funcionalidad y **no introducir nuevas vulnerabilidades**; actualizar documentación; usar herramientas para obtener y validar info; **pasar todo el CI/CD**.
- Permitir que la IA **cuestione, valide y discrepe** de la info del prompt inicial (1Password). Info incorrecta o faltante → mucho menos éxito.
- **Fallas comunes de la IA al corregir** (Shen et al., 2026):
  - **Proteger el síntoma** con checks locales incompletos (la más común).
  - No localizar la vulnerabilidad real.
  - **Silenciar el crash borrando la operación** o incluso toda la funcionalidad.
  - Condiciones demasiado amplias que **rechazan también entradas benignas** → rompe funcionalidad.
- **Proceso de Chrome:** un **agente de fixes** genera **varios candidatos**; un **agente crítico** evalúa cuál encaja mejor y genera artefactos para que los desarrolladores lo evalúen; trabajan **en bucle**, imitando una revisión de código (funcional y conforme al estilo).
- **Cuidado con bucles largos sin revisión** de "mejoras" de la IA sobre su propio código:
  - 400 muestras, 40 rondas: **+37,6 % de vulnerabilidades críticas tras solo 5 iteraciones**.
  - Terraform (hasta 5 iteraciones con errores del validador): en **13,8 %** de escenarios un check de seguridad que pasaba **luego falló**; regresiones ligadas a **reescrituras grandes**; la mejora se estanca tras **~3 iteraciones**.
  - **Limitar iteraciones, preferir cambios pequeños y meter a un humano** si la IA no converge rápido.

### Quiz (corregir)
**5.7** — ¿Cuál es el primer paso de un enfoque guiado por pruebas antes de escribir un fix?
- a) Escribir un test nuevo que falle con el código actual (defectuoso), luego implementar el fix y confirmar que el test pasa sin romper nada más.
- b) Pedir a la IA tres fixes candidatos de inmediato y escribir los tests después.
- c) Desactivar temporalmente la suite de tests existente.
- d) Que un desarrollador reproduzca la vulnerabilidad a mano en producción.

<details><summary>Respuesta</summary>a)</details>

## 5.8 Verificar los fixes
- Verificar sirve para fixes humanos o de IA, pero es **especialmente importante con código de IA**.
- **Incluso una IA muy buena escribe código vulnerable**: puede ser buena **encontrando** vulnerabilidades y aun así **escribir** código con muchas.
- Motivo: la IA se entrenó con **mucho software inseguro**, y es difícil que haga algo contrario a sus datos de entrenamiento.
- La IA moderna es **probabilística**: es difícil predecir exactamente qué generará.

### Revisar el fix primero con IA
- Primer paso: que una **IA revise el fix**. "Haz que un **nuevo agente de descubrimiento** ataque el parche **como un atacante** para confirmar que es completo" (Yan y Dattani).
- Muy útil: que la IA **escriba tests para los fixes**. **Chrome** usa agentes que escriben tests y aseguran que funcionen en todas las plataformas y configuraciones **antes** de que un desarrollador revise → ahorra **hasta semanas** de trabajo.
- Ejecutar la **PoC validada contra la versión corregida** y confirmar que **ya no funciona**.
- Luego un **agente aparte prueba variaciones de la PoC**: un fix que solo bloquea la entrada exacta de la PoC **no es un fix completo**.

### Revisión humana del fix
- La revisión con IA es un buen primer filtro, pero los fixes requieren **revisión humana experta** (a menudo son incompletos, añaden vulnerabilidades o rompen funcionalidad).
- **Problemas comunes a vigilar:**
  1. **Corrige solo la instancia, no la causa raíz:** parches enfocados en las consecuencias inmediatas, sin ver la aplicación y el flujo completos (Rogers).
  2. **No adapta el fix ni reutiliza lo existente:** ej.: crea su propia función de sanitización cuando el equipo quiere usar **su librería existente** → hay que rehacerlo. Duplicar código es "más fácil" para la IA, pero es una **pesadilla de mantenimiento**.
  3. **Agrega dependencias que no existen o no son las que crees:**
     - **"Slopsquatting":** atacantes registran los nombres alucinados y esperan a que alguien los instale → confirmar que el paquete es el **real** y que **hace falta**.
     - 2025 (576.000 muestras, 16 LLM): paquetes alucinados **≥5,2 % en modelos comerciales** y **21,7 % en open source**.
     - 2026 (5 modelos nuevos): **4,62 %–6,10 %**; DeepSeek V3.2 (open-weight) **5,89 %** → el open-weight mejoró muchísimo, los cerrados siguieron igual; "compresión de un orden de magnitud, pero **no la desaparición de la amenaza**".
     - Otro estudio 2026: **0 alucinados** en 1.134 snippets de Python con librerías comunes, pero **todos los modelos** inventaron paquetes con librerías de nicho o inexistentes.
     - Se espera que **siga bajando, pero no que desaparezca**.
- Un fix de IA equivocado **no es inútil**: puede ayudar a **entender cuál era el problema** y orientar a los desarrolladores hacia la solución correcta.

### Aplicar los procesos de verificación habituales
- Aplicar **todos** los procesos de siempre: **compuertas de revisión por pares**, **pipelines de CI/CD** y **reglas de protección de ramas**.
- Estas salvaguardas organizacionales ayudan a mitigar la **complacencia individual** frente a las sugerencias de seguridad de la IA (Kholoosi, Le y Babar).
- La tecnología ayuda, pero ahora **el cuello de botella es la capacidad humana** para hacer triage, reportar y diseñar y desplegar parches (Anthropic, *Project Glasswing: An Initial Update*).

### Convertir hallazgos en controles duraderos
- La IA **no es determinista**: no depender de volver a ejecutarla para atrapar el mismo problema → convertir lo aprendido en **controles deterministas** que corren **en cada cambio**.
- Como mínimo: agregar a la suite el **test de regresión** creado antes.
- Además, puede convenir:
  1. Una **regla de análisis estático** que detecte el patrón vulnerable (ej.: regla de **Semgrep** o consulta de **CodeQL**).
  2. Un **harness de fuzzing** para el código implicado, si es del tipo que el fuzzing maneja bien (ej.: **parsers**).
  3. Un cambio de **hardening o de API** que haga **imposible o improbable toda la clase** de vulnerabilidad.
- La IA puede ayudar a implementarlos. Principio: **si algo es importante, imponerlo con mecanismos deterministas**, no confiar en que la IA lo note cada vez.

### Quiz (verificar)
**5.8** — Aplicaste un fix y la PoC validada ya no funciona contra el código corregido. ¿Qué haces después?
- a) Cerrar el hallazgo, porque que la PoC ya no funcione demuestra que está corregida.
- b) Volver a ejecutar la IA que encontró la falla y tomar un resultado limpio como prueba de que el fix es completo.
- c) Hacer que un agente aparte pruebe variaciones de la PoC, porque el fix podría bloquear solo la entrada exacta y no la vulnerabilidad de fondo.
- d) Quitar la PoC de la suite de tests para que no revele detalles del exploit.

<details><summary>Respuesta</summary>c)</details>

## 5.9 Reportar vulnerabilidades
Tres tipos: a **quienes mantienen el componente**, a **autoridades** (si la ley lo exige) y a **tus propios usuarios**.

### Reportar a proyectos mantenidos externamente
- Usar el **proceso y las reglas del proyecto** → normalmente **divulgación coordinada de vulnerabilidades**.
- **Evitar el AI slop:** el escepticismo hacia los reportes con IA "está ganado".
- **Leer el modelo de amenazas y la guía de reporte** del proyecto (ej.: **SECURITY.md**); si usas IA, que **la IA también los lea** antes de redactar (lo recomienda el kernel de Linux).
- **Aportar valor:** entradas reproducibles, **casos de test** y un **fix propuesto**. **Un humano revisa todo antes de enviar.**
- **Compuerta humana:** acciones de alto impacto o visibles fuera (enviar reportes, publicar, hacer merge, desplegar, tocar producción, recursos sensibles) requieren **autorización aparte**, impuesta en la herramienta o el flujo, **no solo en el prompt** (OWASP LLM06:2025 *Excessive Agency*).
- **Declarar al inicio el modelo de despliegue y la amenaza asumidos:** la IA suele asumir el escenario **más permisivo**, aunque sea inverosímil, y eso infla la severidad. Si el mantenedor no está de acuerdo, puede corregir esa línea en vez de rechazar el reporte.
- **Comprobar que el problema sigue existiendo** en el código actual. Kernel Linux: "**una parte importante de los reportes son de bugs ya corregidos**". Indicar la versión con un **identificador estable** (commit ID o versión exacta, no "latest"). **Ceñirse a hechos verificables**, no a implicaciones especulativas.
- **Si el mantenedor no soporta tu modelo de amenazas:**
  1. Convencerlo de ampliarlo (aportando recursos: cambios propuestos, ser co-mantenedor).
  2. Corregirlo y enviarlo como **defecto normal** (no de seguridad) y cambiar tu diseño para no depender de esa propiedad.
  3. Usar **otro componente** (o uno adicional) para esa funcionalidad.
  - Ejemplo: el kernel Linux dice que **montar un dispositivo de bloque es una operación privilegiada** y el admin responde por el medio. **ChromeOS** permite USB no del todo confiables usando **FUSE** (filesystem en espacio de usuario) en vez de depender solo del kernel. "**Ningún software puede hacerlo todo.**"
- **Seguir las reglas del proyecto para contribuciones con IA.** Kernel Linux:
  - Los agentes **NO deben agregar `Signed-off-by`**: solo humanos certifican el **DCO**.
  - El humano revisa todo el código IA, asume **toda la responsabilidad** y acredita a la IA con **`Assisted-by:`**.
  - Intentar un **reproductor** para todo bug no trivial; escribir y probar el fix ("**no es opcional**"); si no se pudo compilar, probar o reproducir, **decirlo explícitamente**.
  - El asistente **"nunca debe enviar nada por sí mismo"**: decide un humano.
- **No dar fix si el proyecto lo pide**; la mayoría sí quiere uno bueno.
- A menudo el proyecto **no acepta el fix tal cual** (no reutiliza sus métodos, no encaja en su hoja de ruta, reglas no escritas), pero sigue siendo un **borrador útil** que acelera el fix final.
- **Tamaño del reporte:** poner la esencia en **un párrafo (≤6 oraciones) al inicio**; seguir el formato que pida el proyecto; **respetar el tiempo** de los mantenedores.
- **Duplicados:** muchos usan la misma IA sobre el mismo software. Linus Torvalds: "Si encontraste un bug con IA, **probablemente alguien más también**"; para aportar valor: leer la documentación, **crear un parche** y sumar valor real.
- **Akrites** (Linux Foundation): ayuda a organizaciones a **deduplicar** hallazgos antes de enviarlos a proyectos open source, validar, preparar remediaciones y **sincronizar la divulgación**.

### Quizzes (reportar)
**5.9** — ¿Por qué se recomienda declarar al inicio del reporte el modelo de despliegue y la amenaza asumidos?
- a) Porque la CRA de la UE exige legalmente que todo reporte empiece con esa declaración.
- b) Porque la IA suele asumir el despliegue más permisivo e infla la severidad; declararlo permite al mantenedor corregirlo en vez de rechazar el reporte.
- c) Porque los mantenedores deben responder en 24 horas solo si el resumen aparece en el primer párrafo.
- d) Porque las herramientas de análisis estático no procesan reportes sin ese campo estructurado.

<details><summary>Respuesta</summary>b)</details>

**5.10** — ¿Cómo manejó ChromeOS el montaje seguro de medios externos no confiables, que el modelo de amenazas del kernel Linux no soporta?
- a) Convenció a los mantenedores del kernel de ampliar formalmente su modelo de amenazas.
- b) Parcheó el kernel para que montar un dispositivo de bloque dejara de ser una operación privilegiada.
- c) Aceptó el riesgo y lo lanzó sin protección extra, solo con advertencias al usuario.
- d) Usó otro mecanismo (basado en FUSE) para montar medios no confiables, porque el kernel no soportaba esa propiedad.

<details><summary>Respuesta</summary>d)</details>

### Reportar a las autoridades
- Algunas leyes exigen reportar a autoridades. Ejemplo: **Cyber Resilience Act (CRA) de la UE**, para **fabricantes** de productos con elementos digitales distribuidos en la UE y para **administradores (stewards) de software open source**.
- La CRA distingue las vulnerabilidades **activamente explotadas** de las demás.
  - Vulnerabilidad activamente explotada en software que mantienes, o **incidente grave** → requisitos estrictos para fabricantes desde el **2026-09-11**; **reporte inicial en 24 horas**.
- La CRA **no exige** que el software no tenga vulnerabilidades desconocidas (no se puede corregir lo que no se conoce).
- **Anexo I** exige, entre otros:
  - Diseñar, desarrollar y producir con un **nivel adecuado de ciberseguridad según el riesgo**.
  - Comercializarse **sin vulnerabilidades explotables conocidas**.
  - **Configuración segura por defecto** (en general).
  - Poder corregir vulnerabilidades mediante **actualizaciones de seguridad**.
  - **Identificar y documentar** vulnerabilidades y componentes del producto.
  - **Atender y remediar** vulnerabilidades **sin demora**.
  - Aplicar **pruebas y revisiones de seguridad** efectivas y periódicas.
- Curso relacionado: *Understanding the EU Cyber Resilience Act (CRA)* (**LFEL1001**).

## 5.10 Publicar y desplegar
- Un fix que solo está en la máquina del desarrollador **no ayuda a nadie**: hay que **publicarlo y desplegarlo**.
- Anthropic: publicar fixes de seguridad **lo más rápido posible**, facilitar las actualizaciones y **insistir** con quienes usan versiones vulnerables.
- Optimizar el proceso de release; **verificar firma digital** de las actualizaciones; que el propio proceso de actualización **no sea una vulnerabilidad**.
- **Patch diffing:** comparar la versión corregida con la anterior para deducir la vulnerabilidad. La IA lo hizo **rápido y barato**:
  - Claude Mythos Preview: **8 exploits** de ejecución de código a partir de **18 parches** de Firefox (el primero en **menos de una hora**); **8 cadenas** de escalada de privilegios de **21** vulnerabilidades del kernel de Windows.
  - "Un solo operador puede convertir **un mes de parches en exploits en una tarde**, por unos miles de dólares y sin experiencia especializada."
  - El esquema típico (releases mensuales, despliegues escalonados de semanas, retraso entre canales) **ya no sirve**.
- En la práctica:
  1. **Minimizar el tiempo entre que el fix es público y el release**: desarrollar en privado (fork privado o *security advisory* privado) y publicar **fix + release + advisory juntos**.
  2. **Publicar fixes para todas las versiones soportadas a la vez** (si no, el primer fix enseña a atacar la otra rama).
  3. **Acortar el ciclo de release** de seguridad (Mozilla pasó sus *dot releases* de **mensuales a ~semanales**).
  4. **Facilitar y acelerar** la actualización a los usuarios.
- Parchear rápido **no basta**: lo duradero es **atacar la oferta de bugs** (migrar componentes críticos a lenguajes **memory-safe como Rust**, mitigaciones que eliminan clases enteras de exploits) → sección "Endurecer".
- **Avisar a los usuarios:** publicar un **security advisory** (qué es, versiones afectadas, versión que lo corrige, qué hacer) y, si corresponde, un **CVE** para que las herramientas alerten.
- Redactar advisories puede ser cuello de botella → usar IA para borradores de release notes, advisories y CVE, **con revisión humana** (Chrome automatiza release notes y descripciones CVE).
- Los consumidores también deben **aceptar actualizaciones rápido**: procesos para probar y proponer/aplicar automáticamente; solo manual no alcanza. Humanos al mando, apoyados por automatización.
- **Cooldowns de dependencias** (esperar unos días antes de adoptar un release para detectar uno malicioso) normalmente aplican a actualizaciones **no de seguridad**: por defecto, el cooldown de **Dependabot** y el `minimumReleaseAge` de **Renovate** **no retrasan** las de seguridad.

### Quiz (publicar)
**5.11** — En una era de descubrimiento de vulnerabilidades acelerado por IA, las organizaciones que dependen **solo** de pruebas y actualizaciones manuales:
- a) Podrán seguir el ritmo sin problemas, porque la IA acelera sobre todo el descubrimiento, no los fixes.
- b) Solo se quedarán atrás si usan lenguajes sin seguridad de memoria como C o C++.
- c) No podrán seguir el ritmo, así que hacen falta procesos automatizados para probar y aceptar actualizaciones.
- d) Solo se quedarán atrás en los plazos de reporte de la CRA, no en la adopción normal de parches.

<details><summary>Respuesta</summary>c)</details>

## 5.11 Aplicación repetida
- Aplicar la IA **repetidamente**: es **no determinista** (repetir con la misma entrada puede revelar fallas nuevas, sobre todo en las **primeras iteraciones**) y **mejora con el tiempo** (nuevas capacidades → nuevos problemas).
- Volver a ejecutar, sobre todo con **sistemas mejorados**, para encontrar lo que se escapó antes.
- Al encontrar fallas, **buscar patrones similares** en otras partes y confirmar que el problema se corrigió **de forma sistemática**.
- **Buena noticia:** el hardening y las correcciones acaban eliminando las vulnerabilidades "fáciles". **El software es finito, y los defectos también.**
- Cuanto más le cuesta al desarrollador encontrar vulnerabilidades, **más le cuesta también al atacante**.
- El software cambia: los **controles deterministas** (incluidos los creados a partir de hallazgos) corren en **cada cambio**, y una **IA analiza cada PR/MR** antes de aceptarlo.

**5.12** — ¿Por qué se recomienda volver a ejecutar repetidamente la IA sobre el mismo código en vez de dar por suficiente una sola pasada?
- a) Porque la IA es en general no determinista y sigue mejorando, así que ejecuciones posteriores (o modelos mejorados) pueden revelar fallas que antes se escaparon.
- b) Porque la mayoría de las vulnerabilidades solo se detectan tras al menos un ciclo de release completo en producción.
- c) Porque las licencias de la mayoría de herramientas de IA exigen un mínimo de escaneos por periodo de facturación.
- d) Porque un solo escaneo no puede usarse legalmente como prueba de diligencia debida bajo la CRA.

<details><summary>Respuesta</summary>a)</details>

## Quiz final del capítulo 5
**5.1** — En un caso de estudio de 2026, diez revisores IA aprobaron por unanimidad una vulnerabilidad que no existía. ¿Qué lección se saca?
- a) Usar más revisores IA, porque diez no bastaron para un consenso confiable.
- b) Usar solo el modelo más fuerte, porque los débiles se ponen de acuerdo con facilidad.
- c) Exigir confirmación empírica, porque el acuerdo entre IA no es necesariamente prueba de una vulnerabilidad.
- d) Dejar de usar revisores IA, porque la revisión multiagente siempre da resultados falsos.

<details><summary>Respuesta</summary>c)</details>

**5.2** — ¿Cómo debe configurarse un agente verificador para validar un hallazgo?
- a) Que el agente de descubrimiento revise su propio hallazgo, porque es quien más sabe de él.
- b) Decirle al verificador que confirme el hallazgo, porque la mayoría de los hallazgos de IA son reales.
- c) Reutilizar el contenedor y el historial del agente de descubrimiento para no perder contexto.
- d) Hacerlo independiente del agente de descubrimiento y que intente refutar el hallazgo.

<details><summary>Respuesta</summary>d)</details>

**5.3** — Al pedirle a una IA que cree un fix, ¿qué información debes darle?
- a) Solo información verificada, como la entrada reproductora que confirmó la validación.
- b) Todas las suposiciones del descubridor sobre la causa, porque más contexto siempre ayuda.
- c) El fix propuesto por el descubridor, para que la IA no tenga que razonar.
- d) Lo mínimo posible, para que no la influya ningún dato del bug.

<details><summary>Respuesta</summary>a)</details>

**5.4** — ¿Por qué publicar un fix de seguridad para todas las versiones soportadas al mismo tiempo?
- a) Los gestores de paquetes no pueden instalar fixes publicados solo para algunas versiones.
- b) Un fix en una versión da información sobre cómo atacar las demás.
- c) La CRA prohíbe publicarlos por separado.
- d) Publicarlos juntos permite no escribir el aviso de seguridad.

<details><summary>Respuesta</summary>b)</details>

**5.5** — Tras corregir una vulnerabilidad, ¿qué se recomienda para que no vuelva?
- a) Repetir el mismo análisis con IA en cada cambio, porque lo volverá a atrapar.
- b) Pedir a los desarrolladores que lo recuerden en futuras revisiones.
- c) Convertirlo en controles deterministas, como un test de regresión o una regla de análisis.
- d) Agregar un comentario junto al fix advirtiendo a futuros agentes de IA que no lo deshagan.

<details><summary>Respuesta</summary>c)</details>

**5.6** — ¿Cómo tratar en el triage los defectos que parecen inexplotables?
- a) Cerrarlos como inválidos, porque solo vale la pena corregir los explotables.
- b) Dejarlos, porque cambiar código siempre arriesga nuevas vulnerabilidades.
- c) Anunciarlos públicamente de inmediato, porque no suponen riesgo.
- d) Priorizar primero las vulnerabilidades conocidas, pero corregir los demás según lo permitan los recursos.

<details><summary>Respuesta</summary>d)</details>
