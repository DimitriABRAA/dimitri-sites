<div align="center">

# dimitri-sites

**Skills de design e front-end para o Claude Code**

Sites · Landing pages · E-commerce · Web apps · Dashboards · Design systems · Figma · 3D

![Skills](https://img.shields.io/badge/skills-31-111111?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-pronto-D97757?style=flat-square)
![Figma](https://img.shields.io/badge/Figma-MCP-A259FF?style=flat-square)

</div>

---

As skills que eu mais uso para desenhar e programar interfaces, do primeiro rascunho ao código no ar. A seleção saiu do uso real: contei quantas vezes cada uma foi chamada nas minhas sessões e juntei as que entraram no meu dia a dia mais recentemente.

Cada pasta em [`skills/`](skills) é uma skill completa. Instale todas ou só as que fizerem sentido para você.

## Sumário

- [Instalação](#instalação)
- [Por onde começar](#por-onde-começar)
- [Catálogo](#catálogo)
- [Requisitos](#requisitos)
- [Créditos](#créditos)

## Instalação

Copie as pastas de `skills/` para `~/.claude/skills` e reabra o Claude Code.

**Windows (PowerShell)**

```powershell
git clone https://github.com/DimitriABRAA/dimitri-sites.git
Copy-Item -Recurse -Force .\dimitri-sites\skills\* "$HOME\.claude\skills\"
```

**macOS / Linux**

```bash
git clone https://github.com/DimitriABRAA/dimitri-sites.git
mkdir -p ~/.claude/skills && cp -R dimitri-sites/skills/* ~/.claude/skills/
```

O Claude escolhe a skill sozinho quando o pedido combina com a descrição dela. Para chamar uma específica, digite `/nome-da-skill`, por exemplo `/ui-ux-pro-max`.

## Por onde começar

| Vou fazer… | Comece com | Depois use |
|---|---|---|
| Um site ou landing page | `site-dimitri` | `high-end-visual-design`, `build-awwwards-quality-sites` |
| Uma loja ou catálogo | `site-dimitri` | `ui-ux-pro-max`, `21st-ui` |
| Um web app | `ui-ux-orchestrator` | `impeccable`, `ui-styling`, `21st-ui` |
| Um dashboard ou painel | `ui-ux-orchestrator` | `ui-ux-pro-max`, `design-taste-frontend` |
| Um design system | `ui-ux-designer` | `ui-styling`, `web-typography`, `figma-use` |
| Algo no Figma | `figma-use` | `figma-generate-design`, `figma-implement-design` |
| Revisar algo pronto | `impeccable` | `ux-audit`, `ui-taste` |

## Catálogo

Os números mostram quantas vezes eu chamei cada skill. **★** marca as que usei nos últimos dias.

### 1. Estratégia e sistema

A base de decisão: estilo, paleta, tipografia, estrutura e processo.

| Skill | Usos | O que faz |
|---|:---:|---|
| [`ui-ux-orchestrator`](skills/ui-ux-orchestrator) | 32 | Lê o pedido e escolhe o que usar do UI/UX Pro Max (estilo, paleta, fonte, stack). |
| [`ui-ux-pro-max`](skills/ui-ux-pro-max) | 30 ★ | Base com 50+ estilos, 161 paletas, 57 pares de fonte e regras de UX, com busca em Python. |
| [`site-dimitri`](skills/site-dimitri) | 13 ★ | Meu método do briefing à entrega, com estrutura para site, loja, app, dashboard e design system. |
| [`ui-ux-designer`](skills/ui-ux-designer) | 4 | Wireframes, fluxos e design systems. |
| [`site-architecture`](skills/site-architecture) | 9 | Hierarquia de páginas, navegação, URLs e links internos. |

### 2. Direção visual

Para a interface sair com gosto, longe do visual genérico.

| Skill | Usos | O que faz |
|---|:---:|---|
| [`high-end-visual-design`](skills/high-end-visual-design) | 26 ★ | Acabamento de agência: fonte premium, ritmo de espaço, profundidade suave. |
| [`frontend-design`](skills/frontend-design) | 20 ★ | Direção estética intencional, sem cara de template. |
| [`design-taste-frontend`](skills/design-taste-frontend) | 8 ★ | Regras firmes de cor, tipografia e layout responsivo. |
| [`ui-taste`](skills/ui-taste) | 6 ★ | Anti "UI slop" para web e iOS. |
| [`web-typography`](skills/web-typography) | 5 | Escolha, combinação e escala de fontes para web. |

### 3. Construção

Do componente à página inteira, em qualquer tipo de projeto.

| Skill | Usos | O que faz |
|---|:---:|---|
| [`ui-styling`](skills/ui-styling) | 6 | shadcn/ui + Tailwind com acessibilidade, base para apps e painéis. |
| [`21st-ui`](skills/21st-ui) | 19 ★ | Busca, instala e gera componentes do 21st.dev. |
| [`magic-ui-generator`](skills/magic-ui-generator) | 6 ★ | Gera e compara variações de componente com o Magic do 21st.dev. |
| [`21st-cli-use`](skills/21st-cli-use) | 5 ★ | Uso da CLI do 21st para puxar código. |
| [`build-awwwards-quality-sites`](skills/build-awwwards-quality-sites) | ★ | Sites com direção de arte e movimento, nível premiado. |
| [`landing-page`](skills/landing-page) | 4 | LP focada em conversão: headline, oferta, prova, CTA. |
| [`interactive-portfolio`](skills/interactive-portfolio) | 6 | Portfólios que trazem cliente ou emprego. |
| [`frontend-slides`](skills/frontend-slides) | ★ | Apresentações em HTML com animação, ou conversão de PowerPoint. |

### 4. Figma

Ler, criar e sincronizar design com o MCP oficial do Figma.

| Skill | Usos | O que faz |
|---|:---:|---|
| [`figma-use`](skills/figma-use) | 12 ★ | Obrigatória antes de qualquer `use_figma`: regras da Plugin API. |
| [`figma-generate-design`](skills/figma-generate-design) | ★ | Leva páginas e telas do código para o Figma. |
| [`figma-implement-design`](skills/figma-implement-design) | 9 | Do Figma para código com fidelidade 1:1. |
| [`figma-create-new-file`](skills/figma-create-new-file) | 6 ★ | Cria arquivos novos de Design, FigJam ou Slides. |
| [`figma-use-figjam`](skills/figma-use-figjam) | 9 | Fluxos, diagramas e quadros no FigJam. |
| [`figma-shaders`](skills/figma-shaders) | 10 ★ | Shaders e efeitos no Figma. |

### 5. 3D, mockups e movimento

| Skill | Usos | O que faz |
|---|:---:|---|
| [`3d-web-experience`](skills/3d-web-experience) | ★ | Three.js, React Three Fiber e Spline na web. |
| [`mockup-device-3d`](skills/mockup-device-3d) | 9 ★ | iPhone e MacBook em 3D com o HTML real na tela. |
| [`huashu-motion`](skills/huashu-motion) | 4 | Motion graphics e vídeos de lançamento feitos em código. |

### 6. Peças visuais

| Skill | Usos | O que faz |
|---|:---:|---|
| [`canvas-design`](skills/canvas-design) | 30 ★ | Arte em PNG ou PDF a partir de uma filosofia de design, com fontes inclusas. |
| [`banner-design`](skills/banner-design) | 13 ★ | Banners para redes, anúncios, hero de site e impressão. |

### 7. Revisão e qualidade

| Skill | Usos | O que faz |
|---|:---:|---|
| [`impeccable`](skills/impeccable) | 6 ★ | Cria, critica, audita e dá polimento final em interfaces. |
| [`ux-audit`](skills/ux-audit) | 4 | Auditoria pelas heurísticas de Nielsen e boas práticas mobile. |

## Requisitos

| Para usar | Precisa de |
|---|---|
| Skills de Figma | MCP oficial do Figma conectado no Claude Code |
| `21st-ui`, `magic-ui-generator`, `21st-cli-use` | MCP ou CLI do 21st.dev (a própria skill explica) |
| `ui-ux-pro-max`, `impeccable` | Python 3 para os scripts de busca |
| `3d-web-experience`, `mockup-device-3d` | Só o navegador |

## Créditos

A maior parte destas skills é de terceiros, e cada pasta mantém a licença original (`LICENSE`, `LICENSE.txt` ou `NOTICE`).

- **Figma:** skills do plugin oficial, sob os Figma Developer Terms (ver `LICENSE.txt` em cada pasta).
- **21st.dev:** `21st-ui` (ISC).
- **Anthropic:** `frontend-design`, `canvas-design` (Apache 2.0).
- **Comunidade:** `ui-ux-pro-max`, `ui-styling`, `impeccable`, `ui-taste` e as demais, com os créditos dos autores em cada pasta.
- **Minhas:** `site-dimitri` e `ui-ux-orchestrator`.
