# ML&T Marketing

Firemný web. Od 8. 12. 2026 jediné zameranie: kempy. Ponuka = kemp v 3D, v ktorom si hosť vyberie termín a parcelu, a aplikácia Recepcia pre majiteľa (dopyty zoradené a označené, kalendár, platby, šablóny odpovedí). Cenník na stránke: Rezervácie bez 3D (cena po hovore), Kemp v 3D 3 500 € + 119 € mesačne, Bar alebo reštaurácia v 3D 1 650 € + 49 € mesačne. Hostia platia priamo kempu na mieste (zálohové faktúry vopred kemp neposiela, od 9. 12. 2026 sú z Recepcie preč), cez ML&T nejdú žiadne platby hostí a nikde sa nesľubuje platobná brána.

Živá verzia: https://matuslenicky.github.io/ml-marketing/

## Stav

Pracovná verzia. Stránka má `noindex`, telefón je skutočný, e-mail ešte nie je (po jeho zriadení pridať odkaz s `data-contact="email"` a upraviť text pod formulárom). Formulár nič neodosiela na server: kým e-mail chýba, na mobile otvorí SMS s vyplnenou správou a na počítači ukáže telefón.

## Ukážky v `ukazky/`

Vymyslené prevádzky, rezervácie sa ukladajú len do `localStorage` prehliadača. Každá ukážka má hore pás, že ide o ukážku, a `noindex`.

Obe ukážky majú len miestnosť, služby a samotnú rezerváciu (bez úvodu, lístka, kontaktov a pätičky).

- `ukazky/restauracia/` – Bistro Kôrka: sála z Blendera, hosť zvolí deň, čas a počet osôb a ťukne na stôl. Kamera sa „presunie“ k stolu a ukáže sálu z miesta hosťa (`assets/pohlad/stol-NN.webp`), vedľa je formulár. Scéna: `blender/scena.py`, spúšťa `blender/render.sh`; polohy stolov v `assets/stoly.json` sú vypočítané v Blenderi. Pohľady hostí: `bash blender/render.sh --view seat --res 1440 --samples 64 --outdir render/pohlady` (kamera sedí na stoličke najďalej od stredu sály a pozerá cez stôl do sály), potom `python tools/prep.py --pohlady blender/render/pohlady`. Pohľad od stola je 360° panoráma, ktorou sa otáča ťahaním (WebGL, dobeh po švihnutí; na dotyk len vodorovne): `bash blender/render.sh --view seat --pano --res 2048 --samples 48 --outdir render/pano`, potom `python tools/prep.py --pano blender/render/pano` → `assets/pohlad/stol-NN-360.webp`. Bez WebGL, zo stránky otvorenej z disku (file://) alebo kým panoráma chýba, sa ukáže plochý záber.
- `ukazky/autoservis/` – RAMPA 7: auto na dvojstĺpovom zdviháku, pri skrolovaní vyjde hore (`assets/seq/`). Klik na službu priblíži diel a ukáže detailný záber (`assets/det/det-<služba>.webp`): otvorená kapota s motorom, zložené koleso s kotúčom, regloskop, stanica klimatizácie, diagnostický tablet, výfuk zospodu. V karte služby sa vyberá „S čím máte problém?“ alebo „Neviem príčinu – opíšem“, výber sa prenesie do objednávky aj do `admin.html`. Kapotu `blender/scena.py` vyreže z karosérie modelu `blender/auto.py` (generátor zo susedného projektu `parcela`). Render: `sh blender/blender.sh blender/scena.py --out <dir> --detaily all`, potom `python blender/webp.py <dir>`.

Blender skripty berú zámok `.blender.lock` v koreni repozitára, aby naraz nebežali dva Blendery.

### Ukážky pre kempy (odkazuje na ne hlavná stránka)

- `ukazky/recepcia/` – aplikácia pre majiteľa kempu na údajoch Camping Pullmann (cenník je skutočný, hostia a obsadenosť vymyslení). Jeden súbor, stav v `localStorage` (`mlt-recepcia-v6`), „dnes“ je pevne 14. 7. 2027. Od 8. 12. 2026 zjednodušená: prehľad má len vetu, „Treba vybaviť“ a „Dnes v kempe“, menu má štyri časti (šablóny odpovedí sú dole v bočnom paneli), dopyty sa otvárajú na čakajúcich. Platba `faktura` = faktúra na recepcii, platí sa v hotovosti (pri karte sa číslo faktúry nedá uviesť). Žiadosti z webu pre hostí číta z `localStorage` kľúča `mlt-kemp-dopyty-v2` (rovnaká doména github.io).
- Kalendár v Recepcii má od 8. 12. 2026 aj 3D pohľad (`#kalendar/3d`): ten istý model kempu ako web pre hostí, parcely zafarbené podľa stavu v zvolený deň, karta miesta s hosťom a tým, s čím príde, zostava vecí priamo na parcele (ukladá sa k rezervácii ako `kit`) a poznámka pre hosťa (`staffNote`), ktorá sa predvyplní do odpovede zo šablóny. Model sa načíta až pri prvom otvorení z relatívnej cesty `../../../parcela/kempy/pullmann/camp3d.js` (katalóg vecí z `../../../parcela/kempy/katalog/`), preto musia byť oba repozitáre vedľa seba, lokálne aj na github.io. Štýly prehliadky (`.c3…`) sú do Recepcie skopírované zo šablóny `kempy/demo-template-3d.html`; po zmene vzhľadu prehliadky ich treba preniesť znova.
- Web pre hostí je v repozitári `parcela` (`kempy/pullmann/`, šablóna `kempy/demo-template-3d.html`, lebo `camp.json` má `flow: '3d'`; `node kempy/build-demo.js pullmann`). Hosť zvolí termín a veľkosť (M, L, XL) a parcelu si vyberie priamo v 3D pohľade zhora; voľné státie a stanovú lúku prideľuje recepcia na mieste. Obsadené miesta pre 16. – 19. 7. 2027 musia sedieť s ručne napísanými pobytmi v Recepcii.
- Správa hosťa po nemecky alebo po anglicky má pod sebou slovenský preklad v zátvorke (v ukážke napísaný vopred v `NOTE_SK`, kľúčom je pôvodný text; češtinu obsluha číta bez prekladu). Odpoveď, ktorá odchádza po anglicky alebo po nemecky, má pod predmetom a pod textom slovenské znenie tej istej šablóny v zátvorke (`skMail`); hosťovi odchádza len cudzojazyčný text, slovenské znenie sa uloží k odoslanému e-mailu do histórie. Platí pre Recepciu aj 12ku. V ostrej verzii treba preklad prichádzajúcich správ riešiť prekladačom, v ukážke nie je.
- Veci v zostave na parcele sú pomenované druhom a veľkosťou (menší hatchback, väčšie SUV, stredný karavan), nie značkou a modelom; názvy dáva `parcela/kempy/models/size-names.js`, vzorové zostavy v Recepcii (`KN`) ich musia mať rovnaké.
- `ukazky/dvanastka/` – rezervácie stolov pre bar alebo reštauráciu v areáli (dopyty, stoly po hodinách, hostia večera, šablóny). Rovnaká stavba ako Recepcia; hostia a rezervácie sú vymyslení. Rozloženie je od 9. 12. 2026 približne podľa fotky miestnosti: 12 stolov, zóny Pri bare (1–4), Pri oknách (5–8), Zadná časť (9–11) a V strede (stôl 12 = dlhý spoločný stôl pre 12 osôb kolmo na bar); časť za presklením je odhad. Stav v `localStorage` (`mlt-dvanastka-v2`). Žiadosti zo stránky pre hostí (`ukazky/dvanastka/host/`, miestnosť v 3D s pohľadom od stola) číta z kľúča `mlt-dvanastka-dopyty`: pole objektov `{ id, created, name, phone, email, date, time, people, table, zone, note, lang, source }`; neplatný stôl alebo čas mimo 16:00–24:00 po 30 min sa neprevezme.
- `ukazky/restauracia/` a `ukazky/autoservis/` ostali v repozitári, hlavná stránka na ne už neodkazuje.

## Ako je to postavené

- `index.html` je celá hlavná stránka, bez buildu. Farby v pomere približne 50 % biela, 40 % kobaltová modrá, 10 % limetkový akcent, len svetlý režim.
- `data-pack` na tlačidlách cenníka sa musí zhodovať s `<option>` vo formulári.
- Písmo hlavnej stránky je systémové (SF Pro na Apple zariadeniach, Segoe UI Variable na Windows 11, Roboto na Androide), vzhľad v duchu Apple: veľké nadpisy s tesným trackingom, mäkké viacvrstvové tiene, zaoblenie 22–36 px. `assets/fonts` (Wix Madefor, SIL OFL, `node tools/fonts.mjs`) hlavná stránka už nenačítava.
- `assets/img`: zábery prác. `node tools/shots.mjs <dir>` a `node tools/shots-extra.mjs <dir>` (živé weby), `node tools/shots-demos.mjs <dir>` (ukážky v `ukazky/`), prevod na WebP cez `python tools/prep.py`, `prep-extra.py`, `prep-demos.py`.
- `node tools/view.mjs <out.png> <selector> [šírka]` urobí záber časti stránky na kontrolu.
