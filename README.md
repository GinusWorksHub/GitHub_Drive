# 🎨 GinusWorks Icons

Collezione di icone usata da **GinusWorks** per le app e i container di ZimaOS
(dashboard, portali, servizi self-hosted).
Le icone sono servite gratuitamente tramite la CDN **jsDelivr**, quindi restano
sempre raggiungibili anche quando i server di casa o dell'istituto sono spenti.

> 🇬🇧 **English summary**: icon collection by GinusWorks for ZimaOS apps and
> self-hosted dashboards, served for free through the jsDelivr CDN.
> Use the URL pattern below. Third-party logos belong to their respective owners.

---

## 📁 Struttura

```
GitHub_Drive/       ← repository
├── README.md       ← questo file
└── icons/          ← tutte le icone, in un'unica cartella
```

Le icone stanno tutte nella cartella `icons/`. Le icone dei progetti GinusWorks si riconoscono dal prefisso
`ginus-` nel nome (es. `ginus-github-drive.png`).

## 🔗 Come usarle

Schema dell'URL:

```
https://cdn.jsdelivr.net/gh/GinusWorksHub/GitHub_Drive@main/icons/<nome>.png
```

Esempio:

```
https://cdn.jsdelivr.net/gh/GinusWorksHub/GitHub_Drive@main/icons/jellyfin.png
```

### In ZimaOS
1. Apri l'app → **Impostazioni / Modifica**.
2. Nel campo **Icona** incolla l'URL jsDelivr dell'icona.
3. Salva.

Nel file YAML di un'app va nel campo `icon:` della sezione `x-casaos`:

```yaml
x-casaos:
  icon: https://cdn.jsdelivr.net/gh/GinusWorksHub/GitHub_Drive@main/icons/ginus-github-drive.png
```

> ℹ️ Il cambio icona funziona sulle app installate dalla GUI di ZimaOS.
> Le app create da terminale (mostrate come "legacy") possono non accettarlo.

### Altri esempi
- **HTML**: `<img src="https://cdn.jsdelivr.net/gh/GinusWorksHub/GitHub_Drive@main/icons/jellyfin.png" width="48">`
- **Markdown**: `![Jellyfin](https://cdn.jsdelivr.net/gh/GinusWorksHub/GitHub_Drive@main/icons/jellyfin.png)`

## ✏️ Regole per i nomi

- tutto **minuscolo**, senza spazi né accenti: `home-assistant.png`, non `Home Assistant.PNG`
- parole separate dal trattino `-`
- formati preferiti: **PNG** con sfondo trasparente (256×256 o 512×512) oppure **SVG**

## 🔄 Aggiornamenti

La CDN jsDelivr tiene in cache i file: dopo una modifica, la nuova versione può
comparire con qualche ritardo. Quando cambi un'icona, il modo più sicuro è dargli
un **nome nuovo** (es. `jellyfin-v2.png`) invece di sovrascriverla.

Le icone vengono caricate e gestite con **Ginus GitHub Drive**, il gestore file
per GitHub di GinusWorks.

## ⚖️ Licenza, fonti e marchi

Le icone delle app provengono da due raccolte open source e sono state
**modificate** da GinusWorks: ritaglio, margine uniforme, formato 512×512 PNG
trasparente e, dove serve, varianti `-light` per sfondi scuri.

| Fonte | Licenza |
|---|---|
| [homarr-labs/dashboard-icons](https://github.com/homarr-labs/dashboard-icons) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [selfhst/icons](https://github.com/selfhst/icons) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it) |

Il dettaglio delle provenienze è in [`CREDITS.md`](CREDITS.md).

- Le icone create da GinusWorks (prefisso `ginus-`) sono rilasciate con licenza
  **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it)**: puoi usarle
  e modificarle citando "GinusWorks".
- I **loghi e i marchi** di app e servizi restano di proprietà dei rispettivi
  titolari e sono usati solo per identificare il servizio corrispondente.
  Nessuna affiliazione o approvazione è implicata.
- Se sei titolare di un'icona presente qui e vuoi che venga rimossa, apri una
  **Issue** su questo repository: verrà tolta al più presto.

---

**GinusWorks** · realizzato in collaborazione con Claude
