# Nexum

Desktopový klient pro [Matrix](https://matrix.org) — Avalonia UI, C# / .NET 10,
běží na Linuxu, Windows i macOS.

Cílem je funkční parita s Elementem a UX blízké Discordu. Postavený nad
vlastním [MatrixSDK](https://git.action-games.cz/kikizc/MatrixSDK).

> **Tohle GitHub repo je jen vizitka.** Vývoj probíhá na vlastním self-hosted
> Forgeju — zdrojový kód, issues i releasy jsou tady:
> **[git.action-games.cz/kikizc/MatrixClient](https://git.action-games.cz/kikizc/MatrixClient)**

## Stažení

Nejnovější vydání (self-contained — nic se nedoinstalovává, obsahuje i .NET
runtime a nativní knihovny):

**[→ Poslední release](https://git.action-games.cz/kikizc/MatrixClient/releases/latest)**

| Platforma | Co stáhnout |
|---|---|
| Windows | `Nexum-Setup.msi` (instalátor) nebo `.zip` |
| Linux x64 | `.tar.gz` — rozbal a spusť `./install.sh` |

## Co umí

**Komunikace** — místnosti a spaces, DM, vlákna, reakce, edity, odpovědi,
mazání, připnuté zprávy, hlasování, přeposílání, samolepky, vlastní emoji,
markdown se zvýrazněním syntaxe, autocomplete, slash příkazy.

**Šifrování** — E2EE oběma směry, SAS verifikace, cross-signing, záloha
klíčů, šifrované přílohy, lokální vyhledávání v šifrované historii.

**Hovory a média** — 1:1 audio hovory (WebRTC), hlasové zprávy s waveformem,
sdílení polohy, náhledy odkazů a médií, přehrávání videa.

**Ovládání a UX** — quick switcher (Ctrl+K), skok na datum/zprávu, read
receipts, notifikace, multi-account, export chatu, automatické aktualizace.

**Vzhled** — 10 barevných palet, volitelná akcentní barva, barvy jmen
uživatelů, tmavý motiv.

**Jazyky** — čeština a angličtina, přepínatelné za běhu.

Podrobný changelog je v [CHANGELOG.md](CHANGELOG.md).

## Vývoj s pomocí AI

Tenhle projekt vzniká ve spolupráci s AI — konkrétně s Claude (Anthropic) přes
Claude Code. Netají se to, protože pro někoho je to podstatná informace a nemá
ji dolovat z commit historie.

## Stav

Osobní projekt v aktivním vývoji. Zatím bez licence — pokud bys to chtěl
použít, ozvi se.
