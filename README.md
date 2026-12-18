# Ragnarok Beyond Gods

![Ragnarok Beyond Gods](docs/capa.png)

Landing page de estudo para um servidor privado de Ragnarok, o Ragnarok Beyond Gods. Ainda está em andamento: duas seções estão prontas e a terceira é só um espaço reservado, que pretendo terminar.

## A página

A página rola em tela cheia, uma seção por vez.

- **Abertura.** Logo do servidor sobre a arte de fundo, botões para as plataformas (iOS/Mac, Android, Windows e Discord) e ícones das redes sociais com dica ao passar o mouse. Os links ainda apontam para a própria página.
- **Free to Play.** Explica a proposta do servidor, ser gratuito sem vender vantagem, com um fundo que desliza sem parar. Um carrossel de cartas troca o cenário em destaque (Payon, Kapoon, Trading Hall, Mt Mjolnir e Chamber of the Sage), cada um com seu pet.

## Stack

Next.js 16 com React 19, TypeScript e Tailwind CSS 4. Os componentes de botão, carrossel e tooltip seguem o padrão do shadcn/ui, com Radix e Embla por baixo.

## Rodando localmente

```bash
git clone https://github.com/RobertoDev3/ragnarok-beyond-gods.git
cd ragnarok-beyond-gods
npm install
npm run dev
```

A página abre em `http://localhost:3000`.

---

Feito por [Roberto](https://github.com/RobertoDev3).
