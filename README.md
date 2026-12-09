# be-randombook (build)

Build di produzione del BE di [RandomBook.it](https://www.randombook.it).

Contiene solo il bundle generato da esbuild (`server.js`; unica dipendenza esterna `sharp`, modulo nativo installato da `npm install`) e il template del prompt AI (`src/ai/prompt.md`). Il sorgente è in un repository privato: **non modificare questi file a mano**, si rigenerano dalla root del progetto con `npm run be:release`.

Nessun segreto è incluso: le variabili d'ambiente (`CORS_ORIGIN`, `IP_API_URL`, `OPEN_LIBRARY_CONTACT`, `OPENAI_API_KEY`, `AI_PROMPT_TEMPLATE_PATH`, `DEBUG`, `AXIOS_DEBUG`) si impostano nel pannello del servizio di hosting.

## Avvio

- Build Command: `npm install`
- Start Command: `NODE_ENV=prod node server.js`
