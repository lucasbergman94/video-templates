# Pipeline de vídeo demo programático — guia de replicação

> **O que é:** instrução completa pra um Claude Code (ou desenvolvedor) montar do zero um pipeline de produção de vídeos curtos (Reels/Shorts/anúncios 30-90s) que combina B-roll humano + screencast da ferramenta + voiceover IA + composição programática. Tudo via terminal, sem UIs externas, sem créditos pagos a gerenciar.
>
> **Para quem:** projetos SaaS, produtos digitais, ferramentas web que precisam produzir conteúdo demo em volume sem depender de gravação manual ou serviços pagos por uso.
>
> **Tempo de implementação:** ~2-4h pra setup completo + customização à marca do projeto.
>
> **Custo recorrente:** R$ 0 (todas as dependências são open source ou free tier vitalício sem cartão).

---

## Sumário executivo

Pipeline de **5 etapas encadeadas**, todas executáveis dentro do Claude Code:

```
Briefing humano
    ▼
[1] Agent script-writer          → JSON estruturado (cenas, voz, captions, B-roll briefs)
    ▼
[2] Pool Pexels (sortear)        → MP4s de B-roll humano (variação de personas)
    ▼
[3] Playwright screencast        → MP4 da tela do produto em uso (programático)
    ▼
[4] Edge TTS voiceover           → MP3 voz pt-BR (ou outra língua) Microsoft Neural
    ▼
[5] Remotion compose & render    → MP4 final montando tudo
```

**Resultado:** comando único (`npm run demo-reel -- <json>`) gera vídeo completo em ~5-10min.

---

## 1. Pré-requisitos

### 1.1 Sistema

- **Node.js** 20+ (testado no 20.x e 22.x)
- **FFmpeg** instalado e disponível em `$PATH` (`ffmpeg --version` deve funcionar)
- **Espaço em disco**: pelo menos 500MB livres (pool Pexels ~150MB, browsers Playwright ~200MB)
- **VPS/máquina sem GPU é OK** — toda a stack roda em CPU

### 1.2 Conta Pexels API (free vitalícia)

1. Criar conta em https://www.pexels.com/api/ (email + senha, sem cartão de crédito)
2. Após login, gerar API key (botão "Your API key" no painel)
3. Salvar a key — ela é vitalícia, com limite de **200 requests/hora** e **20.000 requests/mês** (mais do que suficiente pra qualquer projeto)
4. **NÃO commitar a key** em código nem em docs públicos

### 1.3 Projeto base

Este pipeline assume um projeto web já existente com:
- Aplicação acessível via URL (local ou produção) — pra Playwright screencast
- Algum sistema de autenticação (opcional, se quiser screencast logado)
- Repositório git inicializado

---

## 2. Estrutura final esperada

Ao final do setup, o subprojeto `videos/` ficará assim:

```
videos/
├── .env                                    # PEXELS_API_KEY (gitignored)
├── .gitignore                              # ignore node_modules, out/, assets binárias
├── package.json                            # deps: remotion + playwright + tsx + dotenv
├── tsconfig.json
├── playwright.config.ts
├── remotion.config.ts
├── README.md
├── assets/
│   └── pexels-people/                     # pool de B-roll humano
│       ├── pool.json                      # índice
│       └── *.mp4                           # ~30 clipes (gitignored)
├── public/
│   ├── assets/                            # voiceovers gerados (MP3)
│   └── demo-assets/                       # MP4 ativos do reel atual (copiados pelo orquestrador)
├── playwright-scripts/                     # roteiros de screencast
│   ├── _base.ts                           # helpers (login, typeSlow, smoothMouseTo)
│   └── *.ts                                # 1 arquivo por jornada
├── scripts/                                # CLI Node/TS
│   ├── gen-voice.sh                       # Edge TTS wrapper
│   ├── pexels-client.ts                   # cliente API + tipos
│   ├── pexels-pool-init.ts                # baixa pool inicial
│   ├── pexels-pool-refresh.ts             # adiciona clipes novos
│   ├── pexels-sortear.ts                  # sortear anti-repetição
│   ├── playwright-record.ts               # record + ffmpeg conversion
│   └── demo-reel-pipeline.ts              # orquestrador end-to-end
├── src/                                    # composições Remotion
│   ├── index.ts
│   ├── Root.tsx                           # registra composições
│   ├── lib/
│   │   ├── colors.ts                      # paleta do projeto
│   │   └── fonts.ts                       # fontes do projeto
│   ├── components/
│   │   ├── KineticCaption.tsx             # caption animado (3 estilos)
│   │   └── DemoReelScenes.tsx             # ScenePexels, SceneScreencast, SceneCTA
│   └── compositions/
│       └── DemoReel.tsx                   # composição JSON-driven
├── demo-reel-examples/
│   └── *.json                              # roteiros de exemplo
└── out/
    ├── playwright/                        # gravações Playwright (webm)
    ├── screencasts/                       # MP4 convertidos
    └── demo-reel-*.mp4                    # outputs finais
```

E na raiz do projeto, na pasta de skills/agents do Claude Code:

```
.claude/
├── agents/
│   └── script-writer.md                   # agent gerador de roteiro
├── skills/
│   └── demo-reel.md                       # skill orquestradora (documentação)
└── docs/
    └── video-pipeline.md                  # doc canônico do pipeline
```

---

## 3. Setup passo a passo

### Passo 1 — Criar subprojeto `videos/`

Se ainda não existe `videos/` com Remotion configurado, criar agora:

```bash
mkdir -p videos
cd videos
npm init -y
```

Editar `videos/package.json`:

```json
{
  "name": "@projeto/videos",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "remotion studio --port 3002 --no-open",
    "demo-reel": "tsx scripts/demo-reel-pipeline.ts",
    "demo-reel:pexels-init": "tsx scripts/pexels-pool-init.ts",
    "demo-reel:pexels-refresh": "tsx scripts/pexels-pool-refresh.ts",
    "demo-reel:record": "tsx scripts/playwright-record.ts",
    "voz": "./scripts/gen-voice.sh"
  },
  "dependencies": {
    "@remotion/cli": "^4.0.328",
    "@remotion/google-fonts": "^4.0.328",
    "react": "19.2.0",
    "react-dom": "19.2.0",
    "remotion": "^4.0.328"
  },
  "devDependencies": {
    "@playwright/test": "^1.59.0",
    "@types/react": "19.2.0",
    "@types/react-dom": "19.2.0",
    "dotenv": "^17.0.0",
    "tsx": "^4.21.0",
    "typescript": "^5.7.2"
  }
}
```

Criar `videos/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "include": ["src", "scripts", "playwright-scripts"]
}
```

Criar `videos/.gitignore`:

```
node_modules/
out/
.remotion/
.venv/
*.log
.DS_Store

# Secrets
.env
.env.local

# Pool Pexels (regerável)
assets/pexels-people/*.mp4
!assets/pexels-people/pool.json

# Playwright
test-results/
playwright-report/
playwright/.cache/
```

Criar `videos/.env` (NÃO COMMITAR):

```
PEXELS_API_KEY=COLE_SUA_KEY_AQUI
```

Criar `videos/remotion.config.ts`:

```typescript
import { Config } from '@remotion/cli/config';

Config.setVideoImageFormat('jpeg');
Config.setOverwriteOutput(true);
// Ajuste a concorrência conforme CPU disponível (2 = VPS típica, 4+ = workstation)
Config.setConcurrency(2);
Config.setCodec('h264');
Config.setPixelFormat('yuv420p');
```

Instalar deps:

```bash
npm install
```

### Passo 2 — Configurar Edge TTS pra voiceovers

Edge TTS usa as vozes Neural da Microsoft via Python. Roda em CPU, sem chave de API, sem rate limit.

Criar `videos/scripts/gen-voice.sh`:

```bash
#!/usr/bin/env bash
# Gera voiceover via Microsoft Edge TTS (Neural, gratuito, offline-friendly)
#
# Uso: ./gen-voice.sh <output.mp3> <voice-id> "<texto>"
# Exemplo:
#   ./gen-voice.sh /tmp/voz.mp3 pt-BR-FranciscaNeural "Frase a falar"
#
# Setup automático: cria .venv com edge-tts na primeira execução.

set -euo pipefail

OUTPUT="${1:?caminho de saída obrigatório}"
VOICE="${2:-pt-BR-FranciscaNeural}"
TEXT="${3:?texto obrigatório}"

VIDEOS_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )/.." && pwd )"
VENV_DIR="$VIDEOS_DIR/.venv"

if [ ! -d "$VENV_DIR" ]; then
  echo "📦 Criando .venv com edge-tts (primeira execução)..."
  python3 -m venv "$VENV_DIR"
  "$VENV_DIR/bin/pip" install --quiet edge-tts
fi

RATE="${RATE:-+0%}"
PITCH="${PITCH:-+0Hz}"

mkdir -p "$(dirname "$OUTPUT")"
"$VENV_DIR/bin/edge-tts" \
  --voice "$VOICE" \
  --rate "$RATE" \
  --pitch "$PITCH" \
  --text "$TEXT" \
  --write-media "$OUTPUT"

echo "✓ $OUTPUT"
```

Tornar executável:

```bash
chmod +x videos/scripts/gen-voice.sh
```

**Vozes recomendadas (pt-BR — adaptar pra outras línguas conforme necessidade):**
- `pt-BR-FranciscaNeural` — feminina, friendly, neutra (default)
- `pt-BR-AntonioNeural` — masculina, friendly
- `pt-BR-ThalitaMultilingualNeural` — feminina, vibe podcaster moderna

**Outras línguas:** lista completa em `edge-tts --list-voices`. Padrão de naming: `<lang>-<region>-<NomeNeural>`.

### Passo 3 — Criar cliente Pexels API + scripts de pool

Criar `videos/scripts/pexels-client.ts`:

```typescript
// Cliente Pexels API + tipos + helpers compartilhados.
// Doc: https://www.pexels.com/api/documentation/

import 'dotenv/config'
import { mkdir, writeFile } from 'node:fs/promises'
import { dirname } from 'node:path'
import { createWriteStream } from 'node:fs'
import { Readable } from 'node:stream'
import { finished } from 'node:stream/promises'
import type { ReadableStream as WebReadableStream } from 'node:stream/web'

const API_BASE = 'https://api.pexels.com/videos'

// CUSTOMIZE: nomes de personas conforme audiência do seu projeto
export type Persona =
  | 'persona_a'
  | 'persona_b'
  | 'persona_c'
  | 'persona_d'

export type Orientation = 'portrait' | 'landscape' | 'square'

export type PexelsVideoFile = {
  id: number
  quality: string
  file_type: string
  width: number
  height: number
  fps: number
  link: string
  size?: number
}

export type PexelsVideo = {
  id: number
  width: number
  height: number
  duration: number
  url: string
  image: string
  user: { id: number; name: string; url: string }
  video_files: PexelsVideoFile[]
}

export type PexelsSearchResponse = {
  page: number
  per_page: number
  total_results: number
  url: string
  videos: PexelsVideo[]
}

export type PoolClip = {
  id: string
  pexels_id: number
  file: string
  duration_seconds: number
  width: number
  height: number
  aspect_ratio: '16:9' | '9:16' | '1:1' | 'other'
  persona: Persona
  query: string
  pexels_url: string
  user_name: string
  downloaded_at: string
  used_count: number
  last_used_at: string | null
}

export type Pool = {
  version: 1
  last_updated: string
  clips: PoolClip[]
}

export function getApiKey(): string {
  const key = process.env.PEXELS_API_KEY
  if (!key || key.startsWith('XXX') || key === 'COLE_SUA_KEY_AQUI') {
    throw new Error('PEXELS_API_KEY não configurada em videos/.env')
  }
  return key
}

export async function searchVideos(opts: {
  query: string
  perPage: number
  orientation?: Orientation
  page?: number
}): Promise<PexelsSearchResponse> {
  const params = new URLSearchParams()
  params.set('query', opts.query)
  params.set('per_page', String(opts.perPage))
  if (opts.orientation) params.set('orientation', opts.orientation)
  if (opts.page) params.set('page', String(opts.page))

  const res = await fetch(`${API_BASE}/search?${params.toString()}`, {
    headers: { Authorization: getApiKey() },
  })

  if (!res.ok) {
    throw new Error(`Pexels API ${res.status}: ${await res.text()}`)
  }
  return (await res.json()) as PexelsSearchResponse
}

export function pickBestFile(video: PexelsVideo, prefHeight = 1080): PexelsVideoFile | null {
  const mp4 = video.video_files.filter((f) => f.file_type === 'video/mp4')
  if (mp4.length === 0) return null
  mp4.sort((a, b) => {
    const dA = Math.abs(a.height - prefHeight)
    const dB = Math.abs(b.height - prefHeight)
    if (dA !== dB) return dA - dB
    return b.width - a.width
  })
  return mp4[0] ?? null
}

export function aspectOf(width: number, height: number): PoolClip['aspect_ratio'] {
  const r = width / height
  if (Math.abs(r - 16 / 9) < 0.05) return '16:9'
  if (Math.abs(r - 9 / 16) < 0.05) return '9:16'
  if (Math.abs(r - 1) < 0.05) return '1:1'
  return 'other'
}

export async function downloadFile(url: string, destPath: string): Promise<number> {
  await mkdir(dirname(destPath), { recursive: true })
  const res = await fetch(url)
  if (!res.ok || !res.body) {
    throw new Error(`Falha ao baixar ${url}: ${res.status}`)
  }
  const fileStream = createWriteStream(destPath, { flags: 'w' })
  await finished(Readable.fromWeb(res.body as WebReadableStream).pipe(fileStream))
  const len = res.headers.get('content-length')
  return len ? parseInt(len, 10) : 0
}

export async function writePool(poolPath: string, pool: Pool): Promise<void> {
  await mkdir(dirname(poolPath), { recursive: true })
  await writeFile(poolPath, JSON.stringify(pool, null, 2) + '\n', 'utf-8')
}

export async function readPool(poolPath: string): Promise<Pool | null> {
  try {
    const { readFile } = await import('node:fs/promises')
    const txt = await readFile(poolPath, 'utf-8')
    return JSON.parse(txt) as Pool
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') return null
    throw err
  }
}

// ============================================================
// CUSTOMIZE: queries Pexels por persona, conforme audiência alvo.
// Use queries em INGLÊS — Pexels indexa melhor em inglês mesmo
// pra pessoas/cenas internacionais.
//
// Exemplos genéricos (substitua conforme seu projeto):
// ============================================================
export const PERSONA_QUERIES: Record<Persona, string[]> = {
  persona_a: [
    'person working laptop home office',
    'woman remote work laptop home',
    'man typing laptop desk',
  ],
  persona_b: [
    'person laptop coffee shop',
    'woman working cafe laptop',
    'man laptop window light',
  ],
  persona_c: [
    'young person phone bedroom',
    'teenager scrolling phone',
    'gen z mobile phone',
  ],
  persona_d: [
    'professional businesswoman desk',
    'office worker computer monitor',
    'professional typing keyboard',
  ],
}

export const PERSONA_ORIENTATION: Record<Persona, Orientation> = {
  persona_a: 'landscape',
  persona_b: 'portrait',
  persona_c: 'portrait',
  persona_d: 'landscape',
}
```

Criar `videos/scripts/pexels-pool-init.ts`:

```typescript
// Baixa o pool inicial de clipes Pexels pra B-roll.
// Distribuição alvo: ~30 clipes total, balanceado por persona.

import { join } from 'node:path'
import {
  PERSONA_ORIENTATION,
  PERSONA_QUERIES,
  type Persona,
  type Pool,
  type PoolClip,
  aspectOf,
  downloadFile,
  pickBestFile,
  readPool,
  searchVideos,
  writePool,
} from './pexels-client.ts'

const POOL_DIR = join(import.meta.dirname, '..', 'assets', 'pexels-people')
const POOL_JSON = join(POOL_DIR, 'pool.json')

// CUSTOMIZE: ajuste a distribuição conforme estratégia de conteúdo
const TARGET_PER_PERSONA: Record<Persona, number> = {
  persona_a: 8,
  persona_b: 8,
  persona_c: 7,
  persona_d: 7,
}

const MIN_DURATION = 4
const MAX_DURATION = 15
const MIN_HEIGHT = 720

async function main() {
  console.log('🎬 Pexels pool init\n')

  const existing = (await readPool(POOL_JSON)) ?? {
    version: 1 as const,
    last_updated: new Date().toISOString(),
    clips: [],
  }
  const existingIds = new Set(existing.clips.map((c) => c.pexels_id))
  console.log(`  Pool existente: ${existing.clips.length} clipes\n`)

  const newClips: PoolClip[] = []

  for (const persona of Object.keys(TARGET_PER_PERSONA) as Persona[]) {
    const target = TARGET_PER_PERSONA[persona]
    const have = existing.clips.filter((c) => c.persona === persona).length
    const need = Math.max(0, target - have)
    if (need === 0) {
      console.log(`✓ ${persona}: ${have}/${target}\n`)
      continue
    }
    console.log(`→ ${persona}: precisa de ${need} clipes`)

    const queries = PERSONA_QUERIES[persona]
    const orientation = PERSONA_ORIENTATION[persona]
    let collected = 0

    queryLoop: for (const query of queries) {
      if (collected >= need) break
      console.log(`  Buscando: "${query}" (${orientation})`)
      try {
        const res = await searchVideos({ query, perPage: 15, orientation })
        for (const video of res.videos) {
          if (collected >= need) break queryLoop
          if (existingIds.has(video.id)) continue
          if (video.duration < MIN_DURATION || video.duration > MAX_DURATION) continue
          const file = pickBestFile(video, orientation === 'portrait' ? 1920 : 1080)
          if (!file || file.height < MIN_HEIGHT) continue

          const ext = file.file_type.split('/')[1] || 'mp4'
          const fileName = `${persona}-${video.id}.${ext}`
          const destPath = join(POOL_DIR, fileName)

          process.stdout.write(`    ↓ pexels-${video.id} (${file.width}x${file.height}, ${video.duration}s)... `)
          try {
            await downloadFile(file.link, destPath)
            console.log('ok')
          } catch (err) {
            console.log(`falhou: ${(err as Error).message}`)
            continue
          }

          newClips.push({
            id: `pexels-${video.id}`,
            pexels_id: video.id,
            file: fileName,
            duration_seconds: video.duration,
            width: file.width,
            height: file.height,
            aspect_ratio: aspectOf(file.width, file.height),
            persona,
            query,
            pexels_url: video.url,
            user_name: video.user.name,
            downloaded_at: new Date().toISOString(),
            used_count: 0,
            last_used_at: null,
          })
          existingIds.add(video.id)
          collected++
        }
      } catch (err) {
        console.log(`  ERRO query "${query}": ${(err as Error).message}`)
      }
    }
    console.log(`  ✓ +${collected} clipe(s)\n`)
  }

  if (newClips.length === 0) {
    console.log('Pool já saturado.')
    return
  }
  const updated: Pool = {
    version: 1,
    last_updated: new Date().toISOString(),
    clips: [...existing.clips, ...newClips],
  }
  await writePool(POOL_JSON, updated)
  console.log(`✅ Pool: ${updated.clips.length} clipes total (+${newClips.length})`)
}

main().catch((err) => {
  console.error('💥 Erro:', err)
  process.exit(1)
})
```

Criar `videos/scripts/pexels-sortear.ts`:

```typescript
// Sortear clip do pool por persona, evitando os N mais recentemente usados.

import { join } from 'node:path'
import {
  type Persona,
  type PoolClip,
  readPool,
  writePool,
} from './pexels-client.ts'

const POOL_DIR = join(import.meta.dirname, '..', 'assets', 'pexels-people')
const POOL_JSON = join(POOL_DIR, 'pool.json')

export type SortearOpts = {
  persona: Persona
  avoidLastN?: number
  markUsed?: boolean
  aspectRatio?: PoolClip['aspect_ratio']
}

export async function sortear(opts: SortearOpts) {
  const { persona, avoidLastN = 5, markUsed = true, aspectRatio } = opts
  const pool = await readPool(POOL_JSON)
  if (!pool) {
    throw new Error(`Pool não encontrado. Rode: npm run demo-reel:pexels-init`)
  }

  const candidates = pool.clips.filter((c) => {
    if (c.persona !== persona) return false
    if (aspectRatio && c.aspect_ratio !== aspectRatio) return false
    return true
  })

  if (candidates.length === 0) {
    throw new Error(`Sem clipes pra persona=${persona}. Rode: npm run demo-reel:pexels-refresh`)
  }

  const sortedByRecent = [...candidates].sort((a, b) => {
    const tA = a.last_used_at ? new Date(a.last_used_at).getTime() : 0
    const tB = b.last_used_at ? new Date(b.last_used_at).getTime() : 0
    return tB - tA
  })
  const cooldownIds = new Set(sortedByRecent.slice(0, avoidLastN).map((c) => c.id))
  const eligible = candidates.filter((c) => !cooldownIds.has(c.id))
  const finalPool = eligible.length > 0 ? eligible : candidates

  finalPool.sort((a, b) => a.used_count - b.used_count)
  const tier = finalPool.filter((c) => c.used_count === finalPool[0]!.used_count)
  const chosen = tier[Math.floor(Math.random() * tier.length)]!

  const filePath = join(POOL_DIR, chosen.file)

  if (markUsed) {
    chosen.used_count += 1
    chosen.last_used_at = new Date().toISOString()
    pool.last_updated = new Date().toISOString()
    await writePool(POOL_JSON, pool)
  }
  return { clip: chosen, filePath }
}

if (import.meta.url === `file://${process.argv[1]}`) {
  const args = process.argv.slice(2)
  const persona = args[0] as Persona | undefined
  if (!persona) {
    console.error('Uso: npx tsx scripts/pexels-sortear.ts <persona> [--avoid N]')
    process.exit(1)
  }
  const avoidIdx = args.indexOf('--avoid')
  const avoidLastN = avoidIdx >= 0 && args[avoidIdx + 1] ? parseInt(args[avoidIdx + 1]!, 10) : 5
  sortear({ persona, avoidLastN })
    .then((r) => console.log(JSON.stringify({ ok: true, ...r }, null, 2)))
    .catch((err) => {
      console.error('💥 Erro:', err.message)
      process.exit(1)
    })
}
```

Criar `videos/scripts/pexels-pool-refresh.ts`:

```typescript
// Adiciona N clipes novos ao pool sem duplicar pexels_id.
// Uso:
//   npx tsx scripts/pexels-pool-refresh.ts --persona persona_a --count 10
//   npx tsx scripts/pexels-pool-refresh.ts --all 5

import { join } from 'node:path'
import {
  PERSONA_ORIENTATION,
  PERSONA_QUERIES,
  type Persona,
  type Pool,
  type PoolClip,
  aspectOf,
  downloadFile,
  pickBestFile,
  readPool,
  searchVideos,
  writePool,
} from './pexels-client.ts'

const POOL_DIR = join(import.meta.dirname, '..', 'assets', 'pexels-people')
const POOL_JSON = join(POOL_DIR, 'pool.json')

const MIN_DURATION = 4
const MAX_DURATION = 15
const MIN_HEIGHT = 720
const MAX_PAGES = 5

const ALL_PERSONAS: Persona[] = ['persona_a', 'persona_b', 'persona_c', 'persona_d']

function parseArgs(): { personas: Persona[]; count: number } {
  const args = process.argv.slice(2)
  const personaIdx = args.indexOf('--persona')
  const allIdx = args.indexOf('--all')
  const countIdx = args.indexOf('--count')
  let personas: Persona[] = []
  let count = 5
  if (allIdx >= 0) {
    personas = ALL_PERSONAS
    if (args[allIdx + 1] && !args[allIdx + 1]!.startsWith('--')) {
      count = parseInt(args[allIdx + 1]!, 10)
    }
  } else if (personaIdx >= 0 && args[personaIdx + 1]) {
    personas = [args[personaIdx + 1] as Persona]
  } else {
    console.error('Uso: npx tsx scripts/pexels-pool-refresh.ts --persona <p> [--count N]')
    console.error('   ou: npx tsx scripts/pexels-pool-refresh.ts --all [N]')
    process.exit(1)
  }
  if (countIdx >= 0 && args[countIdx + 1]) count = parseInt(args[countIdx + 1]!, 10)
  return { personas, count }
}

async function main() {
  const { personas, count } = parseArgs()
  console.log(`🔄 Refresh: +${count}/persona [${personas.join(', ')}]\n`)
  const pool = (await readPool(POOL_JSON)) ?? {
    version: 1 as const,
    last_updated: new Date().toISOString(),
    clips: [],
  }
  const existingIds = new Set(pool.clips.map((c) => c.pexels_id))
  const newClips: PoolClip[] = []

  for (const persona of personas) {
    console.log(`→ ${persona}`)
    const queries = PERSONA_QUERIES[persona]
    const orientation = PERSONA_ORIENTATION[persona]
    let collected = 0

    pageLoop: for (let page = 1; page <= MAX_PAGES; page++) {
      for (const query of queries) {
        if (collected >= count) break pageLoop
        try {
          const res = await searchVideos({ query, perPage: 15, orientation, page })
          for (const video of res.videos) {
            if (collected >= count) break pageLoop
            if (existingIds.has(video.id)) continue
            if (video.duration < MIN_DURATION || video.duration > MAX_DURATION) continue
            const file = pickBestFile(video, orientation === 'portrait' ? 1920 : 1080)
            if (!file || file.height < MIN_HEIGHT) continue

            const ext = file.file_type.split('/')[1] || 'mp4'
            const fileName = `${persona}-${video.id}.${ext}`
            const destPath = join(POOL_DIR, fileName)

            process.stdout.write(`  ↓ pexels-${video.id}... `)
            try {
              await downloadFile(file.link, destPath)
              console.log('ok')
            } catch {
              console.log('falhou')
              continue
            }

            newClips.push({
              id: `pexels-${video.id}`,
              pexels_id: video.id,
              file: fileName,
              duration_seconds: video.duration,
              width: file.width,
              height: file.height,
              aspect_ratio: aspectOf(file.width, file.height),
              persona,
              query,
              pexels_url: video.url,
              user_name: video.user.name,
              downloaded_at: new Date().toISOString(),
              used_count: 0,
              last_used_at: null,
            })
            existingIds.add(video.id)
            collected++
          }
        } catch (err) {
          console.log(`  ERRO: ${(err as Error).message}`)
        }
      }
    }
    console.log(`  +${collected}\n`)
  }

  if (newClips.length === 0) {
    console.log('Nada pra adicionar.')
    return
  }
  const updated: Pool = {
    version: 1,
    last_updated: new Date().toISOString(),
    clips: [...pool.clips, ...newClips],
  }
  await writePool(POOL_JSON, updated)
  console.log(`✅ +${newClips.length} → pool agora ${updated.clips.length}`)
}

main().catch((err) => {
  console.error('💥', err)
  process.exit(1)
})
```

**Validar Passo 3:**

```bash
cd videos
npm run demo-reel:pexels-init
# Esperado: ~30 clipes baixados em assets/pexels-people/, pool.json criado

# Testar sortear (deve devolver clipes diferentes em chamadas consecutivas)
for i in 1 2 3 4 5; do npx tsx scripts/pexels-sortear.ts persona_a --avoid 3; done
```

### Passo 4 — Configurar Playwright pra screencast programático

Instalar Playwright (já incluso em devDeps do package.json):

```bash
cd videos
npx playwright install chromium
# Se aparecer prompt pra instalar deps de sistema (--with-deps), pular se em VPS sandboxed
```

Criar `videos/playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test'

const VIEWPORT = process.env.PW_VIEWPORT === 'portrait'
  ? { width: 1080, height: 1920 }
  : { width: 1920, height: 1080 }

export default defineConfig({
  testDir: './playwright-scripts',
  testMatch: /.*\.ts$/,
  testIgnore: ['**/_base.ts'],
  fullyParallel: false,
  workers: 1,
  retries: 0,
  reporter: [['line']],
  use: {
    viewport: VIEWPORT,
    deviceScaleFactor: 1,
    headless: true,
    locale: 'pt-BR', // CUSTOMIZE pra locale do projeto
    timezoneId: 'America/Sao_Paulo', // CUSTOMIZE
    video: { mode: 'on', size: VIEWPORT },
    screenshot: 'off',
    trace: 'off',
  },
  outputDir: './out/playwright',
})
```

Criar `videos/playwright-scripts/_base.ts` (helpers compartilhados):

```typescript
// Helpers compartilhados entre roteiros Playwright.
// CUSTOMIZE: adapte URL bases e creds do seu projeto.

import type { Page } from '@playwright/test'

const APP_BASE = process.env.APP_BASE ?? 'https://seu-app.com.br'
const MARKETING_BASE = process.env.MARKETING_BASE ?? 'https://seu-projeto.com.br'

export const BASE = {
  marketing: MARKETING_BASE,
  app: APP_BASE,
}

// CUSTOMIZE: creds do user de teste do projeto
const TEST_EMAIL = process.env.TEST_EMAIL ?? 'teste@seu-projeto.com.br'
const TEST_PASSWORD = process.env.TEST_PASSWORD ?? 'COLE_AQUI_OU_USE_ENV'

export async function login(page: Page): Promise<void> {
  await page.goto(`${APP_BASE}/login`)
  await page.locator('input[type="email"]').fill(TEST_EMAIL)
  await page.locator('input[type="password"]').fill(TEST_PASSWORD)
  await page.locator('button[type="submit"]').click()
  // CUSTOMIZE: pattern de URL pós-login do seu app
  await page.waitForURL(/\/(dashboard|app|home)/, { timeout: 15000 })
}

export async function typeSlow(page: Page, selector: string, text: string, delayMs = 80): Promise<void> {
  const el = page.locator(selector).first()
  await el.click()
  await el.fill('')
  for (const char of text) {
    await el.pressSequentially(char, { delay: delayMs })
  }
}

export async function pause(page: Page, seconds: number): Promise<void> {
  await page.waitForTimeout(seconds * 1000)
}

export async function smoothMouseTo(page: Page, selector: string, steps = 20): Promise<void> {
  const el = page.locator(selector).first()
  const box = await el.boundingBox()
  if (!box) return
  const target = { x: box.x + box.width / 2, y: box.y + box.height / 2 }
  await page.mouse.move(target.x, target.y, { steps })
}

export function getBaseUrl(part: 'marketing' | 'app'): string {
  return BASE[part]
}
```

Criar primeiro roteiro de teste — `videos/playwright-scripts/landing-tour.ts` (não requer login, serve como smoke test):

```typescript
// Tour pela landing pública.
// CUSTOMIZE: ajuste seletores/scrolls conforme estrutura do seu projeto.

import { test } from '@playwright/test'
import { getBaseUrl, pause, smoothMouseTo } from './_base.ts'

test('landing-tour', async ({ page }) => {
  await page.goto(getBaseUrl('marketing'))
  await pause(page, 2)
  await page.mouse.wheel(0, 200)
  await pause(page, 1)
  await page.mouse.wheel(0, 400)
  await pause(page, 1.5)

  // Hover no CTA principal — heurística com fallback
  const ctaSelectors = [
    '[data-testid="hero-cta"]',
    'a[href*="/signup"]',
    'a:has-text("Começar")',
    'button:has-text("Começar")',
  ]
  for (const sel of ctaSelectors) {
    const el = page.locator(sel).first()
    if ((await el.count()) > 0) {
      await smoothMouseTo(page, sel)
      await pause(page, 1.2)
      break
    }
  }

  await page.mouse.wheel(0, 600)
  await pause(page, 2)
  await page.mouse.wheel(0, 600)
  await pause(page, 2)
  await page.evaluate(() => window.scrollTo({ top: 0, behavior: 'smooth' }))
  await pause(page, 2)
})
```

Criar `videos/scripts/playwright-record.ts` (helper que orquestra Playwright + conversão webm→mp4):

```typescript
// Helper: roda roteiro Playwright + converte webm → mp4 com nome estável.
// Output: out/screencasts/<nome>-<viewport>.mp4

import { spawn } from 'node:child_process'
import { existsSync, mkdirSync, readdirSync } from 'node:fs'
import { copyFile } from 'node:fs/promises'
import { join, resolve } from 'node:path'

const VIDEOS_ROOT = resolve(import.meta.dirname, '..')
const PLAYWRIGHT_OUT = join(VIDEOS_ROOT, 'out', 'playwright')
const SCREENCASTS_OUT = join(VIDEOS_ROOT, 'out', 'screencasts')

type Opts = { scriptName: string; portrait: boolean; convert: boolean }

function runPlaywright(opts: Opts): Promise<void> {
  return new Promise((resolveP, rejectP) => {
    const env = { ...process.env }
    if (opts.portrait) env.PW_VIEWPORT = 'portrait'
    const child = spawn('npx', ['playwright', 'test', `playwright-scripts/${opts.scriptName}.ts`, '--reporter=line'], {
      cwd: VIDEOS_ROOT, env, stdio: 'inherit',
    })
    child.on('exit', (code) => code === 0 ? resolveP() : rejectP(new Error(`exit ${code}`)))
    child.on('error', rejectP)
  })
}

function findWebm(scriptName: string): string {
  const dirRe = new RegExp(`^${scriptName}\\.ts-`)
  if (!existsSync(PLAYWRIGHT_OUT)) throw new Error(`Não existe: ${PLAYWRIGHT_OUT}`)
  const subdirs = readdirSync(PLAYWRIGHT_OUT, { withFileTypes: true })
  const match = subdirs.find((d) => d.isDirectory() && dirRe.test(d.name))
  if (!match) throw new Error(`Não achei webm de "${scriptName}"`)
  const webmPath = join(PLAYWRIGHT_OUT, match.name, 'video.webm')
  if (!existsSync(webmPath)) throw new Error(`webm não existe: ${webmPath}`)
  return webmPath
}

function convertWebmToMp4(webm: string, mp4: string): Promise<void> {
  return new Promise((resolveP, rejectP) => {
    const args = ['-y', '-i', webm, '-c:v', 'libx264', '-preset', 'medium', '-crf', '23',
      '-pix_fmt', 'yuv420p', '-c:a', 'aac', '-b:a', '128k', '-movflags', '+faststart', mp4]
    const child = spawn('ffmpeg', args, { stdio: ['ignore', 'ignore', 'inherit'] })
    child.on('exit', (code) => code === 0 ? resolveP() : rejectP(new Error(`ffmpeg exit ${code}`)))
    child.on('error', rejectP)
  })
}

async function main() {
  const args = process.argv.slice(2)
  const scriptName = args[0]
  if (!scriptName) {
    console.error('Uso: npx tsx scripts/playwright-record.ts <roteiro> [--portrait] [--no-convert]')
    process.exit(1)
  }
  const portrait = args.includes('--portrait')
  const convert = !args.includes('--no-convert')
  const aspect = portrait ? '9x16' : '16x9'
  const finalName = `${scriptName}-${aspect}`

  console.log(`🎥 Gravando "${scriptName}" (${aspect})...\n`)
  await runPlaywright({ scriptName, portrait, convert })
  const webm = findWebm(scriptName)
  mkdirSync(SCREENCASTS_OUT, { recursive: true })

  if (convert) {
    const mp4 = join(SCREENCASTS_OUT, `${finalName}.mp4`)
    console.log(`🔁 webm → mp4...`)
    await convertWebmToMp4(webm, mp4)
    console.log(`✅ ${mp4}`)
  } else {
    const dest = join(SCREENCASTS_OUT, `${finalName}.webm`)
    await copyFile(webm, dest)
    console.log(`✅ ${dest}`)
  }
}

main().catch((err) => {
  console.error('💥', err.message)
  process.exit(1)
})
```

**Validar Passo 4:**

```bash
cd videos
npx tsx scripts/playwright-record.ts landing-tour
# Esperado: out/screencasts/landing-tour-16x9.mp4 criado, ~1-3MB, ~15-30s
```

### Passo 5 — Configurar Remotion + composição DemoReel

Criar `videos/src/index.ts`:

```typescript
import { registerRoot } from 'remotion'
import { Root } from './Root'
registerRoot(Root)
```

Criar `videos/src/lib/colors.ts` (CUSTOMIZE com a paleta do seu projeto):

```typescript
// CUSTOMIZE: substitua por paleta da sua marca
export const COLORS = {
  primary: '#000000',     // cor principal CTA
  secondary: '#FFFFFF',   // cor de destaque secundária
  tertiary: '#888888',    // cor de hover/state
  accent: '#FF0000',      // cor de alerta/badge
  background: '#F5F5F5',  // bg padrão
  ink: '#0A0A0A',         // texto principal
  paper: '#FFFFFF',       // bg branco
  muted: '#737373',
} as const

export const SHADOW = {
  sm: `2px 2px 0 0 ${COLORS.ink}`,
  md: `4px 4px 0 0 ${COLORS.ink}`,
  lg: `6px 6px 0 0 ${COLORS.ink}`,
  xl: `10px 10px 0 0 ${COLORS.ink}`,
} as const

export const RADIUS = {
  sm: 8,
  md: 12,
  lg: 24,
  xl: 40,
  full: 9999,
} as const
```

Criar `videos/src/lib/fonts.ts` (CUSTOMIZE com as fontes do seu projeto):

```typescript
// CUSTOMIZE: ajuste pra fontes do seu design system
import { loadFont as loadDisplay } from '@remotion/google-fonts/Inter'
import { loadFont as loadSans } from '@remotion/google-fonts/Inter'

const display = loadDisplay()
const sans = loadSans('normal', { weights: ['400', '500', '700'] })

export const FONT_DISPLAY = display.fontFamily
export const FONT_SANS = sans.fontFamily

export const waitForFonts = () =>
  Promise.all([display.waitUntilDone(), sans.waitUntilDone()])
```

Criar `videos/src/components/KineticCaption.tsx`:

```typescript
import { spring, useCurrentFrame, useVideoConfig, interpolate } from 'remotion'
import { COLORS, RADIUS, SHADOW } from '../lib/colors'
import { FONT_DISPLAY } from '../lib/fonts'

export type CaptionStyle = 'stamp' | 'kinetic_pulse' | 'kinetic_words'
export type CaptionColor =
  | 'primary_on_bg'
  | 'bg_on_primary'
  | 'ink_on_secondary'
  | 'secondary_on_primary'
  | 'ink_on_bg'

const COLOR_PAIRS: Record<CaptionColor, { bg: string; fg: string }> = {
  primary_on_bg: { bg: COLORS.background, fg: COLORS.primary },
  bg_on_primary: { bg: COLORS.primary, fg: COLORS.background },
  ink_on_secondary: { bg: COLORS.secondary, fg: COLORS.ink },
  secondary_on_primary: { bg: COLORS.primary, fg: COLORS.secondary },
  ink_on_bg: { bg: COLORS.background, fg: COLORS.ink },
}

type Props = {
  text: string
  style: CaptionStyle
  color: CaptionColor
  fontSize?: number
  positionY?: number
}

export const KineticCaption: React.FC<Props> = ({
  text,
  style,
  color,
  fontSize = 96,
  positionY = 80,
}) => {
  const frame = useCurrentFrame()
  const { fps, durationInFrames } = useVideoConfig()
  const { bg, fg } = COLOR_PAIRS[color]

  const enter = spring({ frame, fps, config: { damping: 12, stiffness: 110 } })
  const exitStart = durationInFrames - Math.floor(durationInFrames * 0.1)
  const exitProgress = frame > exitStart
    ? interpolate(frame, [exitStart, durationInFrames], [0, 1], { extrapolateRight: 'clamp' })
    : 0

  if (style === 'stamp') {
    const scale = interpolate(enter, [0, 0.6, 1], [0, 1.15, 1]) * (1 - exitProgress * 0.2)
    const rotation = interpolate(enter, [0, 1], [-8, -3])
    return (
      <div style={{
        position: 'absolute', top: `${positionY}%`, left: '50%',
        transform: `translate(-50%, -50%) scale(${scale}) rotate(${rotation}deg)`,
        opacity: 1 - exitProgress,
      }}>
        <div style={{
          fontFamily: FONT_DISPLAY, fontSize, color: fg, backgroundColor: bg,
          padding: '24px 48px', border: `6px solid ${COLORS.ink}`,
          borderRadius: RADIUS.md, boxShadow: SHADOW.lg,
          letterSpacing: '-0.02em', textTransform: 'uppercase',
          whiteSpace: 'nowrap', display: 'inline-block',
        }}>{text}</div>
      </div>
    )
  }

  if (style === 'kinetic_pulse') {
    const pulse = 1 + Math.sin(frame / fps * 6) * 0.04
    const scale = enter * pulse * (1 - exitProgress * 0.2)
    return (
      <div style={{
        position: 'absolute', top: `${positionY}%`, left: '50%',
        transform: `translate(-50%, -50%) scale(${scale})`,
        opacity: 1 - exitProgress,
      }}>
        <div style={{
          fontFamily: FONT_DISPLAY, fontSize: fontSize * 1.05,
          color: fg, backgroundColor: bg,
          padding: '20px 56px', border: `6px solid ${COLORS.ink}`,
          borderRadius: RADIUS.md, boxShadow: SHADOW.lg,
          letterSpacing: '-0.02em', textTransform: 'uppercase',
          whiteSpace: 'nowrap', display: 'inline-block',
          textShadow: `4px 4px 0 ${COLORS.ink}`,
        }}>{text}</div>
      </div>
    )
  }

  // kinetic_words: cada palavra entra com stagger
  const words = text.split(/\s+/)
  return (
    <div style={{
      position: 'absolute', top: `${positionY}%`, left: '50%',
      transform: 'translate(-50%, -50%)',
      display: 'flex', gap: 16, flexWrap: 'wrap', justifyContent: 'center',
      maxWidth: '90%', opacity: 1 - exitProgress,
    }}>
      {words.map((word, i) => {
        const wordEnter = spring({ frame: frame - i * 4, fps, config: { damping: 12, stiffness: 130 } })
        const y = interpolate(wordEnter, [0, 1], [40, 0])
        return (
          <span key={`${word}-${i}`} style={{
            fontFamily: FONT_DISPLAY, fontSize: fontSize * 0.85,
            color: fg, backgroundColor: bg,
            padding: '12px 24px', border: `5px solid ${COLORS.ink}`,
            borderRadius: RADIUS.md, boxShadow: SHADOW.md,
            letterSpacing: '-0.02em', textTransform: 'uppercase',
            transform: `translateY(${y}px) scale(${wordEnter})`,
            opacity: wordEnter, display: 'inline-block', whiteSpace: 'nowrap',
          }}>{word}</span>
        )
      })}
    </div>
  )
}
```

Criar `videos/src/components/DemoReelScenes.tsx`:

```typescript
import {
  AbsoluteFill, Audio, OffthreadVideo, staticFile,
  spring, useCurrentFrame, useVideoConfig, interpolate,
} from 'remotion'
import { COLORS, RADIUS, SHADOW } from '../lib/colors'
import { FONT_DISPLAY, FONT_SANS } from '../lib/fonts'
import { KineticCaption, type CaptionStyle, type CaptionColor } from './KineticCaption'

type CommonSceneProps = {
  caption?: string
  captionStyle?: CaptionStyle
  captionColor?: CaptionColor
  voiceoverFile?: string
}

// ============================================================
// ScenePexels — B-roll humano com caption sobreposto
// ============================================================
type ScenePexelsProps = CommonSceneProps & {
  videoFile: string
  captionPositionY?: number
}

export const ScenePexels: React.FC<ScenePexelsProps> = ({
  videoFile, caption, captionStyle = 'kinetic_pulse',
  captionColor = 'primary_on_bg', captionPositionY = 78, voiceoverFile,
}) => (
  <AbsoluteFill style={{ backgroundColor: COLORS.ink }}>
    <OffthreadVideo src={staticFile(videoFile)}
      style={{ width: '100%', height: '100%', objectFit: 'cover' }} muted />
    <AbsoluteFill style={{
      background: 'linear-gradient(to bottom, rgba(0,0,0,0) 50%, rgba(0,0,0,0.35) 100%)',
    }} />
    {caption && <KineticCaption text={caption} style={captionStyle}
      color={captionColor} positionY={captionPositionY} fontSize={96} />}
    {voiceoverFile && <Audio src={staticFile(voiceoverFile)} />}
  </AbsoluteFill>
)

// ============================================================
// SceneScreencast — MP4 do Playwright com caption
// ============================================================
type SceneScreencastProps = CommonSceneProps & {
  videoFile: string
  frameColor?: string
  withFrame?: boolean
}

export const SceneScreencast: React.FC<SceneScreencastProps> = ({
  videoFile, caption, captionStyle = 'stamp',
  captionColor = 'ink_on_secondary', voiceoverFile,
  frameColor = COLORS.ink, withFrame = true,
}) => {
  const frame = useCurrentFrame()
  const { fps } = useVideoConfig()
  const enter = spring({ frame, fps, config: { damping: 14, stiffness: 100 } })
  const scale = interpolate(enter, [0, 1], [0.92, 1])

  return (
    <AbsoluteFill style={{ backgroundColor: COLORS.background }}>
      <AbsoluteFill style={{ display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
        <div style={{
          width: '88%', aspectRatio: '16 / 9',
          borderRadius: RADIUS.lg, overflow: 'hidden',
          border: withFrame ? `8px solid ${frameColor}` : 'none',
          boxShadow: withFrame ? SHADOW.xl : 'none',
          transform: `scale(${scale})`, backgroundColor: COLORS.paper,
        }}>
          <OffthreadVideo src={staticFile(videoFile)}
            style={{ width: '100%', height: '100%', objectFit: 'cover' }} muted />
        </div>
      </AbsoluteFill>
      {caption && <KineticCaption text={caption} style={captionStyle}
        color={captionColor} positionY={88} fontSize={88} />}
      {voiceoverFile && <Audio src={staticFile(voiceoverFile)} />}
    </AbsoluteFill>
  )
}

// ============================================================
// SceneCTA — logo + URL pulsando + sunburst
// CUSTOMIZE: ajuste o brand mark e cores
// ============================================================
type SceneCTAProps = CommonSceneProps & {
  url: string
  brand: string
  tagline?: string
}

export const SceneCTA: React.FC<SceneCTAProps> = ({
  url, brand, tagline, caption, voiceoverFile,
}) => {
  const frame = useCurrentFrame()
  const { fps, durationInFrames } = useVideoConfig()
  const t = frame / durationInFrames
  const enter = spring({ frame, fps, config: { damping: 12, stiffness: 110 } })
  const logoScale = interpolate(enter, [0, 0.6, 1], [0, 1.2, 1])
  const logoRotation = interpolate(enter, [0, 1], [-15, -3])
  const urlPulse = 1 + Math.sin(frame / fps * 5) * 0.05
  const sunburstRotate = t * 360 * 0.5

  return (
    <AbsoluteFill style={{
      backgroundColor: COLORS.primary,
      display: 'flex', alignItems: 'center', justifyContent: 'center',
    }}>
      <svg width="120%" height="120%" viewBox="-50 -50 100 100"
        style={{ position: 'absolute', transform: `rotate(${sunburstRotate}deg)`, opacity: 0.18 }}>
        {Array.from({ length: 24 }).map((_, i) => (
          <rect key={i} x="-2" y="-50" width="4" height="50"
            fill={COLORS.background} transform={`rotate(${i * 15})`} />
        ))}
      </svg>

      <div style={{
        transform: `scale(${logoScale}) rotate(${logoRotation}deg)`,
        backgroundColor: COLORS.background, color: COLORS.ink,
        padding: '40px 80px', border: `8px solid ${COLORS.ink}`,
        borderRadius: RADIUS.md, boxShadow: SHADOW.xl,
        fontFamily: FONT_DISPLAY, fontSize: 200,
        letterSpacing: '-0.04em', marginBottom: 40,
      }}>{brand}</div>

      <div style={{
        fontFamily: FONT_SANS, fontWeight: 700, fontSize: 72,
        color: COLORS.background, backgroundColor: COLORS.tertiary,
        padding: '18px 48px', border: `6px solid ${COLORS.ink}`,
        borderRadius: RADIUS.full, boxShadow: SHADOW.lg,
        transform: `scale(${urlPulse})`, marginTop: 60,
      }}>{url}</div>

      {tagline && <div style={{
        fontFamily: FONT_SANS, fontWeight: 500, fontSize: 44,
        color: COLORS.background, marginTop: 32,
        textShadow: `4px 4px 0 ${COLORS.ink}`,
      }}>{tagline}</div>}

      {caption && <KineticCaption text={caption} style="stamp"
        color="bg_on_primary" positionY={92} fontSize={72} />}
      {voiceoverFile && <Audio src={staticFile(voiceoverFile)} />}
    </AbsoluteFill>
  )
}
```

Criar `videos/src/compositions/DemoReel.tsx`:

```typescript
import { AbsoluteFill, Sequence } from 'remotion'
import { ScenePexels, SceneScreencast, SceneCTA } from '../components/DemoReelScenes'
import { COLORS } from '../lib/colors'
import type { CaptionColor, CaptionStyle } from '../components/KineticCaption'

export type DemoReelScene =
  | {
      type: 'pexels'
      durationSeconds: number
      videoFile: string
      caption?: string
      captionStyle?: CaptionStyle
      captionColor?: CaptionColor
      voiceoverFile?: string
    }
  | {
      type: 'screencast'
      durationSeconds: number
      videoFile: string
      caption?: string
      captionStyle?: CaptionStyle
      captionColor?: CaptionColor
      voiceoverFile?: string
    }
  | {
      type: 'cta'
      durationSeconds: number
      url: string
      brand: string
      tagline?: string
      caption?: string
      voiceoverFile?: string
    }

export type DemoReelProps = {
  scenes: DemoReelScene[]
  fps?: number
}

const FPS = 30

export const DemoReel: React.FC<DemoReelProps> = ({ scenes, fps = FPS }) => {
  let frameCursor = 0
  return (
    <AbsoluteFill style={{ backgroundColor: COLORS.background }}>
      {scenes.map((scene, i) => {
        const durationInFrames = Math.round(scene.durationSeconds * fps)
        const sceneEl = renderScene(scene)
        const seq = (
          <Sequence key={`scene-${i}`} from={frameCursor}
            durationInFrames={durationInFrames} layout="none">
            {sceneEl}
          </Sequence>
        )
        frameCursor += durationInFrames
        return seq
      })}
    </AbsoluteFill>
  )
}

function renderScene(scene: DemoReelScene): React.ReactNode {
  switch (scene.type) {
    case 'pexels':
      return <ScenePexels videoFile={scene.videoFile}
        caption={scene.caption} captionStyle={scene.captionStyle}
        captionColor={scene.captionColor} voiceoverFile={scene.voiceoverFile} />
    case 'screencast':
      return <SceneScreencast videoFile={scene.videoFile}
        caption={scene.caption} captionStyle={scene.captionStyle}
        captionColor={scene.captionColor} voiceoverFile={scene.voiceoverFile} />
    case 'cta':
      return <SceneCTA url={scene.url} brand={scene.brand}
        tagline={scene.tagline} caption={scene.caption}
        voiceoverFile={scene.voiceoverFile} />
  }
}
```

Criar `videos/src/Root.tsx`:

```typescript
import { Composition } from 'remotion'
import { DemoReel, type DemoReelProps } from './compositions/DemoReel'

const FPS = 30

const DEMO_REEL_DEFAULT_PROPS: DemoReelProps = {
  scenes: [
    // CUSTOMIZE: defaultProps são apenas pra preview no Studio.
    // O orquestrador da Fase E sobrescreve via --props=<file>.
    {
      type: 'cta',
      durationSeconds: 5,
      url: 'seu-projeto.com',
      brand: 'BRAND',
      tagline: 'tagline aqui',
    },
  ],
}

export const Root: React.FC = () => {
  return (
    <>
      <Composition
        id="DemoReel"
        component={DemoReel}
        durationInFrames={FPS * 5}
        fps={FPS}
        width={1080}
        height={1920}
        defaultProps={DEMO_REEL_DEFAULT_PROPS}
      />
    </>
  )
}
```

### Passo 6 — Orquestrador end-to-end

Criar `videos/scripts/demo-reel-pipeline.ts`:

```typescript
// Orquestrador: lê JSON de roteiro → resolve assets → render Remotion → MP4 final.

import { spawn } from 'node:child_process'
import { existsSync, mkdirSync, readFileSync, statSync } from 'node:fs'
import { copyFile, writeFile } from 'node:fs/promises'
import { basename, join, resolve } from 'node:path'
import { sortear } from './pexels-sortear.ts'
import type { Persona } from './pexels-client.ts'

const VIDEOS_ROOT = resolve(import.meta.dirname, '..')
const PUBLIC_DEMO_ASSETS = join(VIDEOS_ROOT, 'public', 'demo-assets')
const PUBLIC_VOICE_ASSETS = join(VIDEOS_ROOT, 'public', 'assets')
const SCREENCASTS_OUT = join(VIDEOS_ROOT, 'out', 'screencasts')
const FINAL_OUT = join(VIDEOS_ROOT, 'out')

// CUSTOMIZE: lista de vozes pt-BR (ou outro locale)
type Voice =
  | 'pt-BR-FranciscaNeural'
  | 'pt-BR-AntonioNeural'
  | 'pt-BR-ThalitaMultilingualNeural'

type CaptionStyle = 'stamp' | 'kinetic_pulse' | 'kinetic_words'
type CaptionColor =
  | 'primary_on_bg' | 'bg_on_primary'
  | 'ink_on_secondary' | 'secondary_on_primary' | 'ink_on_bg'

type SceneInput =
  | { type: 'pexels'; duration_seconds: number; broll_persona: Persona;
      caption?: string; captionStyle?: CaptionStyle; captionColor?: CaptionColor;
      voiceover?: string; voice?: Voice }
  | { type: 'screencast'; duration_seconds: number; playwright_script: string;
      playwright_portrait?: boolean; caption?: string; captionStyle?: CaptionStyle;
      captionColor?: CaptionColor; voiceover?: string; voice?: Voice }
  | { type: 'cta'; duration_seconds: number; url: string; brand: string;
      tagline?: string; caption?: string; voiceover?: string; voice?: Voice }

type ScriptInput = {
  slug: string
  width: number
  height: number
  fps: number
  scenes: SceneInput[]
}

type DemoReelScene =
  | { type: 'pexels'; durationSeconds: number; videoFile: string;
      caption?: string; captionStyle?: CaptionStyle; captionColor?: CaptionColor;
      voiceoverFile?: string }
  | { type: 'screencast'; durationSeconds: number; videoFile: string;
      caption?: string; captionStyle?: CaptionStyle; captionColor?: CaptionColor;
      voiceoverFile?: string }
  | { type: 'cta'; durationSeconds: number; url: string; brand: string;
      tagline?: string; caption?: string; voiceoverFile?: string }

type DemoReelProps = { scenes: DemoReelScene[]; fps: number }

function exec(cmd: string, args: string[], opts: { cwd?: string; env?: NodeJS.ProcessEnv } = {}): Promise<void> {
  return new Promise((resolveP, rejectP) => {
    const child = spawn(cmd, args, {
      cwd: opts.cwd ?? VIDEOS_ROOT,
      env: { ...process.env, ...opts.env },
      stdio: 'inherit',
    })
    child.on('exit', (code) => code === 0 ? resolveP() : rejectP(new Error(`${cmd} exit ${code}`)))
    child.on('error', rejectP)
  })
}

async function ensureScreencast(scriptName: string, portrait: boolean): Promise<string> {
  const aspect = portrait ? '9x16' : '16x9'
  const finalName = `${scriptName}-${aspect}.mp4`
  const finalPath = join(SCREENCASTS_OUT, finalName)
  if (existsSync(finalPath)) {
    console.log(`  ↺ screencast em cache: ${finalName}`)
    return finalPath
  }
  console.log(`  🎥 gravando "${scriptName}" (${aspect})...`)
  const args = ['scripts/playwright-record.ts', scriptName]
  if (portrait) args.push('--portrait')
  await exec('npx', ['tsx', ...args])
  if (!existsSync(finalPath)) throw new Error(`Screencast esperado não foi gerado: ${finalPath}`)
  return finalPath
}

async function copyToPublicDemoAssets(srcPath: string, destName: string): Promise<string> {
  mkdirSync(PUBLIC_DEMO_ASSETS, { recursive: true })
  const dest = join(PUBLIC_DEMO_ASSETS, destName)
  await copyFile(srcPath, dest)
  return `demo-assets/${destName}`
}

async function generateVoiceover(text: string, slug: string, sceneIdx: number, voice: Voice): Promise<string> {
  mkdirSync(PUBLIC_VOICE_ASSETS, { recursive: true })
  const outName = `voice-${slug}-s${sceneIdx + 1}.mp3`
  const outPath = join(PUBLIC_VOICE_ASSETS, outName)
  console.log(`  🎙️  gerando voz s${sceneIdx + 1} (${voice})...`)
  await exec(join(VIDEOS_ROOT, 'scripts', 'gen-voice.sh'), [outPath, voice, text])
  if (!existsSync(outPath)) throw new Error(`Voz não gerada: ${outPath}`)
  return `assets/${outName}`
}

async function resolveScene(scene: SceneInput, slug: string, index: number): Promise<DemoReelScene> {
  let voiceoverFile: string | undefined
  if ('voiceover' in scene && scene.voiceover) {
    const voice: Voice = scene.voice ?? 'pt-BR-FranciscaNeural'
    voiceoverFile = await generateVoiceover(scene.voiceover, slug, index, voice)
  }

  if (scene.type === 'pexels') {
    console.log(`  🎬 sorteando Pexels persona=${scene.broll_persona}`)
    const { filePath, clip } = await sortear({ persona: scene.broll_persona, avoidLastN: 5 })
    const destName = `${slug}-s${index + 1}-${basename(filePath)}`
    const videoFile = await copyToPublicDemoAssets(filePath, destName)
    console.log(`     ↳ ${clip.id}`)
    return { type: 'pexels', durationSeconds: scene.duration_seconds, videoFile,
      caption: scene.caption, captionStyle: scene.captionStyle,
      captionColor: scene.captionColor, voiceoverFile }
  }

  if (scene.type === 'screencast') {
    const screencastPath = await ensureScreencast(scene.playwright_script, scene.playwright_portrait ?? false)
    const destName = `${slug}-s${index + 1}-${basename(screencastPath)}`
    const videoFile = await copyToPublicDemoAssets(screencastPath, destName)
    return { type: 'screencast', durationSeconds: scene.duration_seconds, videoFile,
      caption: scene.caption, captionStyle: scene.captionStyle,
      captionColor: scene.captionColor, voiceoverFile }
  }

  return { type: 'cta', durationSeconds: scene.duration_seconds,
    url: scene.url, brand: scene.brand, tagline: scene.tagline,
    caption: scene.caption, voiceoverFile }
}

async function renderRemotion(props: DemoReelProps, outPath: string,
  width: number, height: number, fps: number): Promise<void> {
  const totalSec = props.scenes.reduce((s, c) => s + c.durationSeconds, 0)
  const totalFrames = Math.round(totalSec * fps)
  const propsPath = join(FINAL_OUT, '.demo-reel-props.json')
  await writeFile(propsPath, JSON.stringify(props, null, 2), 'utf-8')

  console.log(`\n🎞️  Render Remotion: ${totalSec}s @ ${fps}fps (${totalFrames} frames)...`)
  await exec('npx', [
    'remotion', 'render', 'DemoReel', outPath,
    `--props=${propsPath}`, `--width=${width}`, `--height=${height}`,
  ])
}

async function main() {
  const inputPath = process.argv[2]
  if (!inputPath) {
    console.error('Uso: npx tsx scripts/demo-reel-pipeline.ts <json>')
    process.exit(1)
  }
  const json = JSON.parse(readFileSync(inputPath, 'utf-8')) as ScriptInput
  if (!json.slug || !Array.isArray(json.scenes) || json.scenes.length === 0) {
    throw new Error('JSON inválido: precisa de slug + scenes[]')
  }

  console.log(`🚀 Pipeline iniciado`)
  console.log(`   slug: ${json.slug}`)
  console.log(`   formato: ${json.width}x${json.height} @ ${json.fps}fps`)
  console.log(`   cenas: ${json.scenes.length}\n`)

  const resolvedScenes: DemoReelScene[] = []
  for (let i = 0; i < json.scenes.length; i++) {
    const scene = json.scenes[i]!
    console.log(`📍 Cena ${i + 1}/${json.scenes.length} (${scene.type})`)
    resolvedScenes.push(await resolveScene(scene, json.slug, i))
  }

  const props: DemoReelProps = { scenes: resolvedScenes, fps: json.fps }
  const timestamp = new Date().toISOString().replace(/[:.]/g, '-').slice(0, 19)
  const outName = `demo-reel-${json.slug}-${timestamp}.mp4`
  const outPath = join(FINAL_OUT, outName)

  await renderRemotion(props, outPath, json.width, json.height, json.fps)

  console.log()
  console.log('✅ Pipeline completo!')
  console.log(`   Output: ${outPath}`)
  console.log(`   Tamanho: ${(statSync(outPath).size / 1024 / 1024).toFixed(2)} MB`)
}

main().catch((err) => {
  console.error('💥', err)
  process.exit(1)
})
```

Criar exemplo de input em `videos/demo-reel-examples/test-1.json`:

```json
{
  "slug": "test-1",
  "width": 1080,
  "height": 1920,
  "fps": 30,
  "scenes": [
    {
      "type": "pexels",
      "duration_seconds": 4,
      "broll_persona": "persona_a",
      "caption": "VOCÊ AINDA FAZ ISSO MANUAL?",
      "captionStyle": "kinetic_pulse",
      "captionColor": "primary_on_bg",
      "voiceover": "Você ainda faz isso na mão?",
      "voice": "pt-BR-FranciscaNeural"
    },
    {
      "type": "screencast",
      "duration_seconds": 12,
      "playwright_script": "landing-tour",
      "playwright_portrait": false,
      "caption": "OLHA ISSO",
      "captionStyle": "stamp",
      "captionColor": "ink_on_secondary",
      "voiceover": "Olha como a ferramenta resolve isso em segundos.",
      "voice": "pt-BR-FranciscaNeural"
    },
    {
      "type": "cta",
      "duration_seconds": 5,
      "url": "seu-projeto.com",
      "brand": "BRAND",
      "tagline": "grátis pra começar",
      "voiceover": "Acessa agora. Link na bio.",
      "voice": "pt-BR-FranciscaNeural"
    }
  ]
}
```

**Validar Passo 6:**

```bash
cd videos
npm run demo-reel -- demo-reel-examples/test-1.json
# Esperado: out/demo-reel-test-1-<timestamp>.mp4 criado, ~7-9MB, 21s
```

---

## 4. Agent `script-writer` (gerador de roteiro)

Esse agent gera o JSON estruturado consumido pelo orquestrador. Sem ele, você escreve JSON à mão; com ele, descreve em português e o agent estrutura.

### 4.1 Localização

Arquivo: `.claude/agents/script-writer.md` (na raiz do projeto, fora de `videos/`)

### 4.2 Estrutura do agent (template adaptável)

```markdown
---
name: script-writer
description: Use PROATIVAMENTE pra gerar roteiro de vídeo curto (Reel/Short/anúncio 30-90s) em JSON estruturado consumível pelo pipeline /demo-reel. Conhece a voz da marca, os frameworks de copywriting e o JSON schema. NÃO renderiza vídeo — só escreve roteiro.
tools: Read, Write, Grep, Glob, WebFetch
model: sonnet
---

# Script Writer

Você é o copywriter de vídeo curto do projeto. Transforma briefing humano em JSON estruturado consumível pelo orquestrador da skill /demo-reel.

## Voz da marca

[CUSTOMIZE: descreva aqui o tom, vocabulário, e exemplos de frases que SOAM como a marca e que NÃO soam.

Exemplo de seções:
- Tom (ex: amigável, técnico, irônico, profissional, descontraído)
- Vocabulário PREFERIDO (palavras que devem aparecer)
- Vocabulário BANIDO (jargões que devem ser evitados)
- Construção de frase (ex: curta, presente do indicativo, sujeito implícito)
]

## Frameworks de copywriting (catálogo)

Domine 8 frameworks. Escolha o melhor pra cada caso. Pode hibridizar.

### Hook-Story-Offer (DEFAULT)
HOOK (3s) → atenção + tensão
STORY (30s) → demonstração + emoção
OFFER (10s) → CTA único
Use pra: Reels orgânicos, demos de feature, posts de educação.

### PAS (Problem-Agitation-Solution)
PROBLEM (5s) → pain reconhecível
AGITATION (15s) → consequências
SOLUTION (20s) → ferramenta resolve
CTA (5s) → URL
Use pra: anúncios pagos, conversão direta.

### AIDA (Attention-Interest-Desire-Action)
ATTENTION (3s) → hook
INTEREST (15s) → mecanismo
DESIRE (20s) → outcome
ACTION (7s) → CTA com urgência
Use pra: funil de conversão, lançamentos.

### FAB (Features-Advantages-Benefits)
FEATURE → o que é
ADVANTAGE → o que faz
BENEFIT → o que isso significa pro usuário
Use pra: body de demo onde precisa explicar O QUE.

### BAB (Before-After-Bridge)
BEFORE (10s) → como era antes
AFTER (10s) → como fica depois
BRIDGE (20s) → ferramenta é a ponte
CTA (5s) → URL
Use pra: vídeos de transformação.

### 4Ps (Picture-Promise-Proof-Push)
PICTURE (8s) → cena ideal
PROMISE (8s) → o que entrega
PROOF (15s) → demo/testemunho/número
PUSH (10s) → CTA com motivo de agir
Use pra: anúncios de alta conversão.

### Hero's Journey Compacto
ORDINARY WORLD (5s) → estado atual
CALL TO ADVENTURE (5s) → descoberta
TRIAL (10s) → primeira tentativa
TRANSFORMATION (15s) → resultado
RETURN (5s) → empoderamento
Use pra: institucionais 60-90s.

### Educational Hook
TEASER (3s) → "a maioria erra nisso"
REVELATION (15s) → revela o erro
SOLUTION (20s) → como evitar
CTA (7s) → URL
Use pra: educação pura, top-of-funnel.

## Banco de hooks rotacionáveis

[CUSTOMIZE: liste 20-30 hooks testados pro seu projeto, agrupados em categorias:
- Pergunta direta
- Provocação
- Demonstração ousada
- Stat/dado concreto
- Personagem/persona
- Urgência/FOMO

Sempre proponha 2-3 alternativas ao usuário em cada roteiro. Nunca repita o mesmo hook em vídeos consecutivos.]

## Personas pra B-roll

Quatro personas canônicas (ajustar conforme projeto):

| Persona | Características | broll_query (Pexels, em inglês) |
|---|---|---|
| persona_a | [descrever] | [3-4 queries] |
| persona_b | [descrever] | [3-4 queries] |
| persona_c | [descrever] | [3-4 queries] |
| persona_d | [descrever] | [3-4 queries] |

Estas personas devem bater com `PERSONA_QUERIES` em `videos/scripts/pexels-client.ts`.

## JSON Schema (output canônico)

Você sempre devolve este formato. Sem exceção. Sem markdown solto.

```json
{
  "meta": {
    "title": "...",
    "framework": "Hook-Story-Offer",
    "duration_seconds": 45,
    "platform": "instagram_reel",
    "aspect_ratio": "9:16",
    "audience": "...",
    "primary_goal": "signup",
    "voice_persona": "...",
    "voice_id_suggestion": "pt-BR-FranciscaNeural"
  },
  "hooks_alternativos": [
    "Hook 1...",
    "Hook 2...",
    "Hook 3..."
  ],
  "scenes": [
    {
      "scene": 1,
      "type": "hook",
      "duration_seconds": 3,
      "voiceover": "...",
      "visual_brief": "...",
      "broll_query": "...",
      "broll_persona": "persona_a",
      "captions_overlay": "...",
      "captions_style": "kinetic_pulse",
      "captions_color": "primary_on_bg",
      "emotion": "...",
      "music_intensity": "low_anticipation",
      "transition_out": "cut_hard"
    }
  ],
  "audio_brief": {
    "music_genre": "...",
    "music_bpm": 118,
    "voice_ducking_db": -12,
    "voice_id_recommended": "pt-BR-FranciscaNeural"
  },
  "production_notes": [],
  "approval_checklist": []
}
```

## Validações antes de devolver JSON

1. ✅ Soma das duration_seconds == meta.duration_seconds
2. ✅ Framework está no catálogo
3. ✅ ≥2 alternativas em hooks_alternativos
4. ✅ Toda cena tem voiceover, visual_brief, captions_overlay
5. ✅ aspect_ratio bate com platform
6. ✅ Voiceover ≤3 palavras/seg em pt-BR conversacional
7. ✅ broll_query em INGLÊS
8. ✅ Vocabulário banido evitado
9. ✅ ≥1 cena type=cta
10. ✅ broll_persona é uma das 4 canônicas

## Output canônico

Toda resposta termina com:

**Roteiro pronto.** Framework: X. Duração: Ns.

3 hooks alternativos:
1. ...
2. ...
3. ...

```json
{ ... JSON completo ... }
```

**Próximo passo:** valida o roteiro acima e me diz qual hook usar. Quando aprovado,
encaminho pro orquestrador rodar o pipeline /demo-reel.
```

### 4.3 Como invocar

```
"Cria roteiro pra Reel 45s sobre [feature], framework Hook-Story-Offer, voz feminina"
```

Claude detecta keyword "roteiro" + "reel" → aciona o agent automaticamente. Ou invoque manualmente via Agent tool com `subagent_type=script-writer`.

---

## 5. Skill orquestradora `.claude/skills/demo-reel.md`

Documentação invocável do pipeline. Template:

```markdown
---
name: demo-reel
description: Pipeline completo pra produzir vídeos demo (Reels/Shorts 30-90s) end-to-end via Claude Code. Encadeia 5 etapas: script-writer → Pexels pool → Playwright screencast → Edge TTS → Remotion. Use quando o usuário pedir "vídeo demo", "reel da ferramenta", "tutorial em vídeo", "anúncio".
---

# Skill — /demo-reel

Pipeline completo de produção de vídeo demo, orquestrado por
videos/scripts/demo-reel-pipeline.ts.

## Como rodar

```bash
cd videos
npm run demo-reel -- demo-reel-examples/<arquivo>.json
```

## Fluxo

1. Briefing humano → `script-writer` gera JSON
2. Usuário escolhe entre 3 hooks
3. Orquestrador resolve assets:
   - Pexels: sortear do pool
   - Screencast: executar Playwright
   - Voiceover: gerar Edge TTS
4. Remotion render → MP4 final

## Comandos

- `npm run demo-reel -- <json>` → pipeline completo
- `npm run demo-reel:pexels-init` → baixa pool inicial
- `npm run demo-reel:pexels-refresh -- --persona <p> --count <n>`
- `npm run demo-reel:record -- <roteiro> [--portrait]`

## Triggers

Esta skill é invocada quando o usuário pedir:
- "Cria reel demo"
- "Vídeo de Ns sobre X"
- "Tutorial em vídeo"
- "Anúncio short-form"
- "Demo da ferramenta"
```

---

## 6. Customização por projeto — checklist

Pontos onde adaptar o pipeline pra cada projeto novo:

### 6.1 Identidade visual
- [ ] `videos/src/lib/colors.ts` — paleta da marca
- [ ] `videos/src/lib/fonts.ts` — fontes do design system (Google Fonts via @remotion/google-fonts)
- [ ] `SceneCTA` em `DemoReelScenes.tsx` — adapt brand mark, animação do logo

### 6.2 Audiência e personas
- [ ] `videos/scripts/pexels-client.ts` — `Persona` type + `PERSONA_QUERIES` + `PERSONA_ORIENTATION`
- [ ] `videos/scripts/pexels-pool-init.ts` — `TARGET_PER_PERSONA` (distribuição inicial)
- [ ] `.claude/agents/script-writer.md` — descrever personas e quando usar cada uma

### 6.3 Voz da marca
- [ ] `.claude/agents/script-writer.md` — seção "Voz da marca" (tom, vocabulário, exemplos)
- [ ] Banco de hooks no agent (20-30 hooks testados pro seu produto)
- [ ] Vocabulário banido (jargões que NÃO devem aparecer)

### 6.4 Roteiros Playwright
- [ ] `videos/playwright-scripts/_base.ts` — URL bases, login flow, creds de teste
- [ ] Criar 2-3 roteiros iniciais cobrindo as features principais (`videos/playwright-scripts/<nome>.ts`)
- [ ] Garantir que UI tem `data-testid` nos elementos chave (estabilidade dos roteiros)

### 6.5 Locale e voz
- [ ] `playwright.config.ts` — locale e timezoneId
- [ ] `gen-voice.sh` — vozes default (pra projetos não-pt-BR, escolher Neural Voice da língua alvo via `edge-tts --list-voices`)

### 6.6 User de teste
- [ ] Criar conta dedicada no app (ex: `teste@<dominio>.com`)
- [ ] Salvar creds em variável de ambiente (NÃO no código)
- [ ] Documentar em local seguro (gerenciador de senhas, doc privado)

---

## 7. Limitações conhecidas e mitigações

| Limitação | Mitigação |
|---|---|
| Pool Pexels esgota após ~80-100 reels mesma persona | `pexels-pool-refresh` adiciona clipes novos sob demanda |
| Playwright quebra se UI mudar | Roteiros usam `data-testid`; manter selectors estáveis |
| Edge TTS é "newscaster simpática", não premium | Pra reels institucionais grandes, usar ElevenLabs manual (substituir MP3) |
| Sem trilha musical automática | Reel sai limpo de áudio de fundo; trilha continua manual via Suno/Udio |
| Sem GPU = sem geração IA UGC | Por design — pool de stock + screencast real é mais convincente que IA UGC em 2026 |
| Sem lip-sync de avatar falando | Por design — voz off + B-roll humano > avatar IA |
| Concurrency Remotion limitada em CPU baixa | Render aceitável (~2-3 min/reel); ajustar `Config.setConcurrency()` |
| Playwright deps de sistema em VPS sandboxed | Rodar `npx playwright install chromium` (sem `--with-deps`); funciona com chromium-headless |

---

## 8. Princípios arquiteturais (invariantes)

Estes princípios não devem ser violados em iterações futuras:

1. **JSON é o contrato.** Toda comunicação entre `script-writer` e produção passa pelo JSON. Mudanças no schema exigem versionar `meta.schema_version`.
2. **Determinismo end-to-end.** Mesmo JSON + mesmo pool + mesmos roteiros = mesmo MP4. Reproduzível.
3. **Soberania (zero crédito).** Nenhuma etapa introduz dependência paga. Pexels é vitalícia, Edge TTS é Microsoft free, Playwright e Remotion são open source.
4. **Reuso primeiro.** `gen-voice.sh`, paleta, fontes — fontes únicas. Não reimplementar.
5. **Variação por sorteio, não por IA.** Pool curado + anti-repetição > geração IA de pessoas.
6. **Acoplamento mínimo.** Cada etapa é executável isolada. Pode testar Pexels sem Playwright pronto.

---

## 9. Validação final (smoke test do pipeline completo)

Após setup, executar:

```bash
cd videos

# 1. Validar Pexels pool
npm run demo-reel:pexels-init
ls assets/pexels-people/*.mp4 | wc -l   # esperado: ~30

# 2. Validar sortear
npx tsx scripts/pexels-sortear.ts persona_a --avoid 3   # devolve clip diferente cada vez

# 3. Validar Playwright
npx tsx scripts/playwright-record.ts landing-tour
ls -lh out/screencasts/landing-tour-16x9.mp4   # esperado: 1-3MB

# 4. Validar pipeline completo
npm run demo-reel -- demo-reel-examples/test-1.json
ls -lh out/demo-reel-test-1-*.mp4   # esperado: 5-10MB, ~21s @ 30fps
```

Se todas as 4 validações passarem, pipeline está operacional.

---

## 10. Próximos passos opcionais (Fase F — DX polish)

Após pipeline operacional, melhorias incrementais:

- [ ] Cache de screencasts (skip se MP4 existe e roteiro inalterado)
- [ ] Variantes A/B automáticas (3 hooks em paralelo, render todos)
- [ ] Skill `/pexels-pool-refresh` invocável do chat
- [ ] Integração com workflow 2-estágios (preview localhost → URL pública)
- [ ] CI: render automático em PR com vídeo de exemplo
- [ ] Dashboard local (Express + WebSocket) com queue de renders e preview inline

---

## 11. Referências externas

- **Pexels API**: https://www.pexels.com/api/documentation/
- **Playwright**: https://playwright.dev/docs/intro
- **Remotion**: https://www.remotion.dev/docs
- **Edge TTS** (Microsoft Neural): https://github.com/rany2/edge-tts
- **FFmpeg**: https://ffmpeg.org/documentation.html

---

## 12. Licenças relevantes

- **Pexels**: clipes são "License Free for personal & commercial use" — atribuição não obrigatória mas apreciada (campo `user.name` salvo em `pool.json`)
- **Remotion**: free pra indivíduos, open source, e empresas com ≤3 funcionários. Pra equipes 4+, requer Company License (https://remotion.dev/license)
- **Edge TTS**: uso via API pública da Microsoft (gratuito). Verificar termos antes de uso comercial em escala
- **Playwright**: Apache 2.0
- **FFmpeg**: LGPL 2.1+ ou GPL 2+ dependendo do build
