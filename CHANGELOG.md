# Ændringslog

> **Auto-genereret** fra [`src/lib/changelog.json`](src/lib/changelog.json). Rediger ikke denne fil direkte.
> Tilføj nye versioner i `src/lib/changelog.json` og kør `mise run changelog`.

Her dokumenterer vi alle væsentlige ændringer til dette website og de data det viser.

**Gennemsigtighedsprincip:** Fejlrettelser og korrektioner dokumenteres med mindst samme prominens som nye funktioner. Hvis vi opdager en fejl i et tal, en beregning eller en visning, beskriver vi klart hvad der var forkert og hvad der er rettet. Det er ikke pinligt at have fejl — det er uigennemsigtigt ikke at sige det højt.

**Sproget her er skrevet til alle** — journalister, borgere og interesserede. Tekniske detaljer fremgår som sekundære noter i parentes.

---

## Ikke frigivet endnu

Kommende ændringer noteres her løbende.

---

## v1.2.9 — 14. december 2026

**Sidefoden viser nu, hvem der står bag siden**

### Forbedring
- Det fremgik ikke af siden, hvem der har lavet den. Sidefoden nævner nu ophavspersonen ved navn med et link til vedkommendes egen hjemmeside, så man kan se, hvem der står bag, og hvor man kan læse mere. Resten af siden og alle tal er uændrede. (Teknisk: link med rel="author" i Footer, samt <link rel="author"> og maintainer i sidens strukturerede data i index.html.)
---

## v1.2.8 — 26. november 2026

**Forsiden vises hurtigere på mobil, fordi kort og grafer først hentes, når de skal bruges**

### Forbedring
- Før forsiden kunne vise noget som helst, skulle telefonen hente og køre al koden til kort, grafer og alle delmålenes afsnit, også dem man ikke havde åbnet endnu. Nu hentes kun det, der skal til for at vise toppen af siden. Kortet, graferne og afsnittene om projekter, fremskrivning og datakilder hentes lige bagefter eller først, når man vælger et delmål. Den kode, forsiden venter på, er dermed under det halve af før. Indholdet og tallene er de samme. (Teknisk: React.lazy for ProjectsSection, ScenarioBuilderSection, DataSourceSection og kortet i DelmaalVaelgKort; versionsmærket læser ikke længere hele changelog.json. Kritisk JS for / gik fra ca. 1.378 kB til 556 kB, brotli fra 370 kB til 159 kB.)
- Skærmlæsere kan nu springe direkte til sidens hovedindhold, fordi forsiden har fået et markeret hovedområde. Fejlmeddelelser i browseren peger nu på den rigtige kodelinje, hvilket gør fejl lettere at finde og rette. (Teknisk: <main>-landmark i Index og build.sourcemap: true.)
---

## v1.2.7 — 26. november 2026

**Forsiden indlæses hurtigere på mobil, og den skjulte topmenu forstyrrer ikke længere tastatur og skærmlæser**

### Fejlrettelse
- Når topmenuen var skjult (før man scroller ned), kunne man stadig tabbe ind i dens knapper med tastaturet, selvom de var usynlige og skjult for skærmlæsere. Nu kan man kun nå menuen, når den er synlig. Klimarådets små vurderingsknapper var også for små at ramme med en finger; de er nu mindst 24 pixel høje. (Teknisk: inert på StickyNav, min-h-6 på KlimaraadetBadge; fundet via PageSpeed Insights.)

### Forbedring
- Forsiden hentede omkring 3 MB projektdata og projekternes kortomrids, før man overhovedet havde valgt et delmål. Det gjorde siden langsom at åbne på mobil. Nu hentes de først, når man vælger et delmål. Samtidig holder oversigtskortet op med at tegne kvælstofprojekter efter et par sekunder: teksten under kortet har hele tiden sagt, at projekter vises, når man har valgt et delmål, og det gør de nu også kun. Tallene på siden er de samme. (Teknisk: ensureDashboardProjectDetails kaldes kun med en valgt søjle; showProjectLayer={false} på oversigtens KommuneMapSection.)
- Skrifttyperne blev hentet i et ekstra trin efter sidens stylesheet, så teksten dukkede senere op. De hentes nu parallelt med resten af siden. Filer, der aldrig ændrer sig, bliver nu husket af browseren i et år, og datafilerne i fem minutter, så gentagne besøg går hurtigere. (Teknisk: Google Fonts flyttet fra CSS-@import til <link> i index.html; Cache-Control i public/_headers.)
---

## v1.2.6 — 26. november 2026

**Lysere og mere overskuelig side: hvid baggrund, kort med dybde og en tydeligere «Kort sagt»-boks**

### Forbedring
- Forsiden havde en grå baggrund, og bokse og kort lå fladt oven på den, så siden virkede tung og avisagtig. Nu er baggrunden hvid, og kort, grafer og paneler i hele trackeren står som lyse flader med en blød skygge, så det er lettere at se, hvad der hører sammen. Kortene for virkemidler og effekter løfter sig let, når man holder musen over dem, for at vise at de kan klikkes. (Teknisk: hvid --background/--card, nyt skyggeniveau i index.css, SURFACE_CARD til projekt-tragt og grafer.)
- «Kort sagt»-boksen på forsiden var en lang tekst, hvor man skulle læse sig frem til, hvordan det enkelte virkemiddel og den enkelte effekt står. Nu viser boksen konklusionen øverst og derunder to overskuelige lister: «Det vi vil gøre» med status for skovrejsning, lavbund og kvælstof-vådområder, og «Det vi vil opnå» med klima, natur og vandmiljø, hver med en farvet statusprik. Tallene og vurderingerne er de samme. (Teknisk: buildHeroConclusion returnerer statusrækker.)
- Nedtællingen til næste frist vises nu i små felter, så tallene er lettere at aflæse.
---

## v1.2.5 — 26. november 2026

**Tallene på siden blev ikke opdateret fra 19. til 26. november**

### Fejlrettelse
- Fra 19. til 26. november viste trackeren data fra 18. november, selvom der blev hentet nye data hver dag. Den daglige opdatering blev standset undervejs, inden de nye tal nåede ud på siden. Opdateringen er rettet, og de nyeste data er lagt ud. (Teknisk: GitHub svarede med fejl 502, når PR'en med de nye data blev oprettet, selvom PR'en blev oprettet; trinnet tjekker nu om PR'en findes og prøver igen.)

### Forbedring
- Når Miljøstyrelsens kortserver leverer projektforslagene i en anden rækkefølge end dagen før, bliver det ikke længere talt som en ændring. Det holder de daglige opdateringer små, så de ikke går i stå. (Teknisk: features i MiljøGIS-lagene sorteres efter id i fetch_miljoegis.py.)
---

## v1.2.4 — 7. november 2026

**Hover-boksen på kortene skjules ikke længere bag projektprikkerne**

### Fejlrettelse
- Når man holdt musen over en kommune på kortet, lagde projektprikkerne sig oven på hover-boksen, så teksten var svær eller umulig at læse. Nu ligger hover-boksen altid øverst. (Teknisk: projektlagets z-index sænket fra 660 til 640, under Leaflets tooltip-lag.)
---

## v1.2.3 — 7. november 2026

**Effektkortene på forsiden er lettere at overskue**

### Forbedring
- Kortene for klima, vandmiljø og natur på forsiden viste mange lange forklaringer på én gang og var tunge at læse. Nu viser hvert kort kun hovedtallet og bjælken, mens forklaringer, forbehold og kilder ligger under korte overskrifter, man kan klikke på for at folde ud. Indholdet er det samme. (Teknisk: udfoldelige DetailToggle-rækker i EffectRow.)
---

## v1.2.2 — 6. november 2026

**Kommunesider og videnscenter-artikler kan nu findes på Google**

### Fejlrettelse
- Google viste næsten ingen af kommunesiderne og flere videnscenter-artikler i søgeresultaterne. Siderne fortalte nemlig Google, at de var en kopi af forsiden eller af oversigtssiden, så Google sprang dem over. Nu peger hver side på sin egen adresse, og de kan blive fundet på Google. (Teknisk: fjernet fast canonical-tag i index.html; usePageMeta bruger sidens egen adresse, mens data indlæses, på KommuneDetailPage og VidenscenterPage.)
---

## v1.2.1 — 6. november 2026

**Sikkerhed: navne fra eksterne kilder kan ikke længere indsætte kode på kortet, og forkerte data stopper før de går live**

### Fejlrettelse
- Navne på projekter fra MARS, Klimaskovfonden og Naturstyrelsen blev vist i kortets hover-bokse uden at blive renset. Et projektnavn med skjult kode kunne derfor have kørt kode på siden. Det er ikke sket — ingen af de nuværende data indeholder kode — men muligheden er lukket, og siden har fået en sikkerhedspolitik (Content-Security-Policy), der kun tillader sidens egne scripts. (Teknisk: escapeHtml i alle Leaflet-tooltips; public/_headers.)

### Forbedring
- Den daglige dataopdatering går automatisk live. Nu tjekkes det først, om tallene er plausible: falder antallet af projekter eller et af hovedtallene for kvælstof, lavbund eller skov mistænkeligt meget, stopper opdateringen, og et menneske skal se på den, før den går live. (Teknisk: etl/check_data_plausibility.py i fetch-data-workflowet.)
---

## v1.2.0 — 6. november 2026

**Flere tal hentes nu fra officielle kilder – og det rettede en fejl i kommunernes lavbundsandel**

### Fejlrettelse
- Kommunernes andel af lavbundsmålet byggede på en optælling af et kortbillede af de kulstofrige jorder, hvor kortets bløde kanter talte som fuld kulstofjord. Det gav 3-20 gange for meget kulstofjord og ramte kommunerne ujævnt, fx 5.803 ha i Lemvig mod reelt 1.417 ha og 30.008 ha i Tønder mod 9.637 ha. Nu bruger vi kortets egne polygoner fra Miljøministeriets officielle kortdata: landets kulstofrige jord (over 6 % tørv) er 219.900 ha, ikke 638.000 ha. Fordelingen af de 140.000 ha mellem kommunerne er ændret, og nogle kommuner flytter flere pladser på lavbundslisten, fx Thisted fra 14. til 7. plads og Fredericia fra 29. til 42. (Teknisk: build_kommune_ansvar.py bruger WFS-laget natur:kulstof2022 i stedet for WMS-pixeltælling.)
- Urørt skov i MARS talte også tomme pladsholdere uden indtegnet areal med som projekter. Nu tælles kun projekter, hvor arealet faktisk er tegnet ind: 8 projekter i stedet for 10. Arealet er uændret.
- Data & metode beskrev Klimaskovfondens data som hentet fra et uofficielt testdomæne. Det var forkert: adressen er den, Danmarks Miljøportals datakatalog selv angiver som officiel kilde – domænenavnet indeholder blot ordet «test». Beskrivelsen er rettet.

### Metodeændring
- Antallet af kystvande i god økologisk tilstand er faldet fra 5 til 0 af 109. Det skyldes ikke en fejl i trackeren: vi bruger nu myndighedernes opdaterede vurdering fra vandområdeplanerne efter genbesøget (endelig december 2025) i stedet for vurderingen fra 2021. Faldet skyldes især nationalt specifikke stoffer – miljøfarlige stoffer med danske grænseværdier. Ser man bort fra dem, er 6 kystvande i god tilstand; det tal vises nu også. Hvert kystvand på kortet har fået et link til vandplandata.dk, og makroalger er fjernet, da de ikke længere indgår i data. (Teknisk: WFS-lag vp3_2endelig2025:vp3_2e2025_marin_samlet.)

### Forbedring
- Projektlisten og projekternes kortomrids hentes nu fra MARS' officielle, dokumenterede kortservice i stedet for et udokumenteret API. Alle projekttal er uændrede. Kystvandgruppernes planer, mål og skitser hentes fortsat fra MARS' API, fordi kun dér er effekterne fordelt på kystvandgrupper. (Teknisk: WFS-lagene mars:projekter_samlet og mars:skitseprojekter.)
- Kommunegrænserne hentes nu igen dagligt fra en officiel kilde (DAGI via Plandata.dk eller Datafordeleren) i stedet for en fastfrosset kopi fra DAWA, som er lukket. Grænserne er uændrede. (Teknisk: fetch_dawa.py med det gemte DAWA-udtræk som reserve.)
---

## v1.1.0 — 4. november 2026

**Kommune-ranglisterne bygget om: hver kommune måles nu mod sin egen andel af målet og på det, der er besluttet eller anlagt**

### Fejlrettelse
- Kommuner uden levering eller uden andel af et mål stod med «Ingen data», som om tallene manglede. Fx stod Tårnby som nr. 1 på natur, men med «Ingen data» på alle tre mål. Nu står der, hvorfor: «Intet godkendt eller anlagt», «For lille andel af målet til at rangere» eller «Intet kvælstofkrav i kommunens oplande».

### Metodeændring
- Kommune-ranglisterne målte alle tre mål mod kommunens andel af landets naturpotentiale — et biodiversitetskort. Det gav ingen mening for kvælstof og lavbund, og små nævnere gav absurde vindere: Vallensbæk stod som landets bedste skovkommune på 16 ha. Nu måles hver kommune mod sin egen andel af hvert mål: kvælstof efter kravene i MARS-oplandene fordelt på landbrugsjorden, lavbund efter oplandenes lavbundspotentiale fordelt på den dyrkede kulstofrige jord, og skov efter andel af landets landbrugsareal. Kommuner med under 0,1 % af et mål rangeres ikke på det. (Teknisk: ny etl/build_kommune_ansvar.py; MARS-planernes mål, DCA kulstofkort 2022 og Danmarks Statistik AREALDK.)
- Ranglisterne talte forundersøgelser med som levering, så kommuner med 0 ha anlagt kunne stå øverst som «udtaget». Standard er nu godkendt + anlagt — det, der er besluttet eller i jorden. Forundersøgelser og skitser kan stadig slås til under projektfaser. Det gælder også kortet og kommunesiderne.
- Skov på ranglisterne talte Naturstyrelsens statsskove og alle Klimaskovfondens projekter med, også skove plantet årtier før aftalen. Nu tæller MARS og Klimaskovfonden fra 2024; Naturstyrelsens skove tælles ikke, fordi kilden ikke angiver, hvornår de er plantet.

### Forbedring
- Tallene på ranglisterne viser nu, hvor stor en del af kommunens egen andel af målet der er godkendt eller anlagt (fx «54 % af kommunens andel») i stedet for et indeks som «7 gange forventet». «Mod målet» sætter samme andel over for, hvor meget af tiden til fristen der er gået, og landets tempo regnes nu på de samme faser som kommunernes.
- På kommunesiderne var valget af delmål til kortet en grå rullemenu, der var svær at få øje på. Nu vælger du delmålet med farvede knapper direkte på kortet, og når et delmål er valgt, står det som en lille farvet knap over kortet.

### Fjernet
- Ranglisterne for beskyttet natur og CO₂ er fjernet. De målte tilstande, ikke trepart-indsats, og afhang mest af geografi og energiforsyning — Læsø stod fx som bedst på CO₂ med negativ udledning. Begge vises stadig på kortet og kommunesiderne.
---

## v1.0.0 — 4. november 2026

**Version 1.0: indsats adskilt fra effekt, tal der følger MARS, kommune-rangliste og nyt videnscenter**

### Fejlrettelse
- Femfase-pipelinen viste de samme projekttal for kvælstof, lavbund og skov, selv om delmålene ikke har de samme projekter. Rettet, så hvert delmål kun tæller projekter med positiv effekt for netop det delmål.
- Links til tilskudsordninger på projektdetaljerne kunne føre til sider, der ikke længere findes (404), fordi Landbrugsstyrelsens tilskudssider er flyttet til Styrelsen for Grøn Arealomlægning og Vandmiljø. Linkene peger nu de rigtige steder hen, og tomme pladsholder-links vises ikke længere.
- Det samme MARS-projekt kunne optræde to gange i kommunelisten, når det indgår i flere kystvandgruppeplaner — det gav dobbeltvisning og forhindrede fold-ud. Listen viser nu ét projekt pr. fysisk projekt, og fold-ud virker stabilt.
- Naturpipelinen talte kvælstofvådområder med som naturprojekter. De er taget ud. Naturindsatsen er nu lavbund plus al skovrejsning — med en særskilt opgørelse af 27,98 ha dokumenteret urørt skov. Overlap med eksisterende natur vises som stedspecifikt, ikke som et ubetinget plus.
- 77 MARS-projekter — 13.514 ha lavbund og 842 ton kvælstof — manglede på alle kommunesider og i kommunesammenligningen. Den offentlige adresseservice DAWA, som vi brugte til at finde projekternes kommune, er lukket, og fejlen blev ikke opdaget. Fx stod Stevns med «Ingen data» for lavbund og så ud til at være foran nabokommunerne, selvom kommunen har 747 ha lavbund i forundersøgelse. Desuden blev et projekt, der krydser en kommunegrænse, lagt i én kommune: 29 af 98 kommuner havde lavbundstal, der afveg mere end 25 % fra MARS. Nu bruger vi MARS' egen kommuneopgørelse, hvor kun den del af et projekt, der ligger i kommunen, tæller med — kommunetallene svarer nu til MARS' kommunesider. (Teknisk: /api/status/municipality; byggeriet stopper nu, hvis et projekt mangler kommune.)
- Den automatiske dataopdatering fejlede hver dag fra 6. oktober 2026, fordi DAWA blev lukket, så tallene på siden stod stille. Kommunegrænserne ligger nu fast i projektet, og ingen del af opdateringen afhænger længere af DAWA. Samtidig stopper en enkelt afbrudt forbindelse til MARS eller Klimaregnskabet ikke længere hele opdateringen.
- I tabellen over kystvandoplande var antallet af projekter i forundersøgelse og med etableringstilsagn byttet om. Fx viste Vesterhavet, nord 117 projekter i forundersøgelse og 56 godkendt — det rigtige er 56 og 117. Årsagen er, at MARS' datafelter hedder det modsatte af, hvad de indeholder. Rettet, og en test slår nu alarm, hvis MARS ændrer det. (Teknisk: countAssessedProjects = etableringstilsagn, countApprovedProjects = forundersøgelsestilsagn.)
- «Natura 2000 (terrestrisk)» stod som 18,0 % af landarealet, ved siden af et samlet beskyttet areal på 15,3 % — men en del kan ikke være større end helheden. Vi skelnede mellem land og hav ud fra områdernes navne, så hav blev talt som land (fx Gule Rev, et rev i Nordsøen), mens land i blandede områder blev udeladt. Nu skærer vi alle Natura 2000-områder med kommunegrænserne: 382.061 ha, 8,9 % af landarealet.
- Klimakortet viste «53 % → 69,8 % (mål 70 %)», som om Danmark lige akkurat misser målet. Klimalovens 70 %-mål måles på nettoudledningen inklusive jord og skov (LULUCF), og sådan når både KF25 (margen ca. 1,5 mio. ton) og KF26-høringsversionen (ca. 0,4 mio. ton) målet. Vi brugte en opgørelse uden LULUCF. Rettet: KF25 giver 72 % i 2030. (Kilde: KF26 del 1 — «nettoudledningerne i 2030 reduceres med ca. 70 pct. … opfyldt med en margen på ca. 0,4 mio. ton».)
- Grafen over projekterne over tid placerede hvert projekt på den dato, det blev søgt, men i den fase det har i dag. Det fik antallet af anlagte projekter til at se ud til at stå næsten stille (126 i december 2025, 133 i oktober 2026), mens MARS' egen historik viser mere end en fordobling — fra 59 til 133. Grafen er nu omdøbt og forklaret, og MARS' faktiske udvikling står under den.
- Klimaskovfondens projekter i skovvisningerne var fra marts 2026 (210 projekter, 2.284 ha), mens overskriften brugte den daglige opdatering (280 projekter, 3.119 ha). Nu opdateres begge dagligt.
- Kommunesiderne målte kvælstoftempoet mod 2030, mens målet — og forsiden — bruger 2027. Det fik kommunernes kvælstoftempo til at se ca. dobbelt så godt ud. Rettet.
- Nogle procenter og små tal på kommunesiderne blev afrundet forkert: 20,49 % blev vist som 21 % ét sted og 20 % et andet, og små mængder som 0,47 ton kvælstof blev vist som 0. Rettet.
- Kvælstofkortet angav det samlede politiske mål som 13.780 ton N/år, mens resten af siden siger 13.800 ton. Rettet til 13.800 ton.
- Beskyttet natur stod som «korrigeret for ca. 30 % overlap» mellem Natura 2000 og §3, og Data & metode daterede aftalen til december 2023. 15,3 % er OECD's estimat fra 2024 — ikke en beregning af overlap i vores egne kortlag — og aftalen er fra 24. juni 2024. Begge dele er rettet.
- Data & metode skrev, at den daglige opdatering sker «08:00 dansk tid», hvilket kun gælder om sommeren. Nu står der kl. 7 eller 8.
- Baggrundskortet under alle kort viste teksten «API KEY REQUIRED» hen over Danmark, fordi kortleverandøren CARTO er begyndt at kræve en adgangsnøgle. Kortene bruger nu i stedet Esris lysegrå grundkort, som ikke kræver nøgle. Det gælder også den nuværende udgave af siden. (Teknisk: L.tileLayer skiftet fra basemaps.cartocdn.com til Esri World Light Gray Canvas.)
- På kvælstof-siden skete der ingenting, når man slog kortlag som Markudledning eller Kystvande til i «Lag»-menuen — knappen sprang straks tilbage. Fejlen skyldtes bogstavet «æ» i sidens adresse og ramte kun kvælstof-siden. Rettet, så lagene nu tændes og slukkes som på de andre sider. (Teknisk: resolveRouteContext afkoder nu den procent-kodede sti /kv%C3%A6lstof.)
- Farveforklaringen til kortlagene Markudledning, Drikkevandsinteresser og Kulstofrige lavbundsjorder passede ikke til farverne på kortet. Markudledning blev fx vist som en brun skala fra lav til høj, selvom kortet tegner grønne til blå klasser. Forklaringerne viser nu de samme klasser og farver som Miljøportalens egne kort. (Teknisk: farver hentet fra lagenes GetLegendGraphic.)
- Sidens ikon (det lille billede i browserfanen, på Googles søgeresultater, som bogmærke på mobilen og i link-forhåndsvisninger) viste stadig det gamle spire-logo flere steder, selvom browserfanen viste det nye blad. Kun én af ikonfilerne var blevet opdateret. Nu viser alle steder det samme blad-ikon. Google og andre tjenester kan være et stykke tid om at hente det nye ikon. (Teknisk: favicon.ico, PNG-ikoner og apple-touch-icon gendannet fra favicon.svg; versionsparameter på ikon-URL'erne.)
- Siden «Data & metode» viste «0 projekter» ved siden af datoen for seneste opdatering, fordi tallet blev lagt sammen fra et felt, der ikke findes i data. Nu vises det samlede antal MARS-projekter, hvor hvert projekt kun tælles én gang. (Teknisk: optælling skiftet til national.projects.total; fundet da typetjekket blev slået til igen.)
- I kommunetabellen havde kolonner uden data på kommuneniveau et lille advarselsikon, som skulle forklare det, når man holdt musen over. Forklaringen dukkede aldrig op. Nu vises teksten «Data ikke tilgængeligt på kommuneniveau», og skærmlæsere læser den også op. (Teknisk: title-attribut flyttet fra SVG-ikonet til et omgivende element.)

### Metodeændring
- «Tid gået siden aftalen» og alle fremskrivninger regner nu fra underskriftsdatoen 24. juni 2024 — ikke 1. januar 2024 — så det matcher sidens egen tekst om, hvornår aftalen blev indgået.
- Hovedtallet øverst er nu en arealvægtet indsats-procent (skov + lavbund anlagt) med lineær fremskrivning — ikke et gennemsnit på tværs af de fem delmål. De fem delmål findes stadig som scoreboard længere nede på siden.
- Ny metode for kommune-sammenligning: ansvar beregnes fra dokumenteret naturpotentiale (DCE 30 %), levering fra MARS uden skitser, og der er en tydelig disclaimer om, at det ikke er en officiel politisk fordeling. Metode og data er beskrevet under Data & metode.
- Kommune-hektar for MARS-projekter klippes nu til kommunegrænserne, hvor der findes geometri — tættere på MARS' egen metode. Projekter uden geometri tilskrives stadig via centroide.
- Skov-ranglisten og kommune-kortet tæller hele trepartens skovindsats — MARS, Klimaskovfonden og Naturstyrelsen — så indekset måler den fulde skovindsats og ikke kun MARS.
- CO₂ vises nu med samme «nu»-tal (53 %, estimat 2025) på både forsiden og CO₂-siden. Faktisk reduktion 2023 vises fortsat som historisk tal, og status vurderes ens de to steder.
- Status-tærsklerne i fremskrivningen er strammet, så «Tæt på målet» først bruges fra 80 % af målet og «Delvis dækning» fra 50 %. Tidligere kunne der stå «Tæt på målet» allerede ved 16–64 %, selv om langt det meste manglede.
- Data til dashboardet deles ved den daglige opdatering i en let oversigtsfil og en separat fil med projektdetaljer, så de vigtigste tal og kort kan vises hurtigere.
- Projekttragt og fremskrivning dækker nu forvaltningens fulde fem-fase-model (skitse → tilsagn → færdig forundersøgelse → etableringstilsagn → anlagt) med frafald undervejs — hvor v1 kun havde en grov tredeling. Det giver et mere præcist billede af, hvor projekterne reelt står i forløbet.
- På kommunesiderne talte standardvisningen kun anlagte projekter. Nu tæller forundersøgelse, godkendt og anlagt med — skitser gør det stadig ikke. Ranglisten og kortet følger det samme fasefilter.
- Vandmiljø vises som et mål med en frist, fordi det er et retligt mål: god økologisk tilstand i alle 109 kystvande senest 22. december 2027 (lov om vandplanlægning § 7 stk. 2 nr. 2 og § 10 stk. 3). Trepartens kvælstof-tons er nødvendige, men ikke nok til god tilstand. Trackeren påstår ikke, at målet er udskudt ét år til 2028.
- Kvælstoftallet følger nu MARS' nationale opgørelse præcist: permanent ekstensivering (45 ton fra 798 tilsagn), som MARS opgør for sig, er med, og kvælstofeffekt tælles kun i deloplande med et indsatsbehov — som MARS gør. Samlet: 6.220 ton i alle faser, samme tal som MARS' oversigt.
- «Beskyttet natur der dyrkes» tæller kun marker med afgrøder, som MARS selv regner som landbrug, og bruger det korrekte Natura 2000-areal på land (se nedenfor). Nationalt er andelen 31,3 %; i Viborg 40,6 %. (Teknisk: MARS' Afgkode-udelukkelsesliste fra fieldDatasetConfigurations.)
- Skovrejsning «anlagt» tæller kun Naturstyrelsens afsluttede projekter. Igangværende projekter (ca. 2.400 ha), hvor jorden er købt, men skoven ikke plantet, vises for sig. Anlagt skov er ca. 5.500 ha.
- Projekttragten, fremskrivningen og overskriften viser nu de samme tal som MARS' nationale oversigt. Et projekt, der ligger i flere kystvandoplande, tælles én gang og med hele sin effekt. Lige nu er der 1.605 unikke MARS-projekter, og 912 af dem er lavbund eller skovrejsning. (Teknisk: national effekt = summen af projektets kommune-afgrænsede rækker i MARS /status/municipality.)

### Ny funktion
- Forsiden viser nu to ærlige hovedtal i stedet for ét sammenvejet gennemsnit: Indsats (hvad treparten faktisk anlægger — skovrejsning, lavbundsarealer og kvælstofvådområder) og Effekt (klima, vandmiljø og natur). De to blandes aldrig sammen, så CO₂ og beskyttet natur ikke længere trækker det samlede tal kunstigt op — og det bliver tydeligt, at selve anlægsarbejdet stadig er i en meget tidlig fase.
- Nyt flow-diagram på forsiden viser, hvordan hvert virkemiddel bidrager til klima, vandmiljø og natur — med forbindelseslinjer der lyser op, når du holder musen over et kort. Hvert virkemiddel og hver effekt kan klikkes for at dykke ned i tal, projekter og kort, og bærer Klimarådets risikovurdering.
- Hvor Klimarådets statusrapport siger noget væsentligt om et delmål, vises et lille mærke med rådets risikovurdering. Klik for at læse hele citatet, og følg linket til den officielle rapport.
- Nyt videnscenter med baggrundsartikler om Den Grønne Trepart: de fem mål, forskellen mellem virkemidler og effekt, kvælstof, lavbund, skov, natur, CO₂, sådan måler vi, og en ordbog. Find det i menuen og via linket i bunden af siden.
- Kommunesiden er bygget om. /kommuner viser en rangliste over alle 98 kommuner på de tre virkemidler (lavbund, skov og kvælstof), målt på hvad de leverer i forhold til deres ansvar — ikke rå hektar. Klik på en kommune for at åbne en fuld detaljeside med projekter, CO₂, naturbenchmark og oplandsinfo.
- Ny fremskrivning erstatter scenariebyggeren: vælg selv hvilke projektstadier du tror bliver til virkelighed, og se både det faktiske tempo (kurs) og pipelinens fulde potentiale (rækkevidde) i én graf over tid — med en tydelig advarsel om, hvor langt der er til målet. Klimaskovfondens og Naturstyrelsens skovprojekter kan tælles med.
- Alle kortvisninger — det nationale delmålskort og kommune-kortene — er bygget om til én samlet lagmodel med tre faste lag: MARS-projekterne i front (altid synlige som prikker zoomet ud og polygoner zoomet ind, default kun de anlagte, fase-knapper tilføjer flere), det farvede grundkort som valgfri baggrund, og alle øvrige WMS- og naturlag samlet under «Lag», slukket som standard. Det erstatter den tidligere ad hoc-blanding af lag.
- Klik på et MARS-projekt på kortet, i projekttragten eller i tabellen åbner det samme detaljekort — med fase, areal, effekt (kvælstof/lavbund/skov), tilskudsordning, datoer og et minikort over projektområdet. Detaljer kan deles via link (?projekt=mars:<id>).
- På beskyttet-natur-siden kan du lægge MARS-projektarealer, §3-beskyttet natur og Natura 2000 oven på hinanden på kortet og med det blotte øje se, hvor trepart-projekterne ligger på kortlagt natur. En note forklarer, at visuelt overlap er en stærk indikator for naturpotentiale — ikke en garanti for, at naturen reelt forbedres.
- Nye kommune-benchmark for natur: hvor stor en del af landets naturpotentiale der ligger i kommunen, hvor mange af kommunens marker der ligger på naturpotentiale, hvor stor en del af kommunens Natura 2000 der stadig er aktivt landbrug, og hvor stor en del af naturværdien der har beskyttelsesstatus.
- Biodiversitets- og omlægningskort kan slås til på Danmarkskortet: gennemsigtige lag fra Arealdata (WMS) og polygoner for Vand, natur & skov 2026 fra Fødevareministeriet.
- De geografiske kort kan nu åbnes i fuld skærm — med lagvælger, grundkort og signaturforklaring bevaret, så du kan udforske kortet uden at miste kontekst.
- Du kan nu kopiere et link, der genskaber præcis den visning du ser: hvilken sektion du er scrollet til, kortets lag og faser, fuld skærm, antal vs. areal, fremskrivningens stadievalg, kommune-ranglistens sortering — og åbne projekter (MARS, Klimaskovfonden, Naturstyrelsen). Brug «Kopiér link» i navigationsbjælken, på kortet, i fremskrivningen og på kommunesiderne. Eksisterende links med ?projekt=mars:… og ?lag=… virker stadig.
- Når du scroller gennem siden, opdateres adresselinjen automatisk med sektionens anker (fx #fremskrivning), så du kan dele præcis hvor du er. De grønne kapiteloverskrifter og sektionslinks i navigationsbjælken viser et lille link-ikon, når du holder musen over — klik for at kopiere linket til sektionen.
- Øverst på siden vises nu et diskret versionsnummer (link til ændringsloggen) og — ved nye udgivelser — en lille «Ny version»-meddelelse med overskrift, dato og link til at læse mere. Meddelelsen kan lukkes og vises ikke igen, før næste version.
- Enkeltkommunesider har nu samme kapitelnavigation som oversigten: Status, Kort og Projekter med ankerlinks, sticky sektionsbjælke og delbare #status / #kort / #projekter-URL'er.
- Kommunekortenes Lag-knap viser nu de samme baggrundskort som på det nationale kort (kystvande, markudledning, biodiversitets-WMS, §3 m.fl.). MARS-projekter følger fasefilteret; Klimaskovfonden og Naturstyrelsen tændes via tilvalg-knapperne — ikke i Lag-panelet, så du ikke møder det samme valg to steder. Valget gemmes i linket (`overlag=`).
- Kommunesider har fået en ny sektion «Proces & fremdrift» der viser hvor langt kommunens MARS-projekter er i faserne — sammenlignet med naboer i samme lokale trepart og med landsgennemsnittet. Sektionen viser fasefordeling i hektar, momentum de seneste 6 måneder (både antal projekter og hektar), median tid i forundersøgelse, seneste milepæle og en nabosammenligning med dropdown. En forbeholds-boks forklarer at tilsagn gives af SGAV — ikke kommunen — og at projektantal og hektar kan pege hver sin vej.

### Forbedring
- Forsiden er bygget op som et sammenhængende forløb, hvor hvert afsnit svarer på ét spørgsmål: Når vi målet? → Hvordan måles det? → Forstå projekterne → Har vi råd? → Når vi det i tide? → Hvor sker det? En bjælke i toppen viser, hvilket afsnit du er i, mens du scroller.
- Alle projektvisninger (projekttragt, udvikling over tid og hvem der står bag) er samlet i ét afsnit med et fælles skift mellem antal projekter og areal/effekt. Som standard vises areal/effekt — hektar, eller ton N for kvælstof.
- Vandmiljø-kortet viser nu kystvandenes økologiske tilstand (VP3) — fx hvor mange af de 109 kystvande der har god tilstand — i stedet for kun at vise fremskridt mod kvælstof-målet. Delmåls-sektionen har fået overskriften «De fem delmål», og vandmiljø er markeret som en effekt af kvælstofindsatsen.
- Siden indlæser hurtigere, fordi de tunge projektlister hentes separat efter de vigtigste tal og kort er vist. Titler og beskrivelser er skrevet om, så det er tydeligere i Google, hvad siden handler om, og kommunesider viser kommunens navn i titlen.
- Klimaskovfondens skovprojekter vises i lys lilla, så de ikke forveksles med anlagte MARS-projekter, og Naturstyrelsen i mørkere violet — ens på kort, i projekttragten og i graferne.
- Sitemap (sitemap.xml) dækker nu alle offentlige sider automatisk — inkl. forsiden, alle 98 kommuner og videnscenter-artikler — med seneste opdateringsdato. Tidligere manglede forsiden, og kommune-URL'er skulle vedligeholdes manuelt.
- Feedback-knappen nederst til venstre har fået tydeligere tekst: «Fejl, feedback eller ønsker» — ikke kun fejlrapportering.
- Nøgletal-kortet for beskyttet natur viser nu opdeling som de øvrige mål: §3, Natura 2000, DCE 30 %-potentiale og MARS-projekters overlap med naturpotentiale — med overskrift som «1.499 ha beskyttet (65 ha naturpotentiale)» når begge dele findes.
- Nøgletal-kort for kvælstof, lavbund og skov viser nu «0 ton N anlagt (318 ton N i proces)» — tydelig skelnen mellem det der er fysisk anlagt og det der stadig er i pipeline. Skov tæller KSF/NST med under anlagt.
- MARS-fasefordelingen under nøgletal vises nu inde i hvert mål-kort (kvælstof, lavbund, skov) — i stedet for én fælles liste nederst.
- Kortene kan nu zoomes et niveau tættere ind — både det nationale kort, kommunekortet og projektkortene — så enkeltprojekter og små kommuner er nemmere at se i detaljer.
- Mål-kortene på forsiden viser nu «tid gået» (med ur) og «anlagt» (med spade) ved de to bjælker — tydeligere end bare «tid».
- Ranglistekortene vender nu med en lille 3D-flip-animation, når du trykker «Hvordan virker det?» — og tilbage igen med «Rangliste».
- På enkelt-kommunesiden er det tydeligere hvad der er mål (Lavbund, Skov, Kvælstof) og hvad der er status: målet står i gråt, status vises med pil op / midt / ned i stedet for farvet baggrund.
- På kommunekort og nationalt kort ligger fasefilter nu på samme linje som grundkort og «Vis som». Supplerende kilder (Klimaskovfonden, Naturstyrelsen) er skiftet til enkle af/på-kontakter — samme type som kortlagene i Lag-panelet.
- «Sådan virker tallene» er flyttet ud af fasefilteret. Hver ranglistekort (lavbund, skov, kvælstof, natur, CO₂) har nu et vend-knap i hjørnet — tryk for at se hvordan netop den liste beregnes, og «Rangliste» for at vende tilbage.
- Fasefilteret på kort (nationalt kort, kommunekort og enkelt-kommune) er nu samlet i en kompakt «Fasefilter»-knap med tæller — samme mønster som på ranglisten. Supplerende kilder (Klimaskovfonden, Naturstyrelsen) står for sig i en egen boks.
- MARS-projekter på kortet forbliver som prikker længere, når du zoomer ind. Hvert projekt skifter først til den rigtige form, når formen på skærmen er mindst lige så stor som prikken — så små projekter undgår at blive til næsten-usynlige firkanter for tidligt.
- På en enkelt kommuneside kan du nu skifte kortvisning direkte på siden — samme metrik, faser, supplerende kilder og kortkontroller (grundkort, absolut/ift. ansvar) som på oversigten over alle kommuner. Du behøver ikke gå tilbage til listen for at ændre visningen.
- Fasefilteret (anlagt, godkendt, forundersøgelse) findes nu også direkte i kontrolbjælken over ranglisterne — ikke kun ved kortet. Valget gælder rangliste, kort og den fulde kommuneliste på én gang.
- På kommuneoversigten og enkeltkommunesider skifter siden ikke længere baggrundsfarve, når du vælger et kort-mål — det var kun kortet, der ændrede sig. Delmål-linkene (Kvælstof, Lavbund m.fl.) er fjernet fra den sticky topbjælke på kommunesider; brug National/Kommuner-skifteren for at gå tilbage til landsoversigten.
- Filterbjælken over ranglisten (område, fase, levering) hænger kun fast under scroll på mobil — på desktop scroller den med siden som resten af indholdet.
- Kommune-siderne har fået flere springpunkter i navigationsbjælken. Oversigten over alle kommuner starter med en kort «Oversigt»-sektion og har derefter Ranglister, Kort og Den fulde liste. På enkeltkommunesider er det lange «Projekter»-afsnit opdelt i Nøgletal, Faseprofil, Natur & opland, CO₂ og Projekter — så du kan hoppe direkte til det, du leder efter.
- Når du vælger et delmål fra kortet på forsiden, bliver du på kortsektionen — URL'en får et kort-anker (#kort), så siden ikke hopper tilbage til toppen.
- På forsiden ligger et kortafsnit under delmålskortene — med Danmarkskortet sløret i baggrunden og delmålsprikkerne ovenpå, som på kommuneoversigten. Vælg et delmål for at gå videre til projekter, kort og fremskrivninger.
- På kommuneoversigten vises delmålene som farvede prikker direkte på kortet, når du endnu ikke har valgt et indsatsområde. Når du vælger, skifter visningen til den kompakte menu med fasefilter og kortindstillinger.
- Teksten under «Kort sagt» på forsiden er opdelt i korte afsnit og punktliste, så den er nemmere at skimme. Vandmiljø nævnes nu på samme overordnede niveau som de øvrige effekter — uden det konkrete antal kystvande i god tilstand.
- I nabosammenligningen under «Proces & fremdrift» vises grænsenaboer (fælles kommunegrænse) først i dropdownen — ikke trepart-naboer fra samme vandoplandsplan. Horsens og Samsø kan dele trepart med Odense uden at være grænsenaboer; de ligger nu under «Øvrige kommuner». Gennemsnitsbjælken hedder «Trepart-naboer gns.» for at skille de to begreber ad.
- «Den fulde liste» har fået den samme filterrække som ranglisten (område, Mod målet / Ift. ansvar / Absolut og Projektfaser) — så du kan ændre visning uden at scrolle tilbage til toppen.
- Knapper og vælgere i kontrolrækker (rangliste, kort, projekter og projektliste) har fået samme størrelse og valgt-stil — grøn markering på segmenter og ens trigger-knapper til dropdowns som Projektfaser og Kortvisning.
- Kortkontrollerne på kommuneoversigten og enkelt-kommunesider bruger nu den kompakte menu på alle skærmstørrelser: indsatsområde-dropdown, Projektfaser og Kortvisning — i stedet for mange rækker med pill-knapper og tilvalg-toggles.
- Fra nøgletal og kommune-benchmarks kan man åbne kortet med de rigtige lag tændt — naturpotentiale, Natura 2000 eller §3 — i fuld skærm.
- Projektlisten viser overlap med naturpotentiale i hektar, eller «0 ha overlap», så man ikke skal åbne hvert projekt for at se det.
- Kommunekortets farveskala har tal (procent eller hektar) i stedet for kun «høj / middel / lav». En kort forklaring under kortet siger, hvad farven måler.
- På den enkelte kommuneside kan man skifte kommune i overskriften uden at gå tilbage til listen. Adressen og filtrene følger med.
- «Det vi vil gøre» og «Det vi vil opnå» har fået en sætning hver, så forskellen mellem indsats og effekt er tydelig uden at åbne mere.
- Opdateringsmærket siger nu «MARS-data opdateret», fordi de øvrige kilder har egne datoer.
- Siden fortæller nu åbent, hvordan den er lavet med AI. Et nyt afsnit på Data og metode forklarer, hvad AI er brugt til (kode og tekster), at tallene ikke kommer fra en sprogmodel men fra åben kode og offentlige data, at vurderinger som «på sporet» er faste regler i koden, og at teksterne ikke er fagligt gennemgået linje for linje. Footeren og videnscentret linker dertil, og der er et link til at melde fejl.
- Alle artikler i videnscentret er gennemgået og tjekket mod primærkilderne (aftaleteksterne, SGAV, Klimarådet, KF26 og lovgivningen) og rettet, hvor de ikke holdt. Bl.a. nævner de nu, at Ministeriet for Grøn Trepart i juni 2026 blev omdøbt til Ministeriet for Natur og Dyrevelfærd. CO₂-artiklen forklarer, at aftalen har et bindende mål for land- og skovbrug på 55–65 % i 2030, og at klimabidraget i 2030 især kommer fra afgifter og andre tiltag i landbruget — ikke fra lavbund og skov. Naturmålet er beskrevet præcist som mindst 20 % af landarealet, fastsat i en kommende lov. Og vandløbsindsatsen er beskrevet som en del af vandområdeplanerne (ca. 7.300 km og 1.400 spærringer), ikke af trepartsaftalen.
- Når du holder musen over et areal i kortlaget «Vand, natur & skov», ser du nu ikke kun projektets navn, men også areal, hvilket EU-direktiv projektet hører under, projektår og sagsnummer. Datakilden (FVM Markkort) har ikke et link til de enkelte projekter.

### Dataopdatering
- KF26's høringsmateriale for lavbund og skov er lagt ind sammen med Klimarådets baggrundsnotat om trepartens arealmål: bl.a. 71.100 ha kulstofrig lavbund under udtagning (december 2025) og rådets risikovurdering — ca. 20.000 ha realiseret ved den nuværende afgift på 40 kr./ton mod ca. 70.000 ha ved rådets anbefalede 125 kr./ton.
- Markkort 2026 og biodiversitetslag fra Arealdata hentes nu i en separat månedlig spatial datakørsel, adskilt fra den daglige opdatering, så de tunge GIS-beregninger kører isoleret.
- Natura 2000 og §3-beskyttet natur tegnes nu fra lokale, forenklede polygoner i stedet for live WMS, så områderne er synlige ved nationalt zoom. Fuldopløsnings-data bruges stadig i overlap-beregningerne.
- Datagrundlaget er opdateret med MARS-udtrækket og de øvrige datakilder fra 4. november 2026.

### Fjernet
- Dyre-silhuetterne bag naturtal og kort er fjernet, så de ikke konkurrerede med tallene.
- Kortlaget «Prioriterede naturarealer (30 %)» er midlertidigt fjernet fra «Lag»-menuen. Danmarks Miljøportal udstiller ikke længere laget, så det viste ingenting, når man slog det til. Det kommer tilbage, hvis Miljøportalen genudgiver det. (Teknisk: Arealdata-navnerummet biodiversitetsindsatsen svarer LayerNotDefined.)
---

## v0.9.6 — 26. april 2026

**Baggrundens dyresilhuetter bruger nu mere danske naturmotiver**

### Forbedring
- Dyresilhuetterne i baggrunden bruger nu mere danske naturmotiver. Kanin/hare er fjernet, og den tidligere generiske sommerfugl er skiftet ud med en mørkegrøn, udfyldt citronsommerfugl-silhuet, som hører hjemme i Danmark.
---

## v0.9.5 — 23. marts 2026

**Delmålskort: tydeligere tal og farvekodet prognosetekst**

### Fejlrettelse
- På bred skærm blev delmålstitler og fodtekst ofte skåret af med prikker, fordi fem kolonner blev meget smalle. Sektionen må nu blive bredere på store skærme, titler brydes over flere linjer (uden ét-linjers afkortning), og tempo-prognosen vises fuldt fra tablet-størrelse og op. På Beskyttet natur forbliver den korte forklaring bevidst i højst to linjer med info-ikon til hele teksten.

### Forbedring
- De store procenttal på delmålskortene er gjort kraftigere (fed skrift). Tempo-linjen starter med "Ved dette tempo når vi:" (tydeliggør at det er et skøn ud fra nuværende hastighed), er sat med fed kursiv, og de projicerede tal og procenten er farvet med samme rød–gul–grøn som statusmærket på kortet.
- På delmålet Beskyttet natur står nu en kort forklaring på, hvorfor der ikke vises samme tempo-fremskrivning som på de øvrige kort (politiske udpegninger frem for MARS-projektfaser).
- De fem delmålskort har nu samme højde i hver række: fodlinjen (prognose eller natur-forklaring) har fast minimumshøjde, og natur-teksten vises i højst to linjer med fuld forklaring bag et lille info-ikon.
- Fodteksten på delmålskortene (tempo-prognose og natur-forklaring) er sat med fed kursiv, så den skiller sig tydeligt ud fra brødteksten ovenfor.
---

## v0.9.4 — 20. marts 2026

**Statuscirklerne på forsiden viser nu konkrete tal mod målet**

### Forbedring
- Under hver af de fem små statuscirkler ved forsiden står nu hvor langt Danmark er i fysiske tal — fx ton kvælstof, hektar lavbund eller skov, og procent ved CO₂ og beskyttet natur. Det matcher samme grundlag som delmålskortene (anlagt / faktisk fremdrift).
---

## v0.9.3 — 18. marts 2026

**UX-forbedringer: pegefinger-cursor på klikbare elementer og konsistent CO₂-navngivning**

### Forbedring
- Klikbare elementer viser nu pegefinger-cursor ved hover — delmålskortene, statuscirklerne, metrikpillerne, luk-knapper og andre interaktive elementer gav tidligere ingen visuel feedback. Rettet.
- Underteksten under overskriften siger nu "CO₂" i stedet for "klima", så den matcher de fem delmål som brugeren ser i brugergrænsefladen.
- Projektets non-profit og ikke-kommercielle karakter er nu tydeliggjort: i footeren og på siden Data og metode står det klart, at Grøn Trepart Tracker er uafhængigt, uden kommercielle interesser og uden finansiering fra organisationer eller myndigheder.
---

## v0.9.2 — 17. marts 2026

**Forklaring tilføjet på kommunekortet: CO₂-data dækker kun frem til 2023**

### Forbedring
- Når CO₂ er valgt på kommunekortet, vises nu en gul informationsboks over kortet. Den forklarer at tallene dækker frem til 2023, at nyere tal kan være undervejs, og linker til Concito / Klimaalliancens dybere kommunale klimamonitorering med 16 omstillingsindikatorer pr. kommune.
---

## v0.9.1 — 17. marts 2026

**CO₂-siden er ryddet op: kort og tabel skjult, link til kommunekort gjort tydeligt**

### Forbedring
- Når CO₂-søjlen er valgt, vises kortet og vandoplande-tabellen ikke længere — de viste begge kun en besked om at data ikke er tilgængeligt på det niveau. Siden er nu renere og fokuseret på det der faktisk er relevant: de nationale KF25-tal.
- Linket til kommunekortet med CO₂-data pr. kommune er nu en tydelig knap nederst i CO₂-sektionen i stedet for en lille tekst gemt væk i en overskrift.
---

## v0.9.0 — 17. marts 2026

**To fejl i automatisk dataopdatering rettet: §3-natur og CO₂ opdaterede aldrig**

### Fejlrettelse
- Tallene for beskyttet natur pr. kommune (§3-arealer) opdaterede aldrig — de viste de tal der lå fra første kørsel og ændrede sig ikke. Fejlen skyldtes at beregningen af §3-arealer pr. kommune blev permanent sprunget over, hvis filen allerede fandtes. Rettet: den geografiske fordeling genberegnes nu ugentligt. (Teknisk: betingelse i fetch_section3.py ændret fra "spring over hvis fil eksisterer" til "spring over hvis fil er under 7 dage gammel".)
- CO₂-fremskrivningen fra KF25 opdaterede aldrig automatisk, selv når Energistyrelsen udgiver nye tal. Scripterne til at hente KF25-kildefilerne og bygge CO₂-data manglede i den daglige workflow. Rettet. (Teknisk: fetch_kf25.py og build_co2_data.py tilføjet til GitHub Actions.)

### Forbedring
- Den daglige automatiske datahentning kørte kun en delmængde af alle datakilder — projektgeometrier (kortpolygoner), Natura 2000, §3-natur, Klimaskovfonden, fredskov og Naturstyrelsen-skov manglede alle. Nu kører alle 12 datakilder automatisk hver morgen. Projektgeometrier hentes kun for nye projekter, så kørslen forbliver hurtig. (Teknisk: fetch_geometries.py, fetch_natura2000.py, fetch_klimaskovfonden.py, fetch_naturstyrelsen_skov.py, fetch_section3.py og fetch_fredskov.py tilføjet til GitHub Actions workflow.)
---

## v0.8.0 — 17. marts 2026

**Ny ETL-sundhedsindikator: se om den daglige datahentning lykkedes**

### Fejlrettelse
- Den daglige automatiske datahentning (GitHub Actions) fejlede ved hvert kørsel med en push-fejl — data blev hentet korrekt, men ændringerne kunne ikke gemmes fordi branch protection-reglerne kræver pull requests. Rettet: botten opretter nu automatisk en pull request og merger den selv. (Teknisk: GH013-fejl ved direkte push til main.)

### Ny funktion
- Siden "Data og metode" viser nu en 30-dages historik over den automatiske datahentning. En række farvede felter — grøn, gul eller rød — afslører med et blik om alle datakilder blev hentet korrekt den pågældende dag. Hold musen over et felt for at se, hvilke kilder der lykkedes og hvilke der evt. fejlede.

### Forbedring
- Den daglige kørsel tog op til 38 minutter på grund af gentagen geokodning af ~6.500 projekter via DAWA's API. Nu caches resultatet mellem kørsler, så kun nye projekter geokodes. Typisk kørselstid reduceret til få minutter.
---

## v0.7.0 — 17. marts 2026

**CO₂-data pr. kommune: for første gang kan du se, hvor meget din kommune udleder**

### Ny funktion
- CO₂-udledning er nu tilgængelig for alle 98 kommuner med faktiske tal — ikke estimater. Kortet farvelægger nu kommunerne efter total CO₂e-udledning (2023), og klik på en kommune viser sektorfordeling (energi, transport, landbrug, affald, industri) samt udviklingen fra 2018 til 2023. (Kilde: Energi- og CO₂-regnskabet, Energistyrelsen / klimaregnskabet.dk)
- National CO₂-oversigt er udvidet med en liste over de kommuner, der udleder mest og mindst — med direkte link til kommunekortet.

### Dataopdatering
- 588 datakald til Klimaregnskabets API hentede data for alle 98 kommuner for årene 2018–2023. Alle kald gennemført uden fejl. Tallene er verificeret mod kildedata for Aalborg og Kalundborg: nøjagtig overensstemmelse (0 afvigelse).
---

## v0.6.0 — 17. marts 2026

**Ekspertfeedback indarbejdet — bedre beskrivelse af datakildernes begrænsninger**

### Forbedring
- Vi har talt med fagfolk hos Miljøstyrelsen og Danmarks Miljøportal og opdateret vores dokumentation. Den beskriver nu mere præcist, hvad tallene dækker — og hvad de ikke dækker.
---

## v0.5.0 — 16. marts 2026

**Ny "Data og metode"-side lanceret. Sitet er nu offentligt.**

### Ny funktion
- En ny side forklarer for hvert tal på dashboardet: præcist hvor data kommer fra, hvordan det behandles, og hvilke forbehold der gælder. Alt er open source — alle kan verificere hvert beregning. ([link](https://github.com/NielsKSchjoedt/groen-trepart-tracker/pull/29))
- En ny illustration viser, hvordan data rejser fra officielle registre til det tal du ser på skærmen.

### Fjernet
- Sitet var beskyttet med et kodeord mens det blev bygget. Kodeordet er nu fjernet — alle kan tilgå sitet frit.
---

## v0.4.0 — 15. marts 2026

**Nyt kommunekort: se fremgangen i din kommune**

### Ny funktion
- Interaktivt kort over alle 98 kommuner, farvekodet efter fremgang på de valgte mål. Klik på en kommune for at se detaljer. ([link](https://github.com/NielsKSchjoedt/groen-trepart-tracker/pull/28))

### Forbedring
- Projektfasernes navne og farver var ikke konsistente på tværs af siden. Nu er "godkendt", "forundersøgelse" og de øvrige faser altid vist ens, uanset hvor man ser dem.
---

## v0.3.0 — 14. marts 2026

**Bedre navigation og kortinteraktion. CO₂-data tilføjet.**

### Ny funktion
- Fast navigationsbar øverst på siden, som følger med når du scroller. Giver hurtig adgang til alle søjler.
- Dato for seneste datahentning vises nu tydeligt — du kan altid se hvornår tallene sidst er opdateret.
- Fremgangsmålerne har fået et farvesignal der viser om et mål er "på sporet", "forsinket" eller "ukendt".
- CO₂-data er nu tilgængeligt i datatabellen med forklaringstekst.

### Forbedring
- Kortet på forsiden er nu nemmere at bruge på mobiltelefon: detaljer vises i et panel der glider op fra bunden af skærmen.

### Dataopdatering
- Daglig automatisk datahentning er kørt.
---

## v0.2.0 — 12. marts 2026

**Første rigtige data hentet. Automatisk daglig opdatering sat op.**

### Ny funktion
- Tallene opdateres nu automatisk hver morgen kl. 06:00 fra de officielle registre (MARS-systemet, MiljøGIS og kommunedata).
- Sitet publiceres automatisk til internettet ved hver opdatering via Cloudflare Pages.

### Dataopdatering
- Første rigtige datahentning gennemført: 1.164 projekter, 37 kystvandsgruppe-planer, 23 vandoplande og data for alle 98 kommuner.
---

## v0.1.0 — 11. marts 2026

**Første version af dashboardet lanceret**

### Fejlrettelse
- Tal og etiketter på fremgangsmålerne overlappede hinanden og var svære at læse. Rettet i flere omgange. (Teknisk: SVG viewBox og label-position justeret.)
- Fremgangsmålernes bue blev klippet af ved kanten og så ufuldstændig ud. Rettet ved at give buen mere plads. (Teknisk: viewBox padding øget.)
- Kortet kunne ikke vises pga. en inkompatibilitet med kortbiblioteket. Løst ved at skifte til en enklere kortintegration. (Teknisk: migreret fra react-leaflet til plain Leaflet.)
- Kortet crashede ved opstart pga. en intern kollision i sidens kode. Rettet.

### Ny funktion
- Dashboard med 5 fremgangsmålere for de centrale mål i aftalen: kvælstof, skov, lavbundsjord, vandløb og beskyttet natur. Nedtælling til 2030-deadline.
- Interaktivt kort over Danmark med kommunegrænser.
- Visualisering af projektpipeline — fra skitse til gennemført projekt.
- Fremskrivning mod 2030-målet baseret på det faktiske tempo, med interaktivt scenarieværktøj.
---

## v0.0.0 — 1. januar 2025

Projektskabelon oprettet. Ingen funktionel release.
