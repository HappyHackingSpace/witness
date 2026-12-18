<div align="center">

![Banner](banner.png)

**Min ew dît. Divê ez îspat bikim ku min ew dît.**

Rûpelên webê winda dibin. Postên medyaya civakî tên jêbirin. Delîl ji holê radibin.
Witness her tiştê ku tu dibînî tomar dike, bi yekparebûna kriptografîk diparêze û dihêle tu îspat bikî ku ew rast bû.

</div>

[English](README.md) · Kurmancî

> [!Important]
> **Ev proje di nav pêşdebirina çalak de ye.** Witness pêveka Chromeê ya belaş û çavkaniya vekirî ye ji bo tomarkirina delîlên webê. Ne sepaneke alîkar, ne abonetî, ne girêdana bi firoşkarekî ve. Her tişt li herêmî di geroka te de dixebite.

---

## Ev ji bo kê ye?

**Lêkolînerên OSINTê** ku hewce ne her gavekê lêkolîneke serhêl bi şopeke kontrolbar belge bikin. Her rûpela ku tu serdan dikî bi awayekî otomatîk tomar bike, selectoran di nav tomaran de bişopîne û paketên delîlan ên ji bo dadgehê amade derxe.

**Rojnamevan** ku li dû çîrokan di malper û medyaya civakî de digerin ku her kêliyê dikarin winda bibin. Her çavkanî tê tomarkirin, dem lê tê xistin û tê parastin. Êdî di notên te de lînkên şikestî tune ne.

**Pisporên hiqûqê** ku hewce ne delîlên li ser webê li dadgehê pêşkêş bikin. Zincîrên hashê yên SHA-256 û timestampên pêbawer ên RFC 3161 îspata kriptografîk didin ku destkarî li delîlan nehatiye kirin.

**Analîstên ewlehiya sîberê** ku li ser webê li aktorên xeterê, kampanyayên phishingê û binesaziyê lêkolîn dikin. Rûpelan biparêze, nîşaneyan di nav tomaran de bişopîne û bo formatên standard derxe.

**Lêkolînerên mafên mirovan** ku binpêkirinên ku hikûmet û platform dixwazin jê bibin belge dikin. Delîlan beriya ku winda bibin tomar bike, li gorî dozê rêk bixe û ji bo pêvajoyên hiqûqî raporan çêke.

**Her kesê** ku carekê fikirîbe "Diviyabû min ew rûpel tomar bikira."

---

## Taybetmendî

### Tomarkirina otomatîk

Her rûpela ku tu di dema tomarkirinê de serdan dikî bi awayekî otomatîk tê tomarkirin. MHTML tevahiya rûpelê diparêze (HTML, CSS, wêne, script). Li kêleka wê dîmenekî ekranê yê viewportê an tevahiya rûpelê tê girtin. Bişkoka "tomar bike" ya bi dest tune. Tenê bigere.

- Dîmenên ekranê yên tevahiya rûpelê bi Chrome DevTools Protocol
- Menuya kontekstê ya bi klîka rastê "Capture this page"
- Allowlist/blocklista domainan ji bo tomarkirina bijartî
- Dîtina dubareyan (heke URL + hasha naverokê neguherîbin, derbas dibe)

### Yekparebûna forensîk

Her tomar bi SHA-256 tê hashkirin. Her hash bi ya berê ve girê dide û zincîreke ku destkariyê eşkere dike çêdike. Xelekekê bişkîne û tevahiya zincîrê wê nîşan dide. Timestampên pêbawer ên RFC 3161 ji FreeTSA.org û DigiCertê îspata aliyê sêyem didin ka delîl kengî hatine tomarkirin.

- Ji bo her tomarê hasha naverokê, hasha dîmena ekranê û hasha delîlê ya SHA-256
- Zincîra hashê ku her tomarê bi ya berê ve girê dide
- Timestampên pêbawer ên RFC 3161 (otomatîk, bê astengkirin)
- Di Settingsê de piştrastkirina zincîrê bi yek klîkê

### Doz û rêxistin

Tomaran di dozên lêkolînê de kom bike. Ji headerê di navbera dozan de biguherîne. Etîketan li tomaran bike, notan zêde bike û bi her tevliheviyê fîltre bike.

- Guherandina doza çalak ji menuyeke daketî ya giştî
- Etîket û notên azad li ser her tomarê
- Lêgerîn di nav hemû naverok û metadataya rûpelên tomarkirî de
- Dîtina timelineê ya li gorî rojan komkirî

### Selector û dîtina jîr

Peyvên sereke, navên bikarhêneran, e-name, hejmarên telefonê, navnîşanên krîpto an patternên regex ên taybet diyar bike. Her rûpela tomarkirî bi awayekî otomatîk li hember hemû selectorên çalak tê skankirin. Encam di tevahiya koma delîlên te de tên berhevkirin.

- Cureyên selectoran: peyva sereke, regex û amadekirî
- Dîtina otomatîk a e-name, telefon, cûzdanên krîpto, IP û handleên civakî
- Dîtina encaman ku nîşan dide kîjan entity li ser kîjan rûpelan xuya dibin
- Nîşaneyên lihevhatinê li ser her tomarê di gerokera delîlan de

### Şîrove

Dîmenên ekranê bêyî guhertina delîla resen nîşan bike. Deverên sereke ronî bike, agahiyên hesas veşêre, tîran xêz bike, hêmanan bixe nav xelekê. Şîrove cuda tên hilanîn da ku dîmena ekranê ya resen ji aliyê forensîk ve saxlem bimîne.

- Amûrên ronîkirin, veşartin, tîr û xelekê
- 5 vebijarkên rengan bi undo û paqijkirinê
- Delîla resen her tim tê parastin

### Derxistin

Delîlên xwe bibe her derê. Paketên ZIP ji bo awayên xebatê yên li ser pelan. WARC (ISO 28500) ji bo arşîv û pêvajoyên hiqûqî. Raporên HTML/PDF bi dîmenên ekranê, hash, timestamp û notên lêkolîner.

- Derxistina yek tomarê, asta dozê an tevahî
- ZIP bi MHTML + dîmena ekranê + metadata + manifesta SHA256SUMS
- Formata arşîva webê ya standard WARC 1.1 (ISO 28500)
- Raporên HTML bi CSSa guncav ji bo çapê, ji bo derketina PDFê

---

## Sazkirin

### Pêdivî

- Node.js 20+
- pnpm 9+

### Ji çavkaniyê ava bike

```bash
git clone https://github.com/HappyHackingSpace/witness.git
cd witness
pnpm install
pnpm build
```

Paşê di Chromeê de bar bike:

1. `chrome://extensions/` veke
2. **Developer mode** çalak bike
3. Li **Load unpacked** bitikîne
4. Pelrêça `.output/chrome-mv3/` hilbijêre

---

## Çawa dixebite

```
  Click icon        Toggle REC        Browse            Organize          Export
 ┌──────────┐    ┌──────────────┐   ┌──────────┐    ┌──────────────┐   ┌──────────┐
 │ Open side │───>│ Start/pause  │──>│ Pages are │──>│ Cases, tags, │──>│ ZIP,WARC │
 │   panel   │    │  recording   │   │ captured  │   │ notes,search │   │ or Report│
 └──────────┘    └──────────────┘   │ with hash │   └──────────────┘   └──────────┘
                                     │ + timestamp│
                                     └──────────┘
```

Hemû dane di geroka te de dimînin. Serverên derveyî tune. Hesab tune. Şopandin tune. Tenê daxwazên derketinê queryên timestampê yên RFC 3161 in ku diçin serverên TSA yên giştî, û tenê hasheke SHA-256 tê de heye, ne daneyên te.

---

## Mîmarî

```
┌──────────────────────────────────────────────────────────────┐
│                 Witness Extension (Chrome MV3)                │
│                                                               │
│  ┌──────────────┬──────────────┬───────────────────────────┐ │
│  │Service Worker │Content Script│  Side Panel (Svelte 5)    │ │
│  │              │              │                            │ │
│  │ Navigation   │ Selector     │  Dashboard                │ │
│  │ tracking     │ scanning     │  Evidence browser          │ │
│  │ MHTML capture│ Smart        │  Cases                     │ │
│  │ Screenshots  │ detection    │  Selectors / Findings      │ │
│  │ Hash chain   │              │  Timeline                  │ │
│  │ RFC 3161 TSA │              │  Annotations               │ │
│  │ Dedup        │              │  Reports                   │ │
│  │ Context menu │              │  Settings                  │ │
│  │ Domain rules │              │                            │ │
│  └──────────────┴──────────────┴───────────────────────────┘ │
│                             │                                 │
│             ┌───────────────┼───────────────┐                │
│             ▼               ▼               ▼                │
│        IndexedDB      chrome.storage   chrome.pageCapture    │
│   (captures, cases,    (settings,       (MHTML snapshots)    │
│    selectors, blobs)    domain rules)                         │
└──────────────────────────────────────────────────────────────┘
```

| Pêkhate | Teknolojî |
|-----------|-----------|
| Ziman | TypeScript |
| Avakirin | Vite + WXT |
| Manifest | V3 |
| Side Panel | Svelte 5 |
| Hilanîn | IndexedDB (idb) + chrome.storage |
| Hashkirin | Web Crypto API (SHA-256) |
| Pêçandin | fflate |
| Timestamp | RFC 3161 (FreeTSA, DigiCert) |

```
witness/
├── src/
│   ├── entrypoints/       # background.ts, sidepanel/, content.ts
│   ├── components/        # Svelte 5 UI components
│   ├── lib/               # Store, export, search, annotations, reports
│   └── shared/            # Hash functions, types, interfaces
└── scripts/               # Build utilities
```

---

## Pêşdebirin

```bash
pnpm install          # Install dependencies
pnpm dev              # Dev server with hot reload
pnpm build            # Production build
pnpm test             # Run tests
pnpm typecheck        # Type check
pnpm lint             # Lint
pnpm format           # Format
```

---

## Civak

- [Discord](https://discord.happyhacking.space)
- [GitHub Issues](https://github.com/HappyHackingSpace/witness/issues)

Li [Happy Hacking Space](https://happyhacking.space), Amed hatiye avakirin.

## Îlham ji

- [Hunchly](https://hunch.ly)

---

## Lîsans

[MIT](LICENSE)
