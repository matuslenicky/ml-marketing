# Kempnote

Firemný web. Od 8. 12. 2026 jediné zameranie: kempy, od 22. 12. 2026 hovorí ku každému kempu a Camping Pullmann je len ukážka, ako to môže vyzerať. Ponuka = kemp v 3D, v ktorom si hosť vyberie termín a parcelu, a aplikácia Recepcia pre majiteľa (dopyty zoradené a označené, kalendár, platby, šablóny odpovedí). Cenník od 23. 12. 2026: Web 690 € + 19 € mesačne, Recepcia 490 € + 49 € mesačne, Recepcia a kemp v 3D od 3 500 € + 119 € mesačne, všetko spolu od 3 900 € + 119 € mesačne; ceny s 3D platia do 80 miest, väčší kemp dostane sumu vopred. Návrh na podkladoch kempu 49 € bez 3D, 149 € s 3D, pri objednávke sa odpočíta. Bar a reštaurácia boli z ponuky zrušené. Hostia platia priamo kempu na mieste (zálohové faktúry vopred kemp neposiela, od 9. 12. 2026 sú z Recepcie preč), cez Kempnote nejdú žiadne platby hostí a nikde sa nesľubuje platobná brána.

Sekcia `#pre-koho` (od 23. 12. 2026) hovorí, v čom sa kempy líšia (štyri kresby) a že na obhliadku prídeme osobne aj s dronom. Kresby sú SVG priamo v `index.html`: symboly `k-*` (strom, karavan, stan…) kreslené zhora a z nich poskladané obrázky.

Živá verzia: https://kempnote.sk/ (GitHub Pages, adresa je v súbore `CNAME`; stará adresa matuslenicky.github.io/ml-marketing/ presmeruje sama)

## Stav

Pracovná verzia. Stránka má `noindex`, telefón je skutočný, e-mail ešte nie je (po jeho zriadení pridať odkaz s `data-contact="email"` a upraviť text pod formulárom). Kontakt nič neodosiela na server: z odpovedí na pár ťuknutí sa zloží správa, na mobile ju otvorí ako SMS, na počítači ju ukáže s tlačidlom Kopírovať, telefónom a QR kódom, ktorý v telefóne otvorí tú istú SMS.

## Ukážky v `ukazky/`

Vymyslené prevádzky, rezervácie sa ukladajú len do `localStorage` prehliadača. Každá ukážka má hore pás, že ide o ukážku, a `noindex`.

Obe ukážky majú len miestnosť, služby a samotnú rezerváciu (bez úvodu, lístka, kontaktov a pätičky).

- `ukazky/restauracia/` – Bistro Kôrka: sála z Blendera, hosť zvolí deň, čas a počet osôb a ťukne na stôl. Kamera sa „presunie“ k stolu a ukáže sálu z miesta hosťa (`assets/pohlad/stol-NN.webp`), vedľa je formulár. Scéna: `blender/scena.py`, spúšťa `blender/render.sh`; polohy stolov v `assets/stoly.json` sú vypočítané v Blenderi. Pohľady hostí: `bash blender/render.sh --view seat --res 1440 --samples 64 --outdir render/pohlady` (kamera sedí na stoličke najďalej od stredu sály a pozerá cez stôl do sály), potom `python tools/prep.py --pohlady blender/render/pohlady`. Pohľad od stola je 360° panoráma, ktorou sa otáča ťahaním (WebGL, dobeh po švihnutí; na dotyk len vodorovne): `bash blender/render.sh --view seat --pano --res 2048 --samples 48 --outdir render/pano`, potom `python tools/prep.py --pano blender/render/pano` → `assets/pohlad/stol-NN-360.webp`. Bez WebGL, zo stránky otvorenej z disku (file://) alebo kým panoráma chýba, sa ukáže plochý záber.
- `ukazky/autoservis/` – RAMPA 7: auto na dvojstĺpovom zdviháku, pri skrolovaní vyjde hore (`assets/seq/`). Klik na službu priblíži diel a ukáže detailný záber (`assets/det/det-<služba>.webp`): otvorená kapota s motorom, zložené koleso s kotúčom, regloskop, stanica klimatizácie, diagnostický tablet, výfuk zospodu. V karte služby sa vyberá „S čím máte problém?“ alebo „Neviem príčinu – opíšem“, výber sa prenesie do objednávky aj do `admin.html`. Kapotu `blender/scena.py` vyreže z karosérie modelu `blender/auto.py` (generátor zo susedného projektu `parcela`). Render: `sh blender/blender.sh blender/scena.py --out <dir> --detaily all`, potom `python blender/webp.py <dir>`.

Blender skripty berú zámok `.blender.lock` v koreni repozitára, aby naraz nebežali dva Blendery.

### Ukážky pre kempy (odkazuje na ne hlavná stránka)

- Recepcia je od decembra 2026 v repozitári `parcela` (`recepcia/`, zverejnená na https://ukazka.kempnote.sk/recepcia/). `ukazky/recepcia/` je len presmerovanie zo starej adresy.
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
