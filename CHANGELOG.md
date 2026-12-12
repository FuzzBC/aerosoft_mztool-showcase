# Istoric versiuni

Toate schimbările importante din Mazak Tools. Numerele de versiune sunt cele afișate lângă titlu în aplicație (`MT_VERSION`). Istoricul versiunilor se ține doar în acest fișier.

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
