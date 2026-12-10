---
name: Pending skill content updates
description: Tracked upstream changes that may warrant skill updates but haven't been applied yet
type: project
originSessionId: cd2d192d-978f-4a72-a852-fcfecda20e42
---
### geo-meta: MDTO and SHACL validation (identified 2026-03-26)

Upstream Geonovum/Metadata-handreiking added MDTO (Metagegevens Duurzaam Toegankelijke Overheidsinformatie) content and SHACL-based DCAT validation guidance. The geo-meta skill doesn't mention MDTO yet.

Recommended updates:
- Add MDTO to the standaarden overzicht as a related standard
- Add section on relationship between ISO 19115, DCAT-AP-NL, and MDTO
- Expand validation section with SHACL validation for DCAT metadata

### geo / geo-model: missing Geonovum thematic standards (identified 2026-04-03)

Comparison of geonovum.nl/geo-standaarden page with geo skills revealed gaps. Core standards are well covered, but several Geonovum workstreams are absent:

- **Medium priority**: Omgevingswet (TPOD) and RO Standaarden - major Geonovum activities, users may ask about these
- **Low priority**: Additional sectormodellen not in geo-model: IMKL, IMEV, IMG, BRO, Informatiemodel Bestuurlijke Gebieden
- **Low priority**: CRS (coordinaatreferentiesystemen), Geo op het web

### ls-api: ADR 2.2.0 — DONE 2026-09-01

ADR v2.2.0 vastgesteld op 2026-06-02 (gitdocumentatie/publicatie/api/adr/2.2.0/). Skill wees drie maanden lang nog naar v2.1.0. Bijgewerkt in skills-standaarden#807:
- Signing en Encryption zijn **normatief** geworden onder sectie *Normative modules* (`/core/modules/signing`, `/core/modules/encryption`). De skill vermeldde beide als draft — statusfout, want ze zijn verplicht bij ondertekende/versleutelde payloads.
- Geospatial: `/core/geospatial` → `/core/modules/geospatial`.
- Transport Security-ambiguïteit uit v2.1.0 opgelost: geen leeswijzer-vermelding en geen `API-mod-transport-security`-verwijzing meer; eisen in sectie 2.11.
- Beide conflicten in ls-api/conflicts.md als opgelost gemarkeerd (niet verwijderd, historie blijft navolgbaar).

**Les:** de monitoring signaleert upstream commits/tags, maar niet dat een DEF-publicatie op gitdocumentatie is verschenen. Controleer bij twijfel `gitdocumentatie.logius.nl/publicatie/<domein>/<slug>/` direct; dat is de bron van waarheid voor DEF-versies, niet de GitHub-tag.

### ls-iam: Authorization Decision Log OpenTelemetry refactor — DONE 2026-04-30

ADL werkversie gerefactored in PR #21 / commit a910e4d (2026-04-28) naar OpenTelemetry-vorm.
Oude flat record (timestamp/type/request/response, ISO8601 timestamp) vervangen door OTel-shape:
trace_id, span_id, parent_span_id, event_name (5 vaste waarden uit AuthZEN APIs),
timestamp uint64 ms, status enum (Unset/Ok/Error), attributes.adl.core.* source-references vs
body voor raw payloads. FSC-veld is nu adl.fsc.transaction_id.
Skill-update gemerged in skills-standaarden#574.

### ls-iam: SAML-spec vastgesteld v1.0.0 — DONE 2026-06-04

st-saml-spec vastgesteld op 2026-06-01 als versie 1.0.0 (repo commit "Publiceer versie 1.0.0 #14"; develop weer werkversie via #16). Geen GitHub-tag/Release en nog geen gitdocumentatie-pagina; published ReSpec op github.io toont "Vastgestelde versie 1.0.0". Skill-update in skills-standaarden#685: SKILL.md DEF-kolom → v1.0.0 (link naar github.io zolang gitdocumentatie ontbreekt), conflicts.md sectie 1c toegevoegd. Herbeoordeel DEF-link zodra gitdocumentatie-pagina verschijnt.

### inet-web/inet-api: Internet.nl v1.11.0 TLS changes — DONE 2026-04-22

v1.11.0 released 2026-04-22. Documentatie toegevoegd in PR developer-overheid-nl/skills-internet#168:
- inet-web/reference.md: sectie *Renegotiation en OCSP (NCSC 2025-05)*
- inet-api/reference.md: tabel *TLS-velddetails sinds v1.11.0 (API v2.7.0)*

### geo-api: ogc-checker versie-pin — DONE 2026-08-31

ogc-checker liep van v1.1.0 naar v1.3.0. Versie-pin bijgewerkt op beide plekken in geo-api/SKILL.md en een CLI-sectie toegevoegd voor het `--standard` / `--version` model (PR skills-geo#318). Inhoudelijk relevant: sinds v1.2.0 selecteert `--standard ogc-api-processes` de goedgekeurde 1.0 (18-062r2) in plaats van de 2.0-draft; vanaf v1.3.0 vereist de CLI Node 22+.

Let op: de vorige triage-ronde noteerde dat PR #306 de pin naar v1.1.0 zou hebben bijgewerkt, maar in de praktijk stond er nog v1.1.0 terwijl upstream al op v1.3.0 zat. Controleer bij een volgende ogc-checker-tag of de pin daadwerkelijk in het bestand staat, niet alleen in de PR-beschrijving.

### ls-egov / ls-logboek: gearchiveerde Logius-repos — DONE 2026-08-31

Logius archiveerde in augustus 2026 e-procurement, basisfactuur-rijk, basisorder-rijk (ls-egov) en logboek-dataverwerkingen-demo (ls-logboek). Gemarkeerd in de repo-tabellen en conflicts.md (PR skills-standaarden#801). Bij de demo staat nu ook een waarschuwing bij de start-instructies in reference.md, omdat Logius zelf meldt dat de demo verouderd is.

### ls-egov: Digimelding tijdzone — DONE 2026-08-31

Digimelding-Koppelvlakspecificatie commit e418b72 (#14) legt vast dat alle tijdstempels van en naar Digimelding tijdzone `Europe/Amsterdam` hebben, niet UTC. Opgenomen in ls-egov/SKILL.md (PR skills-standaarden#801).

### skills-standaarden: lychee SNI-exclude — DONE 2026-08-31, met openstaande actie

`gitdocumentatie.logius.nl` uitgesloten in `.lychee.toml` (PR skills-standaarden#802) omdat het certificaat CN `logius.nl` heeft en de hostnaam niet dekt; lychee (rustls) breekt af waar curl doorgaat. **Openstaande actie:** melden bij Logius zodat het certificaat de hostnaam gaat dekken, daarna de exclude verwijderen. Zolang de exclude er staat, worden 33 DEF-publicatielinks niet meer gecontroleerd.

### Forum beslisboom: ontbrekende standaarden — OPEN, gemeld 2026-08-31

Een betrokkene bij het Forum Standaardisatie meldt dat het Forum Standaardisatie nu een beslisboom heeft met een standaardenoverzicht, en dat het MOZa-team met een quick scan een aantal standaarden vond die in de skills ontbreken. Nog niet uitgezocht welke. Vraagt om een gap-analyse van de Forum-beslisboom tegen de bestaande skills (ls, inet, geo, nerds).

### ls-dk / ls-iam / ls-api: DEF-versies gelijkgetrokken — DONE 2026-09-17

Logius wees op 2026-09-15 de *latest*-verwijzing van het OIN-Stelsel terug van v3.0.1 naar **v2.2.2** (publicatie-commit dc90a94). Niet omdat een release werd teruggedraaid, maar omdat de verwijzing naar een **versie ter vaststelling** wees: "In plaats van dat we verwijzen naar de versie ter vaststelling verwijzen we nu weer naar de laatste definitieve versie." Zowel v3.0.0 als v3.0.1 hebben `specStatus: VV`, geen DEF. De skills presenteerden v3.0.0 sinds maart 2026 dus ten onrechte als vastgesteld (PR #845, gecorrigeerd in PR #847).

Een audit van alle 30 gitdocumentatie-verwijzingen (PR #847) vond nog drie verouderde versies: ADR v2.2.0→v2.2.1 (ls-api), REST-API v4.0.0→v4.0.1 en Beveiligingsstandaarden v3.0.0→v3.0.1 (ls-dk), plus een ls-iam/SKILL.md die bij #845 was gemist. Alle overige rijen kloppen en staan op DEF.

**Structurele fix:** `scripts/check_def_versions.py` + `monitoring-def-versions.yml` (wekelijks, maandag 07:30 UTC) controleren nu elke versieclaim op zowel versienummer als `specStatus`. Eerste live run: alle 30 komen overeen. Bij afwijking komt er een issue met label `def-versie`.

**Les:** een hoger versienummer op gitdocumentatie betekent niet dat het vastgesteld is. De VV-paden blijven gewoon 200 geven, dus alleen `specStatus` op het versiepad zelf geeft uitsluitsel. Controleer bij een versiewijziging álle bestanden die de versie noemen; ls-iam had hem op vijf plekken staan.

### ls-logboek: MOZa als praktijkvoorbeeld — DONE 2026-09-24, buiten triage om

Een `feat:`-commit (e3e1f30, PR #272) voegde MijnOverheid Zakelijk (MinBZK) toe aan `ls-logboek/reference.md`: de open-source Java/Kotlin library met een declaratieve `@Logboek`-annotatie voor Jakarta, een ClickHouse-configuratievoorbeeld, geleerde lessen uit ADR-0007/ADR-0010 en een vergelijkingstabel Python versus Java/Kotlin. Meegekomen in release v0.7.0.

**Let op voor de triage:** dit landde zonder monitoring-issue, dus er wordt ook buiten deze sessies aan de repos gewerkt. Een `git pull` kan dus nieuwe skill-content opleveren, en een release-PR kan een `feat:` bevatten die je niet zelf hebt gemaakt (vandaar de minor bump 0.6.7 → 0.7.0 in plaats van een patch). Lees de changelog van een release-PR dus echt, in plaats van aan te nemen dat die alleen je eigen fixes bevat.

Dit lost de openstaande gap-analyse van de Forum-beslisboom **niet** op; die blijft open.

### geo-api: ogc-checker Docker-gebruik — DONE 2026-09-25

Geonovum voegde een Dockerfile toe aan ogc-checker (commit ff69a53, upstream #857): één image voor zowel de CLI als de web-UI, met een entrypoint dat op het eerste argument dispatcht (`serve`/`web` start de webserver, al het andere gaat naar de CLI). Verwerkt als subsectie *Via Docker* in geo-api/SKILL.md (PR skills-geo#338, release v0.4.0): build-commando, CLI met gemount bestand en met URL, web-UI op poort 8080 (aanpasbaar via `PORT`), plus de exit codes.

Relevant omdat de skill waarschuwt dat v1.3.0+ Node 22 of hoger vereist; via Docker vervalt die eis. De versie-pin bleef op v1.3.1, want er kwam geen nieuwe tag.

**Let op bij overnemen:** de Docker-vorm gebruikt het `validate`-subcommando met `--input`, terwijl de `npx`-vorm in dezelfde sectie zonder subcommando werkt. Overgenomen uit de upstream README en `docker-entrypoint.mjs`, niet zelf geconstrueerd.

### ls-api: twee nieuwe ADR-regels op develop — OPEN, wacht op DEF-publicatie (gezien 2026-09-26, uitgebreid 2026-09-30)

Commit 5bcb823 (upstream #354) voegt op `develop` een nieuwe ontwerpregel toe: een JSON- of XML-response MOET op het hoogste niveau een object zijn, ongeacht de HTTP-methode. Bij een collectie-resource moet dat object een veld bevatten (sleutel MAG `items` heten) met de items als array. Rationale: metadata (paginering, linked-data-velden) kan anders alleen via HTTP-headers mee, en later van array naar object gaan is een breaking change. Spectral-regel `nlgov:always-return-objects`, severity error, plus testcases onder `linter/testcases/return-objects/`.

**Nog niet opgenomen in de skill.** De commit staat alleen op `develop` (de default branch van die repo); `main` divergeert en de vastgestelde versie op gitdocumentatie is v2.2.1 (DEF), die de regel niet bevat. Ook `media/linter.yaml` op `main` heeft de Spectral-regel niet. Opnemen zou een werkversie-regel als verplicht presenteren, terwijl ls-api juist de vastgestelde regels documenteert.

**Wat te doen zodra er een DEF-publicatie met deze regel is:** voeg onder *Technische Regels* een subsectie *Responsestructuur* toe (top-level object verplicht, `items`-array bij collecties, korte rationale, JSON-voorbeeld uit de spec), werk de versietabel bij, en vul de lijst *Belangrijke regels* aan met `nlgov:always-return-objects`.

### ls-api: Spectral-regellijst loopt achter — OPEN, gezien 2026-09-26

`ls-api/SKILL.md` regel 275 zegt "22 regels totaal, 11 extra t.o.v. DON", maar `media/linter.yaml` op upstream `main` bevat **29** regels (geteld met een yaml-parser; een grep op indentatie telt te laag, let daarop). De opgesomde regels kloppen wel, de lijst is alleen niet compleet en het aantal niet meer actueel.

Niet meegenomen in de ronde van 09-26 omdat dit een eigen vergelijking verdient: welke van de 29 staan er al, welke ontbreken, en welke daarvan zijn DON-regels versus alleen-GitHub. Aanpak: `uv run --with pyyaml python -c "import yaml; print(sorted(yaml.safe_load(open('linter.yaml'))['rules']))"` op de upstream `main`-versie, dat afzetten tegen de twee lijstjes in de skill, en het totaal plus de "extra t.o.v. DON"-telling herberekenen.

### skills-geo: geonovum_site uit de content-monitoring — DONE 2026-09-28

De drie `geonovum.nl`-pagina's waren de dominante ruisbron in skills-geo: 30 van de laatste 60 monitoring-issues, over elf losse dagen sinds juni, elke keer met dezelfde hash. De memory noemde het uitsluiten al als structurele fix; nu doorgevoerd in PR skills-geo#345 (release v0.4.1).

Aanpak die de moeite van onthouden waard is: `is_excluded()` wordt gebruikt in de gedeelde extractie die **zowel** de lychee-lijst als het content-manifest voedt, dus daar uitsluiten zou ook de link-check uitschakelen. In plaats daarvan een aparte `CONTENT_MONITORING_EXCLUDE_PATTERNS` + `is_content_monitoring_excluded()`, alleen toegepast in `output_json()`. Zo blijft een dode link op die pagina's wél opvallen. Zes tests dekken het af, inclusief een negatieve test dat andere geonovum.nl-subpagina's nog gemonitord worden.

`extract_urls.py` verschilt per repo, dus dit is niet naar skills-internet of skills-standaarden gekopieerd.

**Update 2026-09-30:** er staat nu een tweede regel op `develop`: commit 535eff0 (upstream #333) "Voeg regel toe voor informatie over talen" (#860/#861). Zelfde situatie, branches nog steeds gedivergeerd (26 ahead / 7 behind) en DEF staat nog op v2.2.1. Verwerk beide regels in één PR zodra er een DEF-publicatie is, dan hoeft de sectie *Technische Regels* maar één keer open.

### geo-api: ogc-checker Docker naar twee build targets — DONE 2026-09-30

De op 09-25 gedocumenteerde Docker-aanroep was op 09-30 al achterhaald. Upstream #870 (release v1.3.2) verving het entrypoint door twee build targets: `cli` (default, distroless non-root Node) en `web` (statische bestanden via Caddy). `docker run ... serve` werkt niet meer. Bijgewerkt in PR skills-geo#349 (release v0.4.2), inclusief stdin-voorbeeld en een werkende PORT-override (`-e PORT=9090 -p 9090:9090`).

**Les:** deze repo release ongeveer maandelijks en verandert daarbij zijn eigen aanroep-interface. Controleer bij elke nieuwe tag of de gedocumenteerde commando's nog kloppen, niet alleen of het versienummer nog actueel is. Een versie-pin die klopt zegt niets over of de voorbeelden nog werken.

**Update 2026-10-03:** ADR v2.2.2 is gepubliceerd (DEF), maar het is een **patch release**: de regelset is identiek aan 2.2.1, gecontroleerd op alle 23 `/core/`-regel-IDs. Geen van beide regels zit erin, dus dit punt blijft open. Versietabel bijgewerkt naar v2.2.2 in skills-standaarden#882 (release v0.8.1).

Let op bij de volgende ronde: `develop` is sinds de merge-van-main `behind_by: 0`, wat eruitziet alsof de regels vastgesteld zijn. Dat is niet zo. Controleer altijd de DEF-publicatie zelf:

```bash
curl -sL https://gitdocumentatie.logius.nl/publicatie/api/adr/ | grep -oE 'canonical" href="\./[^"]+"'
curl -sL https://gitdocumentatie.logius.nl/publicatie/api/adr/<versie>/ | grep -c 'always-return-objects'
```

### geo-inspire: centrale INSPIRE-validator afgeschaft — DONE 2026-10-07

De Europese Commissie heeft de centrale instantie van de INSPIRE Reference Validator per 2026-04-01 uitgezet. De skill verwees er zes maanden later nog naar als werkende dienst: de link gaf 200 (maar redirect naar een algemene EU-hulppagina) en de drie `curl`-voorbeelden tegen `/validator/v2/` gaven een redirect-loop. Bijgewerkt in PR skills-geo#355 (release v0.4.4): let-op-blok met de EC-aankondiging, API-voorbeelden naar een lokale instantie (`localhost:8080`), plus verwijzingen naar INSPIRE-Validator-Container en de ETF-documentatie.

**Les die breder geldt:** een HTTP 200 zegt niets over of een dienst nog bestaat. Bij een URL die een *dienst* is (API, validator, portaal) in plaats van een document, controleer de `url_effective` na redirects en test minstens één endpoint dat de skill daadwerkelijk documenteert. De link-monitoring en lychee vangen dit type verval niet.

### inet-mail / inet-toolbox: DMARC-voorbeelden volgen nog RFC 7489 — OPEN, gezien 2026-11-17

RFC 9989 (mei 2026) vervangt RFC 7489 en RFC 9091. Internet.nl paste op 2026-11-16 de DMARC-parser erop aan (commit 53dfb9e: de separator na `v=DMARC1` is niet langer verplicht). Die commit zelf raakt de skill niet, het monitoring-issue (skills-internet#322) is gesloten.

Wat wel openstaat: RFC 9989 schrapt de `pct`-tag (Appendix A.6) en introduceert `t` (testmodus), `np` en `psd`. De gefaseerde-uitrol-voorbeelden in `inet-mail/SKILL.md` (regels rond 160-188) en `inet-toolbox/SKILL.md` (rond 228) gebruiken `pct=10` en `pct=100`. Die records blijven werken bij ontvangers die RFC 7489 volgen, maar zijn niet meer de aanbevolen vorm.

**Niet zelf doorgevoerd** omdat het een inhoudelijke keuze is: eerst nagaan wat de internet.nl-toolbox en het Forum Standaardisatie nu adviseren voor gefaseerde uitrol, en of de internet.nl-test `pct` afkeurt of negeert. Daarna de voorbeelden herschrijven (`t=y` in plaats van `pct`), RFC 9989 noemen en `np` kort toelichten.

### ls-api: ADR-linter van Spectral naar Openlint — OPEN, wacht op main/DEF (gezien 2026-11-20)

Upstream API-Design-Rules commit 21918ba (#371, 2026-11-19) vervangt Spectral door Openlint (npm `openlint`, docs.openlint.org) in de testsuite, de voorbeeldprojecten en `media/linter.yaml`: de kop noemt nu Openlint, `extends` is `["openlint:openapi", "off"]` in plaats van `spectral:oas`, en het aanbevolen commando is `npx @developer-overheid-nl/don-checker@latest validate --standard adr --input <oas>`. Volgens de upstream PR is Openlint feature-equivalent en bleef de regelset ongewijzigd.

**Nog niet verwerkt** (monitoring-issues skills-standaarden#1002/#1003 gesloten): de commit staat alleen op `develop` (33 ahead van `main`). `media/linter.yaml` op `main` (29 regels) en de DON-ruleset op static.developer.overheid.nl (17 regels) zijn nog Spectral-rulesets. Let op: de `develop`-versie (32 regels) laadt door de `openlint:openapi`-extends niet meer in Spectral.

**Wat te doen zodra dit op `main` staat of de DON-ruleset omgaat:** in `ls-api/SKILL.md` de description, de sectie *OAS valideren* en de "Spectral linter"-vermeldingen aanpassen, plus de rij in `ls/SKILL.md` en de impact-analyse-sectie in `reference.md` (controleer dan of api-linter-impactanalyse ook is omgezet). Combineer met het openstaande punt over de verouderde regelaantallen (skill zegt 11/22, werkelijk 17/29).

### ~~inet-web / inet-mail / inet-api: Internet.nl v1.12.0~~ (DONE 2026-12-02, skills-internet PR #343, release 0.2.11)

Afgerond: tag v1.12.0 kwam 2026-12-01 uit, definitieve changelog gelijk aan het concept. inet-api/reference.md kreeg een sectie *TLS-velddetails sinds v1.12.0 (API v2.8.0)*, inet-web/reference.md een korte sectie over PQ-sleuteluitwisseling en DANE op web. inet-mail niet apart aangepast: de PQ-test is informatief en de mail-velden staan in de inet-api-tabel; de DMARC-parserwijziging raakt de skill niet. Oorspronkelijke notitie:


Op 2026-12-01 stond v1.12.0 alleen in de Changelog.md op main (commit 35695558); laatste tag en live site waren v1.11.9. Pas de skill aan zodra tag v1.12.0 er is, en lees dan eerst de definitieve changelog. De conceptchangelog noemt:
- Nieuwe test voor post-quantum hybrid key exchange (ML-KEM, NCSC TLS-richtlijnen 2025), voor web en mail. Niet verplicht, telt niet mee in de score. De skills noemden PQC nog nergens.
- Ongeldige DANE op web telt mee in de score en geeft een fail; ontbrekende DANE op web blijft informatief (#2027).
- API v2.8.0: `pq_kex_support` (`supported`, `not_supported`, `na_no_tls_1_3`, `unknown`) en `pq_kex_supported_groups` in de TLS-details. Hoort bij de TLS-velddetails in inet-api/reference.md.
- De DMARC-parser accepteert records zonder scheidingsteken na de versietag.

### ls-dk: Grote Berichten 3.9 met POLL-principe — OPEN, wacht op DEF (gezien 2026-12-03)

Logius publiceerde 2026-12-02 versie 3.9 van de Koppelvlakstandaard Grote Berichten als consultatieversie (`specStatus: cv`, publishDate 2026-12-10) in Openbare-Consultaties onder `poll/Digikoppeling-Koppelvlakstandaard-GB/`. Nieuw: POLL-principe (ontvanger vraagt metadata op bij een POLL-service van de verzender, ophalen daarna als PULL), eisen GB021 en GB022, MD010 uitgebreid naar poll. Als consultatieversie opgenomen in `ls-dk/reference.md` en `conflicts.md` (skills-standaarden PR #1017, release 0.9.5); de versietabel in SKILL.md staat bewust nog op v3.8.1.

**Zodra 3.9 DEF is op `gitdocumentatie.logius.nl/publicatie/dk/gb/`:** versietabel in SKILL.md en conflicts.md naar v3.9, het "in consultatie"-voorbehoud uit reference.md halen, en een curl-voorbeeld voor de POLL-variant naast PULL/PUSH in SKILL.md overwegen.

### ls-api: Geospatial-module v1.0.4 + JSON-FG op develop — v1.0.4 DONE 2026-12-05, JSON-FG OPEN

Bij triage van skills-standaarden#1019/#1020 bleek de vastgestelde Geospatial-module al sinds juni 2026 v1.0.4 (DEF, layout-patch via upstream PR #21, tag `v1.0.4` met `v`-voorvoegsel) terwijl de skill v1.0.3 noemde. Bijgewerkt in skills-standaarden PR #1030. **Les:** `check_def_versions.py` controleert alleen of de *genoemde* versie DEF is, niet of er een *nieuwere* DEF-versie bestaat; de canonical op `gitdocumentatie.logius.nl/publicatie/<domein>/<slug>/` geeft de laatste. Overweeg de check uit te breiden met een vergelijking tegen die canonical.

Open: upstream commit 79fdb05 (#27, 2026-12-03) voegt op `develop` JSON-FG (OGC 21-045r1, nu Approved v1.0, mediatype `application/fg+json`) toe als uitwisselformaat naast GeoJSON, met een nieuwe sectie *Encoding* en bijgewerkte referenties naar OGC API Features 1.0.1. Werkversie, niet in v1.0.4. **Zodra een DEF-versie JSON-FG bevat:** sectie Geospatial Module in ls-api/SKILL.md uitbreiden (encoding-links `f=json`/`f=jsonfg`, mediatype), versietabel en conflicts.md bijwerken.

### ls-api: API-mod-geospatial v1.1.0 naar DEF (identified 2026-12-09)

Logius published mod-geo v1.1.0 on 2026-12-08 with `specStatus: VV` (adds JSON-FG `application/fg+json` as encoding next to GeoJSON; `/geo/*` rule IDs unchanged). PR developer-overheid-nl/skills-standaarden#1042 records it as voorstelversie; v1.0.4 stays the DEF version in SKILL.md and conflicts.md.

When monitoring flags `api/mod-geo/1.1.0` again or a `Beheer: verander specStatus naar 'DEF'` commit appears in API-mod-geospatial, check `curl -sL https://gitdocumentatie.logius.nl/publicatie/api/mod-geo/1.1.0/ | grep -oE '"specStatus": *"[A-Z]+"'`. On DEF: move the version table, the section heading and conflicts.md to v1.1.0, and consider a JSON-FG cross-reference to geo-api (which already lists the ogc-checker `json-fg` standard).

### inet-web: NCSC TLS-richtlijnen 2026-12 (identified 2026-12-10)

NCSC publiceerde op 2026-12-09 de TLS-richtlijnen 2026-12 (vervangt 2025-05). Kern: alleen TLS 1.2 is nu "uit te faseren", TLS 1.2 cipher suites hoogstens "voldoende", ECDHE-CBC uit te faseren, secp224r1 onvoldoende, ML-KEM-groepen eigen sectie, applicatieprofielen (hoofdstuk 5). inet-web bijgewerkt in skills-internet#349 (wacht op inhoudelijke review). Follow-up: zodra Internet.nl een release uitbrengt die 2026-12 implementeert, de testbeschrijvingen in inet-web/inet-mail/inet-api bijwerken (nu nog 2025-05-gedrag). inet-mail en inet-toolbox verwijzen ook naar de NCSC-pagina, maar zonder versielabel.
