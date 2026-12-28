# Matthew Cruz

Backend developer and computer science student at Arizona State University

[Website](https://matthewcruz.org) · [LinkedIn](https://www.linkedin.com/in/matthewcruzv/) · [Devpost](https://devpost.com/picfire) · [ORCID](https://orcid.org/0009-0000-6033-8554)

```
┌─ ALTIMIT MINE OS ────────────────────────────────────────────────┐
│  USER.EXE  ›  matthew cruz                                       │
│  NODE: ACTIVE   ·   DISCIPLINE: BACKEND + SYSTEMS                │
│  MODE: OPEN TO BACKEND INTERNSHIPS AND COLLABS                   │
└──────────────────────────────────────────────────────────────────┘
```

I build APIs, data pipelines, and things that stay boring under load. Outside of that, I work on
reverse engineering and game preservation.

### ⌬ &nbsp;STACK.SYS

| Layer | What I reach for |
|---|---|
| Services and APIs | Python (FastAPI, Flask), Go |
| Data | PostgreSQL, SQLite, raw SQL over ORMs when it matters |
| Low-level | C, C++, MIPS and PPC reverse engineering, static recompilation |
| Glue | Docker, Git, Linux, CI |
| When I have to | TypeScript, React |

### ◈ &nbsp;PROJECTS.DIR

#### [TradeWatch](https://github.com/picfire/TradeWatch)

<a href="https://github.com/picfire/TradeWatch"><img src="https://raw.githubusercontent.com/picfire/TradeWatch/main/docs/dashboard.png" alt="TradeWatch dashboard showing a stock's live price, candlestick chart, technical signals and agent votes"></a>

A stock research dashboard you run on your own computer. Search any US stock or ETF for its live price,
charts, technical signals and news. Then six AI agents debate it, and an AI day trader checks what people
are posting against today's chart. Code rejects any trade plan whose entry, stop and target don't add up.

<sub>C# · ASP.NET Core · SignalR · Python · FastAPI · DuckDB · React · TypeScript</sub>

#### [RatchetAndClank-P2P](https://github.com/picfire/RatchetAndClank-P2P)

Preserving Ratchet & Clank (2002) through decompilation. The original game code is rebuilt as readable C,
function by function, until it compiles to a binary identical to retail. It's a work in progress and
includes no game assets.

<sub>C · MIPS · PS2 · Fork of [lombyte-project/Lombyte](https://github.com/lombyte-project/Lombyte)</sub>

#### [dot-hack-versus-port-mali-fix](https://github.com/picfire/dot-hack-versus-port-mali-fix)

A fix for the native Android and Windows port of .hack//Versus (PS3). Arm Mali and Immortalis GPUs
rendered the whole game magenta, because their Vulkan drivers can't sample its DXT (BC1 to BC3) textures.
I added a path that decodes those textures on the CPU instead.

<sub>C · Vulkan · ARM64 · Fork of [joseflores-dev/dot-hack-versus-port](https://github.com/joseflores-dev/dot-hack-versus-port)</sub>

#### [Impulsa](https://github.com/picfire/HackASU)

A web platform for people moving abroad to work or study, with an AI chat assistant, guided lessons and a
community forum on visas, culture and local resources. Won the Claude: Education & Social Good award at
HackASU 2025.

<sub>Next.js · React · TypeScript · Tailwind · Clerk · Claude · [Live site](https://hack-asu.vercel.app/) · [Devpost](https://devpost.com/software/impulsa)</sub>

#### [EduSCAItion](https://github.com/jesus-aguilar-pro/EduSCAItion)

A K-12 tool that teaches variables, data types and logic through Monstercode, a battle game inspired by
Pokémon, with an AI chatbot for going deeper. Won SoDA: K12 Computer Science Education at
InnovationHacks 2025.

<sub>JavaScript · HTML · CSS · [Live site](https://eduscaition.vercel.app/) · [Devpost](https://devpost.com/software/eduscaition)</sub>

Also: [flappybirdproject](https://github.com/picfire/flappybirdproject), Flappy Bird in Python, and
[extractvin](https://github.com/picfire/extractvin), which reads the useful details out of a Vehicle
Identification Number (fork of [idlesign/vininfo](https://github.com/idlesign/vininfo)).

### ◎ &nbsp;CURRENTLY

- Going deeper on Go: concurrency, services and tooling
- Matching more functions in the Ratchet & Clank decompilation, one `OK` at a time
- Query performance and schema design that doesn't fall over at scale
- Shipping side projects faster than I abandon them

<sub>Certified: [Learn Data Structures and Algorithms in Python](https://www.boot.dev/certificates/a5560aa2-9cc8-417c-acdd-6ac8d271fcc3), Boot.dev</sub>
