# Mazak Tools v3.04

> 📖 **Prezentare publică.** Acest repository conține doar acest README, imaginile și
> animațiile de mai jos, fără cod sursă. Aplicația e într-un repository privat; textul de aici
> descrie complet arhitectura și comportamentul ei. Vezi și proiectul înrudit, **[MLS-PC](https://github.com/FuzzBC/aerosoft_mls-showcase)**.

![Mazak Tools, toate funcțiile dintr-o privire](docs/screenshots/00-overview.png)

O aplicație Windows într-un singur fișier (HTA) pentru atelierul CNC Mazak. Face cinci lucruri:

- copiază programe `.eia` din rețeaua biroului în folderul propriu al unei mașini, potrivește automat sculele și corecțiile și face backup înainte să suprascrie ceva;
- estimează timpul de ciclu al unui program doar din codul G;
- face lista de scule de care are nevoie o mașină pentru un set de programe;
- arată (și, pe copia de pe mașină, corectează) sculele, corecțiile și opririle M0 ale unui program, fără editor de text;
- **Mazak Programs**: scrie programe macro parametrice gata de rulat (`_MZT_*.EIA`) pentru lucrări de zi cu zi: frezare plană, găurire, filetare cu freza, buzunare, canale, debitare, gravare. Fiecare are desen explicativ, textul exact al programului și simulare cu îndepărtarea materialului.

Cinci module, o singură aplicație: **Transfer Program**, **Calculare Timp**, **Lista Scule**, **Vizualizare Program** și **Mazak Programs** (se deschide din logo-ul `MT`). Toate folosesc același fișier de configurare și același mecanism de verificare a mașinilor. Primele patru sunt file (taburi) în bara de sus. Butonul `📁 Folder Backup` e în dreapta aceleiași bare, iar numărul versiunii stă lângă titlu. Istoricul complet al versiunilor e în [CHANGELOG.md](CHANGELOG.md).

Toate imaginile sunt pe tot ecranul (1920×1080) și vin dintr-o configurație demo locală, temporară (vezi [Demo pe propriul calculator](#demo-pe-propriul-calculator)). Nu apare nicio mașină, cale de rețea sau program real.

## Cuprins

- [Transfer Program](#transfer-program)
- [Calculare Timp](#calculare-timp)
- [Lista Scule](#lista-scule)
- [Vizualizare Program](#vizualizare-program)
- [Mazak Programs](#mazak-programs)
  - [Cele 12 programe](#cele-12-programe)
  - [Funcții comune tuturor programelor](#funcții-comune-tuturor-programelor)
  - [Formatul programelor](#formatul-programelor)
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

**Ce face.** Un singur ecran: alegi o mașină **sau rădăcina programelor din rețea**, apoi un program din listă (în rețea se navighează folder cu folder, cu calea de navigare afișată sus și cu filtru); raportul apare dedesubt. În dreapta listei e coloana de viteze:

- rapid: comutator R1 / R2 / R10;
- corecția avansului (Avans): −/+ de la 10% la 200%;
- valori fixe 50 / 80 / 100 / 120 / 150%.

Orice clic recalculează imediat raportul. Mișcările rapide se calculează din distanțele G53 și viteza axei rotative din configurare, avansurile din cuvintele F ale programului, plus un timp pentru fiecare prindere (M46/M47). Pentru un program din rețea se folosesc parametrii mașinii alese (sau ai primei mașini online). Raportul arată timpul pe operație și total, sculele, fiecare **oprire M0** (cu mesajul ei) ca rând `STOP`, și se poate exporta ca `.txt`.

## Lista Scule

| | |
|---|---|
| ![Lista Scule](docs/screenshots/08-lista-scule.png) **Lista Scule**: până la 5 programe (P1–P5) și harta magaziei cu locașuri folosite și libere | ![Tabel scule](docs/screenshots/09-lista-scule-tabel.png) **Tabel scule**: fiecare T cu ✓ sub fiecare program (P1–P5) care îl folosește |

**Ce face.** Alegi mașina și bifezi până la **5 programe** pe care urmează să le rulezi (a șasea bifă e refuzată cu un mesaj scurt). Fiecare program bifat primește un nume scurt, **P1..P5**. Vederea se actualizează la fiecare bifă:

- **harta magaziei**: câte o căsuță pe locaș (`1..MAGAZINE_SIZE`, zece pe rând), marcată ca folosită sau liberă; un T peste mărimea magaziei e semnalat;
- **tabelul de scule**: un rând pe număr T, cu numele sculei și câte o coloană ✓ pentru P1..P5.

Totul e așezat pentru tipărire (`Printează Lista Scule`, alb-negru), ca să ajungă pe hârtie la mașină.

## Vizualizare Program

| | |
|---|---|
| ![Vizualizare Program](docs/screenshots/10-vizualizare-program.png) **Vizualizare Program**: scule (T / index / H / R), operații și opriri M0 | ![Mod editare](docs/screenshots/11-vizualizare-edit.png) **Mod editare** (doar copia de pe mașină): o bară de context, valorile schimbate în galben cu numărător, opririle M0 ca întrerupătoare |
| ![Previzualizare salvare](docs/screenshots/12-vizualizare-save-preview.png) **Previzualizare salvare**: fiecare linie schimbată, vechi → nou, înainte de scriere (cu backup `_bkp` și ștampila `Editat`) | |

**Ce face.** Arată orice program, de pe mașină sau din rețea: sculele (nume, index, T, H, R), operațiile cu corecțiile H/R și fiecare oprire M0 cu mesajul ei. `Deschide extern` deschide fișierul în editorul implicit (Notepad, dacă nu există altul).

Programele **de pe mașină** au și mod **Edit**. Lista de programe se ascunde în spatele unei bare galbene (mașină, fișier, `‹ Programe`, `Anulare` / `Salvează`). Poți:

- schimba T/H/R la o sculă sau H/R la o operație;
- adăuga, reformula sau scoate oprirea M0 de la începutul și de la sfârșitul fiecărei operații.

Fiecare valoare schimbată devine galbenă, iar un numărător arată câte schimbări sunt. `Salvează` arată întâi fiecare linie schimbată, **vechi → nou**. Apoi recitește fișierul și refuză să scrie dacă s-a schimbat între timp. Altfel face backup în `_bkp/` și rescrie doar liniile schimbate. Fiecare salvare pune în program linia `( Editat Mazak Tools vX.XX : HH:MM ZZ.LL.AAAA )` (cu versiunea aplicației) sub antetul de scule; vizualizarea arată atunci eticheta `EDITAT`. Copiile din rețea sunt mereu doar pentru citire.

---

## Mazak Programs

Un clic pe logo-ul `MT` deschide **Mazak Programs** (al doilea clic te readuce la ecranul anterior). Acestea sunt programe macro parametrice care stau pe mașină sub nume fixe (`_MZT_*.EIA`). La mașină schimbi doar valorile `#8..` din antet; restul programului nu se modifică.

| | |
|---|---|
| ![Alege mașina](docs/screenshots/13-utils-masina.png) **Pasul 1**: alegi mașina; fiecare card are numele, eticheta `N / 12 programe` și grila cu toate cele 12 programe (cele lipsă cu gri și chenar punctat) | ![Cele 12 programe](docs/screenshots/14-utils-programe.png) **Pasul 2**: cele 12 programe, ce face fiecare și dacă e pe mașină |

**Alegerea mașinii și a programului.** Fiecare mașină apare ca un card: sus numele și câte programe are (`N / 12 programe`, verde când le are pe toate), dedesubt o grilă cu toate cele 12 programe, fiecare cu codul și numele lui. Programele care lipsesc de pe mașină apar gri, cu chenar punctat; se instalează la prima folosire. După ce alegi mașina, ecranul arată cele 12 programe, fiecare marcat `PE MAȘINĂ`, `LIPSĂ`, `UPDATE` (versiune mai veche) sau `NECOMPATIBIL` (există un fișier cu acel nume, dar nu e program Mazak Programs). Când deschizi un program vezi:

- bara **ZERO PIESĂ** sus, iar sub ea un rând albastru deschis cu **explicația parametrului selectat** (limite, cote relative la suprafață);
- **parametrii** în stânga, fiecare cu numărul `#`;
- **desenul explicativ**, la scară, cu cotele parametrului selectat etichetate cu `#`-ul lor;
- **simularea**, cu butonul **3D** pentru vederea 3D a piesei;
- **textul programului** exact cum se scrie pe mașină, cu linia parametrului selectat evidențiată.

### Cele 12 programe

Fiecare program are mai jos o captură și o animație a simulării **cu vederea 3D pornită** (de la START până la final, toate operațiile; la opririle M0 se apasă din nou START). În stânga e vederea de sus (X/Y), în dreapta piesa 3D văzută din colțul de sus: materialul se scoate strat cu strat, cu scula și traseul ei. Trecerile de finisare apar cu verde.

Parametrii au același număr în toate programele: `#800` Z sus (suprafața), `#801` Z siguranță, `#802` Z între găuri, `#803` adâncime, `#804` Z final, `#805` adâncime pe nivel, `#806` pas lateral, `#807` adaos finisare, `#808` degajare, `#809` sens frezare, `#820`–`#829` scula și originea (vezi [Formatul programelor](#formatul-programelor)). Mai jos sunt doar parametrii proprii fiecărui program.

#### Frezare plană: `_MZT_FRZ_PLANA.EIA`

![Frezare plană](docs/screenshots/15-utils-frz-plana.png)

![Simulare Frezare plană](docs/screenshots/sim-frz-plana.gif)

*Simulare 3D: freza coboară pe niveluri și planează toată suprafața în zig-zag; ultimul nivel, de finisare, apare cu verde.*

Planează fața de sus a piesei pe L × l, de la Z semifabricat până la Z cotă finală, în niveluri egale, cu trecere de finisare.

- Parametri: `#830` lungime pe X, `#831` lățime pe Y, `#800` Z semifabricat, `#804` Z cotă finală, `#836` Până la (Cotă Z / Infinit), `#805` adâncime pe trecere, `#807` adaos finisare, `#806` pas lateral (% din D), `#808` degajare laterală (cel puțin 1 mm), `#837` direcție treceri (pe X / pe Y), `#838` mod (Zig-zag / Un sens / Spirală), `#839` oprire M0 după fiecare nivel; `#834` / `#835` unde stă X0 / Y0 pe piesă.
- Pasul lateral e cel mult 95% din freză, iar ultima trecere iese 1 mm peste margine, ca să nu rămână material.
- **Spirală** (din exterior spre interior): intră din exterior la colțul stânga-față, merge pe marginea suprafeței și fiecare tur e mai mic cu pasul lateral (cel mult 50% din freză). Ultima trecere merge drept pe mijlocul zonei rămase, pe direcția lungă.
- **Până la: Infinit** coboară câte un nivel, urcă și se oprește cu M0; verifici, apeși START pentru încă un nivel și oprești cu RESET când ajungi unde vrei. După M0 scula se reia cu `T M6` înainte de `G43.4`.

| | |
|---|---|
| ![Frezare plană Spirală](docs/screenshots/42-utils-frz-plana-spirala.png) **Spirală**: turele de pe margine spre interior și trecerea finală pe mijloc | ![Frezare plană Infinit](docs/screenshots/27-utils-frz-plana-infinit.png) **Infinit**: programul are M0 după fiecare nivel |

#### Frezare la cotă: `_MZT_FRZ_COTA.EIA`

![Frezare la cotă](docs/screenshots/16-utils-frz-cota.png)

![Simulare Frezare la cotă](docs/screenshots/sim-frz-cota.gif)

*Simulare 3D: fața laterală se frezează la cotă în niveluri pe Z și treceri laterale.*

Frezează o față laterală (X+, X−, Y+ sau Y−) la o cotă exactă, scoțând materialul în treceri pe Z și lateral; freza vine din exterior. Numele parametrilor arată axa după fața aleasă (de ex. „Fața finală la Y =”, „Grosime de scos (pe Y)”). Vederea de sus e desenată la scară: zona de lucru e mărită, cu o bandă din semifabricat, trecerile reale (cel mult 6 desenate) și cotele măsurate din X0 Y0.

- Parametri: `#834` ce față frezez, `#835` poziția finală a feței, `#836` grosime de scos, `#837` / `#838` unde începe și unde se termină fața, `#800` Z sus (de unde începe), `#804` Z jos (până unde frezez), `#805` adâncime pe nivel (ap), `#806` pas lateral (ae, cel mult 90% din freză), `#807` adaos finisare, `#808` ieșire după capete.
- Z sus trebuie să fie strict peste Z jos (altfel alarma 2), iar un pas lateral peste 90% din freză dă alarma 5.

#### Găurire cu burghiu: `_MZT_GAU_BURGHIU.EIA`

![Găurire cu burghiu](docs/screenshots/17-utils-gau-burghiu.png)

![Simulare Găurire cu burghiu](docs/screenshots/sim-gau-burghiu.gif)

*Simulare 3D: 6 găuri pe cerc, cu ciocănire.*

Execută găuri cu burghiul: simplu, cu ciocănire (cu ieșire din gaură) sau cu rupere de șpan. Nu folosește cicluri G81/G83: fiecare mișcare e scrisă din parametri. Lângă desen, un panou separat arată mișcarea burghiului pentru modul ales (G1 albastru, G0 roșu).

- Parametri: `#800` Z suprafață, `#803` adâncime gaură, `#834` adâncimea e la vârf / la diametru plin, `#801` plan R (de aici începe avansul), `#810` mod găurire (Simplu / Ciocănire / Rupere de șpan), `#811` pas pe intrare Q, `#812` retragere la ruperea șpanului (implicit 0,5 mm, mai mică decât Q), `#802` Z între găuri.
- Pozițiile: listă (până la 10), cerc sau matrice (vezi [Poziții](#poziții-găuri-listă-cerc-matrice-și-import)).

![Mișcarea burghiului](docs/screenshots/43-utils-gau-burghiu-miscare.png)

*Rupere de șpan: panoul arată coborârile cu pasul Q (G1, albastru) și retragerile scurte (G0, roșu).*

#### Găurire cu freza: `_MZT_GAU_FREZA.EIA`

![Găurire cu freza](docs/screenshots/18-utils-gau-freza.png)

![Simulare Găurire cu freza](docs/screenshots/sim-gau-freza.gif)

*Simulare 3D: 6 găuri în matrice 3 × 2, coborâre în elice și trecere de finisare pe perete (cu verde).*

Face găuri cu o freză mai mică: coboară în elice (G2/G3) până la adâncimea finală, apoi face o trecere de finisare pe perete. Gaura trebuie să fie mai mare decât freza și cel mult de 2 ori cât freza (altfel ar rămâne un miez; pentru găuri mai mari se folosește Buzunar, circular).

- Parametri: `#800` Z suprafață, `#803` adâncime gaură, `#814` diametru gaură, `#815` pas elice (Z pe tur), `#807` adaos finisare, `#801` Z siguranță, `#809` sens frezare: **În urmă (G3)** / **În contra (G2)**, `#802` Z între găuri.

![Sens G2 și import](docs/screenshots/36-utils-gau-freza-sens-import.png)

*Sensul de frezare e desenat cu o săgeată G3/G2 lângă găuri. La „Poziții găuri” apare „importă din Găurire cu Burghiu”.*

#### Filet interior: `_MZT_FILET_INT.EIA`

![Filet interior](docs/screenshots/19-utils-filet-int.png)

![Simulare Filet interior](docs/screenshots/sim-filet-int.gif)

*Simulare 3D: freza de filetat intră în fiecare gaură și urcă în elice.*

Frezează filet interior (M × pas) prin interpolare elicoidală, într-o gaură deja făcută. Desenul arată freza de filet cu dinți, trecerile radiale și corecția de diametru.

- Parametri: `#800` Z suprafață, `#818` lungime filet, `#816` diametru nominal, `#817` pas filet, `#834` treceri radiale (număr întreg), `#835` corecție diametru, `#836` sens filet (dreapta / stânga), `#819` pornire (jos, urcă / sus, coboară), `#801` Z siguranță.
- Pozițiile se pot importa din programele de găurire de pe mașină.

#### Filet exterior: `_MZT_FILET_EXT.EIA`

![Filet exterior](docs/screenshots/20-utils-filet-ext.png)

![Simulare Filet exterior](docs/screenshots/sim-filet-ext.gif)

*Simulare 3D: filet exterior pe bolț, frezat din exterior.*

Frezează filet exterior pe unul sau mai multe bolțuri, din exterior.

- Parametri: `#800` Z sus bolț, `#818` lungime filet, `#816` diametru nominal, `#817` pas filet, `#834` treceri radiale, `#835` corecție diametru, `#836` sens filet, `#819` pornire jos/sus, `#801` Z siguranță.
- Dacă bolțurile sunt prea apropiate pentru freză (freza ar lovi bolțul vecin), aplicația arată eroare, iar pe mașină programul se oprește cu alarma 4 înainte de prima coborâre.

#### Frezare cilindru: `_MZT_FRZ_CILINDRU.EIA`

![Frezare cilindru](docs/screenshots/21-utils-frz-cilindru.png)

![Simulare Frezare cilindru](docs/screenshots/sim-frz-cilindru.gif)

*Simulare 3D: bolțul se aduce de la diametrul semifabricatului la diametrul final, în treceri circulare.*

Frezează un bolț/cilindru de la diametrul semifabricatului la diametrul final, în treceri circulare pe Z. Desenul de sus arată materialul de scos cu portocaliu, prima trecere radială cotată, adaosul de finisare și sensul de frezare ca săgeată curbă după sculă.

- Parametri: `#832` / `#833` X / Y centru, `#800` Z sus, `#803` înălțime, `#834` diametru final, `#835` diametru semifabricat, `#805` adâncime pe nivel (ap), `#806` pas lateral (ae), `#807` adaos finisare, `#809` sens frezare (În urmă G2 / În contra G3), `#808` degajare la intrare (cel puțin 1 mm).

#### Debitare: `_MZT_DEBITARE.EIA`

![Debitare](docs/screenshots/22-utils-debitare.png)

![Simulare Debitare](docs/screenshots/sim-debitare.gif)

*Simulare 3D: trei tăieturi într-un singur program, coborând pe Z cu pasul ales.*

Taie piesa pe linii drepte sau pe contururi din puncte (până la 30 de puncte), coborând pe Z cu pasul ales. Un punct marcat **start nou** începe o tăietură nouă, așa că un program poate avea mai multe tăieturi. Conturul poate fi deschis (zig-zag sau cu revenire) sau închis.

- Parametri: `#800` Z sus (grosime), `#804` Z final, `#805` pas pe Z, `#834` contur deschis/închis, `#835` mod (deschis), `#801` Z siguranță, `#836` avans pătrundere Z.
- Punctele nu sunt variabile: se scriu direct în program ca linii G1, între `(--- ... scris de Mazak Tools ---)` și `(--- SFARSIT ... ---)`.

![Debitare Nr. puncte](docs/screenshots/38-utils-debitare-puncte.png)

*„Nr. puncte” are săgeți ◀ ▶: adaugi sau scoți un punct cu un singur clic.*

#### Lang: `_MZT_LANG.EIA`

![Lang](docs/screenshots/23-utils-lang.png)

![Simulare Lang](docs/screenshots/sim-lang.gif)

*Simulare 3D: 2 Lang = 8 găuri; pentru fiecare: lamaj, apoi gaură, apoi filet.*

Grup de 4 găuri (X0 Y0 la mijloc) sau 2 grupuri = 8 găuri. Pentru fiecare gaură: lamaj, apoi gaură (cu burghiu sau cu freză), apoi filet, fiecare cu scula, turația și avansul proprii. Desenul lateral arată scula și elicea doar pentru zona selectată (lamaj, gaură sau filet). Toate cele trei scule se verifică pe mașină înainte de prima mișcare (diametrul citit din tabelul de scule, freză prea mică sau prea mare, filet mai lung decât gaura).

- Parametri generali: `#834` număr Lang (1 / 2), `#835` distanța între găuri, `#836` distanța între (centrele Lang / găurile 2–5), `#837` distanța dintre centrele Lang, `#800` Z suprafață, `#801` Z siguranță, `#802` Z între găuri.
- Lamaj: `#838` diametru, `#839` adâncime, `#840` pas elice, `#841` T, `#842` S, `#843` F.
- Gaură: `#844` se face cu **Burghiu** / **Freză**, `#803` adâncime; cu burghiul `#810` mod (Simplu / Ciocănire / Rupere de șpan), `#811` pas Q, `#812` retragere; cu freza `#814` diametru gaură, `#815` pas elice; `#820` T, `#822` S, `#823` F.
- Filet: `#816` diametru M, `#817` pas, `#818` lungime, `#819` pornire, `#845` T, `#846` S, `#847` F.

![Lang cu freză](docs/screenshots/44-utils-lang-freza.png)

*Lang cu gaura făcută cu freza: desenul lateral arată elicea și pasul ei pentru gaura selectată.*

#### Buzunar: `_MZT_BUZUNAR.EIA`

![Buzunar](docs/screenshots/24-utils-buzunar.png)

![Simulare Buzunar](docs/screenshots/sim-buzunar.gif)

*Simulare 3D: intrare în elice, inele de la centru spre pereți, nivel cu nivel, apoi finisare pe contur (cu verde).*

Buzunar dreptunghiular (cu rază la colțuri) sau rotund: intrare în elice sau pe rampă, inele de la centru spre pereți, nivel cu nivel, apoi trecere de finisare pe pereți.

- Parametri: `#834` formă (Dreptunghi / Cerc), `#832` / `#833` X / Y centru, `#830` / `#831` lungime / lățime, `#835` rază colț, `#836` diametru (rotund), `#800` Z sus, `#803` adâncime, `#805` adâncime pe nivel, `#806` pas lateral (% din D), `#807` adaos finisare, `#837` intrare (Elice / Rampă), `#815` coborâre pe tur de elice, `#813` unghi rampă.
- O rampă de intrare mai scurtă de 0,25 × D e eroare în aplicație.

#### Canal: `_MZT_CANAL.EIA`

![Canal](docs/screenshots/25-utils-canal.png)

![Simulare Canal](docs/screenshots/sim-canal.gif)

*Simulare 3D: canal pe arc, coborâre pe rampă pe linia de mijloc și treceri în jurul ei.*

Canal drept (între două puncte) sau pe arc, de orice lățime: coboară pe rampă pe mijlocul canalului; dacă e mai lat decât freza, face treceri în jurul liniei de mijloc. Un canal mai scurt decât D/2 e eroare în aplicație.

- Parametri: `#834` formă (Drept / Arc), `#835`–`#838` capetele canalului drept (X1, Y1, X2, Y2), `#832` / `#833` centrul arcului, `#839` rază, `#840` / `#841` unghi start / final, `#842` lățime canal, `#800` Z sus, `#803` adâncime, `#805` adâncime pe nivel, `#806` pas lateral (% din D), `#813` unghi rampă.

#### Gravare text: `_MZT_GRAVARE.EIA`

![Gravare text](docs/screenshots/26-utils-gravare.png)

![Simulare Gravare](docs/screenshots/sim-gravare.gif)

*Simulare 3D: textul „DEMO 001” gravat literă cu literă.*

Gravează un text (număr de piesă, dată) cu o sculă de gravat. Literele sunt linii G1 scrise de Mazak Tools dintr-un font cu o singură linie.

- Parametri: `#800` Z suprafață, `#803` adâncime gravare, `#801` Z siguranță, `#836` avans pătrundere Z. Textul, poziția (X/Y start), alinierea, înălțimea literei, spațiul dintre litere și unghiul se aleg în aplicație și se scriu direct ca linii în program.

### Funcții comune tuturor programelor

#### ZERO PIESĂ

![ZERO PIESĂ](docs/screenshots/28-utils-zero-piesa.png)

Bara **ZERO PIESĂ** alege unde stă Z0 pe piesă: Sus / Jos (`#827`); la Frezare plană alege și X0 Stânga / Centru / Dreapta (`#834`) și Y0 Față / Centru / Spate (`#835`). Când schimbi Z0, geometria rămâne aceeași (cotele Z se recalculează).

#### Originea piesei: G54.1 P sau G55 ... G59

| | |
|---|---|
| ![Origine G54.1 P](docs/screenshots/34-utils-origine-g54-1p.png) **G54.1 P**: `#828 = 0`, numărul originii în `#825` | ![Origine G55..G59](docs/screenshots/35-utils-origine-g55-g59.png) **G55 ... G59**: `#828 = 1`, originea în `#829`, aici G56; desenul arată „X0 Y0 (G56)” |

La fiecare program alegi originea piesei:

- `#828` **Tip origine**: `0` = `G54.1 P#825` (originile suplimentare P1, P2 ...), `1` = una dintre originile standard G55–G59;
- `#825` **Origine G54.1 P**: numărul P (1–300), folosit când `#828 = 0`;
- `#829` **Origine**: `0` = G55, `1` = G56, `2` = G57, `3` = G58, `4` = G59, folosit când `#828 = 1`.

**G54 nu se oferă intenționat** (regulă a atelierului). Blocul de start alege originea cu linii simple `G55` ... `G59`, sărind cu `IF [...] GOTO` (etichete `N8391`–`N8399`), fără coduri G calculate. Dacă P nu e între 1 și 300, `#828` nu e 0/1 sau `#829` nu e 0–4, mașina se oprește cu **alarma 93** înainte de orice mișcare; aplicația arată aceleași erori cu roșu.

#### Poziții găuri: listă, cerc, matrice și import

| | |
|---|---|
| ![Poziții în program](docs/screenshots/37-utils-pozitii-program.png) **Listă de 10 poziții**: în program apar ca linii `G0 X.. Y.. (POZITIA n)` | ![Import poziții](docs/screenshots/32-utils-import-pozitii.png) **Import**: Filet interior preia pozițiile din Găurire cu burghiu de pe mașină |

Programele de găurire și filetare au trei modele de poziții: **Listă** (1–10 poziții X/Y, cu ◀ ▶ la „Nr. poziții”), **Cerc** (centru, diametru, număr de poziții, unghiul primei poziții) și **Matrice** (prima poziție, pas X/Y, coloane, rânduri). Pozițiile **nu sunt variabile `#`**: aplicația le scrie direct în program, în zona

```
(--- POZITII - scrise de Mazak Tools ---)
( MODEL LISTA : N 10 )
...
G0 X15. Y12.5 (POZITIA 1)
...
(--- SFARSIT - scris de Mazak Tools ---)
```

Ca să le schimbi, le modifici în aplicație și salvezi. Filet interior/exterior și găuririle pot **importa** pozițiile din programul de găurire de pe mașină („importă din Găurire cu Burghiu / Freza”).

#### Desen explicativ, explicația parametrului și „Redesenează”

| | |
|---|---|
| ![Explicația parametrului](docs/screenshots/40-utils-explicatie-parametru.png) **Explicația parametrului**: rândul albastru deschis de sub ZERO PIESĂ; desenul arată doar cotele parametrului selectat și ale celor legați de el | ![Clic pe cotă](docs/screenshots/45-utils-clic-cota.png) **Clic pe o cotă**: un clic pe o valoare `#...` din desen selectează parametrul în lista din stânga, gata de modificat |
| ![Redesenează](docs/screenshots/39-utils-redeseneaza.png) **Redesenează**: în timp ce scrii (aici Diametru cerc 160), desenul așteaptă; butonul devine activ | |

Desenul arată vederea de sus și din lateral, **la scară**, din valorile reale. Când sunt multe treceri sau niveluri, se desenează câteva reprezentative (prima, cu cota ei, și ultima), iar restul apar ca „… N niveluri …”. Adaosul de finisare e cotat, iar scula apare pe fiecare desen cu diametrul ei (de ex. `T3 Ø20`). Cotele sunt cu săgeți și sunt etichetate cu `#`-ul lor (de ex. `#835=120`); fără parametru selectat (sau cu clic pe un loc gol) apar doar cotele principale, iar originea și scula apar mereu.

Cât timp scrii într-un câmp, doar câmpul se marchează; desenul se reface când ieși din câmp sau când apeși **Redesenează** (lângă „Desen explicativ”). Explicația parametrului selectat stă pe un rând lat, albastru deschis, între ZERO PIESĂ și parametri. Notele (de ex. „Diametrul sculei se citește pe mașină din tabelul de scule (#61000+T)” când `#821 = 0`) apar cu galben jos în panoul din stânga, lângă parametrii sculei.

#### Simulare

| | |
|---|---|
| ![Simulare](docs/screenshots/29-utils-simulare.png) **Simulare în lucru, cu 3D pornit**: vederea de sus și piesa 3D (aici Buzunar), linia curentă evidențiată în program | ![Simulare la M0](docs/screenshots/30-utils-simulare-m0.png) **Simulare la M0**: se oprește și așteaptă ▶ START, ca mașina |
| ![Finisare cu verde](docs/screenshots/46-utils-simulare-finisare.png) **Finisare**: trecerile de finisare apar cu verde, cu legenda „finisare” | |

Simularea arată vederea de sus (X/Y) și din lateral (X/Z). Butonul **3D**, imediat după titlul „Simulare”, e **oprit implicit**. Pornit, înlocuiește vederea laterală cu piesa în 3D văzută din colțul de sus: materialul scos pe straturi, scula și traseul ei. Oprit, revine vederea laterală. Vederea 3D e desenată fără WebGL, cu un timp limitat pe cadru, ca aplicația să nu se blocheze. Conturul semifabricatului rămâne vizibil peste materialul scos, iar trecerile de finisare (Frezare plană, Frezare la cotă, Găurire cu freza, Frezare cilindru, Buzunar) apar cu verde. Folosește avansurile reale, cu vitezele Încet / Real / 4x / 16x / 64x / Tot și timpul estimat. Pornește doar cu **▶ START**, se oprește la fiecare M0 și așteaptă din nou START. Cu D = 0 (diametrul citit pe mașină), desenul și simularea folosesc o freză estimată (de ex. Ø20 la Frezare plană), iar nota de sub simulare precizează acest lucru.

#### Validare

![Validare](docs/screenshots/31-utils-validare.png)

O valoare greșită face câmpul roșu, cu mesaj sub el și o listă deasupra desenului. Până nu o corectezi, nu se poate salva și simularea nu pornește.

Aceleași reguli se verifică și **pe mașină**, în programul scris (vezi [Blocul de siguranță](#formatul-programelor)). Fiecare parametru de tip opțiune (0/1, 0–2 ...) e verificat pe mașină: trebuie să fie număr întreg între 0 și n-1, altfel programul se oprește cu alarma 91 înainte de orice mișcare.

#### Copiere, salvare, actualizare și ștergere

| | |
|---|---|
| ![Copiază pe mașină](docs/screenshots/33-utils-copiaza-pe-masina.png) **Copiază pe mașină**: un program care lipsește se scrie o dată, cu numele fix, după previzualizare | ![Actualizează](docs/screenshots/41-utils-actualizeaza.png) **Actualizează (cu backup)**: un program mai vechi de pe mașină se rescrie în formatul curent, păstrând valorile |
| ![Update pe mașini](docs/screenshots/47-utils-update-masini.png) **Update**: cardul mașinii arată eticheta portocalie `Update: N`, iar programele vechi au săgeata ↑ | ![Actualizează toate](docs/screenshots/48-utils-actualizeaza-toate.png) **Actualizează toate (N)**: toate programele vechi de pe mașină, deodată, cu backup |
| ![Editor extern și ștergere](docs/screenshots/49-utils-editor-sterge.png) **Editor extern** și **Șterge de pe mașină**, lângă butoanele programului | |

- **Copiază pe mașină**: programul lipsă se scrie o singură dată, după ce vezi primele linii.
- **Salvează pe mașină**: la un program existent se schimbă doar valorile din antet; înainte vezi lista schimbărilor (`#830 400 → 450`), iar copia veche merge în `_bkp/`. Se actualizează și linia `( Editat Mazak Tools vX.XX : ... )`. Dacă scrierea nu reușește, aplicația spune motivul (folder lipsă, fișier doar pentru citire, blocat, fără drepturi) și pune la loc programul vechi din `_bkp/`.
- **Actualizează (cu backup)**: un program mai vechi (alt format sau parametri lipsă) se rescrie în formatul curent, păstrând valorile citite; originalul merge în `_bkp/`.
- **Actualizează toate (N)**: după alegerea mașinii, o notă arată câte programe sunt mai vechi decât versiunea din aplicație; butonul le actualizează pe toate, fiecare cu backup. Programele ale căror valori nu trec verificările sunt sărite și listate.
- **Editor extern**: deschide programul în editorul asociat cu `.EIA` în Windows (altfel Notepad).
- **Șterge de pe mașină**: după confirmare, mută programul în `_bkp/`.
- **Reîncarcă**: recitește programul de pe mașină.

### Formatul programelor

Fiecare program e un program macro Mazak EIA obișnuit, scris o dată de aplicație și apoi modificat **doar în valorile din antet**:

- **Marcaj**: linia `( MT v3.04 : FRZ_PLANA v1.01 )` sus: versiunea Mazak Tools care a scris programul și versiunea formatului programului (de la v1.00). După această linie aplicația își recunoaște programele; un format mai vechi se actualizează cu backup, păstrând valorile.
- **Variabile**:
  - antetul folosește doar `#800`–`#849`, iar același număr are același sens în toate programele;
  - comune: `#820` T sculă, `#821` diametru sculă, `#822` turație S, `#823` avans, `#824` avans finisare, `#825` origine `G54.1 P`, `#826` axa rotativă adusă la 0 (A sau C), `#827` Z0 sus/jos, `#828` tip origine, `#829` origine G55–G59;
  - variabilele de calcul ale programului sunt doar `#850`–`#899`;
  - pozițiile găurilor și punctele de debitare nu sunt variabile: sunt linii G0/G1 scrise de aplicație.
- **Diametrul sculei**: `#821 = 0` înseamnă că programul citește diametrul din tabelul de scule al mașinii, `#[61000+T]`. O valoare scrisă îl forțează.
- **Fără cicluri fixe**: găurirea, ciocănirea și ruperea de șpan sunt scrise ca mișcări G0/G1 calculate din parametri.
- **Bloc de start**: `M9 / M5 / G49`, apoi `G90 G53 Z0.`, `G53 X-1500.` și `G53 Y0.` (zone sigure, înainte de rotirea mesei și de schimbarea sculei), originea (`G54.1 P#825` sau `G55`...`G59` după `#828`/`#829`), A/C și B la 0, `T[#820] M6`, `G43.4`, turație și răcire. Apoi scula merge întâi pe X Y deasupra piesei și abia după aceea coboară la Z siguranță; nu există mișcări rapide combinate X Y Z.
- **Oprire M0 și schimbare de sculă în program**: `G49` înainte de `G53`, iar după M0 scula se reia cu `T M6` înainte de `G43.4`.
- **Bloc de siguranță**: după antet, fiecare valoare e verificată pe mașină. O valoare greșită oprește programul cu alarmă (`#3000`) înainte de orice mișcare. Mesajele sunt scrise fără spații, ca pe mașină:

  | Alarmă | Mesaj | Când apare |
  |---|---|---|
  | 91 | `VALOARE-ZERO-SAU-NEGATIVA` | adâncimi, pași, diametre zero sau negative; orice parametru de tip opțiune care nu e întreg între 0 și n-1 |
  | 92 | `DIST-SIGURANTA-PREA-MICA` | plan R, Z siguranță sau degajare prea mici |
  | 93 | `SCULA-SAU-ORIGINE-GRESITA` | T < 1, P în afara 1–300, `#828` nu e 0/1, `#829` nu e 0–4, valori care nu sunt întregi, nicio poziție de găurit |
  | 94 | `TURATIE-SAU-AVANS-0` | S sau F zero |

  Pe lângă acestea, fiecare program are alarmele lui (`#3000=1`, `2`...), de ex. la Frezare la cotă alarma 2 când Z sus nu e strict peste Z jos.

- **Bloc de final**: Z sus cu G53, X parcat la G53 X-1500, Y în spate, ultima origine refăcută, `M2`.

**Testare.** Generatoarele au trecut printr-o verificare automată de **peste 4.000 de combinații de parametri** pe toate cele 12 programe (inclusiv valori greșite și la limită), rulate prin simulatorul aplicației, fără nicio mișcare nesigură. Pe programele scrise de aplicație se verifică în plus că nicio variabilă `#` nu apare de două ori în antet, că variabilele stau în intervalele de mai sus și că după `G43.4` scula nu coboară pe Z înainte de mișcarea pe X Y. Chiar și așa: **rulează fiecare program nou întâi în aer** (cu Z ridicat sau fără piesă) înainte de prima tăiere.

---

## Structura repository-ului

`README.md`, `CHANGELOG.md` și `docs/` sunt în rădăcină. Aplicația propriu-zisă e în subfolderul **`Mazak Tools/`**: poți copia folderul oriunde, iar aplicația rulează fără nicio modificare.

Totul e într-un singur fișier, **`Mazak_Tools.hta`**: circa 8.500 de linii de HTML, CSS și JScript, fără compilare și fără dependențe externe. `scriptRes/` conține fișierele de configurare citite la pornire. `_bkp/` și `_log/` se creează la rulare și sunt ignorate de git. Toate căile sunt relative la locul aplicației.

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
2. Pentru o cale **UNC** se dă întâi ping la host (`ping.exe -n 1 -w 1000`), asincron, prin `WshShell.Exec` verificat cu `setInterval`, iar procesul e oprit dacă durează prea mult. Un host oprit pică în circa o secundă și nu ajunge la un `FolderExists()` sincron pe un share lipsă, care ar bloca interfața 20+ secunde.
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
- **Avans**: distanța ÷ `F`-ul liniei, ajustată cu procentul Avans;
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
| `CNC_DIR` | pe mașină | Folderul de programe al mașinii: „Program Vechi”, lista din Calculare Timp / Lista Scule / Vizualizare și locul unde se instalează programele Mazak Programs |
| `CNC_G53_DIST_XYZ` | pe mașină | Distanța de rapid în mm pe X,Y,Z (implicit `1000,400,150`) |
| `ROTARY_DEG` | pe mașină | Viteza de rapid a axei rotative, grade/min (implicit `1500`) |
| `CLAMP_SECS` | pe mașină | Secunde adăugate pe fiecare prindere M46/M47 (implicit `1`) |
| `TIME_CORR` | pe mașină | Multiplicator pe total (`1.11` = mașina e cu 11% mai lentă decât calculul; implicit `1.0`) |
| `MAGAZINE_SIZE` | pe mașină | Locașuri în magazia de scule, pentru harta din Lista Scule (implicit `0` = nesetat) |

### `CNC_SkipPrograms.ini`

Numele de programe scrise aici (cu virgulă sau câte unul pe linie, extensia opțională) sunt ascunse din toate listele. Fișierele nu sunt atinse.

## Cerințe

- Windows, cu `mshta.exe` (vine cu Windows). Dublu-clic pe fișierul `.hta` îl pornește.
- Fără instalare, fără build, fără runtime extern. Totul merge prin `Scripting.FileSystemObject`, `WScript.Shell` și `ADODB.Stream`, componente ActiveX din Windows. De aceea e `.hta` și nu pagină web: browserul nu le permite.
- Dacă Windows marchează fișierul ca venit de pe alt calculator (Mark-of-the-Web): clic dreapta → Properties (Proprietăți) → **Unblock** (Deblocare) înainte să-l deschizi.

## Demo pe propriul calculator

Nu e nevoie de o mașină reală. Pui în `CNC_Programs.ini` foldere locale în loc de căi `\\server\share\...` (căile non-UNC nu fac ping și sunt online imediat ce folderul există) și pui câteva fișiere `.eia` cu blocuri `G65P9500` / `G65 P9602` (vezi [Citirea unui program `.eia`](#citirea-unui-program-eia)).

Exact așa s-au făcut imaginile de mai sus:

- o copie temporară a aplicației într-un folder temporar, mapat pe o literă de unitate temporară;
- două mașini demo (`MZ-DEMO-01` cu magazie de 40, `MZ-DEMO-02` cu 30);
- programe inventate `DEMO-*` cu opriri M0, plus revizii mai noi ale unora într-o rețea falsă;
- cele 12 programe Mazak Programs instalate pe `MZ-DEMO-01` cu butonul **Copiază pe mașină** al aplicației; pe `MZ-DEMO-02` câteva programe într-un format mai vechi, pentru capturile cu actualizare;
- animațiile `sim-*.gif` sunt capturi ale simulării din aplicație (cu butonul 3D pornit), de la START până la final, cu toate operațiile; la fiecare M0 s-a apăsat din nou START.

Configurarea reală nu e atinsă niciodată.

## Observații

- `CNC_SkipPrograms.ini` ascunde nume în toată aplicația; fișierele nu sunt atinse.
- Câmpul „T final” la o sculă fără pereche acceptă doar cifre.
- Calculare Timp nu are buton propriu de tipărire (Lista Scule are); folosește Exportă .TXT.
- Backup-urile se adună în `_bkp/` (Transfer, editări din Vizualizare, salvări și ștergeri din Mazak Programs); ștergerea celor vechi se face manual.
- Programele din Mazak Programs scriu `G43.4` și aduc axele A/C și B la 0 la început, ca pe mașinile cu 5 axe pentru care au fost scrise. Verifică blocul de start înainte să le folosești pe o altă mașină.

## Autor

Realizat de **Pamfile Cristian Ștefan** pentru atelierul CNC Mazak al Aerostar.
