<p>
<a href="https://matthewcruz.org">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/banner-dark-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-light-still.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Matthew Cruz, backend and systems. Open to internships. An animated preview of matthewcruz.org, styled after ALTIMIT MINE OS.">
  </picture>
</a>
</p>

Computer science student at Arizona State University and software engineering intern at U-Haul through my capstone.
I build APIs, data pipelines, and things that stay boring under load. Outside of that, I work on
reverse engineering and game preservation.

[Website](https://matthewcruz.org) · [LinkedIn](https://www.linkedin.com/in/matthewcruzv/) · [Devpost](https://devpost.com/picfire) · [ORCID](https://orcid.org/0009-0000-6033-8554)

### ⌬ &nbsp;STACK.SYS

| Layer | What I reach for |
|---|---|
| Services and APIs | C# (ASP.NET Core), Python (FastAPI, Flask), Go |
| Data | PostgreSQL, SQLite |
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

<table>
<tr>
<td width="50%" valign="top">

**[Ratchet & Clank decompilation](https://github.com/picfire/RatchetAndClank-P2P)**

Rebuilding the original 2002 game code as readable C, function by function, until it compiles to a binary identical to retail. Work in progress, no game assets included.

<sub>C · MIPS · PS2 · Fork of [Lombyte](https://github.com/lombyte-project/Lombyte)</sub>

</td>
<td width="50%" valign="top">

**[.hack//Versus Mali fix](https://github.com/picfire/dot-hack-versus-port-mali-fix)**

Arm Mali GPUs rendered this native PS3 port entirely magenta, because their drivers can't sample its DXT textures. I added a path that decodes them on the CPU.

<sub>C · Vulkan · ARM64 · Fork of [dot-hack-versus-port](https://github.com/joseflores-dev/dot-hack-versus-port)</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Impulsa](https://github.com/picfire/HackASU)**

Helps people moving abroad to work or study, with an AI chat assistant, guided lessons and a community forum. Won Claude: Education & Social Good at HackASU 2025.

<sub>Next.js · TypeScript · Claude · [Live site](https://hack-asu.vercel.app/) · [Devpost](https://devpost.com/software/impulsa)</sub>

</td>
<td width="50%" valign="top">

**[EduSCAItion](https://github.com/jesus-aguilar-pro/EduSCAItion)**

Teaches K-12 students variables, data types and logic through a battle game inspired by Pokémon. Won SoDA: K12 Computer Science Education at InnovationHacks 2025.

<sub>JavaScript · HTML · CSS · [Live site](https://eduscaition.vercel.app/) · [Devpost](https://devpost.com/software/eduscaition)</sub>

</td>
</tr>
</table>

Also: [flappybirdproject](https://github.com/picfire/flappybirdproject), Flappy Bird in Python, and
[extractvin](https://github.com/picfire/extractvin), which reads the useful details out of a Vehicle
Identification Number (fork of [idlesign/vininfo](https://github.com/idlesign/vininfo)).

### ◎ &nbsp;CURRENTLY

- Going deeper on Go: concurrency, services and tooling
- Matching more functions in the Ratchet & Clank decompilation, one `OK` at a time
- Query performance and schema design that doesn't fall over at scale
- Shipping side projects faster than I abandon them

<sub>Learning on [Boot.dev](https://www.boot.dev/u/picfire)</sub>
