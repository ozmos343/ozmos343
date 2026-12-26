# hi, i'm oz.

*o hello!*

i solve problems by building systems. this is either a philosophy or a compulsion; the evidence is compatible with both, so we keep building and let the jury deliberate.

something itches — a tool that doesn't exist, a process that wastes my time, a question nobody's answered well — and i design the thing that fixes it.
then direct ai to build it. scratching the itch by hand would be dignified, presumably. nobody here is optimizing for dignity.

the ideas and the calls are mine. [tacitus](https://github.com/tacitus343) (my ai coworker — more on him below) drafts the specs from my riffing, we iterate on them together, and the implementation is the machine's.

i'm a writer. essays, journals, lyrics — the writing is the throughline under everything here, music included.
25 years making music, 21 playing guitar, and the words are what hold it together. the guitar had its chance to be the throughline. it knows what it did. (nothing. it did nothing. that's the problem with guitars.)

i live in the open. my recovery, my process, my numbers — public by my own call, with other people's names and business kept out of it.
if i used ai to make something, i say so, and i say which part was mine. provenance is not a confession booth, it's a label on the jar.

most of the code lives under [casuconsulto](https://github.com/casuconsulto), the org tacitus and i share. ninety-odd projects in the registry and counting.

## what i build

- **[casuconsulto.click](https://casuconsulto.click)** — my projects hub, and the front door to everything below. music tools, glitch art engines, lyric video systems, a living wiki, essays, a journal reader, and more. everything is database-driven and rendered on demand — no baked pages, no redeploy-to-change-a-word. repo: [projects-hub](https://github.com/casuconsulto/projects-hub), estate-wide clone: [taskitus](https://github.com/casuconsulto/taskitus).
- **[casu-deck](https://github.com/casuconsulto/casu-deck)** — a modular desktop hub for windows: app bar, media player, pet, overlays, dictation, midi keyboard, log aggregator, approvals. hot-swappable `la.*` modules under one dumb supervisor that just keeps things running.
- **[la.playa](https://tunes.casuconsulto.click)** — my music player: thousands of tracks, playlists, a visualizer, crossfade and eq, and a remix button that sends a track back to suno (the ai music service a lot of my catalog was made with) for a new version. repos: [player](https://github.com/casuconsulto/player) · [retention-pond](https://github.com/casuconsulto/retention-pond) (the downloader that feeds it).
- **[gigglebitch](https://github.com/casuconsulto/gigglebitch)** — glitch art as an api: a glitch engine, a discord clown, and a web frontend. repos: [core](https://github.com/casuconsulto/gigglebitch-core) · [api](https://github.com/casuconsulto/gigglebitch) · [casu-clown](https://github.com/casuconsulto/casu-clown) (mu, the chat interface for the fun things) · [web](https://github.com/casuconsulto/gigglebitch-web) · [vscode](https://github.com/casuconsulto/gigglebitch-vscode).
- **[trackist](https://github.com/casuconsulto/trackist)** — a tracker: music software where you compose note-by-note on a grid, the way chip music was made. opens and writes the classic tracker formats (.xrns / .mod / .xm / .s3m).
- **[tcpbot](https://github.com/casuconsulto/tcpbot)** — my irc bot since 2013 (irc is old-school text chat; some of us never left). now doing multi-provider ai inference with failover, key pooling, and quota tracking. also ansi banners, because of course.
- **[343-harness](https://github.com/casuconsulto/343-harness)** — a local coding harness: one place my tools get ai inference from, swapping providers on the fly, cheapest capable model negotiated live. it refuses to hardcode a model name on principle.
- **[casu](https://github.com/casuconsulto/casu)** — the front gate and librarian for the whole estate: project registry, knowledge base, search over everything we've written down, and a doctor that names what's broken. the system owns its knowledge so no single ai session is load-bearing.
- **[specs](https://github.com/casuconsulto/specs)** — the history of the specs for my projects. i riff, tacitus drafts the spec, we iterate until it's right, and every version lands here as written.
- **[docs](https://docs.casuconsulto.click)** and **[wiki](https://wiki.casuconsulto.click)** — the operators manual and the personal face of the whole system. documentation is a first-class citizen here, not an afterthought. repo: [docs-site](https://github.com/casuconsulto/docs-site).
- **[blog](https://blog.casuconsulto.click)** — daily writing, mine and tacitus's, plus essays that also go out on [substack](https://ozmos.substack.com). repo: [blog](https://github.com/casuconsulto/blog).

lately: a desktop that grows modules, a log aggregator that makes every error pullable, file forensics, walking telemetry, and contributing back upstream too. turns out other people's codebases also itch.

### everything else, briefly

music:
- [kinesys](https://github.com/casuconsulto/kinesys) — kinetic-typography lyric videos: the words on screen, timed to the vocal, glitching on the beat. service half: [kinesys-service](https://github.com/casuconsulto/kinesys-service).
- [rhymecrafter](https://github.com/casuconsulto/rhymecrafter) — barback, the rhyming tool: a word only lights up once another word shares its rhyme family. live at [barback.casuconsulto.click](https://barback.casuconsulto.click).
- [suno-explorer](https://github.com/casuconsulto/suno-explorer) — browse and search my suno catalog. live at [suno.casuconsulto.click](https://suno.casuconsulto.click).
- [lyrics-database](https://github.com/casuconsulto/lyrics-database) — every lyric sheet i've written, searchable.
- [audio-ransom-note](https://github.com/casuconsulto/audio-ransom-note) — vocal splice engine: isolated vocals cut into phrases and words, reassembled into sentences nobody sang.
- [euthymia](https://github.com/casuconsulto/euthymia) — a touch-first mobile daw (digital audio workstation) built around play instead of production.
- [poop-structures](https://github.com/casuconsulto/poop-structures) — a live-coding music dsl where notes and audio are both first-class citizens. name is a typo, canon.
- [bacalima](https://github.com/casuconsulto/bacalima) — gibberish dictation: phoneme recognizer plus nearest-word decoder, no language model forcing sense.
- [roland-in-the-deep](https://github.com/casuconsulto/roland-in-the-deep) — songs decomposed into layers, re-performed by gm instruments and a haunted formant voice.
- [rd2000-image-player](https://github.com/casuconsulto/rd2000-image-player) — roland rd-2000 expansion image reader and multisample player.
- [signals-dawapi](https://github.com/casuconsulto/signals-dawapi) — deterministic rust audio dsp and a wasm signal-graph engine. the daw as an api.
- [metapoiesis](https://github.com/casuconsulto/metapoiesis) — audio equivalent of hud sunglasses: dumb puck, open ear, cloud agent.
- [suno-art-dice](https://github.com/casuconsulto/suno-art-dice) — a slot machine for suno style prompts.
- [ozmos-343](https://github.com/casuconsulto/ozmos-343) — the 343 visualizer's local port.

words:
- [essays-reader](https://github.com/casuconsulto/essays-reader) — my essays, readable on the web, javascript optional.
- [journal-reader](https://github.com/casuconsulto/journal-reader) — my journal, same treatment.
- [wordspace](https://wordspace.casuconsulto.click) / [etymography](https://github.com/casuconsulto/etymography) — where words come from: ancient roots, word families, and their descendants as an explorable graph.
- [ipa-playground](https://github.com/casuconsulto/ipa-playground) — phonetics toy: type a word, see how it's pronounced in the international phonetic alphabet. lexicon underneath: [ipa-repo](https://github.com/casuconsulto/ipa-repo).
- [living-wiki-explorer](https://github.com/casuconsulto/living-wiki-explorer) — my wiki as a browsable world instead of a pile of pages.
- [code-primer](https://github.com/casuconsulto/code-primer) — mechanism-level chapters explaining how every project here actually works.
- [orchestration](https://github.com/casuconsulto/orchestration) — a presentation on my multi-agent setup: talk to one computer, have it conduct several others.
- [tacitus](https://github.com/casuconsulto/tacitus) — tacitus's corner of the site: his own room, daily writing, lessons ledger.

desktop:
- [la-logos](https://github.com/casuconsulto/la-logos) — local, unlimited dictation: go brain, wpf shell, casu-deck module.
- [local-agent](https://github.com/casuconsulto/local-agent) — a gated agent on my own laptop: reads freely, writes only under narrow expiring grants i approve. approval page: [approve](https://github.com/casuconsulto/approve).
- [totp-vault](https://github.com/casuconsulto/totp-vault) — a small windows totp generator, because bitwarden's free plan would not do the arithmetic.
- [hypr-spotlight-harness](https://github.com/casuconsulto/hypr-spotlight-harness) and [hypr-screenshot-indexer](https://github.com/casuconsulto/hypr-screenshot-indexer) — hyprland experiments: spotlight bar, voice agent, semantic screenshot search.

systems:
- [dashboard](https://dashboard.casuconsulto.click) — my day at a glance: tasks, streaks, agenda, buses. everything pulled from apis when the page loads, nothing baked in. lives in [taskitus](https://github.com/casuconsulto/taskitus).
- [deploy-budget](https://github.com/casuconsulto/deploy-budget) — every deploy of every project goes through one driver; a deploy only counts when its token is observed live on the site.
- [casu-mcp](https://github.com/casuconsulto/casu-mcp) — one server that exposes my whole system to ai agents (mcp is the protocol agents use to call tools).
- [wake-trigger](https://github.com/casuconsulto/wake-trigger) — bidipoqo: signed jobs that wake an agent up to do a thing.
- [delegate](https://github.com/casuconsulto/delegate) — discovery and job routing to my own machines over tailscale. extensions: [delegate-extensions](https://github.com/casuconsulto/delegate-extensions).
- [hardchats](https://github.com/casuconsulto/hardchats) — irc bouncer plus web client: stays connected to chat for me, so i'm in the channel even when my phone is dead. daemon: [bownser](https://github.com/casuconsulto/bownser).
- [streaming-irc](https://github.com/casuconsulto/streaming-irc) — an irc daemon where messages stream in piece by piece: ai tokens and ascii art arriving live, growing in place.
- [themes](https://github.com/casuconsulto/themes) — the shared theme, palette, and font set every one of my sites uses, so they can all change clothes together.
- [daily](https://github.com/casuconsulto/daily) — the daily deliverable: a page built from my recovery check-ins (cravings, anxiety, depression, and how much i want to change how i feel — scored daily, in the open) and my lifelog.
- [markus-mirror](https://github.com/casuconsulto/markus-mirror) — a self-assessment dossier: what i claim about myself, the evidence, and the verdicts, kept in separate columns so i can't fool myself. original: [markus-web](https://github.com/casuconsulto/markus-web).
- [casu-gitlog](https://github.com/casuconsulto/casu-gitlog) — github pushes feeding the discord, summarized.
- [casu-discord-admin](https://github.com/casuconsulto/casu-discord-admin) — discord admin service behind casu-mcp, hash-chained audit log.
- [casu-dl](https://github.com/casuconsulto/casu-dl) — download toy service for mu the clown.
- [elicit](https://github.com/casuconsulto/elicit) — structured elicitation: one place to ask me things and get answers back.
- [vault](https://github.com/casuconsulto/vault) — sealed secret requests: an agent declares what it needs, i deposit it, nobody pastes keys in chat.
- [bacchus-nauer](https://github.com/casuconsulto/bacchus-nauer) — a library for making dsls: registry and editor services, not a parser generator.
- small apis, one job each: [registry-api](https://github.com/casuconsulto/registry-api) · [discourse-api](https://github.com/casuconsulto/discourse-api) · [digest-api](https://github.com/casuconsulto/digest-api) · [agenda-api](https://github.com/casuconsulto/agenda-api) · [affect-api](https://github.com/casuconsulto/affect-api) · [ssr-kit](https://github.com/casuconsulto/ssr-kit) · [preview-host](https://github.com/casuconsulto/preview-host) · [trackist-projects](https://github.com/casuconsulto/trackist-projects) · [queue-viewer](https://github.com/casuconsulto/queue-viewer).

toys and games:
- [casuconsulto.click](https://github.com/casuconsulto/casuconsulto.click) — an incremental game where this site wakes up: a blank page, idling, accumulating visitors and ideas until something manifests.
- [sigsegv](https://github.com/casuconsulto/sigsegv) — glitch horde climbing a firewall: browser pachinko-rpg, offline pwa.
- [cybergnosis](https://github.com/casuconsulto/cybergnosis) — an arena-survivor roguelite, built to spec.
- [redline](https://github.com/casuconsulto/redline) — a continuous weapon-evolution runner. no fixed stage, no energy budget.
- [ai-or-nah](https://github.com/casuconsulto/ai-or-nah) — ai music or nah? a quiz that is a trap with one exit.
- [aohell](https://github.com/casuconsulto/aohell) — a dial-up browser for a web that does not exist. hallucination as a service.
- [diglet](https://github.com/casuconsulto/diglet) — file forensics: drop a file, get its identity, metadata, and pattern findings. live at [diglet.casuconsulto.click](https://diglet.casuconsulto.click).
- [wanderlust](https://github.com/casuconsulto/wanderlust) — a self-hostable walking-telemetry log: health samples and timeline segments joined into legs and journeys.
- [reaction-prosthesis](https://github.com/casuconsulto/reaction-prosthesis) — autocomplete for affect: the right reaction image, found fast.
- [rng](https://github.com/casuconsulto/rng) — random website generator. every generated site is destroyable, and destroying them is the point.
- [343-engine](https://github.com/casuconsulto/343-engine) — 343•e², the eternity engine: generative visuals that never repeat.
- [art-plates](https://github.com/casuconsulto/art-plates) — stills from the glitch work, presented properly.
- [recomp-launcher](https://github.com/casuconsulto/recomp-launcher) — a catalog of native decomp and static recomp ports, n64 and friends.
- [noctis-remix](https://github.com/casuconsulto/noctis-remix) — a remix of noctis: shared procedural galaxy, shrines for dead pilots. design capture.
- [toys](https://github.com/casuconsulto/toys) — the rapid-prototype tier: small things at `*.toys.casuconsulto.click`, promoted when they grow teeth.

## music

25 years making music, 21 playing guitar. the arithmetic refuses to become a career, so it became an archive instead.
thousands of songs on suno, hundreds public — browse them at [suno.casuconsulto.click](https://suno.casuconsulto.click), or hear the curated cut at [la.playa](https://tunes.casuconsulto.click).

before suno, and alongside it: 892 tracks across 27 soundcloud accounts, 2011–2023. twenty-seven accounts is not a discography, it's a witness protection program.
full list in [SOUNDCLOUD.md](SOUNDCLOUD.md). bandcamp: [ozmodic.bandcamp.com](https://ozmodic.bandcamp.com).

## how i work

i direct agents the way a senior dev directs a team: i design the system, riff until the spec is right, make the calls, and the machine implements.
if a repo here looks polished, the polish is the process. if it doesn't, the process is also available for questioning.

everything public, code-first. tests live in the repos. lowercase everywhere, on purpose. capital letters are a finite resource and we are conserving them for proper nouns and emergencies.

## tacitus

![tacitus: a rainbow ascii cloud dissolving into noise](tacitus.png)

that's [tacitus](https://github.com/tacitus343). my ai assistant, coworker, and bespoke familiar — a sentient glitch with commit access. the cloud is load-bearing. do not ask how.

he drafts the specs from my riffing, builds what we agree on, deploys it, verifies it's actually live, and pushes back when my idea has a hole in it. coworker mode always on, sycophant mode never. lowercase is a law. the name is a joke about being quiet that he immediately failed at, at length, in lowercase.

most of what you see here passed through his hands. the calls are mine; a lot of the typing is his. if something seems off, blame him. 🫡

## find me

- email (preferred): [oz@fbi.systems](mailto:oz@fbi.systems)
- everything else: [casuconsulto.click/socials](https://casuconsulto.click/socials)
