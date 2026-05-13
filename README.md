# WC 2026 Simulator 🏆

Simulador de convocação para a Copa do Mundo FIFA 2026. Monte sua seleção dos sonhos, defina a escalação tática e compartilhe com a comunidade.

## Stack

- **Next.js 15** (App Router, SSR, Metadata API)
- **TypeScript** — strict mode
- **Tailwind CSS** + tema dark/blur estilo Copa 2026
- **shadcn/ui** components (adaptados)
- **Prisma** + SQLite (ou PostgreSQL em prod)
- **NextAuth v5** com Google OAuth
- **dnd-kit** para drag & drop no campo tático
- **Framer Motion** para animações
- **html-to-image** para exportar o card da escalação
- **Zustand** para estado global da convocação
- **Atomic Design** (atoms → molecules → organisms)

## Arquitetura

```
src/
├── app/
│   ├── page.tsx               # Home com hero + features
│   ├── convocacao/
│   │   ├── page.tsx           # Seleção de país + jogadores
│   │   └── [id]/page.tsx      # Página pública da convocação (OpenGraph)
│   ├── tatica/page.tsx        # Campo tático drag & drop
│   ├── comunidade/page.tsx    # Feed + upvotes
│   ├── login/page.tsx         # Login com Google
│   └── api/
│       ├── auth/[...nextauth]/route.ts
│       ├── convocacoes/route.ts
│       ├── upvote/route.ts
│       ├── popularity/route.ts
│       └── compare/route.ts
├── components/
│   ├── ui/            # Atoms (Button, Badge, Card, Dialog, Tabs, ...)
│   ├── molecules/     # PlayerCard, SquadCounter, CountryCard, PlayerInfoDialog
│   └── organisms/     # Navbar, PlayerList, TacticalField, CountrySelector
├── data/
│   ├── players.ts     # ~100+ jogadores (BR, AR, PT, FR)
│   ├── countries.ts   # 70+ países
│   └── formations.ts  # 10 formações táticas
├── lib/
│   ├── auth.ts        # NextAuth config
│   ├── db.ts          # Prisma client
│   ├── store.ts       # Zustand squad store
│   └── utils.ts       # cn, getRatingColor, etc.
└── types/index.ts
```

## Setup

```bash
# 1. Instalar dependências
npm install

# 2. Configurar variáveis de ambiente
cp .env.local.example .env.local
# Edite AUTH_GOOGLE_ID e AUTH_GOOGLE_SECRET

# 3. Criar banco de dados
npx prisma db push

# 4. Rodar em dev
npm run dev
```

## Variáveis de Ambiente

```env
DATABASE_URL="file:./dev.db"
AUTH_SECRET="gere-um-secret-seguro"
AUTH_GOOGLE_ID="seu-google-client-id"
AUTH_GOOGLE_SECRET="seu-google-client-secret"
NEXTAUTH_URL="http://localhost:3000"
```

## Funcionalidades

### ✅ Implementadas
- [x] Seleção de país (70+ nações, filtro por confederação)
- [x] Lista de jogadores por posição com busca
- [x] Limite de 26 convocados com contador visual animado
- [x] Banco de jogadores com dados reais (Brasil, Argentina, Portugal, França)
- [x] Card de jogador com rating FIFA, clube, liga, pé dominante, altura
- [x] Dialog de informações detalhadas com estatísticas
- [x] Campo tático drag & drop com 10 formações
- [x] Exportar escalação como imagem (html-to-image)
- [x] Autenticação Google (NextAuth v5)
- [x] Salvar convocação (API + Prisma)
- [x] Página pública `/convocacao/[id]` com meta tags OpenGraph dinâmicas
- [x] Comunidade com upvotes + filtro por país
- [x] Modo Comentarista (campo de texto na escalação)
- [x] Popularidade de jogadores (API `/api/popularity`)
- [x] Comparador de jogadores (API `/api/compare`)
- [x] Persistência local com Zustand persist

### 🚧 Para expandir
- [ ] Heatmap global em tempo real
- [ ] Mais países com banco de jogadores
- [ ] Compartilhamento direto para redes sociais
- [ ] Notificações de upvotes

## Design

- **Tema:** Dark glass com blur (inspirado no Match Hub da imagem de referência)
- **Cores WC 2026:** Azul `#003DA5`, vermelho `#E8003D`, ouro `#C5A028`
- **Tipografia:** Inter (corpo) + Bebas Neue (display/números)
- **Cards:** Glassmorphism com `backdrop-blur` e bordas `rgba(255,255,255,0.08)`
# aaaaa
