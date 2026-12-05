---
name: ui-ux-orchestrator
description: "Orquestrador contextual do UI/UX Pro Max. Detecta automaticamente o domínio de design/UI/UX do pedido e ativa os recursos corretos: 84 UI styles, 161 paletas de cor, 73 font pairings, 1923 Google Fonts, 99 UX guidelines, 25 chart types, 161 product types, e 16 tech stacks. Roteamento inteligente sem precisar de comandos manuais."
---

# UI/UX Orchestrator — Ativação Contextual Automática

Skill global que detecta o contexto de design/UI/UX do pedido do usuário e ativa automaticamente os recursos corretos do **UI/UX Pro Max v2.5.0**.

## Quando Ativar

Esta skill DEVE ser invocada automaticamente sempre que o pedido do usuário envolver:

- Criação, design ou implementação de interfaces (web, mobile, desktop)
- Escolha de cores, tipografia, estilos visuais
- Landing pages, dashboards, SaaS, e-commerce, portfolios
- Componentes UI (botões, modais, cards, tabelas, formulários, gráficos)
- Review de UX, acessibilidade, performance visual
- Design systems, dark mode, responsividade
- Qualquer decisão visual ou de experiência do usuário

## Recursos Disponíveis

| Recurso | Quantidade | Arquivo |
|---------|-----------|---------|
| UI Styles | 84 estilos completos | `styles.csv` |
| Color Palettes | 161 paletas por indústria/produto | `colors.csv` |
| Font Pairings | 73 combinações heading/body | `typography.csv` |
| Google Fonts | 1923 fontes individuais | `google-fonts.csv` |
| UX Guidelines | 99 regras categorizadas | `ux-guidelines.csv` |
| Chart Types | 25 tipos de gráfico com recomendações | `charts.csv` |
| Product Types | 161 tipos de produto com reasoning | `products.csv` |
| UI Reasoning | Regras de raciocínio para seleção | `ui-reasoning.csv` |
| React Performance | Otimizações React/Next.js | `react-performance.csv` |
| App Interface | Guidelines iOS/Android/RN | `app-interface.csv` |
| Landing Patterns | Estruturas de landing page | `landing.csv` |
| Tech Stacks | 16 stacks com best practices | `stacks/*.csv` |

### Stacks Disponíveis

Angular, Astro, Flutter, HTML/Tailwind, Jetpack Compose, Laravel, Next.js, Nuxt UI, Nuxt.js, React Native, React, shadcn/ui, Svelte, SwiftUI, Three.js, Vue.

## Roteamento Contextual

### Mapa de Detecção → Ação

| Contexto Detectado | Domínio(s) a Buscar | Comando |
|---|---|---|
| Projeto novo (landing, dashboard, SaaS, app) | `--design-system` | Design system completo com reasoning |
| Escolher estilo visual | `style` | Busca em 84 estilos |
| Escolher paleta de cores | `color` | Busca em 161 paletas por indústria |
| Escolher tipografia / fontes | `typography` ou `google-fonts` | 73 pairings ou 1923 fonts individuais |
| Componente UI específico | `style` + `ux` | Estilo + guidelines aplicáveis |
| Gráfico / dashboard de dados | `chart` | 25 tipos com lib recommendations |
| Review de UX / acessibilidade | `ux` | 99 guidelines categorizadas |
| Performance React/Next | `react` | Otimizações específicas |
| App mobile (iOS/Android/RN) | `web` (app-interface) | Guidelines plataforma |
| Landing page / CTA | `landing` | Estruturas e patterns |
| Dark mode | `style` (filtro dark) | Estilos com dark mode |
| Animação / motion | `ux` (filtro animation) | Guidelines de animação |
| Formulários | `ux` (filtro forms) | Best practices de forms |
| Navegação | `ux` (filtro navigation) | Patterns de nav |

## Como Executar

### 1. Design System Completo (para projetos novos)

```bash
python "~/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keywords>" --design-system [-p "Nome do Projeto"]
```

### 2. Busca por Domínio Específico

```bash
python "~/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keywords>" --domain <domínio> [-n <max_resultados>]
```

Domínios: `style`, `color`, `typography`, `google-fonts`, `chart`, `ux`, `product`, `landing`, `react`, `web`, `prompt`

### 3. Stack-Specific Guidelines

```bash
python "~/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keywords>" --stack <stack>
```

Stacks: `react`, `nextjs`, `vue`, `svelte`, `flutter`, `swiftui`, `react-native`, `shadcn`, `angular`, `astro`, `html-tailwind`, `jetpack-compose`, `laravel`, `nuxtjs`, `nuxt-ui`, `threejs`

### 4. Persistir Design System

```bash
python "~/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keywords>" --design-system --persist -p "Nome" [--page "pagina"]
```

## Workflow Padrão

1. **Analisar** o pedido → identificar tipo de produto, indústria, estilo desejado, stack
2. **Gerar design system** se é projeto novo ou decisão abrangente
3. **Buscar domínios específicos** para complementar detalhes
4. **Aplicar stack guidelines** para a implementação
5. **Validar** contra as 99 UX guidelines (prioridade 1-3: acessibilidade, touch, performance)

## Regras de Qualidade

- Sempre use o script de busca real — nunca invente estilos/paletas de memória
- Para projetos novos, SEMPRE comece com `--design-system`
- Combine múltiplos domínios quando o pedido cruza áreas (ex: landing + color + typography)
- Valide contra guidelines de acessibilidade WCAG antes de entregar
- Respeite a stack do projeto — use guidelines específicas da tecnologia
- Priorize: Acessibilidade > Touch/Interaction > Performance > Style > Typography > Animation
