# inemaupsk

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Servidor de **upscaling de imagens** (super-resolution) baseado em
[Spandrel](https://github.com/chaiNNer-org/spandrel), com 4 modelos ESRGAN-family
prontos, API HTTP estilo `inemaimg`, e uma UI web pra testar / comparar lado a lado.

> Projeto irmÃ£o de `~/projetos/inemaimg/`. Separado pra nÃ£o travar a GPU
> compartilhada durante o batch de **~11M fotos** (ver `PROJETO.md`).

---

## Stack

- **NGC PyTorch 26.03** arm64-sbsa (Blackwell sm_120, CUDA 13) â€” mesma base do `inemaimg`
- **FastAPI + uvicorn**
- **Spandrel** carrega qualquer `.pth` ESRGAN-family (RRDBNet, SwinIR, HAT, DATâ€¦)
- **Pesos do OpenModelDB** (script de download incluso)
- **Docker Compose** isolado, lock prÃ³prio, porta `8002`

## Modelos inclusos (v0.2)

| modelo | melhor pra | notas |
|---|---|---|
| `4x-UltraSharp` | foto realista (default) | agressivo em detalhe, pode "plasticar" pele |
| `RealESRGAN_x4plus` | foto JPEG-degradada | baseline robusto, treinado com simulaÃ§Ã£o de degradaÃ§Ã£o |
| `4x_NMKD-Siax_200k` | foto comprimida | bom equilÃ­brio detalhe / artefato |
| `4x_foolhardy_Remacri` | nitidez agressiva | mais contrastado |

Todos sÃ£o **4x** (output linear = 4Ã— input). Sem inferÃªncia multi-escala no v1.

---

## Setup

```bash
git clone <repo> ~/projetos/inemaupsk
cd ~/projetos/inemaupsk

# baixa os 4 pesos (.pth) â€” ~256 MB total, idempotente
./models/download.sh

# sobe
docker compose up -d --build
```

Verifica:

```bash
curl -s http://localhost:8002/health | jq
# {"status":"ok", "available":[...4 models...], "cached":[], "default":"4x-UltraSharp.pth", ...}
```

UI: **http://localhost:8002**

---

## API HTTP

Mesmo padrÃ£o do `inemaimg`: JSON, base64 entrada/saÃ­da, lock asyncio serializa GPU.

### `POST /upscale` â€” um modelo

```json
{ "image": "<base64 PNG/JPEG>", "model": "4x-UltraSharp" }
```

`model` Ã© opcional (default `4x-UltraSharp`), aceita com ou sem `.pth`.

Resposta:

```json
{
  "model": "4x-UltraSharp.pth",
  "image": "<base64 PNG>",
  "input_size": [867, 600],
  "output_size": [3468, 2400],
  "elapsed_s": 4.48
}
```

### `POST /upscale_all` â€” todos os modelos em sequÃªncia

```json
{ "image": "<base64>" }
```

Resposta: `{ "input_size": [...], "results": [{model, image, output_size, elapsed_s}, ...] }`

### `GET /models` â€” lista modelos disponÃ­veis
### `GET /health` â€” status, cache, VRAM alocada

### Limites

- Input long side â‰¤ **4096 px** â†’ HTTP `413` acima.
- Output sempre **PNG** (nÃ£o acumula compressÃ£o JPEG).
- **Sem auth no v1** â€” `0.0.0.0:8002` aberto na LAN. Fecha pra `127.0.0.1` ou pÃµe API key antes de expor pra fora.

---

## Exemplos de chamada

### curl

```bash
# Ãºnico modelo
curl -sS -X POST http://localhost:8002/upscale \
  -H 'Content-Type: application/json' \
  -d "{\"image\":\"$(base64 -w0 foto.jpg)\",\"model\":\"RealESRGAN_x4plus\"}" \
  | jq -r .image | base64 -d > foto_4x.png

# todos pra comparar
curl -sS -X POST http://localhost:8002/upscale_all \
  -H 'Content-Type: application/json' \
  -d "{\"image\":\"$(base64 -w0 foto.jpg)\"}" \
  | jq '.results[] | {model, elapsed_s, output_size}'
```

### Python

```python
import base64, requests

with open("foto.jpg", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

r = requests.post(
    "http://localhost:8002/upscale",
    json={"image": b64, "model": "4x-UltraSharp"},
    timeout=300,
)
r.raise_for_status()
data = r.json()
open("foto_4x.png", "wb").write(base64.b64decode(data["image"]))
print(data["elapsed_s"], "s ->", data["output_size"])
```

### n8n / agentes

HTTP Request node â†’ `POST http://<host>:8002/upscale`, body JSON com `image`
em base64. Retorno em `image` (base64 PNG) â€” decodifica num Function node ou
encaminha pra prÃ³ximo step que aceita base64.

---

## UI web (`/`)

`http://localhost:8002` â€” playground minimalista:

1. **Imagem** â€” arrastar, clicar pra escolher, ou colar (Ctrl+V do clipboard)
2. **Modo** â€” toggle `um modelo` â†” `todos (comparar)`
3. **Modelo** (sÃ³ no modo "um") â€” radio button
4. **Upscale** â€” botÃ£o verde; cards lado a lado com tempo + botÃ£o download.
   Clica na imagem pra lightbox em tela cheia.

Modelos carregam **lazy** (1Âª chamada) e ficam **cacheados** em VRAM.

---

## LatÃªncia observada (DGX Spark / GB10)

| input | output | por modelo |
|---|---|---|
| 150Ã—100 | 600Ã—400 | ~0.1 s |
| 256Ã—256 | 1024Ã—1024 | ~0.85 s |
| 867Ã—600 | 3468Ã—2400 | ~4.5 s |

`/upscale_all` Ã© ~4Ã— isso (4 modelos em sequÃªncia sob lock).

---

## Layout

```
.
â”œâ”€â”€ server.py            # FastAPI: /upscale, /upscale_all, /models, /health, /
â”œâ”€â”€ loaders/
â”‚   â””â”€â”€ upscale.py       # UpscaleLoader (Spandrel + tiled inference)
â”œâ”€â”€ web/index.html       # Playground UI (live-mounted)
â”œâ”€â”€ models/
â”‚   â”œâ”€â”€ download.sh      # baixa os 4 pesos
â”‚   â””â”€â”€ upscale/*.pth    # weights (gitignored)
â”œâ”€â”€ outputs/             # debug dumps (gitignored exceto .gitkeep)
â”œâ”€â”€ Dockerfile           # NGC PyTorch 26.03-py3
â”œâ”€â”€ docker-compose.yml   # nvidia runtime, porta 8002, mem cap 8g
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ PROJETO.md           # decisÃµes + perguntas em aberto (ler antes de mudar arquitetura)
â””â”€â”€ CLAUDE.md            # contexto pra futuras sessÃµes Claude Code
```

---

## OperaÃ§Ã£o

- **GPU compartilhada** com `inemaimg`, sem MPS â†’ containers competem por tempo.
  Pra batch grande (11M fotos), rodar em janela ociosa ou GPU separada (ver `PROJETO.md`).
- **mem_limit: 8g** no compose (SR Ã© leve; `inemaimg` usa atÃ© 30g).
- **Lock asyncio** garante que chamadas concorrentes enfileiram, nÃ£o OOMam.
- **Tiling interno** (`tile=512, pad=16`) permite inputs atÃ© 4096px sem estourar VRAM.

## Roadmap

- Endpoint multipart `POST /upscale_file` (upload direto, sem base64)
- Header `X-API-Key` opcional
- Worker batch (fila/diretÃ³rio, checkpoint, idempotÃªncia) â€” bloqueado nas
  8 perguntas em `PROJETO.md`
- 2Ã— modelos especializados (arte/texto/anime) quando aparecer a demanda

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>