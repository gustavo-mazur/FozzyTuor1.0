# Fozzytour

> Landing page do Fozzytour, um guia turístico virtual 24 horas para Foz do Iguaçu, pensado para levar o visitante a conversar com o "Fozzy" pelo WhatsApp, em cinco idiomas.

![Fozzy, mascote do Fozzytour: uma arara azul de chapéu de safári e camiseta com o nome Fozzytour](./public/fozzy.png)

**2º lugar no hackaTuor.**

## Contexto

O serviço funciona assim, segundo a própria página: o visitante manda uma mensagem no WhatsApp, o Fozzy entende o perfil de viagem e responde com dicas, roteiros e ajuda personalizada, a qualquer hora. Esta landing page apresenta esse serviço e leva o visitante à conversa. Foi construída no hackaTuor.

## O que a página tem

- **Cinco idiomas** (português, inglês, espanhol, francês e chinês), com detecção do idioma do navegador e seletor na barra superior.
- **Seções:** hero, como funciona (3 passos), benefícios, experiências (Cataratas do Iguaçu, Usina de Itaipu e Mercado Municipal), roteiros populares e chamada final.
- **Botão de WhatsApp** fixo no canto da tela e nos botões de ação.
- **Animações** de entrada e microinterações com Framer Motion, e layout responsivo.

Preços e roteiros são texto fixo da página, sem integração com sistema de reservas.

## Stack

| Tecnologia | Uso |
|---|---|
| Next.js 15 (App Router) e React 19 | Páginas e roteamento |
| Tailwind CSS e componentes Radix (padrão shadcn/ui) | Estilo e componentes de interface |
| i18next, react-i18next e detector de idioma | Tradução nos cinco idiomas (`locales/` e `utils/i18n.ts`) |
| Framer Motion | Animações |

## Como rodar

Requer Node.js 18.18 ou mais novo (exigência do Next.js 15).

```bash
git clone https://github.com/gustavo-mazur/FozzyTuor1.0.git
cd FozzyTuor1.0
npm install
npm run dev     # http://localhost:3000
```

Build de produção: `npm run build` e `npm start`. O número do botão de WhatsApp fica em `utils/whatsapp.ts`; no código versionado ele é um marcador, então o botão ainda não abre uma conversa real.

## Limitações

- O botão de WhatsApp não aponta para um número real (veja acima).
- Não há demo publicada.
- `next.config.mjs` ignora erros de TypeScript e de ESLint no build.

## Créditos

Desenvolvimento: Gustavo Romagnoli Mazur ([gustavo-mazur](https://github.com/gustavo-mazur)).

## Licença

Este projeto está sob a licença [MIT](LICENSE.txt).
