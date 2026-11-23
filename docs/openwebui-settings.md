# Postavke Open WebUI-ja

Postavke se spremaju u bazu (`webui.db` u volumenu `local-llm_open-webui`), a ne u compose datoteku. Zato se vraćaju iz backupa (vidi README). Ovdje je pregled što je podešeno, ako ih treba ponovno postaviti ručno u Admin Panel.

## Zadani model i parametri (Admin > Settings > Models)

- Zadani model: `huihui_ai/qwen3.5-abliterated:9b`
- Function calling: `native`
- Kontekst (`num_ctx`): 16384
- Sistemski prompt: današnji datum, odgovaranje na jeziku korisnika (standardni hrvatski), za pitanja o aktualnim stvarima prvo `search_web`, zatim `fetch_url` na 1 do 2 rezultata, navesti konkretne brojke i izvore, reći ako nešto nije pronađeno, za račune koristiti code interpreter
- Uključeno po zadanom: web search i code interpreter
- Ugrađeni alati: `time`, `web_search`, `code_interpreter` uključeni; `ask_user`, `memory`, `chats`, `notes`, `knowledge`, `channels`, `image_generation`, `calendar`, `automations`, `tasks`, `notify` isključeni (Qwen 3.5 je upadao u petlje s alatima za memoriju i pitanja korisniku)
- Isto je postavljeno i na razini pojedinih modela (`qwen3.5-abliterated:9b`, `gemma-4-abliterated:12b`), jer zadane vrijednosti same nisu bile dovoljne da se web search uključi

## Web pretraga

- Engine: `duckduckgo`
- Broj rezultata: 5
- Najveća duljina dohvaćenog sadržaja: 15000
- Istodobni zahtjevi: 1

## Dokumenti (RAG)

- Top K: 4
- Full context: isključen (fokusirano dohvaćanje)
- Veličina odlomka: 1000, preklapanje: 100
- Embedding engine: Ollama, model `bge-m3:latest`, batch 16

## Govor u tekst

- Lokalni Whisper, model `small` (zadani `base` je slab za hrvatski)

## Koji model za što

- Opća pitanja i web pretraga: `qwen3.5-abliterated:9b`
- Programiranje: `qwen2.5-coder:7b`
- `gemma-4-abliterated:12b` je pouzdan za razgovor, ali u testovima je povremeno izostavljao pozive alata za web pretragu i izmišljao izvore, pa nije zadani
