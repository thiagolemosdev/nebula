# Nebula · Design System

Sistema de design do **Nebula** — app de Pomodoro + hábitos + comunidade. Cada pomo planta uma estrela, cada dia constrói sua galáxia.

Esta pasta contém os fundamentos visuais, tokens e componentes prontos para uso no desenvolvimento do app (Android primeiro, depois iOS/web).

---

## Index

| Arquivo | Conteúdo |
|---|---|
| `README.md` | Este arquivo: filosofia, fundamentos, tons |
| `colors_and_type.css` | Todos os design tokens em CSS vars + classes utilitárias |
| `preview/` | Cards visuais (renderizados na aba Design System) |
| `SKILL.md` | Manifest para uso como skill no Claude Code |
| `Nebula - Protótipo Fase 1.html` | Protótipo navegável com Timer, Rotina, Galáxia, Amigos |
| `Nebula - Explorações Visuais.html` | Exploração das 6 variações de timer (escolhida: D Constelação) |
| `nebula-prototype.jsx` | UI Kit — telas principais (Timer, Routine, Galaxy, BottomNav) |
| `nebula-social.jsx` | UI Kit — telas sociais (Comunidade, JointStreak, Community) |
| `nebula-onboarding.jsx` | UI Kit — Onboarding, SettingsSheet, InviteSheet, overlays |
| `nebula-history.jsx` | UI Kit — Histórico/estatísticas |

---

## Conceito

**Nebula** é um Pomodoro feito para foco intencional, com 3 camadas:

1. **Solo** — Timer (constelação) + Rotina diária + Galáxia pessoal
2. **Accountability** — Ofensivas individuais e conjuntas (Duolingo-style: se um falha, ambos perdem)
3. **Comunidade** — Friends co-presence + ranking opt-in (Gumrats-style) + comunidades temáticas

A metáfora é cósmica e progressiva:
- 1 pomo → 1 estrela
- 10 estrelas → 1 constelação
- 30+ estrelas → aglomerado / nebulosa / galáxia madura

---

## CONTENT FUNDAMENTALS

### Tom de voz

- **Português brasileiro, segunda pessoa informal** (você). Sem gerúndio gratuito.
- **Quente, presente, encorajador** — sem ser bobo nem motivacional barato.
- **Honesto sobre custos**: dizemos "vai perder o pomo" quando vai, sem rodeio. Mas com cuidado.
- **Curto** — labels enxutos, microcopy de 1-2 linhas no máximo, headers de até 4 palavras quando possível.

**Exemplos** (do app):
- ✅ "Quem vem junto?" (não "Vamos convidar amigos para construir sua jornada")
- ✅ "Largue o celular" (durante detecção, modo médio)
- ✅ "A estrela apagou." (após pomo perdido — calmo, factual)
- ✅ "Pressão saudável, na sua medida." (subtítulo Comunidade)
- ✅ "Cada pomo planta uma estrela. Cada dia constrói sua galáxia."
- ❌ Evitar: "Parabéns! 🎉 Você conseguiu!" (exclamação + emoji = ruído)

### Casing

- **Microcopy em botões e chips**: lowercase com primeira inicial em maiúscula apenas se for nome próprio. Ex: `iniciar pomodoro`, `larguei, continuar foco`, `convidar`.
- **Labels de seção**: UPPERCASE com `letter-spacing: 2px` (ver `.neb-label`). Ex: `ROTINA DE HOJE`, `OFENSIVAS CONJUNTAS`.
- **Headings/títulos**: Sentence case. Ex: "Boa noite, Pedro", "Vocês juntos".

### Emoji

- **Permitido em conteúdo gerado pelo usuário** (posts em comunidade) — é parte de como pessoas se expressam
- **Evitado em UI estrutural** — preferir glifos unicode discretos (`◉`, `★`, `✦`, `▸`) e SVGs lineares
- **Usado parcimoniosamente em moments-of-delight** (ex: emojis de incentivo na ofensiva: 🌟 💪 🌌 ☕ ⚡)

### Números

- Sempre **tabular numerals** em timers e contadores (`.neb-tnum`). Nunca veja "1234" pulando porque '1' é estreito.
- Horas no formato 24h pt-BR: `07:00`, `23:30`.
- Pomos: `15:23` (mm:ss) ou `25 min`.

---

## VISUAL FOUNDATIONS

### Cores

**Brand palette**
- **Roxo** (`#7c3aed`) — cor primária. Identidade.
- **Magenta** (`#c026d3`) — bridge, accent forte.
- **Laranja** (`#fb923c`) — acento quente, recompensa.

**Espaço cósmico (dark)** — `#0a0514` → `#1f1240` em surfaces.
**Papel cósmico (light)** — `#f7f3ff` → `#ddd0ff`.

**Gradiente Nebula** (135deg, roxo → magenta → laranja) é a assinatura. Use em:
- CTAs primários
- Indicadores de progresso ativo
- Texto destacado (com clip-text)
- Auras / glows
- Links entre amigos na ofensiva

**Semantic**: success (`#22c55e`), warning (`#fbbf24`), danger (`#dc2626`), info (`#22d3ee`).

**Categorias** têm cores próprias (Estudo roxo, Foco magenta, Treino laranja, Leitura ciano, etc.) — sempre as mesmas. Usuário pode criar categorias customizadas com paleta de 8 cores curadas.

### Tipografia

- **Inter** (Google Fonts) — pesos 200/300/400/500/600/700/800.
- **Hierarquia clara**: thin (200) e light (300) para números e displays; medium (500) e semibold (600) para emfase utilitária; bold (700) reservado para uppercase labels.
- **Numbers em monospace tabular**: timers, contadores, % progresso. Use `.neb-tnum`.
- Letter-spacing **negativo** em headings grandes (-0.5 a -1px), **positivo** em labels uppercase (+1.5 a +2px).

### Espaçamento e ritmo

- Base **4px**: `--neb-space-1` (4) → `--neb-space-12` (48).
- Padding lateral padrão da app: **20-22px** (mobile).
- Gap entre cards em listas: **8-10px**.
- Cartões com gap interno: **14-16px**.

### Backgrounds

- **Dark mode é o padrão** — combina com a metáfora de espaço.
- **Backgrounds nunca são lisos**: sempre uma camada de radial gradient sutil (`--neb-grad-soft`) + camada de StarField (pontos brancos discretos com twinkle 3-4s).
- **Auras de NebulaGlow** em pontos focais (hero, recompensas, ofensivas) — gradiente radial com blur, opacity ~0.3.

### Cartões

- **Padrão**: `surface` + `border` 1px + `radius-lg` (14px) + sem sombra (sombras só pra elementos elevados como sheets/modais).
- **Destacado** (active/highlighted): gradient nebula soft + `border-strong` + sem sombra.
- **Risk**: gradient com tom vermelho (`rgba(220,38,38,0.18)`) + border vermelho.

### Sombras

- Cards: **sem sombra**, só border.
- Sheets/modais: `--neb-shadow-md` (`0 8px 24px rgba(0,0,0,0.2)`).
- CTAs gradientes: glow correspondente (`--neb-shadow-cta`).
- Avatares "em foco": ring colorido + glow externo (não box-shadow tradicional).

### Animações

- **Easing padrão**: `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out enérgico).
- **Durações curtas**: 80-250ms para state changes; 400ms para page-level.
- **Animações ambientes** (twinkle, pulse): 3s loops, opacity-only para não cansar.
- **Press state**: `transform: scale(0.97)` + `opacity: 0.85`, 120ms.
- **Hover**: opacity ou background sutilmente mais forte; nunca scale em hover (só em press).
- **Reveal de overlays/sheets**: slide-up + fade-in 250ms.

### Bordas e raios

- Bordas sempre **muito sutis** (`rgba(255,255,255,0.08)` no escuro; `rgba(124,58,237,0.14)` no claro). Nunca pretas duras.
- Raios: 10/14/18 para cards; 24 para sheets; pílula (100px) para botões e chips.
- Avatares e ícones-status sempre circulares.

### Transparência e blur

- **Overlays de modal**: `rgba(10,5,20,0.7)` + `backdropFilter: blur(8px)`.
- **Gradiente protetor** no rodapé das telas para nav não "encostar" no conteúdo.
- **Glow blocks** sempre com `filter: blur(10-20px)` para suavizar.

### Estados

- **Active/Hover desktop**: background `rgba(255,255,255,0.05)` (dark) — quase invisível.
- **Pressed mobile**: `scale(0.97)` + `opacity: 0.85`, 120ms.
- **Selected card**: gradient nebula soft + border-strong colorido.
- **Disabled**: opacity 0.4 + cursor:not-allowed.

### Iconografia — ver ICONOGRAPHY abaixo

---

## ICONOGRAPHY

### Estilo
- **SVG lineares** com `stroke-width: 1.8-2px`, `strokeLinecap: round`, `strokeLinejoin: round`.
- Tamanhos padrão: **14px, 16px, 18px** (nav e botões); **22-28px** (em destaque/headers).
- Sempre `currentColor` — herdam a cor do texto/contexto.
- **Sem ícones preenchidos** exceto em estados ativos selecionados (raro).

### Origem
Usamos um subset estilístico inspirado em **Feather Icons / Lucide** (mesma família de linha). Não há icon font; cada ícone é um SVG inline pequeno (~10-30 linhas).

Ícones já implementados no protótipo (inline, em `nebula-prototype.jsx` e `nebula-social.jsx`):
- `RoutineIcon` — calendário com marcadores
- `TimerIcon` — relógio com cabeça (alarm clock)
- `GalaxyIcon` — cluster de pontos preenchidos
- `SocialIcon` — duas figuras + uma terceira (users-plus)
- `PlayIcon`, `PauseIcon`, `StopIcon` — controles do timer
- Settings (engrenagem), History (chart line), Plus, Check, X

### Glifos unicode usados
- `★` `✦` `✧` `✶` — estrelas (Galáxia, recompensas, marcos)
- `◐` `◑` `●` `○` — discos de progresso simples
- `☀` `☾` — acordar / dormir (ritmo do dia)
- `▸` — divider inline
- `✓` `✗` — confirmações
- `—` `·` — separadores

### Logo

Por enquanto o logo é tipográfico:
- **"Nebula"** em Inter 200/300, kerning -1px, com clip-text aplicando `--neb-grad-text`.
- Mark visual concomitante: orbe radial (white → pink → purple → dark purple) com glow externo magenta. Ver preview/`50-brand-logo.html`.

---

## IMAGERY

- **Não usamos fotos de banner** na UI estrutural. A "imagem" do app é o **espaço cósmico simulado por código** (StarField + NebulaGlow + gradientes).
- **Avatares de pessoas**: usar imagens reais (User-Generated Content) com `objectFit: cover`. No protótipo usamos `i.pravatar.cc` como placeholder.
- **Recompensas e cenas**: composições geradas (estrelas em path, constelações conectadas, planetas em órbita). Nunca emoji 🌟.

---

## Próximas etapas do design system

O sistema atual cobre **Fase 1 + 2 + 3** do produto (Solo / Accountability / Social). Próximas evoluções recomendadas:

- **Fase 4** — Componentes de notificação (in-app toast, push template)
- **Fase 5** — Tela de Pausa entre pomos (visual de "respirar")
- **Fase 6** — Profile screen (própria + amigos) com stats grandes
- **Fase 7** — Composer de posts em comunidade
- **Fase 8** — Conquistas/badges (camada além das estrelas)

---

## Como abrir o protótipo

Abra `Nebula - Protótipo Fase 1.html` — protótipo navegável completo. Use o painel **Tweaks** (toggle na toolbar) para experimentar cores, intensidade da nebulosa, dark/light, etc.
# nebula
