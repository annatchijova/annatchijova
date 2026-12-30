# Anna Tchijova

[English](README.md) · **Español** · [Русский](README.ru.md) · [LinkedIn](https://www.linkedin.com/in/anna-tchijova/)

Hola, soy Anna Tchijova. Nací en Rusia y vivo en Argentina. Soy fanática de la F1 —específicamente de McLaren y de Alain Prost—, sensocentrista y practico el altruismo eficaz. ¡Y ahora construyo sistemas! La gran mayoría con licencia Apache 2.0 o MIT.

Una de mis pasiones siempre fue la investigación; otra, la gastronomía de autor, donde me desarrollé profesionalmente. La cocina me enseñó a trabajar con *seguridad primero*: disminuir errores, mantener trazabilidad, reducir riesgos, atender muchos procesos a la vez y optimizar el tiempo. Llegan diez comandas y necesitás un equipo coordinado haciendo bien las cosas, porque todo depende de todo y un pequeño error puede terminar en un plato mal hecho o en una intoxicación.

Toda la vida leí mucho, muchísimo, y siempre tuve buenas ideas, pero no era programadora. Eso cambió con los LLM: te ayudan con la sintaxis, pero no reemplazan el criterio humano. Son como buenos colegas que también pueden equivocarse. Mi primer trabajo lo hice con siete LLM distintos desde la web, poniéndolos a debatir por turnos —debates infinitos— para entender sus alineamientos y sesgos. Después descubrí las CLI y pasé a trabajar de forma híbrida: múltiples terminales y agentes, más algunos que seguían en la web.

No quiero un equipo que me diga que todo está bien, y eso se ve en mis 95 skills, creadas con la metodología que aprendí en años de Ciencias Sociales, investigación, lógica, filosofía, semiótica y epistemología. No necesito resultados rápidos, inmediatos, descartables ni inseguros. Prefiero una metodología que me permita construir de forma coherente, por capas, sin dejar bugs sueltos "para después".

Además de investigar temas de derechos humanos y derechos no humanos, soy investigadora independiente en seguridad e inteligencia artificial: investigación de vulnerabilidades, DFIR, sistemas agénticos, OSINT/HUMINT y arquitecturas de seguridad verificables.

Hice muchos jailbreaks epistemológicos a LLM con un único objetivo: que lo que construyo sea seguro. No los publiqué —ni los prompts ni, menos todavía, las respuestas—; es parte de mi ética. No tengo un "ego hacker" que proteger. Encontrar bugs en mis propios sistemas es una oportunidad: a las matemáticas no les importa el ego.

**Me encantaría que le hagan red team a mis sistemas, y doy mi consentimiento explícito para hacerlo.**

Tengo más de 15 años de experiencia en investigación multidisciplinaria, perfilamiento y conducta: prestar atención a qué se dice, cómo, cuándo, dónde, por qué y para qué. Estudio el comportamiento humano desde los 8 años, el de los LLM desde 2023, y reporto vulnerabilidades de seguridad desde 2025. Desde la niñez me interesan la investigación forense, la criptografía, la física, la inteligencia y la contrainteligencia, OSINT, HUMINT y SIGINT.

---

## Método

Mi método se basa en el método científico y la abducción peirceana: formulo explicaciones rivales para una observación, deduzco qué debería ocurrir si cada una fuera cierta y pongo a prueba esas predicciones con la intención de refutarlas. En investigación de seguridad, las hipótesis que fallan también son evidencia.

Conservo resultados negativos, documento las limitaciones conocidas y diseño pruebas sobre invariantes falsables, no demostraciones que solo confirman lo esperado. La reproducibilidad y la revisión adversarial son parte del resultado de investigación, no una tarea de limpieza posterior.

Por eso —jaja— cada repositorio mío tiene un `/docs` que puede llegar a tener decenas o cientos de documentos: ahí explico rondas de red team, por qué construyo lo que construyo, qué hice y qué falló, por qué tomé una decisión y no otra.

---

## Líneas de investigación

**Investigación de vulnerabilidades.** Investigo fallas en límites de confianza y autoridad: discrepancias de representación, confused deputy, SSRF, divergencias entre validación y acción, y fallas de composición. Mi trabajo incluye PoC ejecutables, análisis de variantes, divulgación coordinada y correcciones de seguridad integradas upstream. Cada auditoría termina en un reporte profesional que distingue lo auditado de lo no auditado, y los hallazgos confirmados de los falseados y los posibles.

**DFIR y sistemas deterministas.** Construyo sistemas forenses donde evidencia, inferencia y narración permanecen separadas, las decisiones son reproducibles y los modelos probabilísticos no adquieren autoridad sobre las conclusiones de manera silenciosa. En muchos casos me baso en el estándar Daubert.

**IA, agentes e ingeniería.** Investigo el comportamiento de modelos, el uso de herramientas, la autoridad de agentes, memoria y procedencia, evaluación adversarial, manipulación y autonomía acotada, especialmente cuando las decisiones automatizadas afectan a personas. En ingeniería trabajo con orquestación multiagente, diseño de harnesses, evaluación, pruebas y disciplina de ingeniería. Me siento cómoda orquestando y coordinando agentes, y construyendo harnesses.

**OSINT/HUMINT.** Mi formación en Ciencias Sociales y mi investigación en derechos humanos informan una práctica OSINT/HUMINT centrada en evaluar fuentes, contrastar hipótesis, corroborar, seguir contradicciones y procedencia, y explicitar la incertidumbre. Mi interés por la investigación forense, la inteligencia y la contrainteligencia empezó en la niñez y forma parte de la misma trayectoria.

---

## Proyectos destacados

### [VIGÍA](https://github.com/annatchijova/vigia-intent-analysis)

Formaliza el análisis de intención forense como un sistema determinista ejecutable. Combina razonamiento abductivo, análisis entre artefactos, incertidumbre y abstención explícitas, aritmética exacta para las decisiones, paquetes de evidencia sellados y autoauditoría adversarial. Amplía los Indicadores de Compromiso (IoC) con Indicadores de Intención (IoI) para analizar fracturas lógicas, contextuales y conductuales que pueden distinguir error, anomalía, acción deliberada, ocultamiento y manipulación. Los LLM pueden investigar o narrar; no controlan el veredicto.

### [KRAKADYL](https://github.com/annatchijova/krakadyl)

Un agente de investigación activa que mantiene intactas la evidencia, la autoridad y la continuidad de un caso bajo presión de tiempo. La IA propone, y un motor determinista decide y sella cada veredicto antes de llamar a ningún modelo — recibos SHA-256, sin coma flotante en la ruta de decisión, y un verificador independiente de biblioteca estándar. Lo reportado no está verificado: separa el trabajo asignado, el reportado como hecho y el verificado de forma independiente, y nunca amplía un mandato en silencio. Construido con Muse Spark y SAM 3.1 de Meta para el Meta Global AI Developer project-sprint; showcase en vivo en [krakadyl-live.vercel.app](https://krakadyl-live.vercel.app).

### [ANNACONDA](https://github.com/annatchijova/annaconda)

Extiende la investigación forense a la adquisición en endpoints y flotas: recolección de evidencia acotada mediante Velociraptor y telemetría, ventanas de evidencia normalizadas, manifiestos y cadena de custodia. El sistema en vivo usa una flota de agentes Google ADK: los agentes investigan y delegan, mientras código determinista sella y adjudica la ventana antes de que un modelo la narre.

### [VELO](https://github.com/annatchijova/velo)

Atestación forense con conocimiento cero (ZK) sobre Midnight: el veredicto se ve, la evidencia permanece privada. Un motor determinista analiza evidencia local con aritmética racional exacta, gates de corroboración y cadena de custodia, más un paso obligatorio de Devil's Advocate antes de permitir un veredicto MALICE. Un circuito Compact prueba restricciones definidas sin revelar el caso. El flujo completo va del análisis local al bundle sellado, la prueba ZK, la atestación on-chain y la verificación independiente.

### [STYLOMETRY-CI](https://github.com/annatchijova/stylometry)

Gate de identidad forense para pipelines de GitLab. Siete núcleos forenses independientes comparan un commit con la línea de base conductual y estilística de la persona o el LLM que figura como autor —patrones de comportamiento, entropía, semiótica, cambios léxicos y de registro, cronobiología, atomicidad del commit y huellas sintácticas— y producen resultados deterministas PASS / WARN / REQUIRE_REVIEW / BLOCK con aritmética racional exacta.

### [JANUS](https://github.com/annatchijova/janus)

Simulador adversarial de ingeniería social que mide cómo una persona maneja decisiones bajo incertidumbre contextual, en vez de puntuar si "cayó" en un intento de phishing. Diseña explícitamente para perfiles cognitivos neurodivergentes —interpretación literal, carga de función ejecutiva, ceguera a la ausencia— y los trata como patrones que los atacantes explotan, no como déficits del usuario a penalizar. La observabilidad conductual y el informe forense determinista son parte de la simulación misma, y el producto es el informe organizacional, no un ranking individual. No es entrenamiento de clics ni un evaluador binario de aprobado y desaprobado.

### [PHOTO CUSTODIAN](https://github.com/annatchijova/photo-custodian)

Ayuda a personas afectadas por violencia de género o digital a organizar una colección privada de evidencia potencial sin tener que reabrir una y otra vez material angustiante. Inventaría los archivos en solo lectura, extrae texto buscable con herramientas locales y permite ubicar referencias sin mostrar los medios ni los fragmentos por defecto. La persona controla qué se escanea, qué modelo —si alguno— recibe contenido y qué se comparte: Ollama local es opcional y OpenAI es una activación explícita. La salida del modelo es una pista no verificada, nunca un hecho probado ni una conclusión legal, y la entrega preparada para un abogado es un índice de revisión privada que declara sus propios huecos de cobertura en vez de presentarse como un informe completo.

### [PHYLO-Google](https://github.com/annatchijova/phylo-google) · código privado, disponible a pedido

La línea de PHYLO para la plataforma de Google. En este sistema evolutivo de optimización de código, el modelo propone mutaciones, sandboxes aislados (Pyodide/WASM y V8) ejecutan los candidatos, y pruebas y benchmarks seleccionan los cambios. Un Evolution Bundle firmado, verificable offline, registra la línea de base, las mutaciones, el candidato ganador y las mediciones.

### Criptografía aplicada: CONTINUUM · PROOF · VELO

Una línea de investigación sobre cómo los mecanismos criptográficos pueden hacer que decisiones, evidencia y estados sensibles sean verificables de forma independiente, sin exponer más información de la necesaria.

- [**CONTINUUM**](https://github.com/annatchijova/continuum) es un archivo de vida cifrado, local y recuperable: AES-256-GCM, cadenas de auditoría SHA-256, clasificación y recuperación deterministas, políticas de acceso y Shamir Secret Sharing para recuperación por umbral. La narración opcional con IA recibe solo evidencia ya seleccionada y no puede alterar el ranking, el acceso, la integridad ni las decisiones de liberación.
- [**PROOF**](https://github.com/annatchijova/proof) verifica reclamos de pago contra el ledger de Stellar, en lugar de confiar en capturas de pantalla o datos declarados por quien paga. Reconstruye los hechos de la transacción, comprueba cada afirmación por separado, distingue VERIFIED / NOT VERIFIED / INSUFFICIENT EVIDENCE y sella el paquete con serialización canónica y SHA-256. Su verificador independiente detecta alteraciones posteriores; se ejercitó end-to-end en Stellar Testnet.

En conjunto exploran la verificabilidad sin divulgación innecesaria: custodia local cifrada, verificación de hechos en un ledger público y atestación forense con privacidad.

---

## Catálogo

Los repositorios están agrupados por área. Los repositorios públicos se pueden abrir directamente. Los repositorios privados se pueden abrir a pedido escribiendo a [anna.tchijova@gmail.com](mailto:anna.tchijova@gmail.com); indicá qué repositorio querés consultar. Los marcados como *archivado* se conservan como referencia y no tienen desarrollo activo.

### Memoria, procedencia e historial de agentes

Son líneas de investigación activas, no resultados establecidos: los mecanismos de
esta sección —recuperación adaptativa, consolidación, trazado de contaminación— están
sujetos a investigación científica, y sus benchmarks publicados son afirmaciones
abiertas a refutación.

- [**mneme**](https://github.com/annatchijova/mneme) — Trata las memorias de agentes como evidencia forense: separa custodia de autoridad, sigue la contaminación hasta decisiones posteriores, reconstruye impacto y exporta bundles verificables offline.
- [**mneme_memory_mcp**](https://github.com/annatchijova/mneme_memory_mcp) — *Privado.* Integración MCP que conecta la memoria de Mneme con flujos de agentes compatibles.
- [**engram**](https://github.com/annatchijova/engram) — Superficie XR para inspeccionar procedencia, custodia y grants de autoridad de la memoria MNEME, recorridos causales, contrafactuales y exportaciones verificables de forma independiente.
- [**raven-memory**](https://github.com/annatchijova/raven-memory) — Reemplaza la recuperación top-k plana por un campo de memoria adaptativo con refuerzo, olvido, contradicciones, resonancia, inhibición y consolidación. En su benchmark publicado obtiene recall@5 de 0,69 frente a 0,57–0,59 de top-k simple.
- [**remember-the-seasons**](https://github.com/annatchijova/remember-the-seasons) — Registra qué memorias se ofrecieron, usaron y reforzaron; sella comprobantes reproducibles y reconstruye estados pasados a partir del historial.
- [**cronos**](https://github.com/annatchijova/cronos) — Registrador black-box para agentes: captura en el momento memorias recuperadas, herramientas llamadas, hipótesis consideradas o descartadas, evidencia y decisiones, y sella la traza en una cadena SHA-256.
- [**stigmergy**](https://github.com/annatchijova/stigmergy) — Memoria multiagente descentralizada: coordinación mediante estado en CockroachDB, hash chains por nodo y un ledger Merkle encadenado, sin orquestador central ni LLM en la ruta de decisión.

### Criptografía y registros verificables

- [**digital-legacy**](https://github.com/annatchijova/digital-legacy) — *Privado.* Antecesor de CONTINUUM: archivos personales cifrados, legado digital y acceso gobernado a los registros.
- [**audit-chain**](https://github.com/annatchijova/audit-chain) — Registros append-only en C, Java y Rust comparados, con cadenas SHA-256 para detectar modificación, inserción, borrado o reordenamiento.
- [**fracture-comercial**](https://github.com/annatchijova/fracture-comercial) — *Privado.* Fork comercial de FRACTURE con licencia propietaria separada; el motor OSS sigue siendo Apache 2.0.
- [**fracture-frontend**](https://github.com/annatchijova/fracture-frontend) — *Privado.* Reconocimiento de frontend e investigación de diseño para FRACTURE, basada en mediciones contra el motor en vivo.
- [**durin**](https://github.com/annatchijova/durin) — Operaciones de pagos a proveedores: procesamiento de facturas, detección de duplicados, resolución de anomalías, aplicación de políticas, lotes de pago e informes operativos.
- [**vertice**](https://github.com/annatchijova/vertice) — Tesorería inteligente para ARGt y BRAt sobre Arbitrum, con revisión de facturas, detección de anomalías, preparación de lotes de pago y evidencia on-chain verificable de forma independiente.
- [**the-black-ledger**](https://github.com/annatchijova/the-black-ledger) — Libro de gastos compartidos auditable: unidades enteras mínimas, conversión de moneda racional con redondeo half-even, un registro de eventos encadenado por hash y serialización canónica; los saldos se derivan solo de eventos validados, y las señales narrativas observan sin modificarlos.
- [**veridra**](https://github.com/annatchijova/veridra) — Verificador de afirmaciones de pago en Monad: contrasta transacciones con evidencia de la cadena y registra adjudicaciones deterministas.
- [**muster**](https://github.com/annatchijova/muster) — Mercado on-chain con colateral para reservar capacidad de respuesta a incidentes, transferir reservas no utilizadas y hacer cumplir plazos y resolución de disputas.
- [**rift**](https://github.com/annatchijova/rift) — Capa de estado on-chain para activos del mundo real tokenizados en Cardano: los protocolos financieros chequean si un activo está `ACTIVE` antes de actuar, y el validador bloquea la operación tras una determinación autorizada confirmada.
- [**zk-criptografia**](https://github.com/annatchijova/zk-criptografia) — Investigación en español sobre los fundamentos criptográficos, matemáticos, legales y de identidad experta de la atestación forense de conocimiento cero.
- [**kryptos-k4**](https://github.com/annatchijova/kryptos-k4) — *Privado.* Criptoanálisis independiente de Kryptos K4 junto a Aleksei Voronoi: experimentos reproducibles sobre métodos de cifrado y claves candidatas, más un registro de contra qué se probó cada afirmación de método y qué quedó descartado.
- [**MORROW**](https://github.com/annatchijova/MORROW) — *Privado.* Protocolo de compromiso y revelación para preguntas cuya respuesta llega después: se publica la pregunta y un compromiso criptográfico a una predicción oculta, se registran las respuestas y recién entonces se prueba que la predicción no fue reescrita una vez conocido el resultado.
- [**PALINODE**](https://github.com/annatchijova/PALINODE) — *Privado.* Un lenguaje reversible, mínimo y orientado a líneas: cada cambio sobre una frase recordada se escribe en una traza determinista encadenada por hash, con los datos inversos suficientes para reconstruir el texto anterior exactamente. Su afirmación — un borrado puede ser real sin fingir que lo borrado nunca existió.
- [**velo**](https://github.com/annatchijova/velo) — Atestación forense de conocimiento cero en Midnight: el veredicto es público y la evidencia queda privada, con compuertas de corroboración y un paso de Abogado del Diablo impuestos como restricciones del circuito. *Destacado arriba.*
- [**continuum**](https://github.com/annatchijova/continuum) — Archivo de vida cifrado, local y recuperable: AES-256-GCM, cadenas de auditoría SHA-256, políticas de acceso y Shamir Secret Sharing para recuperación por umbral. *Destacado arriba.*
- [**proof**](https://github.com/annatchijova/proof) — Verifica afirmaciones de pago contra el ledger de Stellar en vez de confiar en capturas, y sella el paquete con serialización canónica y SHA-256. *Destacado arriba.*

### Ciberseguridad, forense y DFIR

- [**vigia**](https://github.com/annatchijova/vigia) — Centro del proyecto VIGÍA y materiales complementarios.
- [**fracture**](https://github.com/annatchijova/fracture) — Motor de intencionalidad DFIR para SIFT que sella los veredictos antes de que cualquier LLM vea la evidencia y detecta artefactos fabricados y falsos positivos.
- [**vigia-intent-analysis-docs**](https://github.com/annatchijova/vigia-intent-analysis-docs) — Archivo en español de la documentación académica de VIGÍA, actualmente mantenido como material histórico.
- [**zaynor**](https://github.com/annatchijova/zaynor) — Plataforma DFIR local asistida por IA: normaliza y congela la evidencia antes del análisis determinista de VIGÍA; después permite explicar hallazgos sellados o ampliar la investigación con consultas de solo lectura por CLI, web, API y MCP.
- [**vigia-cases**](https://github.com/annatchijova/vigia-cases) — Benchmark DFIR reproducible: material de casos y ground truth separados, mapeo MITRE ATT&CK, manifests SHA-256 y guía de scoring.
- [**dynamic-incident-response-es**](https://github.com/annatchijova/dynamic-incident-response-es) — Guía de estudio técnica en español de *Dynamic Incident Response: A Framework for Security Teams*, de Joshua Wright, con Ryan Chapman, Megan Roddie-Fonseca y Dean Parsons. No es una traducción del libro: es una síntesis técnica propia, capítulo por capítulo, escrita en español; cada archivo atribuye la fuente exacta que resume.
- [**pancito-red-team**](https://github.com/annatchijova/pancito-red-team) — Cada validación adversarial acotada vincula un cambio observable en el objetivo con una falla de control y con la telemetría defensiva que lo registra.
- [**testdev-picanthon**](https://github.com/annatchijova/testdev-picanthon) — *Privado.* VERDANT, una tienda de plantas raras sobre Bagisto (catálogo, búsqueda, carrito, checkout, pedidos, cupones, reseñas, panel de administración). Hice el backend y la metodología de seguridad Red Team / Purple Team; fork de [0xnotwired/testdev-picanthon](https://github.com/0xnotwired/testdev-picanthon).
- [**verdant-anna**](https://github.com/annatchijova/verdant-anna) — *Privado.* Mi propio trabajo sobre VERDANT, separado del fork compartido: los cambios de backend más la metodología Red Team / Purple Team, incluida una contra-auditoría de un informe de vulnerabilidades de terceros que registra el SHA-256 del artefacto y separa los hallazgos confirmados de los refutados y los posibles.
- [**moira**](https://github.com/annatchijova/moira) — Encuentra con aritmética racional exacta el corte causal mínimo de un historial determinista: qué transiciones se pueden quitar para cambiar el resultado.
- [**siberian**](https://github.com/annatchijova/siberian) — Modela el silencio investigativo como cobertura: qué evidencia debería haber producido un alcance de recolección, qué falta, qué es incierto y qué quedó fuera de alcance.
- [**avalanche-hackatwin-lab**](https://github.com/annatchijova/avalanche-hackatwin-lab) — *Privado.* Laboratorio de project-sprint y espacio de investigación.
- [**annacondaa**](https://github.com/annatchijova/annacondaa) — *Privado.* Línea complementaria de ANNACONDA para análisis de casos y flujos de investigación centrados en evidencia.
- [**hackers-argentina**](https://github.com/annatchijova/hackers-argentina) — *Privado.* Recursos curados de ciberseguridad argentina.

### Herramientas para desarrollo

- [**crucible**](https://github.com/annatchijova/crucible) — Compila skills de agentes (`SKILL.md`) como contratos trazables, analiza su composición y prueba los controles mediante mutaciones y replay conductual.
- [**cuartel**](https://github.com/annatchijova/cuartel) — *Privado.* Registro MCP para una flota de herramientas forenses, con renderers para Claude Code, Codex y OpenCode.
- [**funes-the-memorious**](https://github.com/annatchijova/funes-the-memorious) — Procedencia verificable de builds, evidencia de pruebas y detección de alteraciones para QNX 8.0.
- [**necromancer-archaeology**](https://github.com/annatchijova/necromancer-archaeology) — *Privado.* Espacio de investigación complementario para reconstruir proyectos de software abandonados.
- [**koine**](https://github.com/annatchijova/koine) — Gate de integridad para documentación multilingüe: sigue bloques fuente y traducciones por hash, y hace fallar CI ante contenido desactualizado, alterado o sin fuente.
- [**necromancer**](https://github.com/annatchijova/necromancer) — Arqueología de software para proyectos abandonados: reconstruye qué pasó, verifica qué sigue siendo cierto y recupera lo que se puede salvar.
- [**to-build-a-fire**](https://github.com/annatchijova/to-build-a-fire) — Captura una instantánea de solo lectura del merge request, comprueba invariantes acotados de autorización y presenta la evidencia pendiente para revisión humana.
- [**stylometry-ci**](https://github.com/annatchijova/stylometry-ci) — *Privado.* Herramientas de integración continua para el proyecto Stylometry.
- [**phylo**](https://github.com/annatchijova/phylo) — *Privado.* Optimización evolutiva de código: un LLM propone mutaciones, candidatos aislados corren pruebas y benchmarks, y un bundle firmado vuelve reproducible el cambio ganador.
- [**the-ugly-sweater-lab**](https://github.com/annatchijova/the-ugly-sweater-lab) — *Privado.* Espacio experimental de investigación y project-sprint.
- [**triad**](https://github.com/annatchijova/triad) — *Privado.* El bucle abductivo de Peirce impuesto como sistema de tipos en vez de descrito en prosa: `induct()` falla si la hipótesis no lleva una predicción, así que una explicación sin consecuencia verificable directamente no se puede ejecutar. Escrito de forma autónoma por Claude.
- [**orbit-guardian**](https://github.com/annatchijova/orbit-guardian) — Análisis de intención en merge requests: núcleos forenses independientes examinan payloads ofuscados, manipulación e ingeniería social, y exigen corroboración antes de presentar el resultado sellado a quienes revisan.
- [**forge**](https://github.com/annatchijova/forge) — *Privado.* Runtime local, de solo lectura, para auditorías reproducibles de repositorios: analizadores especializados con contratos explícitos, evidencia e hipótesis descartadas conservadas y hallazgos sellados para CLI, Python y MCP.
- [**forge-improved**](https://github.com/annatchijova/forge-improved) — Línea multilenguaje de Forge, con auditoría multiagente y abstención explícita cuando el alcance no permite sostener una conclusión.
- [**forge-results**](https://github.com/annatchijova/forge-results) — *Privado.* Manifests, benchmarks e informes por ejecución, separados del runtime para mantener atribución y reproducibilidad.
- [**logs**](https://github.com/annatchijova/logs) — *Privado.* Trazas operativas y artefactos relacionados.

### IA adversarial, manipulación y decisiones de alto impacto

- [**mutante**](https://github.com/annatchijova/mutante) — Evaluación adversarial de LLM por mutación de prompts: probes repetidos, scoring determinista, trazas selladas y observabilidad por familia de ataque.
- [**mutante_**](https://github.com/annatchijova/mutante_) — *Privado.* Línea complementaria de investigación de Mutante.
- [**argos**](https://github.com/annatchijova/argos) — *Privado.* Analiza textos desde 11 marcos filosóficos y lingüísticos, con evidencia por marco y señales reproducibles basadas en reglas; la lectura semántica de Gemini queda en una capa separada.
- [**wolf-and-cronos**](https://github.com/annatchijova/wolf-and-cronos) — Análisis de ingeniería social desde seis marcos con gate de corroboración y trazas CRONOS de hipótesis, evidencia, alternativas descartadas y decisiones.
- [**corvus**](https://github.com/annatchijova/corvus) — Aplica seis marcos teóricos y baselines personales a conversaciones de Slack, y exige corroboración antes de escalar.
- [**gambit**](https://github.com/annatchijova/gambit) — Copiloto de negociación que expone señales de presión con lentes deterministas y una lectura semántica separada; el modo WATCH puede clasificar y preparar borradores, pero la decisión de enviar sigue siendo de la persona.
- [**discordia**](https://github.com/annatchijova/discordia) — Experimento reproducible de autonomía acotada: tres módulos de convicción razonan sobre un mismo micromundo, y las contradicciones activan coerción mecánica y un registro persistente de incompatibilidades.
- [**ariadne**](https://github.com/annatchijova/ariadne) — Gobierna decisiones de ML de alto riesgo: las señales GraphSAGE para AML deben corroborarse con reglas deterministas, y las decisiones se sellan y se vinculan al linaje de modelo y datos en DataHub.
- [**fintech**](https://github.com/annatchijova/fintech) — *Privado.* Triage determinista de alertas AML que las ordena por riesgo y pérdida esperada, en vez de heredar la severidad que asignó un scanner.
- [**membrete**](https://github.com/annatchijova/membrete) — *Privado.* Benchmark reproducible de sesgo de autoridad en auditorías de documentos por LLM: presenta la misma evidencia sintética con encuadre de autoridad alta, neutra y baja, y mide si las conclusiones cambian cuando lo único que cambia es el autor aparente.
- [**Trust-Fracture**](https://github.com/annatchijova/Trust-Fracture) — Herramienta de investigación basada en grafos para violaciones de límites de confianza en sistemas de agentes de IA; actualmente en construcción.

### Investigación y documentación

- [**investigaciones**](https://github.com/annatchijova/investigaciones) — Archivo personal de informes de investigación escritos con asistencia de IA a partir de preguntas, prompts y decisiones editoriales de Anna Tchijova.
- [**skills-comunicacion**](https://github.com/annatchijova/skills-comunicacion) — *Privado.* Skills de comunicación e investigación, separadas de la colección pública de skills de ingeniería.
- [**habilidades**](https://github.com/annatchijova/habilidades) — *Privado.* Traducción al español del contenido metodológico de mis 95 skills, excluyendo deliberadamente la carpeta `red-team/` y el frontmatter de triggers de cada skill — solo la metodología, para profundizar.
- [**reward-hacking-social**](https://github.com/annatchijova/reward-hacking-social) — Corpus de investigación sobre el reward hacking como fenómeno sociotécnico desde las Ciencias Sociales: sistemas de referencia, la economía del esfuerzo y los límites de observación en agentes LLM — preguntando si medimos cuánto reward hacking ocurre o cuánto somos capaces de reconocer.

### Personas, coordinación y beneficio social

- [**compass**](https://github.com/annatchijova/compass) — Exploración vocacional abductiva: mantiene hipótesis rivales, propone experimentos en el mundo real y solo actualiza sus índices sellados con evidencia validada por la persona. No es un veredicto de personalidad.
- [**impetu**](https://github.com/annatchijova/impetu) — Agente proactivo para personas autistas y con TDAH: acuerda un próximo paso según la energía disponible, usa Gmail y Calendar, mantiene memoria y vuelve con seguimientos programados.
- [**sin-miedo**](https://github.com/annatchijova/sin-miedo) — *Privado.* Un espacio seguro y de baja carga cognitiva para practicar trámites digitales antes de enfrentarlos de verdad, acompañado por IA — para personas que se bloquean ante una tarea digital por carga cognitiva o funciones ejecutivas, no por falta de conocimiento.
- [**lifeline**](https://github.com/annatchijova/lifeline) — Coordinación humanitaria: valida restricciones y procedencia de pedidos, recursos, rutas y refugios, genera propuestas de despacho inspeccionables y registra aprobaciones humanas.
- [**puente**](https://github.com/annatchijova/puente) — Registro clínico hospitalario compartido con traducción bidireccional entre pacientes y profesionales, explicaciones ancladas en fuentes, evidencia trazable y notas revisadas por humanos.
- [**aporia**](https://github.com/annatchijova/aporia) — Convierte preferencias, disponibilidad, presupuestos y restricciones de un grupo en un plan compartido viable; si no hay ninguno, identifica los cambios mínimos que lo harían posible.
- [**hivemind_tidal**](https://github.com/annatchijova/hivemind_tidal) — *Privado.* Monitoreo de lecturas hidrológicas que detecta contradicciones entre sensores, con trazabilidad y alertas, aplicado a la prevención de inundaciones.
- [**mise**](https://github.com/annatchijova/mise) — App MCP determinista para despensa, vencimientos, planificación de comidas, sesiones de cocina reanudables, sustituciones y listas de compras.
- [**nexo**](https://github.com/annatchijova/nexo) — Casos de derechos digitales en Argentina: separa evidencia fuente, afirmaciones, hechos derivados, inferencias acotadas, reclamos legales y acciones posibles; prepara solicitudes, pero no las presenta.
- [**locoporcolt**](https://github.com/annatchijova/locoporcolt) — *Privado.* Marketplace regulado que conecta vendedores y compradores sin custodiar el pago ni intermediar la transferencia regulada.
- [**proyectohermana**](https://github.com/annatchijova/proyectohermana) — *Privado.* Derechos humanos y apoyo comunitario.

### Medios interactivos y accesibilidad

- [**f1-mythos**](https://github.com/annatchijova/f1-mythos) — *Privado.* Museo bilingüe y autocontenido de curiosidades de Fórmula 1, con tarjetas fact-or-myth, navegación táctil y estado de juego local.
- [**poes-cabinet**](https://github.com/annatchijova/poes-cabinet) — *Privado.* Escape room offline point-and-click: cuatro paredes navegables, inventario, puzzles de lógica y criptografía, pistas y progreso guardado.
- [**sonya**](https://github.com/annatchijova/sonya) — *Privado.* Notaría de medios generativos: audita el prompt, genera e inspecciona un asset, aplica correcciones y sella prompt, salida, corrección y veredicto.
- [**rebound**](https://github.com/annatchijova/rebound) — Concepto de navegación interior con sonar biomimético para la orientación de personas con discapacidad visual.
- [**splapground**](https://github.com/annatchijova/splapground) — *Privado.* Concepto de juego de realidad mixta sentado para Meta Quest.
- [**tres-experiencias-para-pensar**](https://github.com/annatchijova/tres-experiencias-para-pensar) — Tres piezas interactivas que plantean un problema, muestran la evidencia que tienen y dejan la conclusión a quien entra. Un solo archivo HTML cada una: sin red, sin cuenta, sin seguimiento, sin build para quien la visita.
- [**sudo-su**](https://github.com/annatchijova/sudo-su) — *Archivado.* Investigación jugable de forense Linux en diez niveles: filesystem, permisos, procesos, logs, sockets, timelines, auditd y escalada de privilegios.

### Juegos e inteligencia competitiva

- [**niven**](https://github.com/annatchijova/niven) — Plataforma de inteligencia competitiva para cuerpos técnicos de VALORANT: distingue explicaciones rivales de un patrón observado —debilidad explotable, preservación de recursos, señalización deliberada o ruido— en lugar de reportar qué pasó. Nivel 1 completo, nivel 2 en progreso.
- [**ocupado**](https://github.com/annatchijova/ocupado) — *Privado.* Simulación de horror social de BAÑO INTERACTIVE: estás en una fiesta en una casa ajena, el agua sube, no hay sopapa y alguien golpea la puerta.
- [**blattella**](https://github.com/annatchijova/blattella) — *Privado.* Sos una cucaracha que trabaja en el Instituto de Estudios Humanos, sección Zócalo: salís de noche por un departamento de Buenos Aires, juntás indicios y proponés explicaciones, y cuando te morís sigue otra.
- [**la-ultima-caja**](https://github.com/annatchijova/la-ultima-caja) — *Privado.* Checkout Mayhem: simulador en primera persona de física, gente y quilombos, con modelos, envases, voces, sonidos y música generados por código.

### Herramientas comerciales

Se venden aparte del trabajo de código abierto, así que son privadas y no llevan licencia pública.

- [**receipt**](https://github.com/annatchijova/receipt) — *Privado.* Arma expedientes de reclamos de consumo a partir de los datos del reclamo y una carpeta de evidencia: cronología fechada donde cada hecho cita la evidencia que lo respalda, índice de evidencia numerada con el SHA-256 de cada archivo, y salida determinista en PDF, HTML, Markdown y JSON. No agrega nada que no esté en el reclamo.
- [**chronicle**](https://github.com/annatchijova/chronicle) — *Privado.* Convierte mails, PDF y capturas en una cronología documental verificable donde cada evento dice qué lo respalda.
- [**clause**](https://github.com/annatchijova/clause) — *Privado.* Compara dos versiones de un contrato y marca qué cláusulas se modificaron, cuáles se eliminaron o agregaron, cuáles cambiaron de número o de lugar, y qué contradicciones aparecen.
- [**ghost-invoice**](https://github.com/annatchijova/ghost-invoice) — *Privado.* Aplica 14 reglas deterministas a facturas en CSV, JSON o PDF con texto; cada alerta dice qué regla la disparó, qué facturas involucra y de qué archivo, fila, columna o línea del PDF salió cada dato.
- [**handover**](https://github.com/annatchijova/handover) — *Privado.* Convierte un repositorio en la documentación de entrega que un freelance le pasa a su cliente, con cada dato trazado al archivo y la línea de donde sale y etiquetado por tipo de afirmación.
- [**last-commit**](https://github.com/annatchijova/last-commit) — *Privado.* Informe técnico y comercial de un proyecto abandonado antes de retomarlo: hace cuánto nadie lo toca, qué dependencias arrastra, si tiene tests, qué deuda declara, qué riesgos hay y cuántas horas llevaría ponerlo en marcha.
- [**misquote**](https://github.com/annatchijova/misquote) — *Privado.* Comprueba si las citas de un documento aparecen realmente en las fuentes, distinguiendo exacta, con detalles menores, parecida, armada con pedazos de lugares distintos o ausente, y siempre indicando archivo, página, párrafo, línea y columna.
- [**kitchen-zero**](https://github.com/annatchijova/kitchen-zero) — *Privado.* Calculadora de costos gastronómicos reales: merma por ingrediente, energía de cada equipo, mano de obra y pérdida de servicio, con sugerencia de precio para el margen buscado.
- [**before-you-charge**](https://github.com/annatchijova/before-you-charge) — *Privado.* La app —13 pruebas cortas para correr sobre tu propia app antes de cobrarla— más una biblioteca bilingüe de 95 skills, instalable para Claude, Codex o Cursor, que funciona sin internet.

### Otros

- [**pichon**](https://github.com/annatchijova/pichon) — Sistema satírico de teorías conspirativas basado en MaxSAT que muestra cómo una doctrina irrefutable descarta hechos para preservar su conclusión.
- [**perimetro-reproducible**](https://github.com/annatchijova/perimetro-reproducible) — Mapa reproducible e imprimible de un radio de exclusión judicial a partir de una dirección o coordenadas, con distancia de Haversine, un margen de incertidumbre explícito y ABSTAIN cuando el margen toca el límite. Construido porque pedirlo por escrito tardó más que construirlo.
- [**resarcimiento-reproducible**](https://github.com/annatchijova/resarcimiento-reproducible) — *Privado.* Herramienta de apoyo para preparar, junto con un abogado, un anexo estructurado de daño civil. No presenta reclamos, no califica jurídicamente nada y no determina montos indemnizatorios; separa siempre lo documentado de lo estimado, y registra el daño incluso sin constancia médica cuando no pudo obtenerse.
- [**SEREIN-ATLAS**](https://github.com/annatchijova/SEREIN-ATLAS) — *Privado.* Partes meteorológicos deterministas para lugares imaginarios: la misma semilla, versión e índice de informe producen siempre el mismo lugar, cielo, viento, precipitación, anomalía y nota de campo. Un instrumento de bolsillo para volver legible el clima ficticio, no un simulador.
- [**xenoflora**](https://github.com/annatchijova/xenoflora) — *Privado.* Guía de campo de plantas que no existen: una semilla devuelve nombre binomial, hábitat, forma de hoja, comportamiento floral, un hecho inexplicado y un bosquejo ASCII, de forma reproducible. Escrito de punta a punta por Claude Code sin intervención humana.
- [**MURMURATION**](https://github.com/annatchijova/MURMURATION) — *Privado.* Bandada sin dependencias sobre una grilla entera toroidal, ocho direcciones y nada de punto flotante: reglas locales simples producen un movimiento que parece coordinado aunque ningún pájaro conoce la forma de la bandada. Deliberadamente un juguete.
- [**anna-poesia**](https://github.com/annatchijova/anna-poesia) — *Privado.* Poemas y cuentos.
- [**FaultLab-Recovery-Witness**](https://github.com/annatchijova/FaultLab-Recovery-Witness) — Laboratorio de investigación diagnóstica automotriz asistida por IA que prueba hipótesis rivales contra síntomas e informes de escaneo mediante experimentos basados en QNX.

### Skills para agentes

- [**SKILLS**](https://github.com/annatchijova/SKILLS) — 95 skills para agentes de programación, cada una con disparadores y un método práctico, más una colección separada `red-team/` de 107 skills de evaluación de seguridad reescritas con metodología propia. Convierten investigación abductiva, epistemología, seguridad, forense e ingeniería en procedimientos reutilizables.
