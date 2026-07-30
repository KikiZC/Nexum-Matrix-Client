# Changelog

Plné poznámky k vydání (včetně kontrolních součtů a assetů) jsou na
[Forgejo releases](https://git.action-games.cz/kikizc/MatrixClient/releases).

## v1.1.1 — 2026-07-30

- Oprava přihlašování na Windows ("Unable to create child window for native
  control host") — chyběla deklarace podporovaných verzí OS v `app.manifest`
- Srovnaný vzhled dialogu aktualizace: stejně široká tlačítka, seznam změn
  jako skutečný bullet list, zbytečné druhé zavírací tlačítko pryč
- Windows: Defender/SmartScreen může hlásit "Neznámý vydavatel" — appka
  zatím nemá kód podepsaný certifikátem. Klikni "Další informace" → "Přesto
  spustit".

## v1.1.0 — 2026-07-30

- Klikací odkazy ve zprávách (dřív jen podtržený text bez reakce na klik)
- Malý náhled odkazu pod zprávou (host, titulek, popis, obrázek/GIF) —
  u nešifrovaných místností
- Automatické aktualizace: ikonka v levé liště, popup s "Co je nového",
  volitelný plně automatický režim v Nastavení → Rozšířené

## v1.0.0 — 2026-07-27

První stabilní vydání. Avalonia UI, C# / .NET 10, postavené nad vlastním
[MatrixSDK](https://git.action-games.cz/kikizc/MatrixSDK).

**Komunikace** — místnosti a spaces, DM, vlákna, reakce, edity, odpovědi,
mazání, připnuté zprávy, hlasování (MSC3381), captions (MSC2530),
přeposílání, samolepky, vlastní emoji (MSC2545), animované GIFy, markdown
se zvýrazněním syntaxe, autocomplete (`@lidi`, `:emoji`, `#místnosti`),
slash příkazy, emoji picker.

**Šifrování** — E2EE oběma směry, SAS verifikace zařízení, cross-signing,
záloha klíčů, SSSS recovery klíč, šifrované přílohy, lokální vyhledávání
v šifrované historii.

**Hovory a média** — 1:1 audio hovory (WebRTC přes SIPSorcery, TURN z
homeserveru), hlasové zprávy (MSC3245) s waveformem, sdílení polohy
(MSC3488), náhledy médií, přehrávání videa.

**Ovládání a UX** — quick switcher (Ctrl+K), skok na datum (MSC3030), skok
na zprávu, read receipts, typing indikátory, notifikace, multi-account,
vlastní status a presence, export chatu do HTML, cache zpráv,
den-separátory, stavové události v chatu.

**Vzhled** — 10 barevných palet (Slate, Element, VS, GitHub, One Dark,
Tokyo Night, Catppuccin, Nord, Dracula, Gruvbox) ve světlé i tmavé
variantě, volitelná akcentní barva, barvy jmen uživatelů i po
jednotlivcích, hover toolbar u zpráv.

**Jazyky** — čeština a angličtina, přepínatelné za běhu.

Známá omezení: macOS balíček není součástí vydání (libolm pro macOS se musí
sestavit přímo na Macu), inline přehrávání videa vyžaduje systémově
nainstalovaný VLC.
