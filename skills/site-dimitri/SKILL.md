---
name: site-dimitri
description: Método do Dimitri para projetos de interface do briefing à entrega — sites institucionais, landing pages, e-commerce, web apps, dashboards e painéis internos. Use ao começar, refazer ou revisar qualquer um desses: processo em etapas, estrutura por tipo de projeto, stack sugerida, estilo e checklist antes de entregar.
---

# Site Dimitri

Um roteiro para sair do briefing até a interface no ar, seja um site, uma loja, um app ou um painel. Não é template: cada projeto pede paleta, fonte e conceito próprios. O que se repete é o método e o acabamento.

## Processo (vale para todo tipo de projeto)

1. **Entender o uso.** Quem usa, para fazer o quê, em qual aparelho. Num site é o visitante decidindo se confia; num app ou painel é alguém que volta todo dia para uma tarefa.
2. **Material real.** Briefing, marca, fotos, textos e dados de verdade. Paleta e fonte saem da marca: amostrar, não inventar.
3. **Conceito em uma frase** e uma ideia visual principal que só faça sentido para aquele projeto.
4. **Tokens primeiro:** cores (com estados de sucesso, erro e aviso quando houver interface), no máximo 2 fontes, escala com `clamp()`, espaçamento, raio, uma curva de easing, largura máxima.
5. **Estrutura** conforme o tipo de projeto (abaixo).
6. **Código** limpo, componentes pequenos, comentários explicando o porquê.
7. **Verificação visual** em celular e desktop, com conteúdo real e os estados difíceis (vazio, carregando, erro, texto longo).
8. **Entrega** com domínio, SEO ou acesso configurado, rastreamento e um registro do que foi decidido.

## Estrutura por tipo de projeto

### Site institucional e landing page
Hero que diz em uma linha o que é e para quem → prova (clientes, credenciais, números reais) → oferta em blocos curtos → diferenciais → prova social → CTA → contato → rodapé com dados legais. Uma ação principal por página.

### E-commerce e catálogo
O produto é o herói: foto grande e reta, preço claro, botão de compra sempre à vista. Filtro e busca simples, card com segunda foto no hover, sacola em gaveta, checkout curto. No celular, o produto aparece antes de qualquer texto.

### Web app
Comece pelo fluxo principal (a tarefa que o usuário faz 80% das vezes) e só depois pelas telas secundárias. Navegação estável, ações primárias sempre no mesmo lugar, formulários com validação na hora e mensagens de erro que dizem como resolver. Desenhe os estados vazio, carregando e erro junto com a tela cheia.

### Dashboard e painel interno
Responda primeiro "está tudo bem?": poucos números grandes no topo, depois tendência, depois detalhe. Um gráfico por pergunta, cores com significado fixo (não decorativo), tabelas com filtro, ordenação e busca. Densidade maior que num site, mas com hierarquia clara. Nada de animação que atrase a leitura.

### Design system
Tokens → componentes base (botão, campo, card, modal, tabela) → padrões (formulário, lista, página vazia). Cada componente com estados (hover, foco, desabilitado, erro) e uso documentado. Mantenha o mesmo nome no Figma e no código.

## Stack sugerida

| Projeto | Stack |
|---|---|
| Site institucional / LP | HTML, CSS e JS puros; GSAP quando houver movimento de verdade |
| E-commerce | Vite + React + TypeScript + Tailwind |
| Web app | React ou Next.js + TypeScript + Tailwind + shadcn/ui |
| Dashboard | Next.js ou Vite + uma lib de gráficos (Recharts, ECharts, visx) |
| Cliente que edita sozinho | Next.js + CMS headless |

## Estilo da casa

- **Texto grande e pouco.** Detalhe longo vai para bloco recolhível ou para uma tela própria.
- **Fundo com personalidade:** base clara alternando com faixas em cor profunda da marca, ou base escura com um acento saturado. Nunca claro chapado nem preto chapado sem luz.
- **Foto real** em vez de ilustração genérica ou imagem de IA com cara de IA.
- **Um efeito por vez**, e nunca atrás do texto atrapalhando a leitura.
- **Mobile primeiro**, `prefers-reduced-motion` respeitado, contraste AA no mínimo.
- **Nada que denuncia "feito por IA":** grade de cards com ícone, blobs de gradiente, emojis, frases genéricas, tudo simétrico e do mesmo tamanho.
- **Nunca inventar** números, depoimentos ou dados.

## Antes de entregar

- [ ] Paleta e fonte vêm da marca
- [ ] A ação principal de cada tela está clara
- [ ] Conferido em celular e desktop, com conteúdo real
- [ ] Estados vazio, carregando e erro desenhados (apps e painéis)
- [ ] Todos os botões e links levam ao lugar certo
- [ ] Title, description e imagem de compartilhamento (sites) ou acesso e permissões (apps) configurados
