# dimitri-sites

As skills de front-end, UI/UX e Figma que eu (Dimitri) mais uso no Claude Code para fazer sites, landing pages e mockups. Escolhi pelo uso real: contei quantas vezes cada uma foi chamada nas minhas sessões e juntei as que usei nos últimos dias.

São 31 skills. Cada pasta em `skills/` é uma skill pronta: é só copiar.

## Como instalar

Copie as pastas de `skills/` para a pasta de skills do Claude Code (`~/.claude/skills`). Depois reabra o Claude Code.

**Windows (PowerShell)**

```powershell
git clone https://github.com/DimitriABRAA/dimitri-sites.git
Copy-Item -Recurse -Force .\dimitri-sites\skills\* "$HOME\.claude\skills\"
```

**Mac / Linux**

```bash
git clone https://github.com/DimitriABRAA/dimitri-sites.git
mkdir -p ~/.claude/skills && cp -R dimitri-sites/skills/* ~/.claude/skills/
```

Quer só algumas? Copie só as pastas que interessam.

O Claude chama a skill sozinho quando o pedido combina com a descrição dela. Para forçar, digite `/nome-da-skill` (ex.: `/ui-ux-pro-max`).

## O que tem aqui

A coluna "Usos" é quantas vezes eu chamei a skill. ★ = usada nos últimos dias.

### Ponto de partida

| Skill | Usos | Para que serve |
|---|---|---|
| `ui-ux-orchestrator` | 32 | Lê o pedido e decide qual parte do UI/UX Pro Max usar (estilo, paleta, fonte, stack). É por onde eu começo. |
| `ui-ux-pro-max` | 30 ★ | A base de dados: 50+ estilos, 161 paletas, 57 pares de fonte, regras de UX, com script de busca em Python. |
| `site-dimitri` | 13 ★ | Versão aberta do meu método: processo em etapas, estrutura de página, stack e checklist. |

### Gosto e acabamento visual

| Skill | Usos | Para que serve |
|---|---|---|
| `high-end-visual-design` | 26 ★ | Interface com cara de agência cara: fonte premium, ritmo de espaço, profundidade suave. |
| `frontend-design` | 20 ★ | Design intencional, longe do visual genérico de IA. |
| `design-taste-frontend` | 8 ★ | Regras rígidas de cor, tipografia e layout responsivo. |
| `ui-taste` | 6 ★ | Checklist anti "UI slop" para web e iOS. |
| `impeccable` | 6 ★ | Criar, revisar, auditar e polir interfaces, com comandos de crítica. |
| `ui-styling` | 6 | shadcn/ui + Tailwind, com fontes inclusas. |
| `web-typography` | 5 | Escolher e combinar fontes para web. |

### Sites e landing pages

| Skill | Usos | Para que serve |
|---|---|---|
| `build-awwwards-quality-sites` | ★ | Direção de arte e código para sites com movimento, nível Awwwards. |
| `site-architecture` | 9 | Mapa do site, navegação, URLs e links internos. |
| `interactive-portfolio` | 6 | Portfólio que consegue cliente. |
| `landing-page` | 4 | Criar ou revisar LP focada em conversão. |
| `frontend-slides` | ★ | Apresentações em HTML com animação (ou convertendo PowerPoint). |

### Componentes prontos (21st.dev)

| Skill | Usos | Para que serve |
|---|---|---|
| `21st-ui` | 19 ★ | Busca, instala e gera componentes do 21st.dev. |
| `magic-ui-generator` | 6 ★ | Gera variações de componente com o Magic do 21st.dev. |
| `21st-cli-use` | 5 ★ | Uso da CLI do 21st. |

### 3D, mockups e motion

| Skill | Usos | Para que serve |
|---|---|---|
| `3d-web-experience` | ★ | Three.js, React Three Fiber, Spline no site. |
| `mockup-device-3d` | 9 ★ | iPhone e MacBook em 3D com o HTML real dentro da tela. |
| `huashu-motion` | 4 | Vídeos de lançamento e motion graphics feitos em código. |

### Figma

| Skill | Usos | Para que serve |
|---|---|---|
| `figma-use` | 12 ★ | Obrigatória antes de qualquer `use_figma`: regras da Plugin API. |
| `figma-shaders` | 10 ★ | Shaders no Figma (`create_shader`). |
| `figma-use-figjam` | 9 | `use_figma` dentro do FigJam. |
| `figma-implement-design` | 9 | Figma → código com fidelidade 1:1. |
| `figma-create-new-file` | 6 ★ | Criar arquivo novo de Design, FigJam ou Slides. |
| `figma-generate-design` | ★ | Página ou tela de código → design no Figma. |

### Peças visuais

| Skill | Usos | Para que serve |
|---|---|---|
| `canvas-design` | 30 ★ | Arte visual em PNG/PDF a partir de uma filosofia de design. Vem com fontes. |
| `banner-design` | 13 ★ | Banners para redes, anúncios, hero de site e impressão. |
| `ui-ux-designer` | 4 | Wireframes e design system. |
| `ux-audit` | 4 | Auditoria pelas heurísticas de Nielsen. |

## O que precisa estar ligado

- **Skills de Figma**: o servidor MCP oficial do Figma conectado no Claude Code (plugin do Figma).
- **21st-ui / magic-ui-generator**: o MCP ou a CLI do 21st.dev (a skill explica como).
- **ui-ux-pro-max / impeccable**: Python 3 para os scripts de busca.

## Créditos

Quase todas são de terceiros, e cada pasta mantém a licença original (`LICENSE`, `LICENSE.txt`, `NOTICE`) quando ela existe. As de Figma vêm do plugin oficial do Figma e seguem os Figma Developer Terms (veja o `LICENSE.txt` de cada uma), `21st-ui` do 21st.dev (ISC), `frontend-design` e `canvas-design` da Anthropic, `ui-ux-pro-max` e `ui-styling` da comunidade, `impeccable` e `ui-taste` dos seus autores. `site-dimitri` (versão aberta) e `ui-ux-orchestrator` são minhas.
