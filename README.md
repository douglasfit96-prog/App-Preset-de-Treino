# 💜 Preset Treino

App mobile-first de gerenciamento de treinos com tema dark premium e glow roxo.

## Stack

- **React 18** + **Vite 5**
- **TailwindCSS 3** — design tokens customizados, tema dark
- **Framer Motion 11** — animações e transições
- **React Router 6** — roteamento com layouts
- **Lucide React** — ícones

## Arquitetura

```
src/
├── animations/
│   └── variants.js        # Framer Motion variants centralizados
├── components/
│   ├── layout/
│   │   ├── AppLayout.jsx  # Layout raiz (bg, noise, animações de página)
│   │   └── BottomNav.jsx  # Navegação inferior mobile
│   ├── ui/
│   │   └── index.jsx      # Button, Badge, Input, ProgressBar, EmptyState...
│   └── workout/
│       ├── PresetCard.jsx  # Card de preset (normal + compact)
│       └── StatsCard.jsx   # Card de estatística
├── context/
│   └── WorkoutContext.jsx  # Global state via useReducer
├── data/
│   └── workouts.js         # Presets, exercícios, histórico, stats mock
├── hooks/
│   ├── useWorkoutTimer.js
│   ├── useLocalStorage.js
│   ├── useDebounce.js
│   ├── useScrollDirection.js
│   └── useMediaQuery.js
├── pages/
│   ├── HomePage.jsx        # Dashboard + metas semanais
│   ├── PresetsPage.jsx     # Lista com busca e filtro por categoria
│   ├── PresetDetailPage.jsx# Detalhe do preset
│   ├── ActiveWorkoutPage.jsx# Treino em andamento (timer, sets)
│   ├── StatsPage.jsx       # Gráficos e estatísticas
│   └── ProfilePage.jsx     # Perfil e configurações
├── routes/
│   └── index.jsx           # createBrowserRouter
└── services/
    └── workoutService.js   # Helpers de formatação e cálculo
```

## Setup

```bash
npm install
npm run dev
```

## Tema

### Cores base
| Token | Hex |
|-------|-----|
| `bg-base` | `#080810` |
| `bg-surface` | `#0f0f1a` |
| `bg-card` | `#141428` |
| `purple-glow` | `#a855f7` |

### Glow system
- `shadow-glow-sm` — `0 0 10px 2px rgba(168,85,247,0.3)`
- `shadow-glow` — `0 0 20px 4px rgba(168,85,247,0.4)`
- `shadow-glow-lg` — `0 0 40px 8px rgba(168,85,247,0.5)`

### Fontes
- **Display**: Syne (headings, UI labels)
- **Body**: DM Sans (texto corrido)
- **Mono**: JetBrains Mono (timer, métricas)

## Funcionalidades

- ✅ Dashboard com metas semanais e streak
- ✅ Lista de presets com busca e filtro por categoria
- ✅ Detalhe completo do preset
- ✅ Treino ativo com timer e marcação de séries
- ✅ Estatísticas com gráfico de barras semanal
- ✅ Perfil do atleta
- ✅ Favoritar presets
- ✅ Context global com useReducer
- ✅ Animações com Framer Motion
- ✅ Layout mobile-first com safe areas
- ✅ Tema dark premium com glow roxo
