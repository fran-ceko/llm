# local-llm

Lokalni AI stack u Dockeru za Windows s NVIDIA karticom (testirano na RTX 5060 Ti, 16 GB VRAM-a):

- **Ollama**: pokreće jezične modele
- **Open WebUI**: web sučelje (port 3000), pretraga weba, dokumenti, govor u tekst
- **ComfyUI**: generiranje slika (SDXL), spojeno na Open WebUI

Pristup s mobitela ide preko Tailscalea. Namjerno nema automatskog pokretanja pri prijavi (`restart:` nije postavljen): Docker i kontejneri pale se ručno ili preko SSH-a.

## Struktura

```
stack/docker-compose.yml   # sva tri servisa, projekt "local-llm"
comfyui/Dockerfile         # gradi ComfyUI s PyTorchom za CUDA 12.8 (RTX 50 / Blackwell)
comfyui/models/            # modeli za slike (ne idu u git)
docs/                      # bilješke o postavkama Open WebUI-ja
```

## Preduvjeti

- Windows s Docker Desktopom (WSL2) i NVIDIA upravljačkim programom
- Docker vidi GPU (`docker run --rm --gpus all alpine nvidia-smi` ne smije javiti grešku)

## Prvo pokretanje (novo računalo)

```powershell
git clone <url ovog repozitorija> C:\local-LLM
cd C:\local-LLM\stack

# Compose koristi postojeće imenovane volumene, pa ih treba napraviti prije prvog pokretanja
docker volume create downloads_ollama
docker volume create local-llm_open-webui

docker compose up -d --build
```

Prvo građenje ComfyUI slike preuzima nekoliko GB (PyTorch, CUDA biblioteke) i traje oko 10 do 15 minuta.

### Modeli za tekst

```powershell
docker exec ollama ollama pull huihui_ai/qwen3.5-abliterated:9b
docker exec ollama ollama pull huihui_ai/gemma-4-abliterated:12b
docker exec ollama ollama pull qwen2.5-coder:7b
docker exec ollama ollama pull deepseek-r1:8b
docker exec ollama ollama pull bge-m3
docker exec ollama ollama pull nomic-embed-text
```

`bge-m3` je embedding model za dokumente (višejezičan, dobar za hrvatski).

### Model za slike

```powershell
curl.exe -L -o C:\local-LLM\comfyui\models\checkpoints\sd_xl_base_1.0.safetensors https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/resolve/main/sd_xl_base_1.0.safetensors
```

ComfyUI sam pronađe datoteku bez restarta. Drugi checkpointi iz zajednice stavljaju se u istu mapu.

## Svakodnevno

```powershell
cd C:\local-LLM\stack
docker compose start     # pokreće Ollama, Open WebUI i ComfyUI
docker compose stop      # zaustavlja sve
```

- Open WebUI: http://localhost:3000
- Ollama i ComfyUI slušaju samo na `127.0.0.1` (ComfyUI nema prijavu). Open WebUI ih vidi kroz Dockerovu mrežu kao `http://ollama:11434` i `http://comfyui:8188`.
- Ollama je podešen s `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0` i `OLLAMA_KEEP_ALIVE=2m`, da stane duži kontekst i da se LLM brzo istovari kad treba VRAM za slike.

## Backup i obnova

Svi razgovori, korisnici i postavke Open WebUI-ja nalaze se u volumenu `local-llm_open-webui`. Backup se **ne** stavlja u git (sadrži razgovore i račune).

Backup:

```powershell
mkdir F:\backup-llm
docker run --rm -v local-llm_open-webui:/data -v F:\backup-llm:/backup alpine tar czf /backup/openwebui-backup.tgz -C /data .
```

Obnova (na prazan volumen, prije prvog pokretanja Open WebUI-ja):

```powershell
docker volume create local-llm_open-webui
docker run --rm -v local-llm_open-webui:/data -v F:\backup-llm:/backup alpine tar xzf /backup/openwebui-backup.tgz -C /data
```

## Što repozitorij ne sadrži

- Modele (Ollama oko 26 GB, SDXL 6,9 GB): preuzimaju se naredbama iznad.
- Podatke i postavke Open WebUI-ja: nalaze se samo u backupu. Pregled postavki je u [docs/openwebui-settings.md](docs/openwebui-settings.md).
- Slike su `ollama/ollama:latest` i `open-webui:main`, pa kasnija obnova može povući novije verzije. Za strogu ponovljivost zamijeni ih konkretnim verzijama u `docker-compose.yml`.
