ï»¿# ARCKHÉupsk

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Servidor de **upscaling de imagens** (super-resolution) baseado em
[Spandrel](https://github.com/chaiNNer-org/spandrel), com 4 modelos ESRGAN-family
prontos, API HTTP estilo `ARCKHÉimg`, e uma UI web pra testar / comparar lado a lado.

> Projeto irmêÂ£o de `~/projetos/ARCKHÉimg/`. Separado pra nêÂ£o travar a GPU
> compartilhada durante o batch de **~11M fotos** (ver `PROJETO.md`).

---

## Stack

- **NGC PyTorch 26.03** arm64-sbsa (Blackwell sm_120, CUDA 13) ê¢â¬â mesma base do `ARCKHÉimg`
- **FastAPI + uvicorn**
- **Spandrel** carrega qualquer `.pth` ESRGAN-family (RRDBNet, SwinIR, HAT, DATê¢â¬Â¦)
- **Pesos do OpenModelDB** (script de download incluso)
- **Docker Compose** isolado, lock prêÂ³prio, porta `8002`

## Modelos inclusos (v0.2)

| modelo | melhor pra | notas |
|---|---|---|
| `4x-UltraSharp` | foto realista (default) | agressivo em detalhe, pode "plasticar" pele |
| `RealESRGAN_x4plus` | foto JPEG-degradada | baseline robusto, treinado com simulaêÂ§êÂ£o de degradaêÂ§êÂ£o |
| `4x_NMKD-Siax_200k` | foto comprimida | bom equilêÂ­brio detalhe / artefato |
| `4x_foolhardy_Remacri` | nitidez agressiva | mais contrastado |

Todos sêÂ£o **4x** (output linear = 4êâ input). Sem inferêÂªncia multi-escala no v1.

---

## Setup

```bash
git clone <repo> ~/projetos/ARCKHÉupsk
cd ~/projetos/ARCKHÉupsk

# baixa os 4 pesos (.pth) ê¢â¬â ~256 MB total, idempotente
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

Mesmo padrêÂ£o do `ARCKHÉimg`: JSON, base64 entrada/saêÂ­da, lock asyncio serializa GPU.

### `POST /upscale` ê¢â¬â um modelo

```json
{ "image": "<base64 PNG/JPEG>", "model": "4x-UltraSharp" }
```

`model` êÂ© opcional (default `4x-UltraSharp`), aceita com ou sem `.pth`.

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

### `POST /upscale_all` ê¢â¬â todos os modelos em sequêÂªncia

```json
{ "image": "<base64>" }
```

Resposta: `{ "input_size": [...], "results": [{model, image, output_size, elapsed_s}, ...] }`

### `GET /models` ê¢â¬â lista modelos disponêÂ­veis
### `GET /health` ê¢â¬â status, cache, VRAM alocada

### Limites

- Input long side ê¢â°Â¤ **4096 px** ê¢â â HTTP `413` acima.
- Output sempre **PNG** (nêÂ£o acumula compressêÂ£o JPEG).
- **Sem auth no v1** ê¢â¬â `0.0.0.0:8002` aberto na LAN. Fecha pra `127.0.0.1` ou pêÂµe API key antes de expor pra fora.

---

## Exemplos de chamada

### curl

```bash
# êÂºnico modelo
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

HTTP Request node ê¢â â `POST http://<host>:8002/upscale`, body JSON com `image`
em base64. Retorno em `image` (base64 PNG) ê¢â¬â decodifica num Function node ou
encaminha pra prêÂ³ximo step que aceita base64.

---

## UI web (`/`)

`http://localhost:8002` ê¢â¬â playground minimalista:

1. **Imagem** ê¢â¬â arrastar, clicar pra escolher, ou colar (Ctrl+V do clipboard)
2. **Modo** ê¢â¬â toggle `um modelo` ê¢â â `todos (comparar)`
3. **Modelo** (sêÂ³ no modo "um") ê¢â¬â radio button
4. **Upscale** ê¢â¬â botêÂ£o verde; cards lado a lado com tempo + botêÂ£o download.
   Clica na imagem pra lightbox em tela cheia.

Modelos carregam **lazy** (1êÂª chamada) e ficam **cacheados** em VRAM.

---

## LatêÂªncia observada (DGX Spark / GB10)

| input | output | por modelo |
|---|---|---|
| 150êâ100 | 600êâ400 | ~0.1 s |
| 256êâ256 | 1024êâ1024 | ~0.85 s |
| 867êâ600 | 3468êâ2400 | ~4.5 s |

`/upscale_all` êÂ© ~4êâ isso (4 modelos em sequêÂªncia sob lock).

---

## Layout

```
.
ê¢âÅê¢ââ¬ê¢ââ¬ server.py            # FastAPI: /upscale, /upscale_all, /models, /health, /
ê¢âÅê¢ââ¬ê¢ââ¬ loaders/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ upscale.py       # UpscaleLoader (Spandrel + tiled inference)
ê¢âÅê¢ââ¬ê¢ââ¬ web/index.html       # Playground UI (live-mounted)
ê¢âÅê¢ââ¬ê¢ââ¬ models/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ download.sh      # baixa os 4 pesos
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ upscale/*.pth    # weights (gitignored)
ê¢âÅê¢ââ¬ê¢ââ¬ outputs/             # debug dumps (gitignored exceto .gitkeep)
ê¢âÅê¢ââ¬ê¢ââ¬ Dockerfile           # NGC PyTorch 26.03-py3
ê¢âÅê¢ââ¬ê¢ââ¬ docker-compose.yml   # nvidia runtime, porta 8002, mem cap 8g
ê¢âÅê¢ââ¬ê¢ââ¬ requirements.txt
ê¢âÅê¢ââ¬ê¢ââ¬ PROJETO.md           # decisêÂµes + perguntas em aberto (ler antes de mudar arquitetura)
ê¢ââê¢ââ¬ê¢ââ¬ CLAUDE.md            # contexto pra futuras sessêÂµes Claude Code
```

---

## OperaêÂ§êÂ£o

- **GPU compartilhada** com `ARCKHÉimg`, sem MPS ê¢â â containers competem por tempo.
  Pra batch grande (11M fotos), rodar em janela ociosa ou GPU separada (ver `PROJETO.md`).
- **mem_limit: 8g** no compose (SR êÂ© leve; `ARCKHÉimg` usa atêÂ© 30g).
- **Lock asyncio** garante que chamadas concorrentes enfileiram, nêÂ£o OOMam.
- **Tiling interno** (`tile=512, pad=16`) permite inputs atêÂ© 4096px sem estourar VRAM.

## Roadmap

- Endpoint multipart `POST /upscale_file` (upload direto, sem base64)
- Header `X-API-Key` opcional
- Worker batch (fila/diretêÂ³rio, checkpoint, idempotêÂªncia) ê¢â¬â bloqueado nas
  8 perguntas em `PROJETO.md`
- 2êâ modelos especializados (arte/texto/anime) quando aparecer a demanda

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>