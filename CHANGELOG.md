# Istoric versiuni

Toate schimbările importante din Mazak Tools. Numerele de versiune sunt cele afișate lângă titlu în aplicație (`MT_VERSION`). Istoricul versiunilor se ține doar în acest fișier.

## v3.04 — 17.12.2026

- Mazak Programs: notele (de ex. diametrul sculei citit din tabel) apar jos în panoul din stânga, lângă parametrii sculei

## v3.03 — 17.12.2026

- Ecranul Utils se numește acum **Mazak Programs** (logo-ul `MT`, mesajele și notele)

## v3.02 — 16.12.2026

- Mazak Programs: explicația parametrului selectat e acum pe un rând lat, albastru deschis, între ZERO PIESĂ și lista de parametri cu desenul (nu mai e sub lista din stânga și nu mai seamănă cu o eroare)

## v3.01 — 16.12.2026

- Frezare plană (v1.01): pasul lateral e cel mult 95% din freză (cel puțin 5% suprapunere), ultima trecere iese 1 mm peste margine; la Spirală pasul e cel mult 50% din freză, ca să nu rămână material; degajarea laterală e de cel puțin 1 mm
- Frezare la cotă (v1.01): pasul lateral peste 90% din freză e eroare în aplicație și alarma 5 pe mașină
- Găurire cu freza (v1.01): o gaură mai mare decât de 2 ori freza (după adaosul de finisare) e eroare în aplicație și alarma 5 pe mașină, ca să nu rămână un miez
- Filet interior și exterior (v1.01): numărul de treceri radiale trebuie să fie întreg (verificat și pe mașină); la Filet exterior, bolțurile prea apropiate pentru freză sunt eroare în aplicație și alarma 4 pe mașină
- Frezare cilindru (v1.01): degajarea la intrare e de cel puțin 1 mm
- Lang (v1.01): toate cele trei scule se verifică înainte de prima mișcare (diametru citit din tabelul de scule, freză prea mică sau prea mare, filet mai lung decât gaura)
- Simulare Lang: fiecare sculă are un diametru potrivit operației ei

## v3.00 — 16.12.2026

- Toate programele pornesc de la versiunea **v1.00**; următoarea schimbare de format a unui program va fi v1.01. Formatele mai vechi apar ca „versiune veche”

## v2.99 — 16.12.2026

- Marcajul din program arată versiunea aplicației și a programului: `( MT v3.00 : FRZ_PLANA v1.00 )`
- Cardurile mașinilor arată eticheta portocalie `Update: N` și săgeata ↑ pe programele vechi; după alegerea mașinii apar o notă și butonul **Actualizează toate (N)** (valorile se păstrează, fiecare program are backup în `_bkp`; programele cu valori greșite sunt sărite și listate)
- Butoane noi lângă program: **Editor extern** și **Șterge de pe mașină** (cu confirmare; fișierul se mută în `_bkp`)

## v2.98 — 16.12.2026

- Parametrii din antet sunt renumerotați: doar `#800`–`#849`, același număr are același sens în toate cele 12 programe (de ex. `#800` Z sus, `#801` Z siguranță, `#803` adâncime, `#820`–`#829` sculă și origine); variabilele interne ale programului sunt doar `#850`–`#899`
- Tipul originii e acum `#828` (era `#863`), iar originea G55–G59 e `#829` (era `#864`)
- Fiecare program trebuie actualizat o dată cu „Actualizează (cu backup)”; valorile se păstrează

## v2.97 — 16.12.2026

- Bloc de start nou în toate programele: `G49`, `G53 Z0`, `G53 X-1500`, `G53 Y0`, originea, A/C, `T M6`, `G43.4`, turația, răcirea, apoi `G0 X Y` deasupra piesei (scula încă sus) și abia apoi coborârea la Z siguranță; la fel după schimbările de sculă de la Lang și după M0 la Frezare plană

## v2.96 — 16.12.2026

- Ștampila de editare are versiunea aplicației: `( Editat Mazak Tools v2.96 : HH:MM ZZ.LL.AAAA )`, atât la salvarea din Mazak Programs, cât și la editarea din Vizualizare Program

## v2.95 — 16.12.2026

- Mesajele de alarmă sunt scrise ca pe mașină, fără spații: `#3000=91(VALOARE-ZERO-SAU-NEGATIVA)`, cel mult 26 de caractere

## v2.93 – v2.94 — 16.12.2026

- După schimbarea sculei se merge întâi la Z sigur, apoi pe X Y; fără mișcări rapide combinate X Y Z (înlocuit de blocul de start din v2.97)

## v2.92 — 16.12.2026

- Frezare plană: după M0, scula se reia cu `T M6` înainte de `G43.4` (altfel Z urca până la limita soft); verificat pe mașină

## v2.91 — 16.12.2026

- Frezare plană (oprirea M0) și Lang (schimbarea sculei): `G49` înainte de `G53`, ca să nu apară alarma 972 (G53 cu G43.4 activ)

## v2.90 — 16.12.2026

- Reparat: salvarea programelor nu mai scria nimic din cauza unei căi goale

## v2.89 — 15.12.2026

- La o salvare eșuată aplicația spune motivul real (folder lipsă, fișier doar pentru citire, blocat, fără drepturi, eroarea Windows) și pune la loc programul vechi din `_bkp` dacă scrierea s-a oprit la jumătate

## v2.88 — 15.12.2026

- Buzunar: rampa de intrare prea scurtă (sub 0,25 × D) și Canal mai scurt decât D/2 sunt erori direct în aplicație

## v2.87 — 15.12.2026

- Lang: comentariile din antet nu mai au paranteze în paranteze
- Desene: etichete mai clare la Frezare la cotă, Găurire cu freza (cel mult 5 ture de elice), Canal, Filet și Lang

## v2.79 – v2.86 — 15.12.2026

- Lang: parametru nou „Distanța între” (centrele Lang / găurile 2–5), pentru 2 Lang
- Lang: burghiul are modurile Simplu / Ciocănire / Rupere de șpan, cu pas Q și retragere (alarmă dacă retragerea e 0 sau ≥ Q)
- Lang: desenul lateral arată scula și elicea doar pentru zona aleasă (lamaj, gaură sau filet), cu pasul, pornirea filetului și diametrul M
- Buzunar: intrarea în elice sau pe rampă e desenată când e aleasă intrarea; etichetele X0 Y0 au fundal opac

## v2.74 – v2.78 — 15.12.2026

- Frezare cilindru: inelul subțire de material e mărit pe desen, adaosul de finisare e cotat, sensul de frezare e o săgeată curbă după sculă, o singură trecere radială e desenată (numărul lor e în notă), degajarea e desenată schematic (eticheta are valoarea reală)
- Nota „Doar finisare” când adaosul de finisare e cel puțin cât materialul

## v2.60 – v2.73 — 15.12.2026

- Frezare la cotă: vederea de sus mărește zona de lucru, cu o bandă din semifabricat și linie de întrerupere
- Desene: nivelurile Z siguranță și Z între găuri, marcajul Z0 sus, freza de filet cu dinți, trecerile radiale și corecția de diametru, numerele găurilor în interiorul găurilor
- Frezare cilindru: originea X0 Y0, cercurile semifabricat / final mai clare, trecerile radiale cotate, degajarea de intrare

## v2.59 — 15.12.2026

- Mazak Programs: desenul arată doar cotele parametrului selectat și ale celor legați de el; fără selecție (sau cu clic pe un loc gol), doar cotele principale. Originea și scula apar mereu

## v2.58 — 15.12.2026

- Frezare la cotă: vederea de sus e desenată la scară din valorile reale, cu trecerile reale (cel mult 6 desenate când sunt multe, ultima de finisare în verde), cu cotele măsurate din X0 Y0

## v2.54 — 15.12.2026

- Mazak Programs: un clic pe o valoare `#...` din desen selectează parametrul respectiv în lista din stânga, gata de modificat

## v2.53 — 15.12.2026

- Găurire cu burghiu: mișcarea burghiului e desenată într-un panou separat, pentru modul ales (G1 albastru, G0 roșu)

## v2.51 — 15.12.2026

- Găurire cu burghiu: parametru nou, retragerea la ruperea șpanului (implicit 0,5 mm; alarmă dacă e 0 sau ≥ Q); pasul Q apare doar la Ciocănire și Rupere de șpan; nume și explicații mai clare

## v2.49 — 15.12.2026

- Frezare la cotă: nume de parametri mai clare, care arată axa după fața aleasă (de ex. „Fața finală la Y =”, „Fața începe la X =”, „Grosime de scos (pe Y)”, „Z jos (până unde frezez)”, „Ieșire după capete”), cu explicații noi

## v2.48 — 15.12.2026

- Simulare: trecerile de finisare (Frezare plană, Frezare la cotă, Găurire cu freza, Frezare cilindru, Buzunar) apar cu verde, cu legenda „finisare”

## v2.47 — 15.12.2026

- Frezare plană: în modul Spirală, ultima trecere merge drept pe mijlocul zonei rămase (pe direcția lungă), în loc să meargă în punctul din centru; se sare peste ea dacă mijlocul e deja frezat. Programele vechi se actualizează cu backup, păstrând valorile

## v2.46 — 15.12.2026

- Desene: o singură trecere pe Z cotată (restul ca „… N niveluri …”), adaosul de finisare cotat, scula cu diametrul pe fiecare desen, trecerile laterale simplificate când sunt multe, degajarea laterală afișată și pe Y și la spirală

## v2.45 — 15.12.2026

- Frezare plană: mod nou, **Spirală** (din exterior spre interior). Programele vechi se actualizează cu „Actualizează (cu backup)”

## v2.44 — 14.12.2026

- Lang: gaura se poate face cu **Burghiu** sau cu **Freză** (diametru gaură și pas elice; alarmă dacă freza lipsește sau e mai mare decât gaura)

## v2.43 — 14.12.2026

- Toate desenele au cote cu săgeți, etichete verticale rotite, iar la cotele scurte eticheta stă lângă săgeți

## v2.42 — 14.12.2026

- Frezare cilindru: vederea de sus redesenată, cu săgeți de cotă

## v2.41 — 13.12.2026

- Textele aplicației au diacritice (Transfer Program, Vizualizare Program, ecranul de start, mesajele simulării); fișierele scrise de aplicație (șabloanele `.ini`, jurnalul de transfer, comentariile din programe) rămân fără diacritice, intenționat

## v2.40 — 12.12.2026

- Istoricul versiunilor e doar în CHANGELOG.md; aplicația păstrează doar numărul versiunii
- README descrie doar funcțiile actuale ale aplicației

## v2.39 — 11.12.2026

- Utils, simulare: vederea 3D e oprită implicit; se pornește doar cu butonul 3D

## v2.38 — 11.12.2026

- Utils, simulare: buton 3D după titlul Simulare; pornit, arată piesa 3D văzută din colțul de sus (material scos pe straturi, sculă, traseu) în locul vederii laterale; oprit, revine vederea laterală

## v2.37 — 11.12.2026

- Utils: texte de ajutor verificate și corectate pentru toate cele 12 programe (limite, cote relative la suprafață, fără referințe vechi)

## v2.36 — 11.12.2026

- Utils, card mașină: nume, număr de programe și grilă cu toate cele 12 programe; cele lipsă apar cu gri și chenar punctat

## v2.35 — 11.12.2026

- Utils: verificări noi pe mașină – fiecare opțiune (0/1/2 …) e verificată (interval și număr întreg); Frezare la cotă: Z sus egal cu Z jos dă alarmă (fără împărțire la zero)

## v2.34 — 11.12.2026

- Utils: caseta mare de sus scoasă; la alegerea mașinii fiecare mașină arată numele sus și programele _MZT_ de pe ea, unul sub altul

## v2.33 — 11.12.2026

- Utils: după alegerea mașinii apare o casetă mare cu numele mașinii și toate programele Mazak Tools aflate pe ea

## v2.32 — 11.12.2026

- Utils: în modul G54.1 P alegerea G55–G59 (ascunsă) nu mai blochează salvarea; câmpurile ascunse nu se verifică și nu se scriu niciodată goale

## v2.31 — 11.12.2026

- Utils: programele din v2.29 cu originea G54.1 P se actualizează direct (G55 implicit la #864)

## v2.30 — 11.12.2026

- Utils: alegerea originii mutată pe #863 (tip) și #864 (G54–G59); în v2.29 #839/#848 se suprapuneau cu pozițiile 5 și 10 din lista de găuri. Actualizarea citește corect programele scrise cu v2.29

## v2.29 — 11.12.2026

- Utils: la toate programele se alege originea piesei: G54.1 P... sau G54 ... G59 (#839 tip, #848 G54–G59); verificare pe mașină și în aplicație

## v2.28 — 11.12.2026

- Utils: butoanele de opțiuni și câmpurile se aliniază pe aceeași margine în panoul din stânga; textul de gravat aliniat la stânga

## v2.27 — 11.12.2026

- Utils: programele se numesc _MZT_*
- Programe noi: _MZT_BUZUNAR (dreptunghi/cerc, intrare elice sau rampă, finisare), _MZT_CANAL (drept sau pe arc, orice lățime), _MZT_GRAVARE (text cu font cu o singură linie)
- Filet interior/exterior și Lang: Pornire jos (urcă) sau sus (coboară)
- Valori greșite: căsuța devine roșie, mesaj sub câmp și listă deasupra desenului; simularea nu pornește cu valori greșite
- Simularea pornește doar cu START
- Frezare plană: la D = 0 desenul și simularea folosesc D = 20

## v2.26 — 11.12.2026

- Simulare: spațiu între titlu și butoane; START și De la început, separate de viteze

## v2.25 — 11.12.2026

- Utils: se caută doar programele MZT_*; fără detectare nume vechi, fără redenumire și fără import din _DEBITARE_CONTUR

## v2.24 — 11.12.2026

- Utils: toate programele se numesc MZT_*; programele vechi cu _ se pot redenumi (vechiul fișier merge în _bkp)
- Utils: în desene apar referințele #800, #821... în loc de text
- Utils: verificări de siguranță în fiecare program (valori zero sau negative, distanțe de siguranță, turație, avans, scula T, G54.1 P) cu alarmă pe mașină
- Utils: Z sus (G53 Z0) înainte de rotirea mesei și de schimbarea sculei la pornire
- Simulare: conturul semifabricatului rămâne vizibil peste materialul scos
- Simulare: la M0 se oprește și așteaptă butonul START

## v2.23 — 11.12.2026

- Utils: toate programele au acum nume MZT_* (MZT_FRZ_PLANA.EIA, MZT_LANG.EIA...); cele vechi cu „_” se recunosc (NUME VECHI) și se redenumesc cu un clic, vechiul fișier merge în _bkp

## v2.22 — 11.12.2026

- Debitare + Debitare contur = un singur program _DEBITARE.EIA: puncte cu „start nou” pentru mai multe tăieturi (până la 30 de puncte); vechiul _DEBITARE se actualizează cu backup, _DEBITARE_CONTUR se poate importa
- Lang: „Distanța între centre Lang” = distanța dintre cele două centre (X0 la mijloc), implicit 200

## v2.21 — 11.12.2026

- Utils: program nou _LANG.EIA – 4 găuri la 96 mm (sau 2 Lang = 8 găuri) cu lamaj, găurire și filet M14, fiecare cu scula proprie

## v2.20 — 11.12.2026

- Utils: opțiunea Sens redenumită „Sens frezare” cu „În urmă (G3)” / „În contra (G2)” și explicație clară

## v2.19 — 11.12.2026

- Utils: la Filet (și Găurire) pozițiile se pot importa din programul de găurire de pe mașină (buton „importă din” la Poziții)

## v2.18 — 11.12.2026

- Utils: bara ZERO PIESĂ deasupra parametrilor și desenului: Z0 Sus/Jos la toate programele, X0 Stânga/Centru/Dreapta și Y0 Față/Centru/Spate la Frezare plană (implicit stânga-față, Z sus)
- Utils: desenele arată axele X/Y la origine și marcajul Z0

## v2.17 — 11.12.2026

- Frezare plană: nou „Până la” = Cotă Z sau Infinit (coboară cu Adâncime pe trecere la fiecare nivel, M0 după fiecare, RESET oprește)
- Utils: program Utils mai vechi (fără parametrii noi) se actualizează cu backup, păstrând valorile

## v2.16 — 11.12.2026

- Utils: Programe = listă pe rânduri, fiecare program cu explicație (ce face)
- Utils: ajutorul parametrului se șterge la schimbarea mașinii/programului
- Utils: cardurile Programe se așază pe rânduri în lățimea ferestrei

## v2.15 — 11.12.2026

- Utils: după alegerea programului, lista Programe se ascunde și programul apare sus, lângă mașină (un clic o schimbă)

## v2.14 — 11.12.2026

- Utils: butoanele de salvare/copiere aliniate la dreapta pe titlul Program
- Utils: pe desen cotele arată numele parametrilor (ca în panoul de parametri) cu valoarea

## v2.13 — 11.12.2026

- Utils: butonul Copiază / Salvează pe mașină e acum în dreapta, pe titlul panoului Program.

## v2.12 — 11.12.2026

- Găurire cu burghiu: fără cicluri G81/G83/G73; mișcările G0/G1 se calculează din parametri (simplu, ciocănire, rupere de șpan).
- Simulare: se vede materialul scos (sus și lateral), timp real după avansuri, mod încet și rapid, timp estimat; linia care rulează e evidențiată în program.
- Utils: filele (taburile) modulelor se ascund; mașina aleasă apare sus (un clic schimbă mașina); explicația parametrului apare sub panoul de parametri.

## v2.11 — 11.12.2026

- Utils: simulare în timp real a programului (vedere de sus și laterală), cu pornire/pauză și viteză; repornește singură când schimbi un parametru.

## v2.10 — 11.12.2026

- Debitare și Debitare contur: tăieturile și punctele sunt linii G0/G1 simple în program (fără variabile macro pentru ele); antetul are doar Z, pas, mod și avansuri.

## v2.09 — 11.12.2026

- Găurire cu freza: desen lateral refăcut (scula, elicea, diametrul găurii nu mai ies din cadru).

## v2.08 — 11.12.2026

- Utils: Programe pe un rând sus; dedesubt parametrii în stânga și desenul + programul în dreapta.

## v2.07 — 11.12.2026

- Utils: la fiecare clic pe MT se alege întâi mașina; programele, parametrii, desenul și programul apar după alegere.

## v2.06 — 11.12.2026

- Utils: scos titlul, textul explicativ și butonul Înapoi; mașinile și Programe încep direct sus.
- Logo MT: primul clic deschide Utils, al doilea revine la Transfer Program.

## v2.05 — 11.12.2026

- Utils: scoasă lista „Alte programe _ pe mașină”.

## v2.04 — 11.12.2026

- Utils: desenul se adaptează la lățimea ecranului (fără bară de derulare).
- Utils: X parcare G53 fix la -1500 în toate programele (scos din tabel).
- Utils: programul se vede în timp real lângă desen; linia parametrului selectat e evidențiată.
- Utils: butonul se numește acum „Copiază pe mașină”.
- Frezare plană: între niveluri freza urcă peste semifabricat; Z semifabricat = Z final face o trecere la cotă.

## v2.03 — 11.12.2026

- Utils: lista din stânga se numește acum „Programe” (era „Operații”).

## v2.02 — 11.12.2026

- Fereastra „Ce este nou” a fost scoasă; versiunea rămâne afișată lângă titlu.
- Logo-ul MT deschide Utils direct din HTML (merge chiar dacă pornirea dă o eroare).

## v2.01 — 11.12.2026

- Utils (ascuns): un clic pe logo-ul MT deschide ecranul de programe parametrizate.
- Programe cu nume fix: _FRZ_PLANA, _FRZ_COTA, _GAU_BURGHIU, _GAU_FREZA, _FILET_INT, _FILET_EXT, _FRZ_CILINDRU, _DEBITARE, _DEBITARE_CONTUR.
- Alegi mașina, vezi ce programe Utils are; se modifică doar valorile din antet ale programului existent (copie în _bkp).
- Găuriri și filete cu model: listă (până la 10), cerc sau matrice. Debitare cu până la 8 tăieturi, debitare contur cu până la 20 de puncte.
- Desen explicativ pentru fiecare operație; cota parametrului selectat apare cu portocaliu. Diametrul sculei se citește de pe mașină (#61000+T).

## v2.00 — 11.12.2026

- Modulele sunt file (taburi) în bara de sus (meniul din stânga a dispărut); Folder Backup sus, în dreapta.
- Bara de sus se adaptează la orice lățime de ecran și mărime de text; ceasul a fost scos.
- Număr de versiune sub titlu, cu lista de noutăți (clic pe versiune).
- Butoane mașină noi (nume + punct de stare) în toate modulele.
- Calculare Timp: coloană îngustă de viteză lângă programe (R1/R2/R10, Avans −/+ 10–200%, valori fixe).
- Lista Scule: maximum 5 programe (P1..P5), hartă magazie cu locașuri libere / ocupate, tabel scule cu bifă pe program.
- Vizualizare Program: mod editare cu o singură bară de context, valori schimbate în galben, M0 cu comutatoare.
- Editare: înainte de salvare se arată fiecare linie modificată (vechi → nou).
- Programele editate primesc linia ( Editat Mazak Tools : HH:MM ZZ.LL.AAAA ), actualizată la fiecare reeditare.

## Istoric mai vechi

- **10.12.2026** — Lista Scule (lista de scule pentru un set de programe), Vizualizare Program (vizualizare cu editare M0 pe copiile de pe mașină), Calculare Timp pe un singur ecran.
- **01.09.2026** — Prima versiune: Transfer Program și Calculare Timp într-o singură aplicație.
