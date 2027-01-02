# Awesome Indie Creator Tools

A structured, verified directory of tools for indie creators and independent game developers — organized by workflow, not by hype. Every entry is data (`data/tools.json`), checked by CI, with pricing model, platforms, the problem it solves, who it fits, and the date it was last verified.

## How to use this list

- **Pick by workflow stage**: making the thing, captioning it, writing it, publishing it, measuring it, or giving your agent skills.
- **Prefer open-source / free tier first** unless a paid tool clearly saves you a weekend.
- **Check the Verified date** and the official source before committing; pricing and terms change.
- Search locally: `node tools/search.mjs subtitle`, `node tools/search.mjs --category distribution --pricing revenue-share`

## Inclusion criteria

A tool is listed only if it: actually works today; has an official site or repository (not a pure ad/landing page); is open-source or has a usable free tier, or is a major distribution channel; and solves a concrete creator workflow problem. Excluded: engagement-farming, policy-evading or scraping-abuse tools, vaporware, and link farms. Descriptions are original one-liners, not copied marketing copy. Unknown pricing is marked `unknown`, never guessed.

## Tools

<!-- TOOLS:START -->
### Make games

| Tool | Pricing | Platforms | Solves | Best for | Verified |
|---|---|---|---|---|---|
| [Godot Engine](https://godotengine.org/) | open-source | Windows, macOS, Linux, Web | Build 2D/3D games in one editor and export to web and desktop without royalties. | Indie devs who want a full engine, not just a library | 2026-12-31 |
| [Phaser](https://phaser.io/) | open-source | Web | Ship 2D browser games fast with scenes, physics, input and tilemaps built in. | JS/TS developers making HTML5 games | 2026-12-31 |
| [GDevelop](https://gdevelop.io/) | freemium | Windows, macOS, Linux, Web | Make 2D games with visual events instead of code, then export to web and stores. | Beginners and no-code creators | 2026-12-31 |
| [Defold](https://defold.com/) | free | Windows, macOS, Linux, Web | Keep web/mobile game builds tiny with a Lua engine built for small downloads. | Casual and portal game developers | 2026-12-31 |
| [PixiJS](https://pixijs.com) | open-source | Web | Render fast 2D WebGL graphics when you want to build your own game layer. | Web developers who need rendering, not a full engine | 2026-12-31 |
| [Three.js](https://threejs.org) | open-source | Web | Add 3D scenes to the browser without writing raw WebGL. | Web developers making 3D games or showcases | 2026-12-31 |
| [PlayCanvas](https://playcanvas.com) | freemium | Web | Edit and publish 3D web games from a browser-based editor. | Teams that want cloud editing for 3D web projects | 2026-12-31 |
| [Construct](https://www.construct.net/) | freemium | Web | Prototype 2D games quickly with event sheets in the browser. | Non-programmers and rapid prototypers | 2026-12-31 |
| [LDtk](https://ldtk.io/) | open-source | Windows, macOS, Linux | Design 2D levels with auto-tiling and typed entities, then export JSON/PNG for your engine. | 2D indie devs making platformer or top-down games | 2026-12-31 |
| [Motion Port](https://lz020316.github.io/motion-port/) | open-source | Web | Convert a Rive state machine into a single JSON GDevelop extension so switches can be toggled from event actions; free in the browser, MIT-licensed, exporter supports top-level inputs (official site and repo). | GDevelop creators who want Rive state-machine animation without writing animation code | 2026-12-31 |
| [Tiled](https://www.mapeditor.org/) | open-source | Windows, macOS, Linux | Edit tile maps and annotate levels with objects and custom properties, then export the open TMX format into any engine; free and open source (official site). | 2D indie devs who need a dedicated level editor instead of hand-coding maps | 2026-12-31 |
| [Ren'Py](https://www.renpy.org/) | open-source | Windows, macOS, Linux, Android, iOS | Write visual novels and life-sim games in an easy script language with Python for complex logic; open source and free for commercial use (official site). | Story-first creators shipping visual novels without building an engine | 2026-12-31 |
| [Bevy](https://bevy.org/) | open-source | Windows, macOS, Linux, Web | Build data-driven games in Rust with a parallel ECS, no license fees or sales cuts; free and open source under MIT/Apache-2.0 (official site). | Rust developers who want a code-first engine instead of an editor | 2026-12-31 |
| [Twine](https://twinery.org/) | open-source | Windows, macOS, Linux, Web | Create interactive nonlinear stories visually and publish straight to HTML, extending with variables, CSS and JavaScript when ready; open source, commercial use allowed (official site). | Writers and narrative designers prototyping branching stories with no code | 2026-12-31 |

### Video & captions

| Tool | Pricing | Platforms | Solves | Best for | Verified |
|---|---|---|---|---|---|
| [Shotcut](https://shotcut.org/) | open-source | Windows, macOS, Linux | Edit vertical short videos and generate speech-to-text subtitles locally. | Short-video creators avoiding subscriptions | 2026-12-17 |
| [Kdenlive](https://kdenlive.org/en/) | open-source | Windows, macOS, Linux | Do multicam/proxy editing and Whisper or VOSK subtitles in one editor. | Creators outgrowing simple editors | 2026-12-17 |
| [OpenShot](https://www.openshot.org/) | open-source | Windows, macOS, Linux | Make simple cuts and title cards without learning a pro editor. | Beginners making occasional videos | 2026-12-17 |
| [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit) | open-source | Windows, macOS, Linux | Fix subtitle timing, convert formats and transcribe with local Whisper engines. | Creators who ship SRT/VTT files | 2026-12-17 |
| [Buzz](https://github.com/chidiwilliams/buzz) | open-source | Windows, macOS, Linux | Transcribe audio/video offline to TXT, SRT or VTT with Whisper. | Creators who cannot upload footage to cloud tools | 2026-12-17 |
| [LosslessCut](https://github.com/mifi/lossless-cut) | open-source | Windows, macOS, Linux | Trim long recordings instantly without re-encoding quality loss. | Anyone cutting highlights from long footage | 2026-12-17 |
| [Whisper](https://github.com/openai/whisper) | open-source | Windows, macOS, Linux | Run speech recognition locally as a scriptable step in a caption pipeline. | Developers automating subtitle generation | 2026-12-17 |
| [SpokesX Multilingual Video Localization Calculator](https://www.spokesx.com/tools/multilingual-video-localization-calculator) | free | Web | Models 8-locale Latin and CJK script expansion, spoken duration trim targets, and 9:16 caption CPL safe-zone caps locally before rendering multi-market videos. | Indie creators and lean teams adapting short-form videos across international markets | 2026-12-18 |
| [SpokesX Video Thumbnail & Poster Contrast Checker](https://www.spokesx.com/tools/video-thumbnail-poster-contrast-checker) | free | Web | Audits WCAG 2.2 AA/AAA title contrast across 16:9, 9:16, 4:5, and 1:1 safe zones and generates zero-CLS HTML5 poster markup locally without uploading files. | Indie creators and web teams shipping accessible video thumbnails and HTML5 posters | 2026-12-19 |
| [Qiayan Subtitle Cues to Timed JSONL](https://tools.qiayanai.com/tools/subtitle-cues-to-timed-jsonl/) | free | Web | Turn SRT or WebVTT cues into timed JSONL chunks so editors can index transcripts without losing the source timing. | Video editors building a searchable transcript index | 2026-12-19 |
| [OpenCreator](https://github.com/krillinai/OpenCreator) | open-source | Windows, macOS | Apache-2.0 local AI creator workbench (formerly KrillinAI): video translation/dubbing, subtitles, image-text and short-video scripts in one workspace; bring your own model keys | Creators who want local, all-in-one video translation, dubbing and captions | 2026-12-19 |
| [OpenCaptions](https://github.com/leogaudin/opencaptions) | freemium | iOS, macOS, Web, Self-hosted | Local speech models generate word-by-word animated captions; export burned-in video plus SRT/VTT/JSON, no subscription (AGPL engine, one-time Pro app) | Short-video creators who want animated captions without uploading footage | 2026-12-19 |
| [auto-editor](https://github.com/WyattBlue/auto-editor) | open-source | Windows, macOS, Linux | Automatically cuts silent or static sections by audio loudness/motion (Unlicense, public domain); exports timelines for Premiere Pro, DaVinci Resolve, Shotcut and Kdenlive | Video creators who want silence/dead-air removed automatically before manual editing | 2026-12-20 |
| [Vibe](https://github.com/thewh1teagle/vibe) | open-source | Windows, macOS, Linux | Local offline transcription with Whisper-family models (MIT); exports SRT/VTT/TXT/DOCX with speaker diarization, no account or upload | Creators who need offline transcripts/subtitles without uploading audio | 2026-12-20 |
| [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | open-source | CLI, MCP | Trim supplied gameplay or product-demo footage, add captions and render a reviewable MP4 from an editable project folder. | Indie creators who already use a coding agent | 2026-12-21 |
| [YouTube Transcript Export](https://microsoftedge.microsoft.com/addons/detail/glplffbabkidmgboinalcdjelenheall) | unknown | Microsoft Edge | Save a YouTube video's existing caption track as a local TXT, Markdown, SRT or VTT file from the browser; it does not transcribe audio when no captions exist. | Creators who need existing captions as a file for notes, quotes or editing | 2026-12-22 |
| [CueBento](https://a88132100.github.io/RowReceipt/cuebento/) | freemium | Web | Turn SRT or WebVTT cues into a transparent MOV overlay plus a separate WAV of timed sound effects for an editing timeline; free exports are limited, a paid edition raises the limits. | Short-form editors comfortable with a Traditional Chinese interface | 2026-12-22 |
| [SpokesX Video Transcript & SRT/VTT Converter](https://www.spokesx.com/tools/video-transcript-srt-vtt-converter) | free | Web | Convert between SRT and WebVTT, auto-time plain scripts, shift cue timestamps and plan audio-description gaps, running locally in the browser; listed under the site's free tools (the separate AI video studio is paid). | Video editors and accessibility producers who need caption files converted or checked | 2026-12-23 |
| [FrameSafeKit](https://framesafekit.com/) | free | Web | Preview 2026 TikTok/Reels/Shorts safe zones locally in the browser, download transparent PNG overlay guides for the editing timeline, plus thumbnail preview, bitrate and script-reading-time calculators; free, no signup, footage never uploaded (official site). | Short-form creators framing TikTok/Reels/Shorts so captions and graphics avoid platform UI | 2026-12-24 |
| [VidTidy](https://vidtidy.cn/) | freemium | Web | AI-erase burned-in subtitles or boxed regions from uploaded video, extract spoken transcripts and restore quality in the browser; new accounts get 50 free credits, subtitle removal then costs 60 credits/minute (1 credit approx CNY 0.01, official site). | Creators cleaning up their own recorded video before re-editing or reposting | 2026-12-25 |
| [ImgAI Video Scene Detection](https://imgai.ai/video-scene-detection) | free | Web | Find cuts in a short video locally in the browser (no upload or sign-in, up to 120 s / 150 MB), compare the opening three seconds with the full edit, check the waveform and save a timed storyboard JPG/CSV for the next shoot (official page). | Short-video creators checking pacing and planning a reshoot | 2026-12-30 |

### Write novels

| Tool | Pricing | Platforms | Solves | Best for | Verified |
|---|---|---|---|---|---|
| [novelWriter](https://novelwriter.io) | open-source | Windows, macOS, Linux | Draft a novel as plain-text scene files that work well with Git backups. | Novelists who want files they fully own | 2027-01-02 |
| [Manuskript](https://www.theologeek.ch/manuskript/) | open-source | Windows, Linux | Outline with index cards, character sheets and the snowflake method. | Planners switching from Scrivener-style tools | 2027-01-02 |
| [bibisco](https://bibisco.com) | freemium | Windows, macOS, Linux | Plan characters, scenes and storylines with guided interview questions. | Character-driven fiction writers | 2027-01-02 |
| [Zettlr](https://zettlr.com) | open-source | Windows, macOS, Linux | Write long Markdown manuscripts with citations and Pandoc export. | Research-heavy authors and academics | 2027-01-02 |
| [Pandoc](https://pandoc.org) | open-source | Windows, macOS, Linux | Convert manuscripts between Markdown, DOCX, EPUB, HTML and PDF in one command. | Authors publishing in multiple formats | 2027-01-02 |
| [Quarry](https://thestoryshack.com/writer/novel-writing-software/) | freemium | Web | Draft a novel chapter by chapter with character and place profiles in a quick-reference panel beside the scene; free access with allowances, Premium $5/month or $25/year for more capacity (official page). | Novelists who draft in chapters and keep character and place notes | 2027-01-02 |
| [kindling](https://kindlingwriter.com/) | open-source | Windows, macOS, Linux | Draft scenes with beats, characters and outline beside the page; imports Scrivener/yWriter/Plottr/novelWriter and exports DOCX/EPUB/Markdown. Free, MIT, no premium tier (official download page). | Plotters and outliners writing long-form fiction | 2027-01-02 |
| [Draftline](https://draftline.ink/) | open-source | Windows, macOS, Linux | Desktop novel studio from first draft to print-ready PDF/EPUB/DOCX, with a character codex built from the manuscript, continuity review and local read-aloud; MIT, no account (official site). | Indie authors finishing a whole novel offline through to print layout | 2027-01-02 |
| [NEO](https://github.com/hughhowey/neo) | open-source | Windows, macOS, Linux | Distraction-free book writing with a bookshelf library, automatic chapter numbering, index-card outlining and a bin for cut passages; plain local files, no account, MIT (official repo). | Authors who want a minimal writing surface and local files | 2027-01-02 |
| [Sigil](https://sigil-ebook.com/sigil/) | open-source | Windows, macOS, Linux | Edit and package EPUB 2/3 ebooks with code/preview views, a TOC generator, metadata editor and regex find-and-replace before publishing to stores; GPLv3 (official site). | Self-publishers who need to polish an EPUB before release | 2027-01-02 |
| [yWriter](https://spacejock.com/yWriter7.html) | free | Windows | Break a novel into chapters and scenes with characters, locations and plot notes tracked beside the draft, then export EPUB/Mobi; free to download and use, optional registration (official page). | Windows novelists who think in chapters and scenes | 2027-01-02 |
| [calibre](https://calibre-ebook.com/about) | open-source | Windows, macOS, Linux | Convert, edit and catalog ebooks in all major formats and sync them to e-readers; completely free and open source (official about page). | Self-publishers converting a finished manuscript between ebook formats | 2027-01-02 |
| [Obsidian](https://obsidian.md/pricing) | freemium | Windows, macOS, Linux, iOS, Android | Write and link local Markdown notes and drafts with graph view and full-text search; app free without limits and no sign-up, optional Sync $4/user/month and Publish $8/site/month billed annually (official pricing page). | Writers keeping research notes and drafts as local Markdown files | 2027-01-02 |

### Publish & distribute

| Tool | Pricing | Platforms | Solves | Best for | Verified |
|---|---|---|---|---|---|
| [itch.io](https://itch.io) | revenue-share | Web | Publish a game page instantly, sell copies or take donations, set your own platform cut. | Indies who want zero gatekeeping | 2026-12-28 |
| [CrazyGames](https://developer.crazygames.com) | revenue-share | Web | Reach a large browser-game audience through test launch then full launch. | HTML5 devs chasing portal traffic | 2026-12-28 |
| [Poki](https://developers.poki.com) | revenue-share | Web | Get curated placement on a major web portal, usually with web exclusivity. | Polished games that can trade exclusivity for reach | 2026-12-28 |
| [Playgama](https://developer.playgama.com) | revenue-share | Web | Upload once with one SDK and syndicate to a partner portal network. | Devs who want many portals from one build | 2026-12-28 |
| [GameDistribution](https://gamedistribution.com) | revenue-share | Web | Syndicate an HTML5 game to publisher sites through their SDK. | Devs adding one more non-exclusive channel | 2026-12-28 |
| [Y8](https://developer.y8.com) | revenue-share | Web | List browser games on a long-running portal with ad revenue share. | Casual game developers diversifying portals | 2026-12-28 |
| [FairValid](https://fairvalid.com/) | freemium | Web, REST API, MCP | Check creator mailing-list addresses before exporting an email campaign while preserving each original CSV row. | Independent creators preparing subscriber lists | 2026-12-28 |
| [IAP Screenshot Check](https://iapscreenshot.com/) | free | Web | Validate App Store Connect in-app purchase review screenshot dimensions client-side before submission without uploading files. | iOS app & game developers preparing App Store IAP submissions | 2026-12-28 |
| [TrimGuard KDP](https://trimguard.deepfundai.com/) | freemium | Web | Preflight and losslessly fix a KDP interior PDF locally in the browser, with a free full-book check, first 5 repaired pages and a 300 DPI cover spine template; full export is $9.90 for 3 books or $29 lifetime (official page). | Self-publishers preparing print interiors and covers for Amazon KDP | 2026-12-28 |
| [Maestro LinkedIn Ad Mockup Generator](https://maestrogtm.com/linkedin-ad-mockup/) | free | Web | Preview a single-image LinkedIn ad in desktop and mobile layouts and export PNG mockups locally in the browser; free, no LinkedIn Ads account or payment needed, and the preview is an estimate, not official Campaign Manager rendering (official page). | Creators showing a sponsor how a LinkedIn ad will look before approval | 2026-12-28 |
| [Etsy Fee Calculator](https://etsy-fee-calculator-six.vercel.app/) | free | Web | Break down every Etsy fee line by line (listing, transaction, payment processing, Offsite Ads) and see what a sale actually leaves, free with no sign-up (official page; submitted in PR #21 by its builder, disclosed). | Indie sellers pricing handmade or digital goods on Etsy | 2026-12-28 |
| [Sofia](https://www.sofia-post.com/en) | freemium | Web, WhatsApp | Turn a product photo into editable captions for several networks and schedule them without switching between social apps; free to start with no card, Lite plan $9/month (official page; submitted in PR #22 by its builder, disclosed) | Independent creators managing social posts from a phone | 2026-12-28 |
| [Indiely](https://getindiely.com/) | free | Web | Free Steam launch workspace: analyze a public store page, design capsule art in every Steam format, preview it on a simulated shelf, A/B test variants with the community and follow a launch checklist, no Steam login needed (official site) | Indie game developers preparing a Steam page and launch | 2026-12-28 |
| [Adnelo](https://adnelo.app/en/tools) | freemium | Web | Ten free no-sign-up checks for a launch: website SEO/meta/Open Graph, App Store and Google Play listing limits, AI-search readiness, plus fix prompts formatted for Codex, Cursor or Claude Code (official tools page) | Indie makers shipping a website or mobile app who want concrete pre-launch fixes | 2026-12-28 |
| [Stripe Fee Calculator](https://stripe-fee-calculator-six.vercel.app/) | free | Web | Work out what Stripe keeps and what a sale actually leaves at US standard rates (2.9% + 30c domestic, +1.5% international, +1% conversion, ACH 0.8% capped at $5), or what to charge to net an exact amount; free, no sign-up (official page; submitted in PR #25 by its builder, disclosed). | Indie creators and sellers taking card payments through Stripe | 2026-12-29 |
| [Whatnot Fee Calculator](https://whatnot-fee-calculator-fawn.vercel.app/) | free | Web | Estimate Whatnot commission by category and four-week sales tier plus payment processing on the buyer total, and see the payout or the break-even price for a target amount; free, no sign-up (official page; submitted in PR #26 by its builder, disclosed). | Indie live sellers pricing cards, TCG, fashion or coins on Whatnot | 2026-12-29 |
| [Steam Page Audit](https://steampageaudit.com/) | freemium | Web | Paste a public Steam store URL for a free score and top issue in about a minute, no signup; a $29 one-time report adds your percentile vs 596 upcoming benchmark pages, a wishlist estimate range, competitor set, price band and launch window, and $149 adds human-reviewed paste-ready copy (official site). | Indie game developers preparing a Steam page and wishlist push | 2026-12-30 |
| [LabelTrim Pro](https://labeltrim.deepfundai.com/) | freemium | Web | Crop carrier label PDFs (Poshmark, Vinted A4, InPost, Evri, eBay, Etsy, USPS and more) to exact 4x6 vector labels locally in the browser with zero uploads; free for 5 exports a day, Lifetime Pro is $14.99 once (early bird, standard $19) for 10-200 label batches, SKU note strips and a pick list (official page). | Indie sellers printing 4x6 thermal shipping labels for marketplace orders | 2026-12-30 |
| [EU EPR Cost Calculator](https://eu-epr-cost-calculator-azure.vercel.app/) | free | Web | Estimate yearly EU packaging EPR registration plus eco-fees per country (Germany EUR149/yr, France EUR190/yr, Spain EUR199/yr published all-in prices) and what blocking a country saves, free with no sign-up; registration links go to a provider and a referral fee may apply (official page). | Indie sellers shipping physical goods to EU buyers | 2026-12-30 |
| [TikTok Shop Fee Calculator](https://tiktok-shop-fee-calculator.pages.dev/) | free | Web | Work out TikTok Shop referral fee (6% standard, 5% selected categories), creator commission, payout and break-even price per sale, free with no sign-up (official page; community submission #31, builder-disclosed). | Indie sellers and creators pricing products on TikTok Shop | 2027-01-01 |

### Data & ledgers

| Tool | Pricing | Platforms | Solves | Best for | Verified |
|---|---|---|---|---|---|
| [Umami](https://github.com/umami-software/umami) | open-source | Web, Self-hosted | See traffic, referrers and events without cookies or consent banners. | Creators tracking their own sites and game pages | 2026-12-28 |
| [Plausible](https://github.com/plausible/analytics) | open-source | Web, Self-hosted | Get one-page privacy-friendly analytics instead of a heavy GA setup. | Solo creators who only need the headline numbers | 2026-12-28 |
| [Metabase](https://github.com/metabase/metabase) | open-source | Web, Self-hosted | Turn your own database of sales/plays into dashboards without writing SQL. | Indies keeping earnings data in a database | 2026-12-28 |
| [PostHog](https://github.com/PostHog/posthog) | freemium | Web, Self-hosted | Combine product analytics, funnels, replay and feature flags in one platform. | Tool/game makers measuring in-product behavior | 2026-12-28 |
| [Apache Superset](https://github.com/apache/superset) | open-source | Web, Self-hosted | Explore SQL data and build charts when spreadsheets stop scaling. | Data-heavy creators with a warehouse | 2026-12-28 |
| [GoatCounter](https://www.goatcounter.com/) | open-source | Web, Self-hosted | Count pageviews and referrers with a lightweight, privacy-friendly analytics tool, hosted free for reasonable use or self-hosted. | Indie creators who want simple traffic stats without tracking visitors | 2026-12-28 |
| [B2B Influencers](https://b2binfluencer.marketing/for-creators/) | freemium | Web | Research brands that sponsor creators in your niche and compare published sponsorship asking prices before pitching. | Newsletter writers and podcasters preparing a sponsorship proposal | 2026-12-28 |
| [Pug](https://pug.sh/) | open-source | Web, Self-hosted | Open-source product analytics with trends, funnels, retention and per-person profiles; self-host free with no event limit, or use the cloud free tier of 100k events a month (official pricing page) | Indie makers who outgrow pageview counters and want funnel/retention data without per-seat pricing | 2026-12-28 |
| [Rybbit](https://rybbit.com/) | open-source | Web, Self-hosted | Open-source cookieless web and product analytics with an 11 KB script: autocapture, session replay, funnels, journeys and Core Web Vitals in one dashboard, plus an MCP server so an agent can query traffic; self-host free or use the EU cloud from $13/month billed annually at 100k pageviews with a 7-day trial (official pricing page). | Indie creators who want GA depth without cookies or consent banners | 2026-12-30 |
| [OpenPanel](https://openpanel.dev/) | open-source | Web, Self-hosted | Open-source web and product analytics (funnels, retention, cohorts, revenue tracking, cookieless) as a Mixpanel alternative; self-host free with no event limit, or EU cloud from $2.50/month charged by events only with unlimited websites, members and dashboards and a 30-day no-card trial (official pricing page). | Indie makers who want Mixpanel-style funnels and retention without per-seat pricing | 2026-12-30 |
| [Matomo](https://matomo.org/) | open-source | Web, Self-hosted | Privacy-first analytics with unsampled data, funnels, heatmaps, session recordings and A/B testing; download the on-premise version free and self-host with full data ownership, or use the paid cloud with a free trial (official site). | Creators who need full GA-style reporting with complete data ownership | 2026-12-30 |

### Agent skills

| Tool | Pricing | Platforms | Solves | Best for | Verified |
|---|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | open-source | Codex, Claude Code, Cursor | Teach a coding agent everyday engineering craft: TDD, review, specs. | Developers using coding agents daily | 2027-01-01 |
| [obra/superpowers](https://github.com/obra/superpowers) | open-source | Codex, Claude Code, Cursor | Force an agent through design, plan, test and review before shipping. | Devs tired of agents coding before thinking | 2027-01-01 |
| [anthropics/skills](https://github.com/anthropics/skills) | open-source | Claude Code, Codex | Get official document skills (docx/pdf/pptx/xlsx) and the skills spec itself. | Anyone authoring or using agent skills | 2027-01-01 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | open-source | Codex, Claude Code, Cursor | Add production-grade engineering workflows to a coding agent. | Web developers shipping with agents | 2027-01-01 |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | open-source | Codex, Claude Code, Cursor | Apply React and web-design best practices through agent skills. | Frontend developers using agents | 2027-01-01 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | open-source | Codex, Claude Code, Cursor | Install a large all-in-one agent harness and skill toolbox at once. | Power users who want everything pre-wired | 2027-01-01 |
| [Maestro Video Skill](https://github.com/AceDataCloud/Skills/tree/main/skills/maestro-video) | paid | Claude Code, Codex | Turn a brief and approved reference media into a captioned draft and revise the same production by task ID. | Independent creators producing narrated video drafts from a brief | 2027-01-01 |
| [MartLLM plugin for Claude](https://github.com/AL-Global-Org/martllm-claude-plugin) | paid | Claude Code, Claude Desktop, claude.ai | Generate pictures, videos, voice-overs, music and 3D models from a Claude session on one prepaid account; each request's price is shown before it runs and failed requests are not billed, and model prices can be read with no account (official repo README). | Indie creators generating pictures, video, voice-overs and music inside Claude sessions | 2027-01-01 |
| [skills.sh](https://skills.sh/) | free | Claude Code, Codex, Cursor, Web | Discover agent skills on a leaderboard ranked by anonymous install telemetry and install them into Claude Code, Codex, Cursor and 70+ other agents with the open-source npx skills CLI; browsing and installing are free (official docs). | Creators who want to find proven skills instead of browsing repos one by one | 2027-01-01 |
| [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) | open-source | Claude Code, Codex, Cursor, Gemini CLI | Browse a hand-picked, MIT-licensed directory of 1000+ agent skills from official dev teams and the community, compatible with Claude Code, Codex, Gemini CLI, Cursor and more (official repo). | Indie devs who want vetted official-team skills rather than bulk-generated lists | 2027-01-01 |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | open-source | Claude Code | Install Claude Code agents, commands, skills, hooks, MCPs and settings from an open MIT-licensed catalog (aitmpl.com) with one CLI command instead of wiring each component by hand (official repo). | Claude Code users who want ready-made components beyond skills alone | 2027-01-01 |
<!-- TOOLS:END -->

## Our projects

Transparency note: the maintainer's own projects are **not** mixed into the directory above. They live separately: convergent-save, caption-lint, story-state-check, creator-ledger and indie-creator-skills under the same GitHub account.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). One tool per PR, with evidence links.

## License

MIT for the directory data and tooling. Listed tools keep their own licenses and trademarks.
