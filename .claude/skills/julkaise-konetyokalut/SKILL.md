---
name: julkaise-konetyokalut
description: Julkaise Konetyökalut-sovelluksen uusi versio GitHub Pagesiin ja Nikon koneelle. Käytä aina, kun sovellukseen on tehty muutos ja se viedään käyttöön.
---

# Konetyökalujen julkaisu

1. **Versio:** nosta footerin versio kaikissa näkymissä (`' · vX.YY</footer>'`, esiintyy jokaisessa näkymässä – vaihda kaikki).
2. **Tarkistus:** irrota `<script>`-sisältö ja aja `node --check`. Aja Playwright-läpikäynti (kaikki näkymät puhelin- ja työpöytäkoossa, ei virheitä). Katso muuttunut kohta kuvakaappauksena.
3. **Yksityinen master:** tallenna `C:\Työkalut\Konetyokalut.html` (avaimet mukana).
4. **Sanitointi:** tee julkinen `index.html` masterista tyhjentämällä avaimet:
   ```python
   import re
   s = open(master, encoding='utf-8').read()
   s, n = re.subn(r"const OMAT_ASETUKSET = \{\n  url:    '[^']*',\n  tunnus: '[^']*',",
                  "const OMAT_ASETUKSET = {\n  url:    '',\n  tunnus: '',", s)
   assert n == 1
   open('index.html', 'w', encoding='utf-8').write(s)
   ```
5. **Salaisuustarkistus:** aja `CLAUDE.local.md`:n grep-tarkistukset `index.html`:lle. Kaikkien tulos 0, muuten pysähdy.
6. **Commit ja push:** commit-viesti suomeksi, lyhyt. `git push`.
7. **Kerro Nikolle** 1–3 lauseella mitä muuttui. Asennettu sovellus näyttää päivitysilmoituksen tai päivittyy uudelleen avattaessa.

Älä koskaan laita makrojen ohjelmakoodia sovellukseen tai repoon.
