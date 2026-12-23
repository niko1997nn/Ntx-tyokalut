# Konetyökalut (Ntx-tyokalut)

Nikon NTX3000-käyttäjäsovellus. Vastaa suomeksi, lyhyesti. Sovelluksessa ei pitkiä tekstejä.

## Rakenne
- Yksi tiedosto `index.html` (~15 000 riviä, ~880 kt): kaikki CSS ja JS samassa, ei build-vaihetta. Ainoa ulkoinen kirjasto ZXing (jsdelivr) viivakoodiskannerin varalle.
- `sw.js` network-first sivuille, `manifest.webmanifest`, `icons/`. GitHub Pages: https://niko1997nn.github.io/Ntx-tyokalut/
- Repo on JULKINEN. `index.html` on sanitoitu versio yksityisestä masterista (`C:\Työkalut\Konetyokalut.html`), jossa vakiossa `OMAT_ASETUKSET` on synkkaosoite ja tunnus. Julkaisu: skill `julkaise-konetyokalut`. Salaisuuksien tarkistus: `CLAUDE.local.md` (ei repossa).

## Tallennus ja synkka
- `localStorage`, avaimet `ntx_*`. `store.set` merkitsee muutoksen ja ajastaa lähetyksen.
- Synkka Google Apps Scriptiin: rivikohtainen yhdistäminen, tombstone-poistot, versiovahdit, palautuspiste ennen ylikirjoitusta. Taustalähetys vain https-osoitteeseen.
- `META_AVAIMET` ovat laitekohtaisia (kiilaura, karki, syva, sync, teema, kaavat, tabletti, lukitus…), eivät synkronoidu.
- Asetukset laitteelle: Asetukset → Synkronointi → Liitä asetukset, muoto `KONETYOKALUT-SYNC <url> <tunnus>` (koodin antaa Niko K). Sovellus toimii myös ilman synkkaa paikallisesti.
- Varmuuskopiot: Drive 30 kiertävää + laitteessa 7 päiväkopiota.

## Välilehdet
`TAB_DEFS` (näkyvyys koneittain, `tabNakyy`; karki ja syva oletuksena vain NTX3000:lla):
tools/viewToolList, jaw/viewJawCalc (aloitus), sp2/viewSP2Calc, tyosto/viewTyosto, kappaleet/viewKappaleet, kiilaura/viewKiilaura, karki/viewKarki, syva/viewSyva. Lisäksi Tarkistus ja Asetukset (`viewData`).
Uutta näkymää lisättäessä päivitä: näkymän HTML (kloonaa olemassa oleva), tabbar-napit kaikkiin näkymiin, `TAB_DEFS`, `VIEWS`, showView-render-hook, `META_AVAIMET`, `LASKURIT`, `TYH_NAKYMAT` ja tyhjennä-haara.

Puhelimella (≤ 600 px) makrosivut ovat yhden Makrot-välilehden alla (`MAKRO_NAKYMAT`, `.makro-tab`, `.makro-valinta`), jos niitä on näkyvissä vähintään kaksi. Uusi makrosivu lisätään myös sinne.

## Makrovälilehdet (vain kutsut, ohjeet ja laskenta – EI makrokoodia)
- Yhteinen malli: tila-objekti (KU/KA/SY), `xxLaske` toistaa makron tarkistukset samassa järjestyksessä ja antaa hälytysnumeron (3000 + n), `xxRivit` kopioitava kutsu (vain annetut kirjaimet, `kuNc` aina desimaalipisteellä), sivut Kutsu / Ohjeet / Hälytykset.
- Kelluva animoitu ohjekuva per kenttä: `ohjeKuvaSijoita` (yhteinen), SVG-apurit `kkM`, `kkA`, `KK_DEFS`, liikerata `kkRata` (G00 punainen katkoviiva, G01 vihreä), `kkPelkistys`. Kuvan muoto lasketaan arvoista ja päivittyy reaaliajassa.
- Esikatselu sivulta: otsa oikealla, työstö −Z vasemmalle, napauta = toista ~4 s.
- Kiilaura O8990 v2.5 (`kuLaske`, suora/vino/kartio, työvarat), Kärki O6005–O6009 (`kaLaske`, Y2 30° muunnos), Syväporaus O8960 v2.4 (`syLaske`, G65/G66-valinta, E ja K mm/min).

## Muut toiminnot
- Avustaja (`nvLaske`): vc ja f ±50 %, särmän kesto Taylor, "Tallenna korttiin".
- Yleishaku (`.yh-btn`), tyhjennä (`.tyh-btn`, kumottava), tablettitila, PIN-lukitus (vahinkosuoja), viivakoodiskanneri, päivitysilmoitus (`versioTarkistus`, vertaa footerin versiota).
- Näppäimistö (`nappaimistoKentissa`): Tab/Enter vain kirjoitettaviin kenttiin, nuolet ±0,5 mm, lausekkeet, automaattinen kohdistus ≥ 900 px.
- Teema asetetaan `<head>`-skriptissä ennen piirtoa (ei vaaleaa välähdystä).

## Testaus
- `node --check` irrotetulle `<script>`-sisällölle.
- Playwright: käy kaikki `VIEWS` läpi puhelin- (390×844) ja työpöytäkoossa, klikkaa valinnat ja täytä kentät, ei `pageerror`-virheitä (`testit/sweep.py` Nikon yksityisessä paketissa).
- Katso muutokset kuvakaappauksena tummalla teemalla ennen julkaisua.
