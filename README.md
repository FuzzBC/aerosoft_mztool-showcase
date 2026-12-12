# Mazak Tools

> 📖 **Prezentare publică.** Acest repository conține doar acest README, imaginile și
> animațiile de mai jos, fără cod sursă. Aplicația e într-un repository privat; textul de aici
> descrie complet arhitectura și comportamentul ei. Vezi și proiectul înrudit, **[MLS-PC](https://github.com/FuzzBC/aerosoft_mls-showcase)**.

![Mazak Tools v2.39, toate funcțiile dintr-o privire](docs/screenshots/00-overview.png)

O aplicație Windows într-un singur fișier (HTA) pentru atelierul CNC Mazak. Face cinci lucruri:

- copiază programe `.eia` din rețeaua biroului în folderul propriu al unei mașini, potrivește automat sculele și corecțiile și face backup înainte să suprascrie ceva;
- estimează timpul de ciclu al unui program doar din codul G;
- face lista de scule de care are nevoie o mașină pentru un set de programe;
- arată (și, pe copia de pe mașină, corectează) sculele, corecțiile și opririle M0 ale unui program, fără editor de text;
- **Utils (programele MT)**: scrie programe macro parametrice gata de rulat (`_MZT_*.EIA`) pentru lucrări de zi cu zi: frezare plană, găurire, filetare cu freza, buzunare, canale, debitare, gravare. Fiecare are desen explicativ, textul exact al programului și simulare cu îndepărtarea materialului.

Cinci module, o singură aplicație: **Transfer Program**, **Calculare Timp**, **Lista Scule**, **Vizualizare Program** și **Utils** (se deschide din logo-ul `MT`). Toate folosesc același fișier de configurare și același mecanism de verificare a mașinilor. Primele patru sunt taburi în bara de sus. Butonul `📁 Folder Backup` e în dreapta aceleiași bare, iar versiunea (`v2.39`) stă lângă titlu. Istoricul complet al versiunilor e în [CHANGELOG.md](CHANGELOG.md).

Toate imaginile sunt pe tot ecranul (1920×1080) și vin dintr-o configurație demo locală, temporară (vezi [Demo pe propriul calculator](#demo-pe-propriul-calculator)). Nu apare nicio mașină, cale de rețea sau program real.

## Cuprins

- [Transfer Program](#transfer-program)
- [Calculare Timp](#calculare-timp)
- [Lista Scule](#lista-scule)
- [Vizualizare Program](#vizualizare-program)
- [Utils: programele MT](#utils-programele-mt)
  - [Cele 12 programe](#cele-12-programe)
  - [Funcții comune tuturor programelor](#funcții-comune-tuturor-programelor)
  - [Formatul programelor Utils](#formatul-programelor-utils)
- [Structura repository-ului](#structura-repository-ului)
- [Cum funcționează](#cum-funcționează)
- [Configurare](#configurare)
- [Cerințe](#cerințe)
- [Demo pe propriul calculator](#demo-pe-propriul-calculator)
- [Observații](#observații)

---

## Transfer Program

| | |
|---|---|
| ![Transfer Program](docs/screenshots/01-transfer-program.png) **Transfer Program**: programele vechi (mașina) și cele noi (rețeaua), câte un buton pe mașină | ![Sugestie](docs/screenshots/02-suggestion-match.png) **Sugestie după nume**: alegi fișierul vechi și se evidențiază înlocuitorul probabil din rețea |
| ![Potrivire scule și operații](docs/screenshots/03-tool-op-matching.png) **Potrivire scule și operații**: numerele T se renumerotează, corecțiile H/R se preiau din programul vechi după nume | ![Confirmare](docs/screenshots/04-confirm-transfer.png) **Confirmare**: incluzi sau excluzi fiecare rând, chiar și o singură corecție, înainte să se scrie ceva |
| ![Rezultat](docs/screenshots/05-transfer-result.png) **Rezultat**: unde s-a scris, unde e backup-ul și lista completă a schimbărilor | |

**Ce face.** Două panouri: programul care stă acum în folderul mașinii („Program Vechi”) și folderul din rețea cu reviziile curente („Program Nou”). Când alegi fișierul vechi, aplicația compară după nume toate fișierele și folderele din vederea curentă a rețelei și evidențiază cea mai bună potrivire peste pragul de 0,60. De obicei e revizia mai nouă a aceluiași program. După ce alegi ambele, aplicația citește antetul de scule și blocurile de corecții ale fiecărei operații și arată ce se schimbă de fapt:

- ce scule fizice se păstrează după nume, cu corecțiile H/R din programul *vechi*, pentru că acelea sunt indexate în tabelul de scule al mașinii;
- ce scule sunt noi;
- ce operații se potrivesc după număr sau după nume.

**Cum se folosește.** Alegi mașina, alegi programul vechi, alegi programul nou (sau iei sugestia), verifici tabelele, apeși **Transferă pe mașină** și confirmi. Nu se scrie nimic până nu confirmi. Un fișier cu același nume se salvează întâi cu dată și oră în `_bkp/`.

## Calculare Timp

| | |
|---|---|
| ![Calculare Timp](docs/screenshots/06-calculare-timp.png) **Calculare Timp**: lista de programe, cu o coloană îngustă de viteze (R1/R2/R10, Avans −/+ și valori fixe), raportul dedesubt | ![Raport timp ciclu](docs/screenshots/07-cycle-time-report.png) **Raport timp ciclu**: timp de avans, rapid și total pe fiecare operație, cu opririle M0 ca rânduri `STOP` |

**Ce face.** Un singur ecran: alegi o mașină **sau rădăcina programelor din rețea**, apoi un program din listă (în rețea se navighează folder cu folder, cu „breadcrumbs” și filtru); raportul apare dedesubt. În dreapta listei e coloana de viteze:

- rapid: comutator R1 / R2 / R10;
- override avans (Avans): −/+ de la 10% la 200%;
- valori fixe 50 / 80 / 100 / 120 / 150%.

Orice clic recalculează imediat raportul. Mișcările rapide se calculează din distanțele G53 și viteza axei rotative din configurare, avansurile din cuvintele F ale programului, plus un timp pentru fiecare prindere (M46/M47). Pentru un program din rețea se folosesc parametrii mașinii alese (sau ai primei mașini online). Raportul arată timpul pe operație și total, sculele, fiecare **oprire M0** (cu mesajul ei) ca rând `STOP`, și se poate exporta ca `.txt`.

## Lista Scule

| | |
|---|---|
| ![Lista Scule](docs/screenshots/08-lista-scule.png) **Lista Scule**: până la 5 programe (P1–P5) și harta magaziei cu locașuri folosite și libere | ![Tabel scule](docs/screenshots/09-lista-scule-tabel.png) **Tabel scule**: fiecare T cu ✓ sub fiecare program (P1–P5) care îl folosește |

**Ce face.** Alegi mașina și bifezi până la **5 programe** pe care urmează să le rulezi (a șasea bifă e refuzată cu un mesaj scurt). Fiecare program bifat primește un nume scurt, **P1..P5**. Vederea se actualizează la fiecare bifă:

- **harta magaziei**: câte o căsuță pe locaș (`1..MAGAZINE_SIZE`, zece pe rând), marcată folosit sau liber; un T peste mărimea magaziei e semnalat;
- **tabelul de scule**: un rând pe număr T, cu numele sculei și câte o coloană ✓ pentru P1..P5.

Totul e așezat pentru tipărire (`Printează Lista Scule`, alb-negru), ca să ajungă pe hârtie la mașină.

## Vizualizare Program

| | |
|---|---|
| ![Vizualizare Program](docs/screenshots/10-vizualizare-program.png) **Vizualizare Program**: scule (T / index / H / R), operații și opriri M0 | ![Mod editare](docs/screenshots/11-vizualizare-edit.png) **Mod editare** (doar copia de pe mașină): o bară de context, valorile schimbate în galben cu numărător, opririle M0 ca întrerupătoare |
| ![Previzualizare salvare](docs/screenshots/12-vizualizare-save-preview.png) **Previzualizare salvare**: fiecare linie schimbată, vechi → nou, înainte de scriere (cu backup `_bkp` și ștampila `Editat`) | |

**Ce face.** Arată orice program, de pe mașină sau din rețea: sculele (nume, index, T, H, R), operațiile cu corecțiile H/R și fiecare oprire M0 cu mesajul ei. `Deschide extern` deschide fișierul în editorul implicit (Notepad dacă nu e altul).

Programele **de pe mașină** au și mod **Edit**. Lista de programe se ascunde în spatele unei bare galbene (mașină, fișier, `‹ Programe`, `Anulare` / `Salvează`). Poți:

- schimba T/H/R la o sculă sau H/R la o operație;
- adăuga, reformula sau scoate oprirea M0 de la începutul și de la sfârșitul fiecărei operații.

Fiecare valoare schimbată devine galbenă, iar un numărător arată câte schimbări sunt. `Salvează` arată întâi fiecare linie schimbată, **vechi → nou**. Apoi recitește fișierul și refuză să scrie dacă s-a schimbat între timp. Altfel face backup în `_bkp/` și rescrie doar liniile schimbate. Fiecare salvare pune în program linia `( Editat Mazak Tools : HH:MM ZZ.LL.AAAA )` sub antetul de scule; vizualizarea arată atunci eticheta `EDITAT`. Copiile din rețea sunt mereu doar pentru citire.

---

## Utils: programele MT

Clic pe logo-ul `MT` deschide Utils (al doilea clic te întoarce). Programele Utils sunt programe macro parametrice care stau pe mașină sub nume fixe (`_MZT_*.EIA`). La mașină schimbi doar valorile `#8..` din antet; restul programului nu se modifică.

| | |
|---|---|
| ![Alege mașina](docs/screenshots/13-utils-masina.png) **Pasul 1**: alegi mașina; fiecare card are numele, insigna `N / 12 programe` și grila cu toate cele 12 programe (cele lipsă în gri punctat) | ![Cele 12 programe](docs/screenshots/14-utils-programe.png) **Pasul 2**: cele 12 programe, ce face fiecare și dacă e pe mașină |

**Alegerea mașinii și a programului.** Fiecare mașină apare ca un card: sus numele și câte programe Utils are (`N / 12 programe`, verde când le are pe toate), dedesubt o grilă cu toate cele 12 programe, fiecare cu codul și numele lui. Programele care lipsesc de pe mașină apar gri, cu chenar punctat; se instalează la prima folosire. După ce alegi mașina, ecranul arată cele 12 programe, fiecare marcat `PE MAȘINĂ`, `LIPSĂ` sau `NECOMPATIBIL` (există un fișier cu acel nume, dar nu e program Utils). Când deschizi un program vezi patru lucruri:

- bara **ZERO PIESĂ** și **parametrii** în stânga, fiecare cu numărul `#` și un text de ajutor (din v2.37 verificat și corectat la toate cele 12 programe: limite, cote relative la suprafață, fără referințe vechi);
- **desenul explicativ**, unde cota parametrului ales e evidențiată și etichetată cu `#`-ul ei;
- **simularea**, cu butonul **3D** pentru vederea 3D a piesei;
- **textul programului** exact cum se scrie pe mașină, cu linia parametrului ales evidențiată.

### Cele 12 programe

Fiecare program are mai jos o captură și o animație a simulării **cu vederea 3D pornită** (de la START până la final, toate operațiile; la opririle M0 se apasă din nou START). În stânga e vederea de sus (X/Y), în dreapta piesa 3D văzută din colțul de sus: materialul se scoate strat cu strat, cu scula și traseul ei.

#### Frezare plană: `_MZT_FRZ_PLANA.EIA`

![Frezare plană](docs/screenshots/15-utils-frz-plana.png)

![Simulare Frezare plană](docs/screenshots/sim-frz-plana.gif)

*Simulare 3D: freza coboară pe niveluri și planează toată suprafața în zig-zag.*

Planează fața de sus a piesei pe L × l, de la Z semifabricat până la Z cotă finală, în niveluri egale, cu trecere de finisare.

- Parametri: `#800` lungime pe X, `#801` lățime pe Y, `#802` Z semifabricat, `#803` Z cotă finală, `#811` Până la (Cotă Z / Infinit), `#804` adâncime pe trecere, `#805` adaos finisare, `#806` pas lateral (% din D), `#807` degajare laterală, `#808` direcție treceri (pe X / pe Y), `#809` mod (zig-zag / într-un sens), `#810` oprire M0 după fiecare nivel.
- **Până la: Infinit** coboară câte un nivel, urcă și se oprește cu M0; verifici, apeși START pentru încă un nivel și oprești cu RESET când ajungi unde vrei.

![Frezare plană Infinit](docs/screenshots/27-utils-frz-plana-infinit.png)

*Frezare plană cu „Infinit”: schimbarea apare în lista Modificări, iar programul are M0 după fiecare nivel.*

#### Frezare la cotă: `_MZT_FRZ_COTA.EIA`

![Frezare la cotă](docs/screenshots/16-utils-frz-cota.png)

![Simulare Frezare la cotă](docs/screenshots/sim-frz-cota.gif)

*Simulare 3D: fața laterală se frezează la cotă în niveluri pe Z și treceri laterale.*

Frezează o față laterală (X+, X−, Y+ sau Y−) la o cotă exactă, scoțând materialul în treceri pe Z și lateral; freza vine din exterior.

- Parametri: `#800` fața frezată, `#801` cota finală a feței, `#802` material de scos, `#803` / `#804` început și sfârșit față, `#805` Z sus, `#806` Z jos (Z sus trebuie să fie strict peste Z jos, altfel alarma 2), `#807` adâncime pe nivel (ap), `#808` pas lateral (ae), `#809` adaos finisare, `#810` degajare capete.

#### Găurire cu burghiu: `_MZT_GAU_BURGHIU.EIA`

![Găurire cu burghiu](docs/screenshots/17-utils-gau-burghiu.png)

![Simulare Găurire cu burghiu](docs/screenshots/sim-gau-burghiu.gif)

*Simulare 3D: 6 găuri pe cerc, cu ciocănire.*

Dă găuri cu burghiul: simplu, cu ciocănire cu ieșire sau cu rupere de șpan. Nu folosește cicluri G81/G83: fiecare mișcare e scrisă din parametri.

- Parametri: `#800` Z suprafață, `#801` adâncime gaură, `#802` adâncimea e la vârf / la diametru plin, `#803` plan R, `#804` ciclu, `#805` pas ciocănire Q, `#806` Z între găuri.
- Pozițiile: listă (până la 10), cerc sau matrice (vezi [Poziții](#poziții-găuri-listă-cerc-matrice-și-import)).

#### Găurire cu freza: `_MZT_GAU_FREZA.EIA`

![Găurire cu freza](docs/screenshots/18-utils-gau-freza.png)

![Simulare Găurire cu freza](docs/screenshots/sim-gau-freza.gif)

*Simulare 3D: 6 găuri în matrice 3 × 2, coborâre în elice și trecere de finisare pe perete.*

Face găuri de orice diametru cu o freză mai mică: coboară în elice (G2/G3) până la adâncime, apoi o trecere de finisare pe perete.

- Parametri: `#800` Z suprafață, `#801` adâncime gaură, `#802` diametru gaură, `#803` pas elice (Z pe tură), `#804` adaos finisare, `#805` Z siguranță, `#806` sens frezare: **În urmă (G3)** / **În contra (G2)**, `#807` Z între găuri.

![Sens G2 și import](docs/screenshots/36-utils-gau-freza-sens-import.png)

*Sensul de frezare e desenat cu o săgeată G3/G2 lângă găuri. La „Poziții găuri” apare „importă din Găurire cu Burghiu”.*

#### Filet interior: `_MZT_FILET_INT.EIA`

![Filet interior](docs/screenshots/19-utils-filet-int.png)

![Simulare Filet interior](docs/screenshots/sim-filet-int.gif)

*Simulare 3D: freza de filetat intră în fiecare gaură și urcă în elice.*

Frezează filet interior (M × pas) prin interpolare elicoidală, într-o gaură deja făcută.

- Parametri: `#800` Z suprafață, `#801` lungime filet, `#802` diametru nominal, `#803` pas filet, `#804` treceri radiale, `#805` corecție diametru, `#806` sens filet (dreapta / stânga), `#808` pornire (jos, urcă / sus, coboară), `#807` Z siguranță.
- Pozițiile se pot importa din programele de găurire de pe mașină.

#### Filet exterior: `_MZT_FILET_EXT.EIA`

![Filet exterior](docs/screenshots/20-utils-filet-ext.png)

![Simulare Filet exterior](docs/screenshots/sim-filet-ext.gif)

*Simulare 3D: filet exterior pe bolț, frezat din exterior.*

Frezează filet exterior pe un bolț, din exterior.

- Parametri: `#800` Z sus bolț, `#801` lungime filet, `#802` diametru nominal, `#803` pas filet, `#804` treceri radiale, `#805` corecție diametru, `#806` sens filet, `#808` pornire jos/sus, `#807` Z siguranță.

#### Frezare cilindru: `_MZT_FRZ_CILINDRU.EIA`

![Frezare cilindru](docs/screenshots/21-utils-frz-cilindru.png)

![Simulare Frezare cilindru](docs/screenshots/sim-frz-cilindru.gif)

*Simulare 3D: bolțul se aduce de la diametrul semifabricatului la diametrul final, în treceri circulare.*

Frezează un bolț/cilindru de la diametrul semifabricatului la diametrul final, în treceri circulare pe Z.

- Parametri: `#800` / `#801` X / Y centru, `#802` Z sus, `#803` înălțime, `#804` diametru final, `#805` diametru semifabricat, `#806` adâncime pe nivel (ap), `#807` pas lateral (ae), `#808` adaos finisare, `#809` sens frezare (În urmă G2 / În contra G3), `#810` degajare intrare.

#### Debitare: `_MZT_DEBITARE.EIA`

![Debitare](docs/screenshots/22-utils-debitare.png)

![Simulare Debitare](docs/screenshots/sim-debitare.gif)

*Simulare 3D: trei tăieturi într-un singur program, coborând pe Z cu pasul ales.*

Taie piesa pe linii drepte sau pe contururi din puncte (până la 30 de puncte), coborând pe Z cu pasul ales. Un punct marcat **start nou** începe o tăietură nouă, așa că un program poate avea mai multe tăieturi. Contur deschis (zig-zag sau cu revenire) sau închis.

- Parametri: `#800` Z sus (grosime), `#801` Z final, `#802` pas pe Z, `#803` contur deschis/închis, `#804` mod (deschis), `#806` Z siguranță, `#807` avans pătrundere Z.
- Punctele nu sunt variabile: se scriu direct în program ca linii G1, între `(--- ... scris de Mazak Tools ---)` și `(--- SFARSIT ... ---)`.

![Debitare Nr. puncte](docs/screenshots/38-utils-debitare-puncte.png)

*„Nr. puncte” are săgeți ◀ ▶: adaugi sau scoți un punct dintr-un clic.*

#### Lang: `_MZT_LANG.EIA`

![Lang](docs/screenshots/23-utils-lang.png)

![Simulare Lang](docs/screenshots/sim-lang.gif)

*Simulare 3D: 2 Lang = 8 găuri; pentru fiecare: lamaj, apoi gaură, apoi filet.*

Grup de 4 găuri la 96 mm (X0 Y0 la mijloc) sau 2 grupuri = 8 găuri. Pentru fiecare gaură: lamaj, apoi gaură, apoi filet (M14), fiecare cu scula, turația și avansul lui.

- Parametri: `#800` număr Lang, `#801` distanța între găuri, `#802` distanța între centrele Lang, `#803` Z suprafață, `#804` Z siguranță, `#805` Z între găuri; lamaj `#806`–`#811` (diametru, adâncime, pas elice, T, S, F); gaură `#812`–`#816` (adâncime, Q, T, S, F); filet `#817`–`#819` (diametru M, pas, lungime), `#831` pornire filet, `#828`–`#830` (T, S, F).

#### Buzunar: `_MZT_BUZUNAR.EIA`

![Buzunar](docs/screenshots/24-utils-buzunar.png)

![Simulare Buzunar](docs/screenshots/sim-buzunar.gif)

*Simulare 3D: intrare în elice, inele de la centru spre pereți, nivel cu nivel, apoi finisare pe contur.*

Buzunar dreptunghiular (cu rază la colțuri) sau rotund: intrare în elice sau pe rampă, inele de la centru spre pereți, nivel cu nivel, apoi trecere de finisare pe pereți.

- Parametri: `#800` formă, `#801` / `#802` X / Y centru, `#803` / `#804` lungime / lățime, `#805` rază colț, `#806` diametru (rotund), `#807` Z sus, `#808` adâncime, `#809` adâncime pe nivel, `#810` pas lateral, `#811` adaos finisare, `#812` intrare (elice / rampă), `#813` coborâre pe tur elice, `#814` unghi rampă.

#### Canal: `_MZT_CANAL.EIA`

![Canal](docs/screenshots/25-utils-canal.png)

![Simulare Canal](docs/screenshots/sim-canal.gif)

*Simulare 3D: canal pe arc, coborâre pe rampă pe linia de mijloc și treceri în jurul ei.*

Canal drept (între două puncte) sau pe arc, de orice lățime: coboară pe rampă pe mijlocul canalului; dacă e mai lat decât freza, face treceri în jurul liniei de mijloc.

- Parametri: `#800` formă (drept / arc), `#801`–`#804` capetele canalului drept, `#805`–`#809` centru, rază și unghiuri arc, `#810` lățime canal, `#811` Z sus, `#812` adâncime, `#813` adâncime pe nivel, `#814` pas lateral, `#815` unghi rampă.

#### Gravare text: `_MZT_GRAVARE.EIA`

![Gravare text](docs/screenshots/26-utils-gravare.png)

![Simulare Gravare](docs/screenshots/sim-gravare.gif)

*Simulare 3D: textul „DEMO 001” gravat literă cu literă.*

Gravează un text (număr de piesă, dată) cu o sculă de gravat. Literele sunt linii G1 scrise de Mazak Tools dintr-un font cu o singură linie.

- Parametri: `#800` Z suprafață, `#801` adâncime gravare, `#802` Z siguranță, `#803` avans pătrundere Z. Textul, poziția (X/Y start), alinierea, înălțimea literei, spațiul dintre litere și unghiul se aleg în aplicație și se scriu direct ca linii în program.

### Funcții comune tuturor programelor

#### ZERO PIESĂ

![ZERO PIESĂ](docs/screenshots/28-utils-zero-piesa.png)

Bara **ZERO PIESĂ** alege unde stau X0 / Y0 / Z0 pe piesă: X0 Stânga / Centru / Dreapta (`#812`), Y0 Față / Centru / Spate (`#813`), Z0 Sus / Jos (`#827`). Când schimbi Z0, geometria rămâne aceeași (cotele Z se recalculează).

#### Originea piesei: G54.1 P sau G55 ... G59

| | |
|---|---|
| ![Origine G54.1 P](docs/screenshots/34-utils-origine-g54-1p.png) **G54.1 P**: `#863 = 0`, numărul originii în `#825` | ![Origine G55..G59](docs/screenshots/35-utils-origine-g55-g59.png) **G55 ... G59**: `#863 = 1`, originea în `#864`, aici G56; desenul arată „X0 Y0 (G56)” |

La fiecare program alegi originea piesei:

- `#863` **Tip origine**: `0` = `G54.1 P#825` (originile suplimentare P1, P2 ...), `1` = una din originile standard;
- `#825` **Origine G54.1 P**: numărul P (1–300), folosit când `#863 = 0`;
- `#864` **Origine**: `0` = G55, `1` = G56, `2` = G57, `3` = G58, `4` = G59, folosit când `#863 = 1`.

**G54 nu se oferă intenționat** (regulă a atelierului). Blocul de start alege originea cu linii simple `G55` ... `G59`, sărind cu `IF [...] GOTO` (etichete `N8391`–`N8399`), fără coduri G calculate. Dacă P nu e între 1 și 300, `#863` nu e 0/1 sau `#864` nu e 0–4, mașina se oprește cu **alarma 93** „SCULA T SAU ORIGINE PIESA GRESITA”, înainte de orice mișcare; aplicația arată aceleași erori cu roșu.

> În v2.29 originea folosea `#839`/`#848`, aceleași numere ca Y5 și X10 din lista de găuri. Din v2.30 originea e pe `#863`/`#864`, iar pozițiile găurilor sunt scrise direct în program, deci nu mai există suprapuneri. Programele scrise cu v2.29 se citesc corect și se actualizează cu backup (vezi mai jos); din v2.31 se actualizează direct și cele cu originea `G54.1 P`.

#### Poziții găuri: listă, cerc, matrice și import

| | |
|---|---|
| ![Poziții în program](docs/screenshots/37-utils-pozitii-program.png) **Listă de 10 poziții**: în program apar ca linii `G0 X.. Y.. (POZITIA n)` | ![Import poziții](docs/screenshots/32-utils-import-pozitii.png) **Import**: Filet interior preia pozițiile din Găurire cu burghiu de pe mașină |

Programele de găurire și filetare au trei modele de poziții: **Listă** (1–10 poziții X/Y, cu ◀ ▶ la „Nr. poziții”), **Cerc** (centru, diametru, număr de poziții, unghiul primei poziții) și **Matrice** (prima poziție, pas X/Y, coloane, rânduri). Pozițiile **nu mai sunt variabile `#`**: aplicația le scrie direct în program, în zona

```
(--- POZITII - scrise de Mazak Tools ---)
( MODEL LISTA : N 10 )
...
G0 X15. Y12.5 (POZITIA 1)
...
(--- SFARSIT - scris de Mazak Tools ---)
```

Ca să le schimbi, le modifici în aplicație și salvezi. Filet interior/exterior și găuririle pot **importa** pozițiile din programul de găurire de pe mașină („importă din Găurire cu Burghiu / Freza”).

#### Desen explicativ și „Redesenează”

| | |
|---|---|
| ![Redesenează](docs/screenshots/39-utils-redeseneaza.png) **Redesenează**: în timp ce scrii (aici Diametru cerc 160), desenul așteaptă; butonul devine activ | ![Note galbene](docs/screenshots/40-utils-note-galbene.png) **Note galbene** sub panoul din stânga: ajutorul parametrului ales și atenționări |

Desenul arată vederea de sus și din lateral, cu cotele etichetate cu `#`-ul lor (de ex. `#854=120`, `#801=20`); parametrul ales e evidențiat. Cât timp scrii într-un câmp, doar câmpul se marchează; desenul se refă când ieși din câmp sau când apeși **Redesenează** (lângă „Desen explicativ”). Sub panoul din stânga, notele galbene explică parametrul ales și dau atenționări, de ex. „Diametrul sculei se citește pe mașină din tabelul de scule (#61000+T)” când `#821 = 0`.

#### Simulare

| | |
|---|---|
| ![Simulare](docs/screenshots/29-utils-simulare.png) **Simulare în lucru, cu 3D pornit**: vederea de sus și piesa 3D (aici Buzunar), material scos colorat după adâncime, linia curentă evidențiată în program | ![Simulare la M0](docs/screenshots/30-utils-simulare-m0.png) **Simulare la M0**: se oprește și așteaptă ▶ START, ca mașina |

Simularea arată vederea de sus (X/Y) și din lateral (X/Z). Butonul **3D**, imediat după titlul „Simulare”, e **oprit implicit** (din v2.39). Pornit, înlocuiește vederea laterală cu piesa în 3D văzută din colțul de sus, puțin rotită: materialul scos pe straturi, colorat după adâncime, scula și traseul ei. Oprit, revine vederea laterală. Vederea 3D e desenată fără WebGL, cu un timp limitat pe cadru, ca aplicația să nu se blocheze. Materialul scos e colorat după adâncime, conturul semifabricatului rămâne vizibil. Folosește avansurile reale, cu vitezele Încet / Real / 4x / 16x / 64x / Tot și timpul estimat. Pornește doar cu **▶ START**, se oprește la fiecare M0 și așteaptă din nou START. Cu D = 0 (diametrul citit pe mașină), desenul și simularea folosesc o freză estimată (de ex. Ø20 la Frezare plană), iar nota de sub simulare o spune.

#### Validare

![Validare](docs/screenshots/31-utils-validare.png)

O valoare greșită face câmpul roșu, cu mesaj sub el și o listă deasupra desenului. Până nu o corectezi, nu se poate salva și simularea nu pornește.

Aceleași reguli se verifică și **pe mașină**, în programul scris (vezi [Blocul de siguranță](#formatul-programelor-utils)). Din v2.35 fiecare parametru de tip opțiune (0/1, 0-2...) e verificat pe mașină: trebuie să fie număr întreg între 0 și n-1, altfel programul se oprește cu alarma 91 înainte de orice mișcare. La Frezare la cotă, Z sus egal cu Z jos dă alarma 2 (Z SUS SUB Z JOS), deci nu se mai ajunge la o împărțire la zero.

#### Copiere, salvare și actualizare cu backup

| | |
|---|---|
| ![Copiază pe mașină](docs/screenshots/33-utils-copiaza-pe-masina.png) **Copiază pe mașină**: un program care lipsește se scrie o dată, cu numele fix, după previzualizare | ![Actualizează](docs/screenshots/41-utils-actualizeaza-v229.png) **Actualizează (cu backup)**: un program scris cu v2.29 se rescrie în formatul v2.30, păstrând valorile (aici G56) |

- **Copiază pe mașină**: programul lipsă se scrie o singură dată, după ce vezi primele linii.
- **Salvează pe mașină**: la un program existent se schimbă doar valorile din antet; înainte vezi lista schimbărilor (`#800 400 → 450`), iar copia veche merge în `_bkp/`. Se actualizează și linia `( Editat Mazak Tools : ... )`.
- **Actualizează (cu backup)**: un program Utils mai vechi (alt format sau parametri lipsă) se rescrie cu formatul nou, păstrând valorile citite; originalul merge în `_bkp/`.
- **Reîncarcă**: recitește programul de pe mașină.

### Formatul programelor Utils

Fiecare program Utils e un program macro Mazak EIA obișnuit, scris o dată de aplicație și apoi modificat **doar în valorile din antet**:

- **Marcaj**: linia `( MT-UTILS : <ID> : v<N> )` sus. După ea aplicația își recunoaște programele; o versiune mai veche se actualizează cu backup, păstrând valorile.
- **Variabile**:
  - `#800`–`#819` (la Lang și `#828`–`#831`): parametrii proprii ai programului;
  - comune: `#820` T sculă, `#821` diametru sculă, `#822` turație S, `#823` avans, `#824` avans finisare, `#825` origine `G54.1 P`, `#826` axa rotativă adusă la 0 (A sau C), `#827` Z0 sus/jos, `#812`/`#813` X0/Y0 unde există, `#863` tip origine, `#864` origine G55–G59;
  - pozițiile găurilor și punctele de debitare nu sunt variabile: sunt linii G0/G1 scrise de aplicație.
- **Diametrul sculei**: `#821 = 0` înseamnă că programul citește diametrul din tabelul de scule al mașinii, `#[61000+T]`. O valoare scrisă îl forțează.
- **Fără cicluri fixe**: găurirea, ciocănirea și ruperea de șpan sunt scrise ca mișcări G0/G1 calculate din parametri.
- **Bloc de start**: `M9 / M5 / G49`, apoi **`G90 G53 Z0.` înainte de rotirea mesei și de schimbarea sculei**, originea (`G54.1 P#825` sau `G55`...`G59` după `#863`/`#864`), A/C și B la 0, `T[#820] M6`, `G43.4`, turație și răcire.
- **Bloc de siguranță**: după antet, fiecare valoare e verificată pe mașină. O valoare greșită oprește programul cu alarmă (`#3000`) și mesaj clar, înainte de orice mișcare:

  | Alarmă | Mesaj | Când apare |
  |---|---|---|
  | 91 | VALOARE GRESITA - ZERO SAU NEGATIVA | adâncimi, pași, diametre zero sau negative; din v2.35 și orice parametru de tip opțiune care nu e întreg între 0 și n-1 |
  | 92 | DISTANTA DE SIGURANTA PREA MICA | plan R sau Z siguranță prea mici |
  | 93 | SCULA T SAU ORIGINE PIESA GRESITA | T < 1, P în afara 1–300, `#863` nu e 0/1, `#864` nu e 0–4, valori care nu sunt întregi, nicio poziție de găurit |
  | 94 | TURATIE SAU AVANS ZERO | S sau F zero |

  Pe lângă acestea, fiecare program are alarmele lui (`#3000=1`, `2`...), de ex. la Frezare la cotă alarma 2 când Z sus nu e peste Z jos (din v2.35 și când sunt egale).

- **Bloc de final**: Z sus cu G53, X parcat la G53 X-1500, Y în spate, ultima origine refăcută, `M2`.

**Testare.** Generatoarele au trecut printr-o verificare automată de **peste 4.000 de combinații de parametri** pe toate cele 12 programe (inclusiv valori greșite și la limită), rulate prin simulatorul aplicației, fără nicio mișcare nesigură. Pentru v2.30 am verificat în plus, pe programele scrise de aplicație, că nicio variabilă `#` nu apare de două ori în antet și că o listă de 10 poziții se scrie corect. Chiar și așa: **rulați fiecare program nou întâi în aer** (cu Z ridicat sau fără piesă) înainte de prima tăiere.

---

## Structura repository-ului

`README.md`, `CHANGELOG.md` și `docs/` sunt în rădăcină. Aplicația propriu-zisă e în subfolderul **`Mazak Tools/`**: copiezi folderul oriunde și rulează așa cum e.

Totul e într-un singur fișier, **`Mazak_Tools.hta`**: circa 7.500 de linii de HTML, CSS și JScript, fără build și fără dependențe externe. `scriptRes/` conține fișierele de configurare citite la pornire. `_bkp/` și `_log/` se creează la rulare și sunt ignorate de git. Toate căile sunt relative la locul aplicației.

```
Mazak Tools/                     aplicația: copiezi tot folderul
  Mazak_Tools.hta                 toată aplicația
  scriptRes/
    CNC_Programs.ini              lista de mașini + rădăcina rețelei (NU e în git, vezi Configurare)
    CNC_Programs.ini.template     șablon gol
    CNC_SkipPrograms.ini          nume de programe ascunse din toate listele
  _bkp/                           backup automat înainte de orice suprascriere / editare (la rulare)
  _log/                           CNC_TransferLog.txt, o linie pe transfer (la rulare)
docs/screenshots/                 imaginile din README (00-overview.png, câte una pe funcție, sim-*.gif)
CHANGELOG.md
README.md
```

## Cum funcționează

### Verificarea mașinilor: ping, apoi citire

Fiecare mașină configurată (și rădăcina rețelei) e verificată la fel, prin `APP.net`, înainte să apară ca disponibilă:

1. O cale care **nu** e UNC (folder local sau unitate mapată) e „online” imediat ce `FolderExists()` o găsește.
2. Pentru o cale **UNC** se dă întâi ping la host (`ping.exe -n 1 -w 1000`), asincron, prin `WshShell.Exec` verificat cu `setInterval`, și e oprit dacă durează prea mult. Un host oprit pică în circa o secundă și nu ajunge la un `FolderExists()` sincron pe un share lipsă, care ar bloca interfața 20+ secunde.
3. Doar după ping reușit se apelează `FolderExists()` pe share.

Lista se verifică **pe rând**, câte un host, la fiecare încărcare și la fiecare Refresh.

### Citirea unui program `.eia`

`APP.parse` citește două lucruri, după apelurile macro Mazak:

- **Antetul de scule**: fiecare linie dinainte de primul `G17` care conține `G65` și `P9500` definește o sculă: `G65P9500 T<n> H<h> R<r> M1 (<nume>) I<index>`.
- **Operațiile**: un comentariu `(* <nr>-<nume> )` marchează o operație; linia ei `G65 ... P9602 H<h> R<r>` are corecția de lungime/rază.

Extragerea valorilor păstrează formatul numerelor din sursă, așa că o linie rescrisă își schimbă doar valoarea.

### Potrivire vechi ↔ nou și rescriere

- **Sculele** se potrivesc după **nume**. O sculă renumerotată e tot „aceeași sculă”, iar corecțiile H/R vin din fișierul *vechi*. O sculă din rețea fără pereche e marcată „sculă nouă” și își păstrează H/R, cu T editabil.
- **Operațiile** se potrivesc **exact** (același număr *și* nume), apoi **doar după nume**, altfel sunt „operație nouă”.

Transferul rescrie doar valorile schimbate (T în fiecare `G65P9500`; H/R în antet și în linia `P9602` potrivită), niciodată tot fișierul. Un fișier existent se copiază întâi în `_bkp/<nume>_<dată-oră>.EIA`.

### Estimarea timpului de ciclu

Pentru fiecare linie de mișcare raportul adună:

- **Rapid**: mișcările G53 din `CNC_G53_DIST_XYZ` la viteza aleasă (R1 / R2 / R10), mișcările rotative la `ROTARY_DEG`;
- **Avans**: distanța ÷ `F`-ul liniei, înmulțit cu override-ul Avans;
- **Schimbare sculă**: un timp fix pe schimbare;
- **Prindere**: `CLAMP_SECS` pe fiecare `M46`/`M47`;
- **Corecție**: totalul se înmulțește cu `TIME_CORR`.

Opririle M0 (cu mesajele lor) apar unde sunt în program.

### Lista Scule și Vizualizare Program

Lista Scule citește o dată antetul fiecărui program bifat și îl ține în memorie. Listele se unesc după numărul T, câte un rând pe T cu toate numele de sculă văzute. Locașurile libere sunt numerele 1..`MAGAZINE_SIZE` pe care nu le folosește niciun program bifat.

Vizualizare Program folosește aceleași funcții de citire plus o căutare de M0. În fiecare operație găsește mișcările reale de lucru (G1/G2/G3; G0 și G53 nu contează), ca să deosebească un M0 *înainte de prima tăiere* de un M0 *după ultima tăiere*: acestea sunt cele două pe care le gestionează modul Edit. La salvare, modificările se aplică de jos în sus, ca numerele liniilor să rămână valide.

## Configurare

### `CNC_Programs.ini`

Fișierul real `Mazak Tools/scriptRes/CNC_Programs.ini` **nu** e în repository (e ignorat de git). Copiezi `CNC_Programs.ini.template` în `CNC_Programs.ini` și îl completezi. Dacă lipsește, aplicația scrie același șablon la prima pornire și îți cere să-l completezi.

```ini
CNC_NETWORK_PROGRAMS=\\SERVER\CNC_MEM\

[1]
CNC_NAME=Masina 1
CNC_DIR=C:\CNC\Masina1\Programs
CNC_G53_DIST_XYZ=1000,400,150
ROTARY_DEG=1500
CLAMP_SECS=1
TIME_CORR=1.0
MAGAZINE_SIZE=40
```

| Cheie | Unde | Ce înseamnă |
|---|---|---|
| `CNC_NETWORK_PROGRAMS` | global, o dată | Folderul rădăcină pentru „Program Nou”, reviziile curente din rețea |
| `[N]` | pe mașină | Numărul din meniu (1–999); ordinea din fișier e ordinea de afișare |
| `CNC_NAME` | pe mașină | Numele de pe butoanele mașinii în toate modulele (cu punct online/offline) |
| `CNC_DIR` | pe mașină | Folderul de programe al mașinii: „Program Vechi”, lista din Calculare Timp / Lista Scule / Vizualizare și locul unde se instalează programele Utils |
| `CNC_G53_DIST_XYZ` | pe mașină | Distanța de rapid în mm pe X,Y,Z (implicit `1000,400,150`) |
| `ROTARY_DEG` | pe mașină | Viteza de rapid a axei rotative, grd/min (implicit `1500`) |
| `CLAMP_SECS` | pe mașină | Secunde adăugate pe fiecare prindere M46/M47 (implicit `1`) |
| `TIME_CORR` | pe mașină | Multiplicator pe total (`1.11` = mașina e cu 11% mai lentă decât calculul; implicit `1.0`) |
| `MAGAZINE_SIZE` | pe mașină | Locașuri în magazia de scule, pentru harta din Lista Scule (implicit `0` = nesetat) |

### `CNC_SkipPrograms.ini`

Numele de programe scrise aici (cu virgulă sau câte unul pe linie, extensia opțională) sunt ascunse din toate listele. Fișierele nu sunt atinse.

## Cerințe

- Windows, cu `mshta.exe` (vine cu Windows). Dublu-clic pe fișierul `.hta` îl pornește.
- Fără instalare, fără build, fără runtime extern. Totul merge prin `Scripting.FileSystemObject`, `WScript.Shell` și `ADODB.Stream`, componente ActiveX din Windows. De aceea e `.hta` și nu pagină web: browserul nu le permite.
- Dacă Windows marchează fișierul ca venit de pe alt calculator (Mark-of-the-Web): clic dreapta → Properties → **Unblock** înainte să-l deschizi.

## Demo pe propriul calculator

Nu e nevoie de o mașină reală. Pui în `CNC_Programs.ini` foldere locale în loc de căi `\\server\share\...` (căile non-UNC nu fac ping și sunt online imediat ce folderul există) și pui câteva fișiere `.eia` cu blocuri `G65P9500` / `G65 P9602` (vezi [Citirea unui program `.eia`](#citirea-unui-program-eia)).

Exact așa s-au făcut imaginile de mai sus:

- o copie temporară a aplicației într-un folder temporar, mapat pe o literă de unitate temporară;
- două mașini demo (`MZ-DEMO-01` cu magazie de 40, `MZ-DEMO-02` cu 30);
- programe inventate `DEMO-*` cu opriri M0, plus revizii mai noi ale unora într-o rețea falsă;
- cele 12 programe Utils instalate pe `MZ-DEMO-01` cu butonul **Copiază pe mașină** al aplicației; pe `MZ-DEMO-02` doar câteva (iar pentru captura 41, un program scris cu v2.29, pentru actualizare);
- animațiile `sim-*.gif` sunt capturi ale simulării din aplicație (v2.39, butonul 3D pornit), de la START până la final, cu toate operațiile; la fiecare M0 s-a apăsat din nou START.

Configurarea reală nu e atinsă niciodată.

## Observații

- `CNC_SkipPrograms.ini` ascunde nume în toată aplicația; fișierele nu sunt atinse.
- Câmpul „T final” la o sculă fără pereche acceptă doar cifre.
- Calculare Timp nu are buton de tipărire propriu (Lista Scule are); folosește Exportă .TXT.
- Backup-urile se adună în `_bkp/` (Transfer, editări din Vizualizare și salvări Utils); ștergerea celor vechi se face manual.
- Programele Utils scriu `G43.4` și aduc axele A/C și B la 0 la început, ca pe mașinile cu 5 axe pentru care au fost scrise. Verifică blocul de start înainte să le folosești pe altă mașină.
- Capturile 01–12 (Transfer, Calculare Timp, Lista Scule, Vizualizare) sunt din v2.27; aceste module nu s-au schimbat de atunci.
- Captura 13 (cardurile mașinilor), captura 29 (simulare cu 3D) și animațiile sunt din v2.39. Celelalte capturi Utils sunt din v2.30–v2.32: de atunci s-au schimbat doar cardul mașinii, butonul 3D (oprit implicit), verificările de pe mașină și textele de ajutor.

## Autor

Realizat de **Pamfile Cristian Ștefan** pentru atelierul CNC Mazak al Aerostar.
