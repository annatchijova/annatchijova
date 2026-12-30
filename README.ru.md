# Анна Чижова

[English](README.md) · [Español](README.es.md) · **Русский** · [LinkedIn](https://www.linkedin.com/in/anna-tchijova/)

Я Анна Чижова. Я родилась в России и живу в Аргентине. Я независимый исследователь в области безопасности и искусственного интеллекта: vulnerability research, DFIR, агентные системы, OSINT/HUMINT и проверяемые архитектуры безопасности.

Я также исследую права человека и нечеловеческие права. Мой профессиональный опыт в авторской кухне научил меня работать по принципу «сначала безопасность»: снижать количество ошибок, сохранять прослеживаемость, управлять риском и координировать много процессов одновременно.

Я не хочу, чтобы команда просто говорила, что всё хорошо. Поэтому мои 95 skills основаны на социальных науках, исследовании, логике, философии, семиотике и эпистемологии. LLM помогают с синтаксисом, но не заменяют человеческое суждение.

**Я открыто приглашаю людей проводить red-team моих систем и даю на это явное согласие.**

---

## Метод

Мой метод опирается на научный метод и пейрсовскую абдукцию: я формулирую конкурирующие объяснения наблюдения, вывожу проверяемые следствия каждого из них и тестирую их с намерением опровергнуть. Неудачные гипотезы тоже являются данными.

Я сохраняю отрицательные результаты, документирую известные ограничения и строю тесты на фальсифицируемых инвариантах. В моих системах доказательства, решения и повествование разделены: LLM может исследовать или объяснять, но детерминированное ядро принимает и запечатывает решение.

---

## Избранные проекты

### [VIGÍA](https://github.com/annatchijova/vigia-intent-analysis)

Детерминированная система судебно-криминалистического анализа намерений. Она объединяет абдуктивное рассуждение, анализ нескольких артефактов, явную неопределённость и воздержание, точную арифметику, запечатанные пакеты доказательств и adversarial self-audit. LLM могут исследовать или рассказывать, но не управляют вердиктом.

### [KRAKADYL](https://github.com/annatchijova/krakadyl)

Агент активного расследования, сохраняющий доказательства, полномочия и непрерывность дела под давлением времени. ИИ предлагает, а детерминированный движок принимает и запечатывает каждый вердикт до вызова модели: SHA-256 receipts, независимый verifier и правило «reported is not verified». [Живая демонстрация](https://krakadyl-live.vercel.app).

### [ANNACONDA](https://github.com/annatchijova/annaconda)

Расширяет расследование до endpoint и fleet acquisition: ограниченный сбор доказательств через Velociraptor и телеметрию, нормализованные окна доказательств, manifests и chain of custody.

### [VELO](https://github.com/annatchijova/velo)

Zero-knowledge attestation судебно-криминалистических вердиктов на Midnight: вердикт публичен, доказательства остаются приватными. Детерминированный движок анализирует локальные доказательства, а Compact circuit доказывает заданные ограничения без раскрытия дела.

### [STYLOMETRY-CI](https://github.com/annatchijova/stylometry)

Судебно-криминалистический identity gate для GitLab pipelines. Независимые ядра сравнивают commit с поведенческой и стилистической базой автора и выдают детерминированные PASS / WARN / REQUIRE_REVIEW / BLOCK.

### [JANUS](https://github.com/annatchijova/janus)

Состязательный симулятор социальной инженерии: измеряет, как человек принимает решения в условиях контекстной неопределённости, а не то, «попался» ли он на фишинг. Явно проектируется под нейроотличные когнитивные профили — буквальное понимание, нагрузка на исполнительные функции, слепота к отсутствию — и рассматривает их как паттерны, которые эксплуатируют атакующие, а не как недостатки пользователя. Поведенческая наблюдаемость и детерминированный отчёт встроены в саму симуляцию, а продукт — организационный отчёт, а не индивидуальный рейтинг.

### [PHOTO CUSTODIAN](https://github.com/annatchijova/photo-custodian)

Помогает пострадавшим от гендерного и цифрового насилия собрать приватную коллекцию возможных доказательств, не открывая травматичный материал снова и снова. Инвентаризация файлов только на чтение, извлечение искомого текста локальными средствами, поиск по ссылкам без показа медиа и фрагментов по умолчанию. Человек сам решает, что сканируется, какая модель — если вообще — получает содержимое и что передаётся: локальная Ollama опциональна, OpenAI включается явно. Вывод модели — непроверенная зацепка, а не установленный факт и не юридический вывод; материал для адвоката — приватный индекс для проверки, который сам указывает пробелы в охвате.

### Прикладная криптография: CONTINUUM · PROOF · VELO

Исследовательская линия о том, как сделать решения, доказательства и чувствительные состояния независимо проверяемыми без лишнего раскрытия данных.

---

## Каталог

Репозитории сгруппированы по направлениям. Публичные репозитории можно открыть напрямую. К закрытым репозиториям можно запросить доступ по адресу [anna.tchijova@gmail.com](mailto:anna.tchijova@gmail.com); укажите нужный репозиторий. Пометка *archived* означает, что репозиторий сохранён для справки и больше не развивается активно.

### Память, происхождение и история агентов

Это активные исследовательские линии, а не установленные результаты: механизмы этого
раздела — адаптивный поиск, консолидация, отслеживание загрязнения памяти — находятся
под научным исследованием, а опубликованные бенчмарки являются утверждениями,
открытыми для опровержения.

- [**mneme**](https://github.com/annatchijova/mneme) — память агентов как доказательство с chain of custody.
- [**engram**](https://github.com/annatchijova/engram) — XR-интерфейс для проверяемой памяти MNEME.
- [**raven-memory**](https://github.com/annatchijova/raven-memory) — adaptive memory substrate для agentic AI.
- [**remember-the-seasons**](https://github.com/annatchijova/remember-the-seasons) — receipts и реконструкция прошлых состояний памяти.
- [**cronos**](https://github.com/annatchijova/cronos) — black-box recorder для AI agents.
- [**stigmergy**](https://github.com/annatchijova/stigmergy) — децентрализованная multi-agent memory.
- [**mneme_memory_mcp**](https://github.com/annatchijova/mneme_memory_mcp) — *private*, MCP integration Mneme.

### Криптография и проверяемые записи
- [**digital-legacy**](https://github.com/annatchijova/digital-legacy) — *private*, предшественник CONTINUUM: зашифрованные личные архивы, цифровое наследие и управляемый доступ к записям.

- [**continuum**](https://github.com/annatchijova/continuum) — локальный зашифрованный и восстанавливаемый архив.
- [**proof**](https://github.com/annatchijova/proof) — проверка платёжных утверждений по Stellar ledger.
- [**zk-criptografia**](https://github.com/annatchijova/zk-criptografia) — публичная испаноязычная база знаний о zero-knowledge cryptography и судебно-криминалистической аттестации.
- [**audit-chain**](https://github.com/annatchijova/audit-chain) — append-only logs и SHA-256 chains в C, Java и Rust.
- [**fracture-comercial**](https://github.com/annatchijova/fracture-comercial) — *private*, коммерческий форк FRACTURE под отдельной проприетарной лицензией.
- [**fracture-frontend**](https://github.com/annatchijova/fracture-frontend) — *private*, исследование фронтенда и дизайна для FRACTURE, на основе измерений против живого движка.
- [**rift**](https://github.com/annatchijova/rift) — on-chain слой состояния для токенизированных реальных активов на Cardano.
- [**the-black-ledger**](https://github.com/annatchijova/the-black-ledger) — проверяемый ledger общих расходов.
- [**durin**](https://github.com/annatchijova/durin) — операции платежей поставщикам: обработка счетов, обнаружение дубликатов и аномалий, применение политик и платёжные batches.
- [**vertice**](https://github.com/annatchijova/vertice) — интеллектуальное казначейство для ARGt и BRAt на Arbitrum, с проверкой счетов, обнаружением аномалий и независимой проверкой on-chain evidence.
- [**veridra**](https://github.com/annatchijova/veridra) — on-chain payment verification на Monad.
- [**muster**](https://github.com/annatchijova/muster) — on-chain рынок будущей capacity специалистов.
- [**kryptos-k4**](https://github.com/annatchijova/kryptos-k4) — *private*, независимый криптоанализ Kryptos K4 совместно с Алексеем Вороновым: воспроизводимые эксперименты с методами шифрования и ключами-кандидатами, с журналом того, что именно проверялось и что было исключено.
- [**MORROW**](https://github.com/annatchijova/MORROW) — *private*, протокол commit–reveal для вопросов, ответ на которые приходит позже: публикуется вопрос и криптографическое обязательство к скрытому прогнозу, затем фиксируются ответы и доказывается, что прогноз не переписали после того, как результат стал известен.
- [**PALINODE**](https://github.com/annatchijova/PALINODE) — *private*, маленький строчно-ориентированный обратимый язык: каждое изменение запомненной фразы записывается в детерминированную хеш-цепочку с достаточными обратными данными, чтобы точно восстановить предыдущий текст. Удаление может быть настоящим, не притворяясь, что удалённого никогда не было.
- [**velo**](https://github.com/annatchijova/velo) — форензическая аттестация с нулевым разглашением на Midnight: вердикт публичен, доказательства остаются приватными; правила корроборации и шаг «адвоката дьявола» закреплены как ограничения схемы. *Избранный проект выше.*

### Кибербезопасность, форензика и DFIR

- [**vigia**](https://github.com/annatchijova/vigia) — центр проекта VIGÍA и связанные материалы.
- [**fracture**](https://github.com/annatchijova/fracture) — DFIR intentionality engine для SIFT, который запечатывает вердикты до того, как LLM увидит evidence, и обнаруживает fabricated artifacts и false flags.
- [**vigia-intent-analysis-docs**](https://github.com/annatchijova/vigia-intent-analysis-docs) — испаноязычный архив академической документации VIGÍA.
- [**zaynor**](https://github.com/annatchijova/zaynor) — локальная DFIR-платформа с AI-assisted analysis.
- [**vigia-cases**](https://github.com/annatchijova/vigia-cases) — воспроизводимый DFIR benchmark с ground truth и ATT&CK mapping.
- [**dynamic-incident-response-es**](https://github.com/annatchijova/dynamic-incident-response-es) — техническое учебное руководство на испанском по *Dynamic Incident Response: A Framework for Security Teams* Джошуа Райта, при участии Райана Чапмана, Меган Родди-Фонсека и Дина Парсонса. Это не перевод книги, а самостоятельный технический синтез по главам; каждый файл указывает точный источник, который он обобщает.
- [**pancito-red-team**](https://github.com/annatchijova/pancito-red-team) — ограниченная adversary validation с воспроизводимыми доказательствами.
- [**testdev-picanthon**](https://github.com/annatchijova/testdev-picanthon) — *private*, VERDANT, магазин редких растений на Bagisto; я сделала backend и методологию Red Team / Purple Team; форк [0xnotwired/testdev-picanthon](https://github.com/0xnotwired/testdev-picanthon).
- [**moira**](https://github.com/annatchijova/moira) — минимальный причинный cut детерминированной истории.
- [**siberian**](https://github.com/annatchijova/siberian) — анализ следственной тишины и отсутствующих доказательств.
- [**avalanche-hackatwin-lab**](https://github.com/annatchijova/avalanche-hackatwin-lab) — *private*, лаборатория project-sprint и исследовательское пространство.
- [**annacondaa**](https://github.com/annatchijova/annacondaa) — *private*, companion line ANNACONDA.

### Инструменты разработки и исследовательская документация
- [**forge**](https://github.com/annatchijova/forge) — *private*, локальный read-only runtime для воспроизводимых аудитов репозиториев.
- [**phylo**](https://github.com/annatchijova/phylo) — *private*, evolutionary code optimization с изолированными кандидатами, тестами и benchmarks.
- [**phylo-google**](https://github.com/annatchijova/phylo-google) — *private*, линия PHYLO для платформы Google.
- [**stylometry-ci**](https://github.com/annatchijova/stylometry-ci) — *private*, continuous-integration tooling для Stylometry.
- [**the-ugly-sweater-lab**](https://github.com/annatchijova/the-ugly-sweater-lab) — *private*, экспериментальное исследовательское и project-sprint-пространство.

- [**crucible**](https://github.com/annatchijova/crucible) — компиляция agent skills в traceable contracts.
- [**cuartel**](https://github.com/annatchijova/cuartel) — *private* MCP registry forensic tool fleet.
- [**koine**](https://github.com/annatchijova/koine) — integrity gate для многоязычной документации.
- [**to-build-a-fire**](https://github.com/annatchijova/to-build-a-fire) — evidence-driven review для agentic DevSecOps.
- [**funes-the-memorious**](https://github.com/annatchijova/funes-the-memorious) — verifiable build provenance и test evidence для QNX 8.0.
- [**necromancer-archaeology**](https://github.com/annatchijova/necromancer-archaeology) — *private*, исследовательское пространство для реконструкции заброшенных software projects.
- [**necromancer**](https://github.com/annatchijova/necromancer) — software archaeology для заброшенных проектов.
- [**investigaciones**](https://github.com/annatchijova/investigaciones) — архив исследовательских отчётов, созданных с помощью ИИ.
- [**skills-comunicacion**](https://github.com/annatchijova/skills-comunicacion) — *private*, skills по коммуникации и исследованию, отдельно от публичной коллекции инженерных skills.
- [**habilidades**](https://github.com/annatchijova/habilidades) — *private*, перевод методологии 95 skills на испанский, только для личного изучения.
- [**SKILLS**](https://github.com/annatchijova/SKILLS) — 95 оригинальные skills для агентной разработки, плюс отдельная коллекция `red-team/` из 107 переработанных skills по оценке безопасности.
- [**hackers-argentina**](https://github.com/annatchijova/hackers-argentina) — *private*, аргентинские ресурсы по кибербезопасности; доступ по разрешению.
- [**triad**](https://github.com/annatchijova/triad) — *private*, абдуктивный цикл Пирса, закреплённый системой типов, а не прозой: `induct()` падает, если у гипотезы нет прогноза, поэтому объяснение без проверяемого следствия просто нельзя выполнить. Написано Claude автономно.
- [**orbit-guardian**](https://github.com/annatchijova/orbit-guardian) — forensic MR audit skill для GitLab Orbit.
- [**forge-improved**](https://github.com/annatchijova/forge-improved) — multi-language forensic repository governance engine.
- [**forge-results**](https://github.com/annatchijova/forge-results) — *private* manifests, benchmarks и отчёты Forge.
- [**logs**](https://github.com/annatchijova/logs) — *private*, операционные трассы и связанные артефакты.
- [**reward-hacking-social**](https://github.com/annatchijova/reward-hacking-social) — исследовательский корпус о reward hacking как социотехническом явлении.

### Adversarial AI и решения высокого риска
- [**mutante_**](https://github.com/annatchijova/mutante_) — *private*, companion research line for Mutante.

- [**mutante**](https://github.com/annatchijova/mutante) — adversarial LLM evaluation.
- [**argos**](https://github.com/annatchijova/argos) — *private* 11 philosophical and linguistic frameworks для анализа текстов.
- [**wolf-and-cronos**](https://github.com/annatchijova/wolf-and-cronos) — детерминированный анализ social engineering.
- [**gambit**](https://github.com/annatchijova/gambit) — negotiation copilot с human-controlled send.
- [**discordia**](https://github.com/annatchijova/discordia) — эксперимент bounded autonomy.
- [**ariadne**](https://github.com/annatchijova/ariadne) — auditable AML verdicts в DataHub.
- [**fintech**](https://github.com/annatchijova/fintech) — *private* детерминированный AML alert triage.
- [**corvus**](https://github.com/annatchijova/corvus) — анализ разговоров Slack.
- [**membrete**](https://github.com/annatchijova/membrete) — *private*, воспроизводимый бенчмарк предвзятости к авторитету при аудите документов языковыми моделями: одни и те же синтетические данные подаются с высоким, нейтральным и низким авторитетом, и измеряется, меняются ли выводы, когда меняется только предполагаемый автор.
- [**Trust-Fracture**](https://github.com/annatchijova/Trust-Fracture) — graph-based инструмент для исследования нарушений trust boundaries в AI agent systems; пока в разработке.

### Люди, координация и социальное благо
- [**hivemind_tidal**](https://github.com/annatchijova/hivemind_tidal) — *private*, мониторинг гидрологических показаний и противоречий между сенсорами для предотвращения наводнений.
- [**locoporcolt**](https://github.com/annatchijova/locoporcolt) — *private*, регулируемый marketplace, соединяющий продавцов и покупателей без хранения платежа.
- [**proyectohermana**](https://github.com/annatchijova/proyectohermana) — *private*, права человека и поддержка сообщества.
- [**sin-miedo**](https://github.com/annatchijova/sin-miedo) — *private*, безопасное пространство с низкой когнитивной нагрузкой для практики цифровых процедур.

- [**compass**](https://github.com/annatchijova/compass) — abductive career discovery.
- [**impetu**](https://github.com/annatchijova/impetu) — proactive assistant для аутичных людей и людей с ADHD.
- [**lifeline**](https://github.com/annatchijova/lifeline) — inspectable humanitaria coordination.
- [**puente**](https://github.com/annatchijova/puente) — общая больничная клиническая запись с двунаправленным переводом между пациентом и врачом, source-grounded explanations, traceable evidence и human review.
- [**aporia**](https://github.com/annatchijova/aporia) — совместное планирование с ограничениями группы.
- [**mise**](https://github.com/annatchijova/mise) — детерминированный MCP-помощник для кухни и покупок.
- [**nexo**](https://github.com/annatchijova/nexo) — verifiable digital-rights case graph.

### Интерактивные медиа и доступность
- [**poes-cabinet**](https://github.com/annatchijova/poes-cabinet) — *private*, offline point-and-click escape room с логическими и криптографическими puzzles.

- [**f1-mythos**](https://github.com/annatchijova/f1-mythos) — *private* двуязычный интерактивный музей Formula 1.
- [**rebound**](https://github.com/annatchijova/rebound) — biomimetic echolocation для навигации незрячих.
- [**splapground**](https://github.com/annatchijova/splapground) — *private* seated mixed-reality playground для Meta Quest.
- [**sonya**](https://github.com/annatchijova/sonya) — *private* notarization pipeline для generative media.
- [**tres-experiencias-para-pensar**](https://github.com/annatchijova/tres-experiencias-para-pensar) — три интерактивные работы: каждая ставит задачу, показывает имеющиеся свидетельства и оставляет вывод вошедшему. По одному HTML-файлу: без сети, без аккаунта, без слежения.
- [**sudo-su**](https://github.com/annatchijova/sudo-su) — *archived*, интерактивное расследование Linux forensics.

### Игры и конкурентная разведка

- [**niven**](https://github.com/annatchijova/niven) — Платформа конкурентной разведки для тренерских штабов VALORANT: различает конкурирующие объяснения наблюдаемого паттерна — уязвимость, сохранение ресурсов, намеренная сигнализация или шум — вместо простого отчёта о случившемся. Уровень 1 завершён, уровень 2 в работе.
- [**ocupado**](https://github.com/annatchijova/ocupado) — *private*, социальный хоррор от BAÑO INTERACTIVE: вы на вечеринке в чужом доме, вода поднимается, вантуза нет, а в дверь стучат.
- [**blattella**](https://github.com/annatchijova/blattella) — *private*, вы таракан из Института исследований человека, секция плинтуса: ночью выходите в квартиру в Буэнос-Айресе, собираете улики и выдвигаете объяснения, а когда умираете, продолжает другой.
- [**la-ultima-caja**](https://github.com/annatchijova/la-ultima-caja) — *private*, Checkout Mayhem: симулятор от первого лица про физику, людей и хаос, где модели, упаковка, голоса, звуки и музыка сгенерированы кодом.

### Коммерческие инструменты

Продаются отдельно от открытого кода, поэтому они приватны и без публичной лицензии.

- [**receipt**](https://github.com/annatchijova/receipt) — *private*, составляет дела по потребительским претензиям: датированная хронология, где каждый факт ссылается на доказательство, нумерованный индекс доказательств с SHA-256 каждого файла и детерминированный вывод в PDF, HTML, Markdown и JSON.
- [**chronicle**](https://github.com/annatchijova/chronicle) — *private*, превращает письма, PDF и скриншоты в проверяемую документальную хронологию, где каждое событие указывает, чем оно подтверждено.
- [**clause**](https://github.com/annatchijova/clause) — *private*, сравнивает две версии договора и отмечает изменённые, удалённые, добавленные, перенумерованные и перемещённые пункты, а также противоречия.
- [**ghost-invoice**](https://github.com/annatchijova/ghost-invoice) — *private*, применяет 14 детерминированных правил к счетам в CSV, JSON или текстовом PDF; каждое предупреждение называет правило, задействованные счета и файл, строку, колонку или строку PDF, откуда взято значение.
- [**handover**](https://github.com/annatchijova/handover) — *private*, превращает репозиторий в сдаточную документацию для клиента, где каждый факт прослежен до файла и строки и помечен по типу утверждения.
- [**last-commit**](https://github.com/annatchijova/last-commit) — *private*, технический и коммерческий отчёт по заброшенному проекту до его возобновления: сколько к нему не прикасались, какие зависимости тянет, есть ли тесты, какой долг заявлен, какие риски и сколько часов на возврат в строй.
- [**misquote**](https://github.com/annatchijova/misquote) — *private*, проверяет, действительно ли цитаты документа встречаются в указанных источниках, различая точное, с мелкими отличиями, похожее, собранное из разных мест и отсутствующее, всегда называя файл, страницу, абзац, строку и колонку.
- [**kitchen-zero**](https://github.com/annatchijova/kitchen-zero) — *private*, калькулятор реальной себестоимости в гастрономии: потери по каждому ингредиенту, энергия оборудования, труд и потери на сервисе, затем предлагаемая цена под нужную маржу.
- [**before-you-charge**](https://github.com/annatchijova/before-you-charge) — *private*, приложение из 13 коротких проверок, которые стоит прогнать по собственному приложению прежде чем брать за него деньги, плюс двуязычная библиотека из 95 skills, устанавливаемая для Claude, Codex или Cursor и работающая без интернета.

### Другое

- [**pichon**](https://github.com/annatchijova/pichon) — сатирическая MaxSAT-система о conspiracy theories, показывающая, как неопровержимая доктрина отбрасывает факты, чтобы сохранить вывод.
- [**perimetro-reproducible**](https://github.com/annatchijova/perimetro-reproducible) — Воспроизводимая, печатаемая карта судебного периметра исключения по адресу или координатам, с расстоянием Хаверсина, явной границей неопределённости и ABSTAIN, когда граница касается предела. Создано потому, что письменный запрос об этом занял больше времени, чем сама разработка.
- [**resarcimiento-reproducible**](https://github.com/annatchijova/resarcimiento-reproducible) — *private*, инструмент поддержки для подготовки, вместе с адвокатом, структурированного приложения о гражданском вреде; не подаёт иски и не определяет суммы возмещения.
- [**SEREIN-ATLAS**](https://github.com/annatchijova/SEREIN-ATLAS) — *private*, детерминированные метеосводки для вымышленных мест: одно и то же зерно, версия и номер выпуска всегда дают одно и то же место, небо, ветер, осадки, аномалию и полевую заметку. Карманный инструмент, а не симулятор.
- [**xenoflora**](https://github.com/annatchijova/xenoflora) — *private*, полевой определитель несуществующих растений: по зерну возвращает биномиальное название, местообитание, форму листа, поведение цветка, один необъяснённый факт и ASCII-набросок. Написано Claude Code от начала до конца без участия человека.
- [**MURMURATION**](https://github.com/annatchijova/MURMURATION) — *private*, стая без зависимостей на тороидальной целочисленной сетке, восемь направлений, без чисел с плавающей точкой: простые локальные правила дают движение, которое выглядит согласованным, хотя ни одна птица не знает формы стаи. Намеренно игрушка.
- [**anna-poesia**](https://github.com/annatchijova/anna-poesia) — *private*, стихи и рассказы.
- [**FaultLab-Recovery-Witness**](https://github.com/annatchijova/FaultLab-Recovery-Witness) — AI-powered лаборатория автомобильной диагностики, которая проверяет конкурирующие гипотезы по симптомам и scan reports с помощью экспериментов на QNX.
