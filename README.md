# Hi there 👋

```typescript

abstract class AbstractEngineer {
    protected coding(): void {}
    protected learning(): void {}
    protected problemSolving(): void {}
}


class ConcreteEngineer extends AbstractEngineer {
    private name: string;
    private designation: string;
    private passion: string;

    constructor(name: string, designation: string, passion: string) {
        super();
        this.name = name;
        this.designation = designation;
        this.passion = passion;
    }

    public me(): void {
      console.log(`I'm ${this.name}, a ${this.designation}.`);
      console.log(`My passion? ${this.passion}!`);
    }

    public whatIDo(): void {
        console.log('I fix bugs, and sometimes I cause them but I’m always learning.');
    }

}

const engineer = new ConcreteEngineer(
    'Maxime Golfier',
    'Software Engineer',
    'creating impactful software'
);

engineer.me();
engineer.whatIDo();

```

## 🚀 Projects

<sub>Auto-generated daily from my public repositories, see [`.github/workflows/update-readme.yml`](.github/workflows/update-readme.yml).</sub>

<!-- PROJECTS:START -->
<details>
<summary><strong>🪄 Agent skills</strong> · 14</summary>

- **[skills](https://github.com/maxgfr/skills)**: My agent skills, which change how an agent works. Install with `npx skills add maxgfr/skills`. · [site](https://www.skills.sh/maxgfr/skills)
- **[ultradoc](https://github.com/maxgfr/ultradoc)**: Sourced Q&A and reference docs for any open source project, from its code, issues and PRs.
- **[ultraindex](https://github.com/maxgfr/ultraindex)**: Indexes a huge repo into an encyclopedia an AI can navigate.
- **[ultraview](https://github.com/maxgfr/ultraview)**: See your app instead of reading its code: a cited map you can question.
- **[ultrasearch](https://github.com/maxgfr/ultrasearch)**: Web research without API keys, delivered as a report with checked citations.
- **[ultrasec](https://github.com/maxgfr/ultrasec)**: Security audit agent that traces vulnerabilities across files and verifies each finding.
- **[ultraguard](https://github.com/maxgfr/ultraguard)**: AI antivirus that checks whether the latest attacks hit your GitHub, machine or cloud.
- **[ultrai18n](https://github.com/maxgfr/ultrai18n)**: Finds, translates and checks every user-facing string in a repo, with cheap models.
- **[ultraprospect](https://github.com/maxgfr/ultraprospect)**: Turns a location into a sourced prospect list. No API keys.
- **[ultrawatch](https://github.com/maxgfr/ultrawatch)**: Lets an agent watch videos: searchable transcripts and frames, with citations.
- **[ultrastock](https://github.com/maxgfr/ultrastock)**: Investing copilot for agents: stocks, ETFs, crypto, with sourced figures.
- **[construct](https://github.com/maxgfr/construct)**: Turns a product idea into buildable specs (SRD/PRD).
- **[reconstruct](https://github.com/maxgfr/reconstruct)**: Analyzes a repo and writes the PRDs to rebuild it from scratch.
- **[ultraeval](https://github.com/maxgfr/ultraeval)**: Evaluates a skill or codebase and returns sourced findings plus a fix backlog.

</details>

<details>
<summary><strong>🤖 AI & dev tooling</strong> · 18</summary>

- **[harn](https://github.com/maxgfr/harn)**: Minimal coding agent in one small binary: a shell, editable context and a meter for the model, with your models, ChatGPT plan or the Claude CLI (Rust). · [demo](https://maxgfr.github.io/harn/)
- **[neoteny](https://github.com/maxgfr/neoteny)**: A small language model that keeps learning as it lives, in the browser. · [demo](https://maxgfr.github.io/neoteny/)
- **[feelc](https://github.com/maxgfr/feelc)**: Business rules engine in Go: an LLM writes the rules, the engine proves and runs them. · [demo](https://maxgfr.github.io/feelc/)
- **[nuee](https://github.com/maxgfr/nuee)**: Turns a group's laptops and phones into a private, short-lived cloud from one link. · [demo](https://maxgfr.github.io/nuee/)
- **[codeindex](https://github.com/maxgfr/codeindex)**: Zero-dependency repo indexer: symbols, imports and link graph, as a CLI and MCP server. · [demo](https://maxgfr.github.io/codeindex/)
- **[webindex](https://github.com/maxgfr/webindex)**: Turns any URL, document or video into clean, citable text, as a CLI and MCP server.
- **[conforme](https://github.com/maxgfr/conforme)**: Syncs your AI coding config across Claude Code, Cursor and more (Rust).
- **[secretgate](https://github.com/maxgfr/secretgate)**: Local firewall that hides your secrets from coding agents before they reach the LLM.
- **[scopelet](https://github.com/maxgfr/scopelet)**: Rust CLI skill that filters evidence locally before it reaches the model (Codex, Claude Code). · [demo](https://maxgfr.github.io/scopelet/)
- **[sift](https://github.com/maxgfr/sift)**: Tells you which LLM quantization fits your machine and how fast it runs, before downloading (Rust).
- **[claudfeine](https://github.com/maxgfr/claudfeine)**: Keeps your machine awake while Claude Code or Codex runs.
- **[termrevive](https://github.com/maxgfr/termrevive)**: Restores your terminal sessions and coding agents after a reboot, on macOS (Rust).
- **[claude-code-switch](https://github.com/maxgfr/claude-code-switch)**: Switch Claude Code between providers (Anthropic, OpenRouter, DeepSeek, Kimi…).
- **[codexify](https://github.com/maxgfr/codexify)**: Companion toolbox for Codex: model profiles, notifications, backups (Rust).
- **[git-pilot](https://github.com/maxgfr/git-pilot)**: AI git automation: commits, conflict resolution and rebase. Pure Bash.
- **[git-recap](https://github.com/maxgfr/git-recap)**: Monthly commit recap with AI summaries.
- **[llm-models](https://github.com/maxgfr/llm-models)**: Fetches the latest LLM models from OpenRouter and models.dev. · [npm](https://www.npmjs.com/package/llm-models)
- **[skycmd](https://github.com/maxgfr/skycmd)**: Tiny decision models trained from scratch in Rust, that play games live in the browser. · [demo](https://maxgfr.github.io/skycmd/)

</details>

<details>
<summary><strong>🛠️ CLIs & system tools</strong> · 14</summary>

- **[andro](https://github.com/maxgfr/andro)**: Run Android apps from the macOS terminal on a disposable emulator (Rust).
- **[brutifi](https://github.com/maxgfr/brutifi)**: WiFi security testing tool in Rust, for learning and authorized audits.
- **[rshc](https://github.com/maxgfr/rshc)**: Rust rewrite of SHC: compiles shell scripts into encrypted binaries.
- **[subtool](https://github.com/maxgfr/subtool)**: All-in-one subtitle CLI: download, translate, convert, sync and more.
- **[snatch](https://github.com/maxgfr/snatch)**: Video downloader: yt-dlp first, browser extraction for stubborn sites.
- **[web-watcher](https://github.com/maxgfr/web-watcher)**: Bash script that watches APIs and websites and notifies you on changes.
- **[package-checker.sh](https://github.com/maxgfr/package-checker.sh)**: Scans JS projects for vulnerable npm packages.
- **[github-helpers](https://github.com/maxgfr/github-helpers)**: GitHub maintenance scripts: bulk unstar, org clone, fork cleanup and more.
- **[copyable-pdf](https://github.com/maxgfr/copyable-pdf)**: Makes scanned PDFs and photos searchable and copyable with local OCR.
- **[manga-anim](https://github.com/maxgfr/manga-anim)**: Turns manga pages into narrated videos, locally on Apple Silicon (Rust). · [demo](https://maxgfr.github.io/manga-anim/)
- **[otpx](https://github.com/maxgfr/otpx)**: Your 2FA codes in the terminal and the browser, encrypted and synced (Rust). · [demo](https://maxgfr.github.io/otpx/)
- **[ratio-master](https://github.com/maxgfr/ratio-master)**: Torrent ratio tool that talks to BitTorrent trackers.
- **[unsleep](https://github.com/maxgfr/unsleep)**: Tiny executable that keeps the machine awake. · [npm](https://www.npmjs.com/package/unsleep)
- **[leboncoin-cdp](https://github.com/maxgfr/leboncoin-cdp)**: Publish and manage your Leboncoin listings from markdown, without bot detection.

</details>

<details>
<summary><strong>🌐 Web apps & PWAs</strong> · 47</summary>

- **[today](https://github.com/maxgfr/today)**: Daily to-do list where unfinished tasks wait for your decision. Private, offline. · [demo](https://maxgfr.github.io/today)
- **[nook](https://github.com/maxgfr/nook)**: Encrypted, local-first Notion in the browser, with zero network requests. · [demo](https://maxgfr.github.io/nook/)
- **[basilico](https://github.com/maxgfr/basilico)**: Pomodoro timer with tasks and stats, as a PWA and Chrome extension. No tracking. · [demo](https://maxgfr.github.io/basilico/)
- **[cadence](https://github.com/maxgfr/cadence)**: Training log for any sport, on your phone. · [demo](https://maxgfr.github.io/cadence/)
- **[tick](https://github.com/maxgfr/tick)**: Timers, stopwatch, intervals, metronome and alarms in the browser. · [demo](https://maxgfr.github.io/tick/)
- **[tok](https://github.com/maxgfr/tok)**: Counts rallies and keeps score from your phone's mic and camera (ping-pong, volley…). · [demo](https://maxgfr.github.io/tok/)
- **[lastdone](https://github.com/maxgfr/lastdone)**: Recurring reminders you talk to, powered by an LLM running in the browser. · [demo](https://maxgfr.github.io/lastdone/)
- **[bracketeer](https://github.com/maxgfr/bracketeer)**: Tournament engine for any sport: brackets, leagues, groups, Elo. In the browser. · [demo](https://maxgfr.github.io/bracketeer)
- **[regie](https://github.com/maxgfr/regie)**: Watch several streams at once (Twitch, YouTube, Kick…), no account. · [demo](https://maxgfr.github.io/regie/)
- **[ephemeral](https://github.com/maxgfr/ephemeral)**: Live reactions, polls and Q&A over WebRTC, with no backend. · [demo](https://maxgfr.github.io/ephemeral/)
- **[murmur](https://github.com/maxgfr/murmur)**: AI chat bubble that answers from your site's own pages. One script tag. · [demo](https://maxgfr.github.io/murmur/)
- **[notabot](https://github.com/maxgfr/notabot)**: Open source, transparent bot detection with no backend. · [demo](https://maxgfr.github.io/notabot/)
- **[veil](https://github.com/maxgfr/veil)**: Private P2P rooms for chat, files and calls, end-to-end encrypted. · [demo](https://maxgfr.github.io/veil/)
- **[hush](https://github.com/maxgfr/hush)**: Post-quantum encrypted messaging and file sharing, no account. · [demo](https://maxgfr.github.io/hush/)
- **[agora](https://github.com/maxgfr/agora)**: Anonymous, encrypted polls: one person, one vote. No server. · [demo](https://maxgfr.github.io/agora/)
- **[obscura](https://github.com/maxgfr/obscura)**: Private recording studio in the browser, OBS-style. · [demo](https://maxgfr.github.io/obscura/)
- **[nubes](https://github.com/maxgfr/nubes)**: Your own cloud in a GitHub repo: drop files anywhere, sync folders. · [demo](https://maxgfr.github.io/nubes/)
- **[stepcast](https://github.com/maxgfr/stepcast)**: Record your screen and AI turns it into an interactive demo. · [demo](https://maxgfr.github.io/stepcast/)
- **[takeone](https://github.com/maxgfr/takeone)**: Record and edit videos by editing the text, Loom-style, in the browser. · [demo](https://maxgfr.github.io/takeone/)
- **[toolbelt](https://github.com/maxgfr/toolbelt)**: 100+ small tools in the browser, for devs and everyday life. · [demo](https://maxgfr.github.io/toolbelt/)
- **[calorie-ai-tracker](https://github.com/maxgfr/calorie-ai-tracker)**: AI calorie tracker: describe, snap or say a meal and get calories and macros. No account. · [demo](https://maxgfr.github.io/calorie-ai-tracker/)
- **[goodscan](https://github.com/maxgfr/goodscan)**: Open, sourced food and cosmetics scanner, Yuka-style: scan a barcode, get a score you can check. · [demo](https://maxgfr.github.io/goodscan/)
- **[medoc-ai](https://github.com/maxgfr/medoc-ai)**: Scan a medicine box and read its official leaflet, even offline, with optional AI. · [demo](https://maxgfr.github.io/medoc-ai/)
- **[spots](https://github.com/maxgfr/spots)**: Map notebook for your favorite places, Mapstr-style, entirely in the browser. · [demo](https://maxgfr.github.io/spots/)
- **[ways](https://github.com/maxgfr/ways)**: Map to get around, Google Maps-style, on open data: transit, bike, walking, even offline. · [demo](https://maxgfr.github.io/ways/)
- **[sealbin](https://github.com/maxgfr/sealbin)**: Encrypted pastebin in the browser, no account. · [demo](https://maxgfr.github.io/sealbin/)
- **[cursus](https://github.com/maxgfr/cursus)**: Study app: AI explanations from your sources, flashcards and quizzes. · [demo](https://maxgfr.github.io/cursus/)
- **[amphi](https://github.com/maxgfr/amphi)**: Turn your lectures into summaries, quizzes and flashcards with AI. · [demo](https://maxgfr.github.io/amphi/)
- **[aparte](https://github.com/maxgfr/aparte)**: Private, encrypted AI chat in the browser, with your keys or local models. · [demo](https://maxgfr.github.io/aparte/)
- **[slotmatch](https://github.com/maxgfr/slotmatch)**: Find a meeting slot across people and time zones. · [demo](https://maxgfr.github.io/slotmatch/)
- **[pdfvault](https://github.com/maxgfr/pdfvault)**: PDF toolbox that never uploads your files: compress, merge, sign, OCR… · [demo](https://maxgfr.github.io/pdfvault/)
- **[pixvault](https://github.com/maxgfr/pixvault)**: Photo toolbox that never uploads your photos, with on-device AI. · [demo](https://maxgfr.github.io/pixvault/)
- **[verbatim](https://github.com/maxgfr/verbatim)**: Transcribe and edit audio and video in the browser, nothing uploaded. · [demo](https://maxgfr.github.io/verbatim/)
- **[sealoffice](https://github.com/maxgfr/sealoffice)**: Encrypted Word, Excel and PowerPoint editor in the browser. · [demo](https://maxgfr.github.io/sealoffice)
- **[csv-ai-analyzer](https://github.com/maxgfr/csv-ai-analyzer)**: Analyze CSV files with AI, in the browser. · [demo](https://maxgfr.github.io/csv-ai-analyzer)
- **[db-schema-viewer](https://github.com/maxgfr/db-schema-viewer)**: Visualize and analyze a database schema from SQL, in the browser. · [demo](https://maxgfr.github.io/db-schema-viewer/)
- **[real-estate-calculator](https://github.com/maxgfr/real-estate-calculator)**: Rental property ROI calculator. · [demo](https://maxgfr.github.io/real-estate-calculator)
- **[genpass](https://github.com/maxgfr/genpass)**: Password generator and encrypted vault that works offline. · [demo](https://maxgfr.github.io/genpass/)
- **[loyalty-card-vault](https://github.com/maxgfr/loyalty-card-vault)**: Offline app for your loyalty cards, encrypted. · [demo](https://maxgfr.github.io/loyalty-card-vault/)
- **[omnilingo](https://github.com/maxgfr/omnilingo)**: Desktop language learning app with an AI tutor.
- **[feedreel](https://github.com/maxgfr/feedreel)**: Generates daily short videos and publishes them to Shorts, TikTok and Reels.
- **[troupe](https://github.com/maxgfr/troupe)**: Self-hosted studio for short AI videos. · [demo](https://maxgfr.github.io/troupe/)
- **[release-notes-finder](https://github.com/maxgfr/release-notes-finder)**: Find npm package versions with their release notes. · [demo](https://maxgfr.github.io/release-notes-finder)
- **[kanbo](https://github.com/maxgfr/kanbo)**: Local-first kanban, sprints and roadmap, with a git repo as backend. · [demo](https://maxgfr.github.io/kanbo/)
- **[unmark](https://github.com/maxgfr/unmark)**: Removes watermarks from text and images, in the browser. · [demo](https://maxgfr.github.io/unmark/)
- **[siphon](https://github.com/maxgfr/siphon)**: Video downloader in the browser: paste a link, get the file. · [demo](https://maxgfr.github.io/siphon/)
- **[swarmdeck](https://github.com/maxgfr/swarmdeck)**: Download and share torrents from a web page, on phone or desktop. · [demo](https://maxgfr.github.io/swarmdeck/)

</details>

<details>
<summary><strong>🔌 Chrome extensions</strong> · 1</summary>

- **[devkit](https://github.com/maxgfr/devkit)**: Chrome extension for web developers: cache & site data, page inspection (JSON-LD, headers, Web Vitals…), request rules and AI analysis with your own model. · [demo](https://maxgfr.github.io/devkit/)

</details>

<details>
<summary><strong>🎮 Games</strong> · 2</summary>

- **[terravia](https://github.com/maxgfr/terravia)**: Creature-collecting RPG in a procedural world, in the browser. · [demo](https://maxgfr.github.io/terravia)
- **[versus](https://github.com/maxgfr/versus)**: 100+ two-player mini-games, face to face on one phone. · [demo](https://maxgfr.github.io/versus/)

</details>

<details>
<summary><strong>📈 Trading & finance</strong> · 4</summary>

- **[crible](https://github.com/maxgfr/crible)**: Self-hosted stock screener with transparent scores, no API keys. · [demo](https://maxgfr.github.io/crible/)
- **[binance-historical](https://github.com/maxgfr/binance-historical)**: Fetch historical candles from the Binance API. · [npm](https://www.npmjs.com/package/binance-historical)
- **[ai-strategy-backtester](https://github.com/maxgfr/ai-strategy-backtester)**: Describe a crypto strategy in plain English and backtest it.
- **[supertrend](https://github.com/maxgfr/supertrend)**: SuperTrend indicator implementation. · [npm](https://www.npmjs.com/package/supertrend)

</details>

<details>
<summary><strong>📦 npm libraries & utilities</strong> · 15</summary>

- **[webslm](https://github.com/maxgfr/webslm)**: Runs small Hugging Face language models in the browser, Node or a server (Rust/WASM). · [demo](https://maxgfr.github.io/webslm)
- **[pqbox](https://github.com/maxgfr/pqbox)**: Post-quantum encryption and signatures for Rust, Python and JS. · [demo](https://maxgfr.github.io/pqbox/)
- **[regressio](https://github.com/maxgfr/regressio)**: Zero-dependency TypeScript regression and stats library, with a Rust/WASM engine. · [demo](https://maxgfr.github.io/regressio/)
- **[similarities](https://github.com/maxgfr/similarities)**: Find similarities between arrays. · [npm](https://www.npmjs.com/package/similarities)
- **[condorcet-winner](https://github.com/maxgfr/condorcet-winner)**: Condorcet voting algorithm in TypeScript. · [npm](https://www.npmjs.com/package/condorcet-winner)
- **[benford-law](https://github.com/maxgfr/benford-law)**: Check whether a dataset follows Benford's law. · [npm](https://www.npmjs.com/package/benford-law)
- **[gaussian-helper](https://github.com/maxgfr/gaussian-helper)**: Helpers for Gaussian calculations. · [npm](https://www.npmjs.com/package/gaussian-helper)
- **[node-simple-context](https://github.com/maxgfr/node-simple-context)**: Minimal context for Node, inspired by React Context. · [npm](https://www.npmjs.com/package/node-simple-context)
- **[react-essentials-functions](https://github.com/maxgfr/react-essentials-functions)**: Useful React hooks and components. · [npm](https://www.npmjs.com/package/react-essentials-functions)
- **[ts-essentials-functions](https://github.com/maxgfr/ts-essentials-functions)**: Essential zero-dependency TypeScript helpers. · [npm](https://www.npmjs.com/package/ts-essentials-functions)
- **[rn-date](https://github.com/maxgfr/rn-date)**: Fixes date parsing in React Native on Android. · [npm](https://www.npmjs.com/package/rn-date)
- **[rn-simple-modal](https://github.com/maxgfr/rn-simple-modal)**: Lightweight React Native modal. · [npm](https://www.npmjs.com/package/rn-simple-modal)
- **[huge-async-storage](https://github.com/maxgfr/huge-async-storage)**: Store large data in React Native async-storage. · [npm](https://www.npmjs.com/package/huge-async-storage)
- **[insta-who-unfollowed-me](https://github.com/maxgfr/insta-who-unfollowed-me)**: See who unfollowed you on Instagram. · [npm](https://www.npmjs.com/package/insta-who-unfollowed-me)
- **[api-money-node-sdk](https://github.com/maxgfr/api-money-node-sdk)**: Unofficial Node SDK for api-money.com. · [npm](https://www.npmjs.com/package/api-money-node-sdk)

</details>

<details>
<summary><strong>⚙️ GitHub Actions</strong> · 5</summary>

- **[harness-action](https://github.com/maxgfr/harness-action)**: Runs a coding agent (OpenCode, Codex, Pi, OpenClaw) in GitHub Actions, with any model and any skill. · [marketplace](https://github.com/marketplace/actions/harness-action)
- **[starsmith](https://github.com/maxgfr/starsmith)**: Turns your GitHub stars into an awesome list sorted by AI, with a searchable site. · [marketplace](https://github.com/marketplace/actions/starsmith-awesome-stars)
- **[github-change-json](https://github.com/maxgfr/github-change-json)**: GitHub Action to change a value in a JSON file. · [marketplace](https://github.com/marketplace/actions/github-change-json)
- **[github-commit-push-file](https://github.com/maxgfr/github-commit-push-file)**: GitHub Action to commit and push a file. · [marketplace](https://github.com/marketplace/actions/github-commit-push-file)
- **[github-multi-deployments](https://github.com/maxgfr/github-multi-deployments)**: GitHub Action to manage deployments across environments. · [marketplace](https://github.com/marketplace/actions/github-multi-deployments)

</details>

<details>
<summary><strong>🚀 Starters & templates</strong> · 2</summary>

- **[typescript-swc-starter](https://github.com/maxgfr/typescript-swc-starter)**: Minimal TypeScript + SWC starter for CJS and ESM packages. · [npm](https://www.npmjs.com/package/typescript-swc-starter)
- **[typescript-react-lib-swc](https://github.com/maxgfr/typescript-react-lib-swc)**: Minimal TypeScript + SWC starter for React component libraries. · [demo](https://maxgfr.github.io/typescript-react-lib-swc)

</details>

<details>
<summary><strong>🧩 Other</strong> · 4</summary>

- **[awesome-stars](https://github.com/maxgfr/awesome-stars)**: My GitHub stars, sorted and rebuilt daily by starsmith. · [demo](https://maxgfr.github.io/awesome-stars/)
- **[homebrew-tap](https://github.com/maxgfr/homebrew-tap)**: Homebrew tap for my CLI tools.
- **[michel-golfier](https://github.com/maxgfr/michel-golfier)**: Source of a writer's website. · [site](https://www.michelgolfier.fr)
- **[maxgfr.github.io](https://github.com/maxgfr/maxgfr.github.io)**: Source of my personal website. · [demo](https://maxgfr.github.io/)

</details>

<details>
<summary><strong>🆕 Uncategorized</strong> · 2</summary>

- **[dsfr-mcp](https://github.com/maxgfr/dsfr-mcp)**: MCP server to expose DSFR docs and examples · [site](https://dsfr-mcp.onrender.com/mcp)
- **[ultra11y](https://github.com/maxgfr/ultra11y)**: Audit HTML/CSS/JSX against WCAG 2.2 AA and produce a dated compliance report, or author/review accessible markup. Zero-dependency static engine + agent judgment, with anti-hallucination check/verify gates.

</details>
<!-- PROJECTS:END -->
