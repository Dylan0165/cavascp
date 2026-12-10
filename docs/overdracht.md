# Overdracht: portfolio en dashboard

Voor een nieuwe chat. Alles wat je moet weten om verder te gaan zonder het
gesprek van gisteren.

## Wat dit project is

`/home/ubuntu/cavascp` is een Node-project (Node 24, **geen npm-pakketten**) dat
draait op een mini-pc. Het heeft vier gezichten:

1. **Canvas-koppeling en dashboard** op poort 8787. Toont portfolio-opdrachten,
   deadlines, criteria-dekking en documenten. Beveiligd met een wachtwoord.
2. **Stagebot** (onderdeel van het dashboard, `/stage`): bedrijven zoeken,
   mailen, antwoorden lezen en opvolgen voor de stage in 2027.
3. **Vault** (`vault/`): markdown-notities met alle portfolio-teksten. Hieruit
   worden de Word-documenten gemaakt.
4. **Los inlever-dashboard** op poort 8792: één pagina met per Portflow-collectie
   de leeswijzer, de bewijsbeschrijvingen en de downloads.

## Waar alles staat

| Wat | Waar |
|---|---|
| Dashboard (met login) | `http://dsh-harness.tail13dd48.ts.net:8787` |
| Stagebot | `.../stage` |
| Los inlever-dashboard | `http://dsh-harness.tail13dd48.ts.net:8792` |
| Repository | <https://github.com/Dylan0165/cavascp> |
| Vault-notities | `vault/Portfolio/` en `vault/Documentatie/` |
| Word-documenten | naast de markdown, maar **niet in git** |
| Diensten | `systemctl --user status cavascp portfolio-site` (beide enabled) |

Opnieuw genereren van de Word-bestanden:

```
node tools/md-naar-docx.mjs --alles
```

Dat gebruikt de Krava-generator (`mcp/lib/docx.mjs`): omslag, inhoudsopgave,
genummerde koppen, tabellen met gevulde kopregel, kop- en voettekst.

## De portfolio-opdracht

Minor AI (V-OL-MAIFS), tweede review. Inleveren als **Portflow-snapshot**.

- **Deadline tweede review: 13 november 2026, 22:59.**
- Derde review: 11 december 2026. Eindbeoordeling: 17 januari 2027.
- **Let op:** de midterm review van INTERN5-T-CMK (10 november) en de eerste
  review (29 september) staan in Canvas nog op *open*. Die zijn ouder en wegen
  zwaar.

Zes criteria, elk 0 tot 4 punten: Responsible AI for Society, Data & Knowledge
Stewardship, Model Interaction & Adaptation, Professional Standard, Personal
Leadership, AI-Augmented Learning.

## De feedback die je moet oplossen

Geert-Jan van Ouwendorp, 4 november, na de eerste poging:

> "De producten zijn sterk. Wat ontbreekt is ordening en verantwoording: er is
> geen leeswijzer, geen beschrijving bij het bewijs en geen reflectie. Het
> RAG-verslag is herkenbaar AI-gegenereerd, zonder uitleg over hoe je het proces
> hebt aangestuurd."

Scores toen: 1, 2, 2, 1, 1 en **0** van de 4. Samen 7 van de 24.

## Wat er nu klaar is

| Document | Woorden | Waar |
|---|---|---|
| Leeswijzer orientatie | 261 | `vault/Portfolio/Leeswijzer orientatie.md` |
| Leeswijzer klantproject | 239 | `vault/Portfolio/Leeswijzer klantproject.md` |
| Leeswijzer persoonlijk project | 242 | `vault/Portfolio/Leeswijzer persoonlijk project.md` |
| Ik en de minor | 625 | `vault/Portfolio/Ik en de minor.md` |
| Reflectie semester | 854 | `vault/Portfolio/Reflectie semester.md` |
| Reflectie Studio040 | 399 | `vault/Portfolio/Reflectie Studio040.md` |
| Reflectie cavascp | 513 | `vault/Portfolio/Reflectie cavascp.md` |
| Bewijsbeschrijvingen | 830 | `vault/Portfolio/Bewijsbeschrijvingen.md` |
| Documentatie cavascp | 688 | `vault/Documentatie/cavascp documentatie.md` |
| Documentatie Studio040 | 714 | `vault/Documentatie/studio040 documentatie.md` |

De leeswijzers verwijzen met `@` naar de **echte** namen in Portflow. Die zijn
gelezen uit Portflow zelf op 13 november.

## Wat er in Portflow staat (gelezen, niet geraden)

**orientatie** (6 bewijsstukken): `Ik en de mino.docx`,
`Reflectie semester.docx`, `Flascards.zip`, `Verslag RAG-assistent.docx`,
`startopdract`, `flashcards`.

**klantproject** (4): `Studio040 tool`,
`AI-Editor-Presentatie-DylanSchuurman.pptx`, `Reflectie Studio040.docx`,
`Indruk klantopdrachten Dylan Schuurman.docx`.

**Persoonlijk project** (2): `CanvasMCP en Dashboard`,
`canvas mcp documentatie.docx`.

**Het probleem:** `Flascards.zip` en `flashcards` hangen aan **alle zes** de
leeruitkomsten. Een bewijsstuk dat alles aantoont, toont niets aan. Bij
`klantproject` hebben drie leeruitkomsten nog niets, en `Persoonlijk project`
heeft er nul.

Verder hebben twee bestandsnamen een typefout (`Ik en de mino.docx`,
`startopdract`). De leeswijzers gebruiken die namen letterlijk, want `@` werkt
alleen met de exacte naam.

## Wat er nog moet gebeuren

1. **Leeruitkomsten losmaken** in Portflow: per leeruitkomst één of twee
   bewijsstukken, niet alles aan alles.
2. **De drie leeswijzers plakken** in de collection descriptions (staan op het
   losse dashboard met een kopieerknop).
3. **Snapshot maken en inleveren.**
4. **De rolzin in de Studio040-reflectie controleren**: er staat nu dat Dylan de
   technische lijn op zich nam (architectuur, modelkoppeling, controles).
5. **Studio040-app op GitHub**: wacht op de zip van zijn laptop. Uploaden via het
   dashboard onder *Documenten*, dan uitpakken, README schrijven, repo
   `studio040-ai-editor` aanmaken. Heeft geen haast meer.

## Hoe je Portflow uitleest (als dat weer nodig is)

Portflow is `portfolio.drieam.app`, alleen bereikbaar via een Canvas LTI-start.

- Chromium met CDP draait op **127.0.0.1:9224** (Playwright-profiel
  `KravaDoc/data/reddit-venster/profile`), daar zit zijn Canvas-sessie in.
- Open eerst `https://fhict.instructure.com/accounts/1/external_tools/23360?launch_type=global_navigation&toolId=portfolio-23360`
  in de **page**-target.
- De app zelf is een **iframe-target** met url `https://portfolio.drieam.app/...`.
  Verbind daarmee en lees `document.body.innerText`.
- Direct naar `portfolio.drieam.app` navigeren geeft "Er ging iets mis"; de LTI
  start is verplicht.

Canvas ligt op het nieuwe domein `fontysict.instructure.com`; het oude
`fhict.instructure.com` wordt uitgefaseerd.

## Afspraken en voorkeuren

- Alles in het Nederlands, en geen lange streepjes in de teksten (het
  koppelteken voor samenstellingen mag wel).
- Documentatie houdt hij kort: 1000 tot 1500 woorden, bij de kern, bronnen
  kloppend.
- Bij elke keuze: wat, waarom, en **wat je ervoor opgaf**. Dat laatste miste en
  daar ging de beoordeling op stuk.
- Kritisch blijven: een sectie "waar ik kritisch op ben" voordat de beoordelaar
  het vindt.
- Reflection: ongeveer 2 A4, en de semesterreflectie blijft een doorlopend
  document dat per inlevermoment wordt aangevuld.

## Technische valkuilen

- De sessiesleutel van het dashboard staat in `data/.sessie`; die overleeft een
  herstart (eerder niet, dat logde hem steeds uit).
- De poorten 8788, 8790 en 8791 zijn bezet door de Portflow-bridge
  (`python3 bridge/server.py`). Het inlever-dashboard gebruikt daarom 8792.
- GitHub-token staat in `~/.gh-token` (mode 600), git-credentials in
  `~/.git-credentials`. Pushen werkt zonder vragen.
- De Word-bestanden zijn bewust uit git gehouden (`.gitignore`); de markdown is
  de bron.
- Tests: `node stagebot/test-*.mjs`, `ov/test-ov.mjs`, `dashboard/test-*.mjs`.
