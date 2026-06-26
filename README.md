# Árkalkulátor

Modern, reszponzív **árkalkulátor** lépésről lépésre (wizard) felépítéssel. Egyetlen önálló `index.html` fájl — Vercelre (vagy bármilyen statikus tárhelyre) tehető, és `<iframe>`-mel beágyazható weboldalba.

## Funkciók

- **Wizard / lépéses folyamat** felső haladásjelző idővonallal (Vissza / Tovább navigáció).
- A végösszeg **kizárólag az utolsó „Összesítés" lépésen** jelenik meg, kiemelt zöld dobozban.
- **Real-time** számítás, ezres csoportosítással (`hu-HU`, pl. `280 000 Ft`).
- Teljesen **reszponzív** (asztali / tablet / mobil), a [gl-digital.hu](https://www.gl-digital.hu) betűméret-skálájához igazítva.
- A változó árú tételek (weboldal) miatt a végösszeg automatikusan **„…-tól"** formában jelenik meg.

## Szolgáltatások és árazás

| Lépés | Szolgáltatás | Ár |
|------|--------------|----|
| 1. Hirdetéskezelés | Facebook / Google / TikTok (külön választható) | 100 000 Ft / platform |
| 2. Weboldalkészítés | Landing page vagy összetett, többoldalas weboldal | 180 000 Ft-tól |
| 3. Tartalomgyártás | Teljes körű videós és fotós szolgáltatás | 180 000 Ft |
| 3. Tartalomgyártás | Videóvágás | 10 000 Ft |
| 4. Grafikai szolgáltatás | Social grafika | 6 500 Ft / kreatív |

Az árak a `index.html` végén, a `<script>` blokk `PRICES` objektumában módosíthatók.

## Technológia

- [Tailwind CSS](https://tailwindcss.com/) (CDN) a megjelenéshez
- Tiszta (vanilla) JavaScript, build lépés nélkül
- **Michroma** betűtípus (Google Fonts)
- Színpaletta: fekete `#000000` + sötétszürke `#201E1E` háttér, zöld `#4F7942` kiemelés, fehér/világosszürke szöveg
- Minden egyetlen fájlban: `index.html`

## Helyi futtatás

Mivel statikus HTML, elég egy egyszerű webszerver. Néhány lehetőség:

```bash
# Python 3
python -m http.server 8000

# Node (npx)
npx serve

# VS Code: "Live Server" bővítmény
```

Majd nyisd meg: `http://localhost:8000`. (Vagy egyszerűen kattints duplán a `index.html`-re.)

## Vercel deploy

A projekt **konfiguráció nélkül** deployolható: a Vercel automatikusan kiszolgálja a gyökérben lévő `index.html`-t.

1. Importáld a repót a [Vercel](https://vercel.com/)-en.
2. Framework Preset: **Other** (nincs build parancs).
3. Deploy.

## Beágyazás iframe-mel

```html
<iframe
  src="https://<a-vercel-domained>.vercel.app/"
  width="100%"
  height="660"
  style="border:0; max-width:900px;"
  title="Árkalkulátor"
  loading="lazy">
</iframe>
```

> A legmagasabb állapot (teljes „Összesítés") kb. **570–610 px**, ezért ajánlott iframe-magasság **~640–660 px**, hogy a navigációs gombok se vágódjanak le. A `body { overflow: hidden }` miatt belső görgetősáv nem jelenik meg.

## Licenc

Privát projekt. Minden jog fenntartva.
