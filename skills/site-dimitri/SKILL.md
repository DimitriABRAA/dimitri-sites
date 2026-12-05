---
name: site-dimitri
description: Versão aberta do método do Dimitri para sites e landing pages de cliente. Use ao criar ou revisar um site/LP: processo em etapas, estrutura de página, stack e checklist antes de entregar.
---

# Site Dimitri (versão aberta)

Um roteiro geral para sair do briefing até o site no ar. Não é template: cada cliente pede paleta, fonte e conceito próprios.

## Processo

1. **Briefing e material real.** Ler o briefing, os textos do site antigo, o brandbook e as fotos. Paleta e fonte saem da marca do cliente.
2. **Conceito em uma frase** ligado ao negócio, e uma ideia visual principal que só faça sentido para aquele cliente.
3. **Tokens primeiro:** cores, no máximo 2 fontes, escala com `clamp()`, uma curva de easing, raio e largura máxima.
4. **Estrutura:** hero que vende em uma linha → prova (clientes, credenciais) → oferta → diferenciais → prova social → CTA → contato → rodapé.
5. **Código** limpo e comentado.
6. **Verificação visual** em celular e desktop antes de mostrar.
7. **Entrega** com domínio do cliente, SEO básico e rastreamento.

## Stack sugerida

- Site institucional / LP: HTML, CSS e JS puros.
- Movimento: CSS + IntersectionObserver; GSAP quando precisar.
- E-commerce: Vite + React + TypeScript + Tailwind.
- Cliente que edita sozinho: Next.js + um CMS headless.

## Boas práticas

- Pouco texto e texto grande. Detalhe longo vai para bloco recolhível.
- Foto real em vez de ilustração genérica.
- Um efeito por vez; nada atrás do texto que atrapalhe a leitura.
- Mobile primeiro e `prefers-reduced-motion` respeitado.
- CTA principal claro (no Brasil, quase sempre WhatsApp com mensagem pronta).
- Nunca inventar números ou depoimentos.

## Antes de entregar

- [ ] Paleta e fonte vêm da marca do cliente
- [ ] Hero com uma frase e um CTA
- [ ] Conferido em celular e desktop
- [ ] Todos os botões levam ao contato certo
- [ ] Title, description e imagem de compartilhamento configurados
