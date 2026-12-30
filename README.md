# Anna Tchijova

**English** · [Español](README.es.md) · [Русский](README.ru.md) · [LinkedIn](https://www.linkedin.com/in/anna-tchijova/)

Hi, I'm Anna Tchijova. I was born in Russia and I live in Argentina. I'm a Formula 1 fan —McLaren and Alain Prost, specifically—, a sentientist, and I practice effective altruism. And now I build systems! Almost all of them under Apache 2.0 or MIT.

Research has always been one of my passions; the other is signature cuisine, where I built my professional career. The kitchen taught me to work *safety first*: reduce errors, keep traceability, lower risk, run many processes at once and make the most of every minute. Ten tickets come in and you need a coordinated team doing things right, because everything depends on everything else, and one small mistake can end in a ruined plate or in food poisoning.

I've read a lot my whole life —a lot— and I always had good ideas, but I wasn't a programmer. LLMs changed that: they help you with syntax, but they don't replace human judgment. They're like good colleagues who can also be wrong. I built my first project with seven different LLMs from the web, making them debate each other in turns —endless debates— to understand their alignments and biases. Then I discovered CLIs and moved to a hybrid way of working: multiple terminals and agents, plus some that stayed on the web.

I don't want a team that tells me everything is fine, and you can see that in my 95 skills, built with the methodology I learned over years of Social Sciences, research, logic, philosophy, semiotics and epistemology. I don't need fast, disposable or insecure results. I'd rather follow a method that lets me build coherently, layer by layer, without leaving loose bugs "for later".

Besides researching human rights and non-human rights, I'm an independent security and AI researcher: vulnerability research, DFIR, agentic systems, OSINT/HUMINT and verifiable security architectures.

I've done many epistemological jailbreaks on LLMs with a single goal: making what I build safe. I never published them —not the prompts, and even less the responses—; that's part of my ethics. I don't have a "hacker ego" to protect. Finding bugs in my own systems is an opportunity: math doesn't care about ego.

**I'd love for people to red-team my systems, and I give my explicit consent to do so.**

I have over 15 years of experience in multidisciplinary research, profiling and behavior: paying attention to what is said, how, when, where, why and what for. I've studied human behavior since I was 8, LLM behavior since 2023, and I've been reporting security vulnerabilities since 2025. Since childhood I've been drawn to forensics, cryptography, physics, intelligence and counterintelligence, OSINT, HUMINT and SIGINT.

---

## Method

My method is grounded in the scientific method and Peircean abduction: I formulate rival explanations for an observation, deduce what should happen if each one were true, and test those predictions with the intention of refuting them. In security research, failed hypotheses are evidence too.

I keep negative results, document known limitations and design tests around falsifiable invariants, not demos that only confirm what was expected. Reproducibility and adversarial review are part of the research output, not a cleanup task for later.

That's why —haha— every repo of mine has a `/docs` folder that can hold dozens or hundreds of documents: red-team rounds, why I build what I build, what I did and what failed, why I made one decision and not another.

---

## Research lines

**Vulnerability research.** I study failures at trust and authority boundaries: representation mismatches, confused deputy, SSRF, validation/action divergence and composition failures. My work includes runnable PoCs, variant analysis, coordinated disclosure and security fixes merged upstream. Every audit ends in a professional report that separates what was audited from what wasn't, and confirmed findings from falsified and possible ones.

**DFIR and deterministic systems.** I build forensic systems where evidence, inference and narration stay separate, decisions are reproducible, and probabilistic models never silently gain authority over conclusions. In many cases I rely on the Daubert standard.

**AI, agents and engineering.** I research model behavior, tool use, agent authority, memory and provenance, adversarial evaluation, manipulation and bounded autonomy, especially when automated decisions affect people. On the engineering side I work on multi-agent orchestration, harness design, evaluation, testing and engineering discipline. I'm at home orchestrating and coordinating agents, and building harnesses.

**OSINT/HUMINT.** My background in Social Sciences and human rights research shapes an OSINT/HUMINT practice focused on assessing sources, testing hypotheses against each other, corroborating, following contradictions and provenance, and making uncertainty explicit. My interest in forensics, intelligence and counterintelligence started in childhood and is part of the same research path.

---

## Featured projects

### [VIGÍA](https://github.com/annatchijova/vigia-intent-analysis)

Formalizes forensic intent analysis as an executable deterministic system. It combines abductive reasoning, cross-artifact analysis, explicit uncertainty and abstention, exact arithmetic for decisions, sealed evidence packages and adversarial self-audit. It extends Indicators of Compromise (IoC) with Indicators of Intent (IoI) to analyze logical, contextual and behavioral fractures that can tell apart error, anomaly, deliberate action, concealment and manipulation. LLMs can investigate or narrate; they don't control the verdict.

### [KRAKADYL](https://github.com/annatchijova/krakadyl)

An active-investigation agent that keeps a case's evidence, authority and continuity intact under time pressure. The AI proposes, and a deterministic engine decides and seals every verdict before any model is called — SHA-256 receipts, no float in the decision path, and an independent standard-library verifier. Reported is not verified: it separates work that was assigned, reported done and independently verified, and never silently expands a mandate. Built with Meta's Muse Spark and SAM 3.1 for the Meta Global AI Developer project-sprint; live showcase at [krakadyl-live.vercel.app](https://krakadyl-live.vercel.app).

### [ANNACONDA](https://github.com/annatchijova/annaconda)

Extends forensic investigation to endpoint and fleet acquisition: bounded evidence collection through Velociraptor and telemetry, normalized evidence windows, manifests and chain of custody. The live system runs a fleet of Google ADK agents: agents investigate and delegate, while deterministic code seals and adjudicates the window before any model narrates it.

### [VELO](https://github.com/annatchijova/velo)

Zero-knowledge (ZK) forensic attestation on Midnight: the verdict is public, the evidence stays private. A deterministic engine analyzes local evidence with exact rational arithmetic, corroboration gates and chain of custody, plus a mandatory Devil's Advocate step before a MALICE verdict is allowed. A Compact circuit proves defined constraints without revealing the case. The full flow runs from local analysis to sealed bundle, ZK proof, on-chain attestation and independent verification.

### [STYLOMETRY-CI](https://github.com/annatchijova/stylometry)

A forensic identity gate for GitLab pipelines. Seven independent forensic cores compare a commit against the behavioral and stylistic baseline of the person or LLM listed as author —behavioral patterns, entropy, semiotics, lexical and register shifts, chronobiology, commit atomicity and syntactic fingerprints— and produce deterministic PASS / WARN / REQUIRE_REVIEW / BLOCK results with exact rational arithmetic.

### [JANUS](https://github.com/annatchijova/janus)

An adversarial social engineering simulator that measures how a person handles decisions under contextual uncertainty, instead of scoring whether they "fell for" a phishing attempt. It designs explicitly for neurodivergent cognitive profiles — literal interpretation, executive-function load, absence-blindness — treating them as patterns attackers exploit, not as user deficiencies to score down. Behavioral observability and deterministic forensic reporting are part of the simulation itself, and the product is the organizational report, not an individual leaderboard. It is not phishing-click training and not a binary pass/fail evaluator.

### [PHOTO CUSTODIAN](https://github.com/annatchijova/photo-custodian)

Helps people affected by gender-based or digital violence organize a private collection of potential evidence without repeatedly reopening distressing material. It inventories files read-only, extracts searchable text with local tools, and lets the person locate references without displaying media or excerpts by default. The person controls what is scanned, which model — if any — receives content, and what is shared: a local Ollama is optional and OpenAI is an explicit opt-in. Model output is an unverified lead, never a finding of fact or a legal conclusion, and the handoff prepared for a lawyer is a private review index that states its own coverage gaps instead of claiming to be a complete report.

### [PHYLO-Google](https://github.com/annatchijova/phylo-google) · private code, available on request

The PHYLO line for Google's platform. In this evolutionary code optimization system, the model proposes mutations, isolated sandboxes (Pyodide/WASM and V8) run the candidates, and tests and benchmarks select the changes. A signed Evolution Bundle, verifiable offline, records the baseline, the mutations, the winning candidate and the measurements.

### Applied Cryptography & Verifiable Systems: CONTINUUM · PROOF · VELO

A research line on how cryptographic mechanisms can make decisions, evidence and sensitive state independently verifiable, without exposing more information than necessary.

- [**CONTINUUM**](https://github.com/annatchijova/continuum) is an encrypted, local, recoverable life archive: AES-256-GCM, SHA-256 audit chains, deterministic classification and retrieval, access policies and Shamir Secret Sharing for threshold recovery. Optional AI narration only receives already-selected evidence and cannot alter ranking, access, integrity or release decisions.
- [**PROOF**](https://github.com/annatchijova/proof) verifies payment claims against the Stellar ledger instead of trusting screenshots or data declared by the payer. It reconstructs the transaction facts, checks each claim separately, distinguishes VERIFIED / NOT VERIFIED / INSUFFICIENT EVIDENCE and seals the package with canonical serialization and SHA-256. Its independent verifier detects later tampering; it was exercised end-to-end on Stellar Testnet.

Together they explore verifiability without unnecessary disclosure: encrypted local custody, fact verification on a public ledger, and privacy-preserving forensic attestation.

---

## Catalog

Repositories grouped by area. Public repositories can be opened directly. Private repositories can be opened on request to [anna.tchijova@gmail.com](mailto:anna.tchijova@gmail.com); please write which repository you want to access. Those marked *archived* are kept for reference and are not under active development.

### Agent memory, provenance and history

These are active research lines, not settled results: the mechanisms here —
adaptive retrieval, consolidation, contamination tracing — are under scientific
investigation, and their published benchmarks are claims open to refutation.

- [**mneme**](https://github.com/annatchijova/mneme) — Treats agent memories as forensic evidence: separates custody from authority, traces contamination into later decisions, reconstructs impact and exports offline-verifiable bundles.
- [**mneme_memory_mcp**](https://github.com/annatchijova/mneme_memory_mcp) — *Private.* MCP integration connecting Mneme memory to compatible agent workflows.
- [**engram**](https://github.com/annatchijova/engram) — XR surface to inspect provenance, custody and authority grants of MNEME memory, causal paths, counterfactuals and independently verifiable exports.
- [**raven-memory**](https://github.com/annatchijova/raven-memory) — Replaces flat top-k retrieval with an adaptive memory field featuring reinforcement, forgetting, contradictions, resonance, inhibition and consolidation. On its published benchmark it reaches recall@5 of 0.69 versus 0.57–0.59 for plain top-k.
- [**remember-the-seasons**](https://github.com/annatchijova/remember-the-seasons) — Records which memories were offered, used and reinforced; seals reproducible receipts and reconstructs past states from history.
- [**cronos**](https://github.com/annatchijova/cronos) — Black-box recorder for agents: captures retrieved memories, tool calls, considered or discarded hypotheses, evidence and decisions as they happen, and seals the trace in a SHA-256 chain.
- [**stigmergy**](https://github.com/annatchijova/stigmergy) — Decentralized multi-agent memory: coordination through CockroachDB state, per-node hash chains and a chained Merkle ledger, with no central orchestrator or LLM in the decision path.

### Cryptography and verifiable records

- [**digital-legacy**](https://github.com/annatchijova/digital-legacy) — *Private.* Predecessor of CONTINUUM: encrypted personal archives, digital legacy and governed access to records.
- [**audit-chain**](https://github.com/annatchijova/audit-chain) — Append-only logs compared across C, Java and Rust, with SHA-256 chains to detect modification, insertion, deletion or reordering.
- [**fracture-comercial**](https://github.com/annatchijova/fracture-comercial) — *Private.* Commercial fork of FRACTURE under a separate proprietary license; the OSS engine stays Apache 2.0.
- [**fracture-frontend**](https://github.com/annatchijova/fracture-frontend) — *Private.* Frontend reconnaissance and design research for FRACTURE, grounded in measurements against the live engine.
- [**durin**](https://github.com/annatchijova/durin) — Supplier payment operations: invoice processing, duplicate detection, anomaly resolution, policy enforcement, payment batches and operational reporting.
- [**vertice**](https://github.com/annatchijova/vertice) — Intelligent treasury for ARGt and BRAt on Arbitrum, with invoice review, anomaly detection, payment-batch preparation and independently verifiable on-chain evidence.
- [**the-black-ledger**](https://github.com/annatchijova/the-black-ledger) — Auditable shared-expense ledger: integer minor units, rational FX with half-even rounding, a hash-chained event log and canonical serialization; balances are derived only from validated events, and narrative signals observe without changing them.
- [**veridra**](https://github.com/annatchijova/veridra) — Payment claim verifier on Monad: checks transactions against on-chain evidence and records deterministic adjudications.
- [**muster**](https://github.com/annatchijova/muster) — Collateralized on-chain market to reserve incident response capacity, transfer unused reservations, and enforce service deadlines and dispute resolution.
- [**rift**](https://github.com/annatchijova/rift) — On-chain state layer for tokenized real-world assets on Cardano: financial protocols check whether an asset is `ACTIVE` before acting, and the validator blocks the operation after an authorized determination is confirmed.
- [**zk-criptografia**](https://github.com/annatchijova/zk-criptografia) — Spanish-language research on the cryptographic, mathematical, legal and expert-identity foundations of zero-knowledge forensic attestation.
- [**kryptos-k4**](https://github.com/annatchijova/kryptos-k4) — *Private.* Independent cryptanalysis of Kryptos K4 with Aleksei Voronoi: reproducible experiments on candidate cipher methods and keys, plus a ledger recording what each method claim was tested against and what it ruled out.
- [**MORROW**](https://github.com/annatchijova/MORROW) — *Private.* Commit–reveal protocol for questions whose answers arrive later: publish a question and a cryptographic commitment to a hidden prediction, record the responses, then prove the prediction was not rewritten once the result was known.
- [**PALINODE**](https://github.com/annatchijova/PALINODE) — *Private.* A tiny line-oriented reversible language: every change to a remembered sentence is written into a deterministic hash-chained trace carrying enough inverse data to reconstruct the earlier text exactly. Its claim — a deletion can be real without pretending the deleted thing never existed.
- [**velo**](https://github.com/annatchijova/velo) — Zero-knowledge forensic attestation on Midnight: the verdict is public and the evidence stays private, with corroboration gates and a Devil's Advocate step enforced as circuit constraints. *Featured above.*
- [**continuum**](https://github.com/annatchijova/continuum) — Encrypted, local, recoverable life archive: AES-256-GCM, SHA-256 audit chains, access policies and Shamir Secret Sharing for threshold recovery. *Featured above.*
- [**proof**](https://github.com/annatchijova/proof) — Verifies payment claims against the Stellar ledger instead of trusting screenshots, sealing the package with canonical serialization and SHA-256. *Featured above.*

### Cybersecurity, forensics and DFIR

- [**vigia**](https://github.com/annatchijova/vigia) — Hub for the VIGÍA project and supporting materials.
- [**fracture**](https://github.com/annatchijova/fracture) — DFIR intentionality engine for SIFT that seals verdicts before any LLM sees the evidence and detects fabricated artifacts and false flags.
- [**vigia-intent-analysis-docs**](https://github.com/annatchijova/vigia-intent-analysis-docs) — Spanish-language archive of VIGÍA's academic documentation, currently maintained as historical material.
- [**zaynor**](https://github.com/annatchijova/zaynor) — Local AI-assisted DFIR platform: normalizes and freezes evidence before VIGÍA's deterministic analysis; then lets you explain sealed findings or extend the investigation with read-only queries via CLI, web, API and MCP.
- [**vigia-cases**](https://github.com/annatchijova/vigia-cases) — Reproducible DFIR benchmark: case material and ground truth kept separate, MITRE ATT&CK mapping, SHA-256 manifests and scoring guide.
- [**dynamic-incident-response-es**](https://github.com/annatchijova/dynamic-incident-response-es) — Technical study guide in Spanish to *Dynamic Incident Response: A Framework for Security Teams* by Joshua Wright, with Ryan Chapman, Megan Roddie-Fonseca and Dean Parsons. This is an original chapter-by-chapter technical synthesis, not a translation; each file attributes the exact source it summarizes.
- [**pancito-red-team**](https://github.com/annatchijova/pancito-red-team) — Each bounded adversarial validation links an observable change in the target to a control failure and to the defensive telemetry that recorded it.
- [**testdev-picanthon**](https://github.com/annatchijova/testdev-picanthon) — *Private.* VERDANT, a rare-plants marketplace on Bagisto (catalog, search, cart, checkout, orders, coupons, reviews, admin panel). I built the backend and the Red Team / Purple Team security methodology; forked from [0xnotwired/testdev-picanthon](https://github.com/0xnotwired/testdev-picanthon).
- [**verdant-anna**](https://github.com/annatchijova/verdant-anna) — *Private.* My own work on VERDANT, kept separate from the shared fork: the backend changes plus the Red Team / Purple Team methodology, including a counter-audit of a third-party vulnerability report that records the artifact's SHA-256 and separates confirmed findings from falsified and possible ones.
- [**moira**](https://github.com/annatchijova/moira) — Uses exact rational arithmetic to find the minimal causal cut of a deterministic history: which transitions can be removed to change the outcome.
- [**siberian**](https://github.com/annatchijova/siberian) — Models investigative silence as coverage: what evidence a collection scope should have produced, what's missing, what's uncertain and what fell out of scope.
- [**avalanche-hackatwin-lab**](https://github.com/annatchijova/avalanche-hackatwin-lab) — *Private.* project-sprint laboratory and research workspace.
- [**annacondaa**](https://github.com/annatchijova/annacondaa) — *Private.* Companion line to ANNACONDA for case analysis and evidence-centered investigation workflows.
- [**hackers-argentina**](https://github.com/annatchijova/hackers-argentina) — *Private.* Curated Argentine cybersecurity resources.

### Developer tools

- [**crucible**](https://github.com/annatchijova/crucible) — Compiles agent skills (`SKILL.md`) into traceable contracts, analyzes their composition and tests the controls through mutation and behavioral replay.
- [**cuartel**](https://github.com/annatchijova/cuartel) — *Private.* MCP registry for a fleet of forensic tools, with renderers for Claude Code, Codex and OpenCode.
- [**funes-the-memorious**](https://github.com/annatchijova/funes-the-memorious) — Verifiable build provenance, test evidence and tamper detection for QNX 8.0.
- [**necromancer-archaeology**](https://github.com/annatchijova/necromancer-archaeology) — *Private.* Companion research workspace for reconstructing abandoned software projects.
- [**koine**](https://github.com/annatchijova/koine) — Integrity gate for multilingual documentation: tracks source blocks and translations by hash, and fails CI on stale, altered or sourceless content.
- [**necromancer**](https://github.com/annatchijova/necromancer) — Software archaeology for abandoned projects: reconstructs what happened, verifies what remains true and recovers what can be saved.
- [**to-build-a-fire**](https://github.com/annatchijova/to-build-a-fire) — Takes a read-only snapshot of a merge request, checks bounded authorization invariants and surfaces pending evidence for human review.
- [**stylometry-ci**](https://github.com/annatchijova/stylometry-ci) — *Private.* Continuous-integration tooling for the Stylometry project.
- [**phylo**](https://github.com/annatchijova/phylo) — *Private.* Evolutionary code optimization: an LLM proposes mutations, isolated candidates run tests and benchmarks, and a signed bundle makes the winning change reproducible.
- [**the-ugly-sweater-lab**](https://github.com/annatchijova/the-ugly-sweater-lab) — *Private.* Experimental research and project-sprint workspace.
- [**triad**](https://github.com/annatchijova/triad) — *Private.* Peirce's abduction loop enforced as a type system instead of prose: `induct()` raises if a hypothesis carries no prediction, so an explanation with no checkable consequence cannot be run at all. Written autonomously by Claude.
- [**orbit-guardian**](https://github.com/annatchijova/orbit-guardian) — Intent analysis for merge requests: independent forensic cores examine obfuscated payloads, manipulation and social engineering, and require corroboration before presenting the sealed result to reviewers.
- [**forge**](https://github.com/annatchijova/forge) — *Private.* Local, read-only runtime for reproducible repository audits: specialized analyzers with explicit contracts, preserved evidence and discarded hypotheses, and sealed findings for CLI, Python and MCP.
- [**forge-improved**](https://github.com/annatchijova/forge-improved) — Multi-language line of Forge, with multi-agent auditing and explicit abstention when the scope can't support a conclusion.
- [**forge-results**](https://github.com/annatchijova/forge-results) — *Private.* Per-run manifests, benchmarks and reports, kept separate from the runtime to preserve attribution and reproducibility.
- [**logs**](https://github.com/annatchijova/logs) — *Private.* Operational traces and related artifacts.

### Adversarial AI, manipulation and high-stakes decisions

- [**mutante**](https://github.com/annatchijova/mutante) — Adversarial LLM evaluation by prompt mutation: repeated probes, deterministic scoring, sealed traces and per-attack-family observability.
- [**mutante_**](https://github.com/annatchijova/mutante_) — *Private.* Companion research line for Mutante.
- [**argos**](https://github.com/annatchijova/argos) — *Private.* Analyzes texts through 11 philosophical and linguistic frameworks, with per-framework evidence and reproducible rule-based signals; Gemini's semantic reading stays in a separate layer.
- [**wolf-and-cronos**](https://github.com/annatchijova/wolf-and-cronos) — Social engineering analysis through six frameworks with a corroboration gate and CRONOS traces of hypotheses, evidence, discarded alternatives and decisions.
- [**corvus**](https://github.com/annatchijova/corvus) — Applies six theoretical frameworks and personal baselines to Slack conversations, and requires corroboration before escalating.
- [**gambit**](https://github.com/annatchijova/gambit) — Negotiation copilot that surfaces pressure signals through deterministic lenses and a separate semantic reading; WATCH mode can classify and draft, but the decision to send stays with the person.
- [**discordia**](https://github.com/annatchijova/discordia) — Reproducible bounded-autonomy experiment: three conviction modules reason about the same microworld, and contradictions trigger mechanical coercion and a persistent incompatibility log.
- [**ariadne**](https://github.com/annatchijova/ariadne) — Governs high-risk ML decisions: GraphSAGE AML signals must be corroborated by deterministic rules, and decisions are sealed and linked to model and data lineage in DataHub.
- [**fintech**](https://github.com/annatchijova/fintech) — *Private.* Deterministic AML alert triage that ranks alerts by risk and expected loss instead of inheriting scanner-assigned severity.
- [**membrete**](https://github.com/annatchijova/membrete) — *Private.* Reproducible benchmark for authority bias in LLM document audits: the same synthetic evidence is presented under high-authority, neutral and low-authority framing, measuring whether conclusions change when only the purported author changes.
- [**Trust-Fracture**](https://github.com/annatchijova/Trust-Fracture) — Graph-based investigation tool for trust-boundary violations in AI agent systems; currently under construction.

### Research and documentation

- [**investigaciones**](https://github.com/annatchijova/investigaciones) — Personal archive of research reports written with AI assistance from Anna Tchijova's questions, prompts and editorial decisions.
- [**skills-comunicacion**](https://github.com/annatchijova/skills-comunicacion) — *Private.* Communication and research skills kept separate from the public engineering skills collection.
- [**habilidades**](https://github.com/annatchijova/habilidades) — *Private.* Spanish translation of the methodology content of my 95 skills, deliberately excluding the `red-team/` folder and each skill's trigger frontmatter — methodology only, for personal study.
- [**reward-hacking-social**](https://github.com/annatchijova/reward-hacking-social) — Research corpus on reward hacking as a sociotechnical phenomenon from a Social Sciences lens: reference systems, the economy of effort and the limits of observation in LLM agents — asking whether we measure how much reward hacking happens or how much we can recognize.

### People, coordination and social good

- [**compass**](https://github.com/annatchijova/compass) — Abductive career exploration: keeps rival hypotheses, proposes real-world experiments and only updates its sealed indices with evidence validated by the person. It's not a personality verdict.
- [**impetu**](https://github.com/annatchijova/impetu) — Proactive agent for autistic and ADHD people: agrees on a next step based on available energy, uses Gmail and Calendar, keeps memory and comes back with scheduled follow-ups.
- [**sin-miedo**](https://github.com/annatchijova/sin-miedo) — *Private.* A safe, low-cognitive-load space to practice digital procedures before facing them for real, accompanied by AI — for people who block on a digital task because of cognitive load or executive function, not lack of knowledge.
- [**lifeline**](https://github.com/annatchijova/lifeline) — Humanitarian coordination: validates constraints and provenance of requests, resources, routes and shelters, generates inspectable dispatch proposals and records human approvals.
- [**puente**](https://github.com/annatchijova/puente) — Shared hospital clinical record with bidirectional patient–doctor translation, source-grounded explanations, traceable evidence and human-reviewed clinical notes.
- [**aporia**](https://github.com/annatchijova/aporia) — Turns a group's preferences, availability, budgets and constraints into a viable shared plan; if none exists, identifies the minimal changes that would make one possible.
- [**hivemind_tidal**](https://github.com/annatchijova/hivemind_tidal) — *Private.* Hydrological reading monitor that detects contradictions between sensors, with traceability and alerts, applied to flood prevention.
- [**mise**](https://github.com/annatchijova/mise) — Deterministic MCP app for pantry inventory, expiration dates, meal planning, resumable cooking sessions, substitutions and shopping lists.
- [**nexo**](https://github.com/annatchijova/nexo) — Digital rights cases in Argentina: separates source evidence, claims, derived facts, bounded inferences, legal claims and possible actions; prepares requests but doesn't file them.
- [**locoporcolt**](https://github.com/annatchijova/locoporcolt) — *Private.* Regulated marketplace connecting sellers and buyers without holding the payment or intermediating the regulated transfer.
- [**proyectohermana**](https://github.com/annatchijova/proyectohermana) — *Private.* Human rights and community support.

### Interactive media and accessibility

- [**f1-mythos**](https://github.com/annatchijova/f1-mythos) — *Private.* Self-contained bilingual museum of Formula 1 trivia, with fact-or-myth cards, touch navigation and local game state.
- [**poes-cabinet**](https://github.com/annatchijova/poes-cabinet) — *Private.* Offline point-and-click escape room: four navigable walls, inventory, logic and cryptography puzzles, hints and saved progress.
- [**sonya**](https://github.com/annatchijova/sonya) — *Private.* Generative media notary: audits the prompt, generates and inspects an asset, applies corrections and seals prompt, output, correction and verdict.
- [**rebound**](https://github.com/annatchijova/rebound) — Indoor navigation concept using biomimetic sonar to help visually impaired people find their way.
- [**splapground**](https://github.com/annatchijova/splapground) — *Private.* Seated mixed-reality game concept for Meta Quest.
- [**tres-experiencias-para-pensar**](https://github.com/annatchijova/tres-experiencias-para-pensar) — Three interactive pieces that each set up a problem, show the evidence they have and leave the conclusion to whoever walked in. One HTML file each: no network calls, no account, no tracking, no build step for the visitor.
- [**sudo-su**](https://github.com/annatchijova/sudo-su) — *Archived.* Playable Linux forensics investigation in ten levels: filesystem, permissions, processes, logs, sockets, timelines, auditd and privilege escalation.

### Games and competitive intelligence

- [**niven**](https://github.com/annatchijova/niven) — Competitive-intelligence research platform for VALORANT coaching staff: distinguishes rival explanations for an observed pattern — exploitable weakness, resource preservation, deliberate signaling, or noise — instead of reporting what happened. Level 1 complete, level 2 in progress.
- [**ocupado**](https://github.com/annatchijova/ocupado) — *Private.* Social horror simulation by BAÑO INTERACTIVE: you are at a party in someone else's house, the water is rising, there is no plunger and somebody is knocking.
- [**blattella**](https://github.com/annatchijova/blattella) — *Private.* You are a cockroach working at the Institute of Human Studies, baseboard section: you go out at night through a Buenos Aires flat, gather clues and propose explanations, and when you die another one continues.
- [**la-ultima-caja**](https://github.com/annatchijova/la-ultima-caja) — *Private.* Checkout Mayhem: a first-person simulator of physics, people and chaos, with models, packaging, voices, sounds and music all generated by code.

### Commercial tools

Sold separately from the open-source work, so they are private and carry no public license.

- [**receipt**](https://github.com/annatchijova/receipt) — *Private.* Builds consumer-claim case files from a claim description and an evidence folder: a dated chronology where every fact cites its evidence, a numbered evidence index with the SHA-256 of each file, and deterministic output in PDF, HTML, Markdown and JSON. It adds nothing that is not in the claim.
- [**chronicle**](https://github.com/annatchijova/chronicle) — *Private.* Turns emails, PDFs and screenshots into a verifiable documentary chronology where each event states what supports it.
- [**clause**](https://github.com/annatchijova/clause) — *Private.* Compares two versions of a contract and marks which clauses changed, were removed or added, were renumbered or moved, and which contradictions appear.
- [**ghost-invoice**](https://github.com/annatchijova/ghost-invoice) — *Private.* Applies 14 deterministic rules to commercial invoices in CSV, JSON or text PDF; each alert states the rule, the invoices involved and the file, row, column or PDF line each value came from.
- [**handover**](https://github.com/annatchijova/handover) — *Private.* Turns a repository into the handover documentation a freelance developer gives a client, with every fact traced to the file and line it came from and labelled by claim type.
- [**last-commit**](https://github.com/annatchijova/last-commit) — *Private.* Technical and commercial report on an abandoned project before restarting it: how long untouched, what dependencies it drags, whether it has tests, the declared debt, the risks, and the hours to bring it back.
- [**misquote**](https://github.com/annatchijova/misquote) — *Private.* Checks whether a document's quotations actually appear in the sources given, distinguishing exact, minor-detail, similar, stitched-together and absent, always naming file, page, paragraph, line and column.
- [**kitchen-zero**](https://github.com/annatchijova/kitchen-zero) — *Private.* Real gastronomic cost calculator: per-ingredient trim loss, equipment energy, labour and service loss, then a suggested price for a target margin.
- [**before-you-charge**](https://github.com/annatchijova/before-you-charge) — *Private.* The app — 13 short tests to run on your own app before you charge for it — plus a bilingual library of 95 skills, installable for Claude, Codex or Cursor, that works without internet.

### Other

- [**pichon**](https://github.com/annatchijova/pichon) — Satirical MaxSAT-based conspiracy-theory system that exposes how an unfalsifiable doctrine discards facts to preserve its conclusion.
- [**perimetro-reproducible**](https://github.com/annatchijova/perimetro-reproducible) — Reproducible, printable map of a judicial exclusion radius from an address or coordinates, with Haversine distance, an explicit uncertainty margin and ABSTAIN when the margin touches the boundary. Built because asking for this in writing took longer than building it.
- [**resarcimiento-reproducible**](https://github.com/annatchijova/resarcimiento-reproducible) — *Private.* Support tool to prepare a structured civil-harm annex together with a lawyer. It never files claims, qualifies them legally or sets compensation amounts; it only separates what's documented from what's estimated, and registers harm even without a medical record when none could be obtained.
- [**SEREIN-ATLAS**](https://github.com/annatchijova/SEREIN-ATLAS) — *Private.* Deterministic field reports for imaginary places: the same seed, version and report index always produce the same place, sky, wind, precipitation, anomaly and field note. A pocket instrument for making fictional weather legible, not a simulator.
- [**xenoflora**](https://github.com/annatchijova/xenoflora) — *Private.* A field guide to plants that don't exist: a seed returns a binomial name, habitat, leaf shape, flower behavior, one unexplained fact and an ASCII sketch, reproducibly. Written end to end by Claude Code with no human intervention.
- [**MURMURATION**](https://github.com/annatchijova/MURMURATION) — *Private.* Dependency-free flocking on a toroidal integer grid with eight directions and no floating point: simple local rules produce motion that looks coordinated even though no bird knows the shape of the flock. Deliberately a toy.
- [**anna-poesia**](https://github.com/annatchijova/anna-poesia) — *Private.* Poems and short stories.
- [**FaultLab-Recovery-Witness**](https://github.com/annatchijova/FaultLab-Recovery-Witness) — AI-powered automotive diagnostic investigation lab that tests competing hypotheses against symptoms and scan reports with QNX-based experiments.

### Agent skills

- [**SKILLS**](https://github.com/annatchijova/SKILLS) — 95 skills for coding agents, each with triggers and a practical method, plus a separate `red-team/` collection of 107 methodologically rewritten security assessment skills. They turn abductive research, epistemology, security, forensics and engineering into reusable procedures.
