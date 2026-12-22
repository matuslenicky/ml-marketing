# Kempnote

Firemný web. Od 8. 12. 2026 jediné zameranie: kempy, od 22. 12. 2026 hovorí ku každému kempu a Camping Pullmann je len ukážka, ako to môže vyzerať. Ponuka = kemp v 3D, v ktorom si hosť vyberie termín a parcelu, a aplikácia Recepcia pre majiteľa (dopyty zoradené a označené, kalendár, platby, šablóny odpovedí). Cenník na stránke: Rezervácie bez 3D (cena po hovore), Kemp v 3D 3 000 – 5 000 € podľa počtu a druhov miest, prípojok, položiek a veľkosti areálu + 119 € mesačne, Bar alebo reštaurácia v 3D 1 650 € + 49 € mesačne. Hostia platia priamo kempu na mieste (zálohové faktúry vopred kemp neposiela, od 9. 12. 2026 sú z Recepcie preč), cez Kempnote nejdú žiadne platby hostí a nikde sa nesľubuje platobná brána.

Živá verzia: https://matuslenicky.github.io/ml-marketing/

## Stav

Pracovná verzia. Stránka má `noindex`, telefón je skutočný, e-mail ešte nie je (po jeho zriadení pridať odkaz s `data-contact="email"` a upraviť text pod formulárom). Kontakt nič neodosiela na server: z odpovedí na pár ťuknutí sa zloží správa, na mobile ju otvorí ako SMS, na počítači ju ukáže s tlačidlom Kopírovať, telefónom a QR kódom, ktorý v telefóne otvorí tú istú SMS.

## Ukážky v `ukazky/`

Vymyslené prevádzky, rezervácie sa ukladajú len do `localStorage` prehliadača. Každá ukážka má hore pás, že ide o ukážku, a `noindex`.

Obe ukážky majú len miestnosť, služby a samotnú rezerváciu (bez úvodu, lístka, kontaktov a pätičky).

- `ukazky/restauracia/` – Bistro Kôrka: sála z Blendera, hosť zvolí deň, čas a počet osôb a ťukne na stôl. Kamera sa „presunie“ k stolu a ukáže sálu z miesta hosťa (`assets/pohlad/stol-NN.webp`), vedľa je formulár. Scéna: `blender/scena.py`, spúšťa `blender/render.sh`; polohy stolov v `assets/stoly.json` sú vypočítané v Blenderi. Pohľady hostí: `bash blender/render.sh --view seat --res 1440 --samples 64 --outdir render/pohlady` (kamera sedí na stoličke najďalej od stredu sály a pozerá cez stôl do sály), potom `python tools/prep.py --pohlady blender/render/pohlady`. Pohľad od stola je 360° panoráma, ktorou sa otáča ťahaním (WebGL, dobeh po švihnutí; na dotyk len vodorovne): `bash blender/render.sh --view seat --pano --res 2048 --samples 48 --outdir render/pano`, potom `python tools/prep.py --pano blender/render/pano` → `assets/pohlad/stol-NN-360.webp`. Bez WebGL, zo stránky otvorenej z disku (file://) alebo kým panoráma chýba, sa ukáže plochý záber.
- `ukazky/autoservis/` – RAMPA 7: auto na dvojstĺpovom zdviháku, pri skrolovaní vyjde hore (`assets/seq/`). Klik na službu priblíži diel a ukáže detailný záber (`assets/det/det-<služba>.webp`): otvorená kapota s motorom, zložené koleso s kotúčom, regloskop, stanica klimatizácie, diagnostický tablet, výfuk zospodu. V karte služby sa vyberá „S čím máte problém?“ alebo „Neviem príčinu – opíšem“, výber sa prenesie do objednávky aj do `admin.html`. Kapotu `blender/scena.py` vyreže z karosérie modelu `blender/auto.py` (generátor zo susedného projektu `parcela`). Render: `sh blender/blender.sh blender/scena.py --out <dir> --detaily all`, potom `python blender/webp.py <dir>`.

Blender skripty berú zámok `.blender.lock` v koreni repozitára, aby naraz nebežali dva Blendery.

### Ukážky pre kempy (odkazuje na ne hlavná stránka)

- `ukazky/recepcia/` – aplikácia pre recepciu na údajoch Camping Pullmann (cenník je skutočný, hostia a obsadenosť vymyslení). Od 22. 12. 2026 večer zjednodušená tak, aby ju bez zaučenia zvládol aj človek, ktorý s počítačom veľa nerobí; prvá verzia ostáva v `ukazky/recepcia/v1/`. Jeden súbor, stav v `localStorage` (kľúč `KEY` v kóde), „dnes“ je pevne 14. 7. 2027.
  - **Zásada: uberať.** Na obrazovke jedna otázka a jedno zelené tlačidlo, slová namiesto ikon, zriedkavé veci pod „Viac“ alebo „Zmeniť“. Hranice, ktoré sa merajú v okne 1280 × 600: Dnes do 25 klikateľných prvkov a 130 slov, karta do 6 tlačidiel, text od 16 px, tlačidlá od 48 px.
  - Tri časti: Dnes (voľné podľa druhu miesta, čo vybaviť, kto príde, kto odíde), Kalendár (Miesta, Mapa, Tabuľka, filter XL, L, M, Voľné státie, Stany, Ubytovanie), Rezervácie (hľadanie a štyri filtre). Žiadosť, rezervácia aj miesto sa otvárajú v jednej karte v strede obrazovky.
  - Nová rezervácia sú štyri otázky: kedy, s čím a koľkí, kam, kto. Rozpísané okno sa ťuknutím vedľa nezavrie.
  - Menu vždy začína dneškom, celým kempom a prázdnym hľadaním, aby si obrazovka potichu nepamätala iný deň.
  - Farby stavov: zelená s fajkou znamená len prijaté peniaze („Zaplatené“). Obsadené a schválené je sivomodré, čaká je žltá, nezaplatené tehlová, vyradené miesto šrafované.
  - E-mail hosťovi odíde až po čase na vrátenie; „Vrátiť späť“ to povie.
  - Mapa berie pôdorys z `../../../parcela/kempy/pullmann/plan.js` a `plan.webp`, 3D pohľad z `camp3d.js` tamtiež, preto musia byť oba repozitáre vedľa seba, lokálne aj na github.io.
  - Vymyslenú obsadenosť pre web hostí vyrobí `node ukazky/recepcia/obsadenost.cjs` do `parcela/kempy/pullmann/obsadenost.json`; po zmene ukážkových rezervácií ho treba spustiť znova.
  - Platba `faktura` = faktúra na recepcii, platí sa v hotovosti (pri karte sa číslo faktúry nedá uviesť). Žiadosti z webu pre hostí číta z `localStorage` kľúča `mlt-kemp-dopyty-v2` (rovnaká doména github.io).
- Web pre hostí je v repozitári `parcela` (`kempy/pullmann/`, šablóna `kempy/demo-template-app.html`; `node kempy/build-demo.js pullmann`), prvá verzia v `kempy/pullmann/v1/`. Nový web kempu s mapou okolia je v `kempy/pullmann/web/` a posiela do rezervácie termín, počet hostí a s čím prídu.
- Správa hosťa po nemecky alebo po anglicky má pod sebou slovenský preklad v zátvorke (v ukážke napísaný vopred v `NOTE_SK`, kľúčom je pôvodný text; češtinu obsluha číta bez prekladu). Odpoveď, ktorá odchádza po anglicky alebo po nemecky, má pod predmetom a pod textom slovenské znenie tej istej šablóny v zátvorke (`skMail`); hosťovi odchádza len cudzojazyčný text, slovenské znenie sa uloží k odoslanému e-mailu do histórie. Platí pre Recepciu aj 12ku. V ostrej verzii treba preklad prichádzajúcich správ riešiť prekladačom, v ukážke nie je.
- Veci v zostave na parcele sú pomenované druhom a veľkosťou (menší hatchback, väčšie SUV, stredný karavan), nie značkou a modelom; názvy dáva `parcela/kempy/models/size-names.js`, vzorové zostavy v Recepcii (`KN`) ich musia mať rovnaké.
- `ukazky/dvanastka/` (rezervácie stolov pre bar 12ka) bola 19. 12. 2026 odstránená, projekt je zrušený; v histórii gitu ostala (posledná verzia v commite 708cbab).
- `ukazky/restauracia/` a `ukazky/autoservis/` ostali v repozitári, hlavná stránka na ne už neodkazuje.

## Ako je to postavené

- `index.html` je celá hlavná stránka, bez buildu. Farby: biela, jemná teplá sivá a tlmená bridlicová #2d4654, teplý akcent #f2a93b nesie len logo; len svetlý režim. Logo je v `assets/logo/` (SVG, ikony, jednofarebná verzia).
- `data-pack` na tlačidlách cenníka sa musí zhodovať s `<option>` vo formulári.
- Písmo hlavnej stránky je systémové (SF Pro na Apple zariadeniach, Segoe UI Variable na Windows 11, Roboto na Androide), vzhľad v duchu Apple: veľké nadpisy s tesným trackingom, mäkké viacvrstvové tiene, zaoblenie 22–36 px. `assets/fonts` (Wix Madefor, SIL OFL, `node tools/fonts.mjs`) hlavná stránka už nenačítava.
- `assets/img`: zábery prác. `node tools/shots.mjs <dir>` a `node tools/shots-extra.mjs <dir>` (živé weby), `node tools/shots-demos.mjs <dir>` (ukážky v `ukazky/`), prevod na WebP cez `python tools/prep.py`, `prep-extra.py`, `prep-demos.py`.
- `node tools/view.mjs <out.png> <selector> [šírka]` urobí záber časti stránky na kontrolu.
