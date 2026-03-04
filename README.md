# ⚡ OddsHunter AI – Arbitrážní skener kurzů

Automatický skener kurzů napříč sázkovými kancelářemi. Detekuje arbitrážní příležitosti a velké rozdíly kurzů.

---

## 🚀 Nasazení na Vercel (5 minut)

### Možnost A – přes GitHub (doporučeno)

1. Nahrajte tuto složku na GitHub (nové repo)
2. Jděte na [vercel.com](https://vercel.com) → **Add New Project**
3. Importujte své GitHub repo
4. Vercel automaticky detekuje Vite → klikněte **Deploy**
5. ✅ Hotovo! Dostanete URL jako `oddshunter.vercel.app`

### Možnost B – přes Vercel CLI

```bash
npm install -g vercel
cd oddshunter
npm install
vercel
```

---

## 💻 Lokální spuštění

```bash
npm install
npm run dev
```

Otevřete [http://localhost:5173](http://localhost:5173)

---

## 📦 Build pro produkci

```bash
npm run build
```

Výstup je ve složce `dist/` – lze nahrát kamkoliv (Netlify, GitHub Pages, vlastní server).

---

## 🔌 Připojení reálných dat (další krok)

Aplikace aktuálně používá simulovaná data. Pro reálné kurzy:

1. Zaregistrujte se na [the-odds-api.com](https://the-odds-api.com) (free tier = 500 požadavků/měsíc)
2. Získejte API klíč
3. Nahraďte funkci `generateOdds()` voláním API

Příklad volání:
```
GET https://api.the-odds-api.com/v4/sports/soccer_epl/odds/
    ?apiKey=VÁŠ_KLÍČ
    &regions=eu
    &markets=h2h
    &bookmakers=tipsport,fortuna,betano
```

---

## 🏗️ Struktura projektu

```
oddshunter/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx
    └── App.jsx
```
