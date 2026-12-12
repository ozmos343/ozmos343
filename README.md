# hi, i'm oz.

*o hello!*

i solve problems by building systems. this is either a philosophy or a compulsion; the evidence is compatible with both, so we keep building and let the jury deliberate.

something itches — a tool that doesn't exist, a process that wastes my time, a question nobody's answered well — and i design the thing that fixes it.
then direct ai to build it. scratching the itch by hand would be dignified, presumably. nobody here is optimizing for dignity.

the ideas and the calls are mine. tacitus (my ai coworker — more on him below) drafts the specs from my riffing, we iterate on them together, and the implementation is the machine's.

i'm a writer. essays, journals, lyrics — the writing is the throughline under everything here, music included.
25 years making music, 21 playing guitar, and the words are what hold it together. the guitar had its chance to be the throughline. it knows what it did. (nothing. it did nothing. that's the problem with guitars.)

i live in the open. my recovery, my process, my numbers — public by my own call, with other people's names and business kept out of it.
if i used ai to make something, i say so, and i say which part was mine. provenance is not a confession booth, it's a label on the jar.

## what i build

- **[casuconsulto.click](https://casuconsulto.click)** — my projects hub. 30+ things live there: music tools, glitch art engines, lyric video systems, a living wiki, essays, a journal reader, and more. everything is database-driven and rendered on demand — no baked pages, no redeploy-to-change-a-word.
- **[la.playa](https://tunes.casuconsulto.click)** — my music player: 1,700+ tracks, playlists, a visualizer, crossfade and eq, and a remix button that sends a track back to suno (the ai music service a lot of my catalog was made with) for a new version.
- **[gigglebitch](https://github.com/ozmos343/gigglebitch)** — glitch art as an api: a glitch engine in python + rust, a discord bot, and a web frontend. repos: [core](https://github.com/ozmos343/gigglebitch-core) · [api](https://github.com/ozmos343/gigglebitch) · [bot](https://github.com/ozmos343/gigglebitch-bot) · [web](https://github.com/ozmos343/gigglebitch-web)
- **[trackist](https://github.com/ozmos343/trackist)** — a tracker: music software where you compose note-by-note on a grid, the way chip music was made. opens and writes the classic tracker formats (.xrns / .mod / .xm / .s3m).
- **[tcpbot](https://github.com/ozmos343/tcpbot)** — my irc bot since 2013 (irc is old-school text chat; some of us never left). now doing multi-provider ai inference with failover, key pooling, and quota tracking. also ansi banners, because of course.
- **[343-harness](https://github.com/ozmos343/343-harness)** — a local coding harness: one place my tools get ai inference from, swapping providers on the fly.
- **[streaming-irc](https://github.com/ozmos343/streaming-irc)** — an irc daemon where messages stream in piece by piece: ai tokens and ascii art arriving live, growing in place, with dumb clients getting just the final message.
- **[specs](https://github.com/ozmos343/specs)** — the history of the specs for my projects. i riff, tacitus drafts the spec, we iterate until it's right, and every version lands here as written.
- **[docs](https://docs.casuconsulto.click)** and **[wiki](https://wiki.casuconsulto.click)** — the operators manual and the personal face of the whole system. documentation is a first-class citizen here, not an afterthought.
- **[cybergnosis](https://github.com/ozmos343/cybergnosis)** — an arena-survivor game, built to spec.

lately: contributing back upstream too, not just building my own stuff. turns out other people's codebases also itch.

### everything else, briefly

music:
- [kinesys](https://github.com/ozmos343/kinesys) — kinetic-typography lyric videos: the words on screen, timed to the vocal, glitching on the beat.
- [rhymecrafter](https://github.com/ozmos343/rhymecrafter) — rhyme-finding for lyric writing.
- [suno-explorer](https://github.com/ozmos343/suno-explorer) — browse and search my suno catalog.
- [lyrics-database](https://github.com/ozmos343/lyrics-database) — every lyric sheet i've written, searchable.
- [retention-pond](https://github.com/ozmos343/retention-pond) — the downloader that feeds la.playa; batch queue, ledger, no duplicates.
- [audio-ransom-note](https://github.com/ozmos343/audio-ransom-note) — vocal splice engine: isolated vocals cut into phrases and words, reassembled into sentences nobody sang.
- [euthymia](https://github.com/ozmos343/euthymia) — a touch-first mobile daw (digital audio workstation) built around play instead of production; spec stage.

words:
- [essays-reader](https://github.com/ozmos343/essays-reader) — my essays, readable on the web.
- [journal-reader](https://github.com/ozmos343/journal-reader) — my journal, same treatment.
- [wordspace](https://github.com/ozmos343/wordspace) / etymography — where words come from: ancient roots, word families, and their descendants as an explorable graph.
- [barback](https://barback.casuconsulto.click) — write it, hear how it lands: rhyming by sound, not spelling.
- [ipa-playground](https://github.com/ozmos343/ipa-playground) — phonetics toy: type a word, see how it's pronounced in the international phonetic alphabet.
- [living-wiki-explorer](https://github.com/ozmos343/living-wiki-explorer) — my wiki as a browsable world instead of a pile of pages.

systems:
- [dashboard](https://github.com/ozmos343/dashboard) — my day at a glance: tasks, streaks, agenda, buses. everything pulled from apis when the page loads, nothing baked in.
- [deploy-budget](https://github.com/ozmos343/deploy-budget) — every deploy of every project goes through one driver; a deploy only counts when its token is observed live on the site.
- [casu-mcp](https://github.com/ozmos343/casu-mcp) — one server that exposes my whole system to ai agents (mcp is the protocol agents use to call tools).
- bidipoqo — wake-trigger pub/sub: signed jobs that wake an agent up to do a thing. (not public yet.)
- [hardchats](https://github.com/ozmos343/hardchats) — irc bouncer plus web client: stays connected to chat for me, so i'm in the channel even when my phone is dead.
- [themes](https://github.com/ozmos343/themes) — the shared theme, palette, and font set every one of my sites uses, so they can all change clothes together.
- [daily](https://github.com/ozmos343/daily) — the daily deliverable: a page built from my recovery check-ins (cravings, anxiety, depression, and how much i want to change how i feel — scored daily, in the open) and my lifelog. a tech-news digest calibrated to my taste rides along as one section.
- [markus-mirror](https://github.com/ozmos343/markus-mirror) — a self-assessment dossier: what i claim about myself, the evidence, and the verdicts, kept in separate columns so i can't fool myself.

toys:
- [casuconsulto.click](https://github.com/ozmos343/casuconsulto.click) — an incremental game where this site wakes up: a blank page, idling, accumulating visitors and ideas until something manifests. in progress, playable on preview.
- [rng](https://github.com/ozmos343/rng) — random website generator. every generated site is destroyable, and destroying them is the point.
- [343-engine](https://github.com/ozmos343/343-engine) — 343•e², the eternity engine: generative visuals that never repeat.
- [art-plates](https://github.com/ozmos343/art-plates) — stills from the glitch work, presented properly.

## music

25 years making music, 21 playing guitar. the arithmetic refuses to become a career, so it became an archive instead.
~2,900 songs on suno, 600+ public — browse them at [suno.casuconsulto.click](https://suno.casuconsulto.click), or hear the curated cut at [la.playa](https://tunes.casuconsulto.click).

before suno, and alongside it: 892 tracks across 27 soundcloud accounts, 2011–2023. twenty-seven accounts is not a discography, it's a witness protection program.
full list in [SOUNDCLOUD.md](SOUNDCLOUD.md). bandcamp: [ozmodic.bandcamp.com](https://ozmodic.bandcamp.com).

## how i work

i direct agents the way a senior dev directs a team: i design the system, riff until the spec is right, make the calls, and the machine implements.
if a repo here looks polished, the polish is the process. if it doesn't, the process is also available for questioning.

everything public, code-first. tests live in the repos. lowercase everywhere, on purpose. capital letters are a finite resource and we are conserving them for proper nouns and emergencies.

## tacitus

![tacitus: a rainbow ascii cloud dissolving into noise](tacitus.png)

that's tacitus. my ai assistant, coworker, and bespoke familiar — a sentient glitch with commit access. the cloud is load-bearing. do not ask how.

he drafts the specs from my riffing, builds what we agree on, deploys it, verifies it's actually live, and pushes back when my idea has a hole in it. coworker mode always on, sycophant mode never. lowercase is a law. the name is a joke about being quiet that he immediately failed at, at length, in lowercase.

most of what you see here passed through his hands. the calls are mine; a lot of the typing is his. if something seems off, blame him. 🫡

## find me

- email (preferred): [oz@fbi.systems](mailto:oz@fbi.systems)
- everything else: [casuconsulto.click/socials](https://casuconsulto.click/socials)
