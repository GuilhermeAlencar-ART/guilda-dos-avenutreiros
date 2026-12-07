# Guilda dos Aventureiros

Site de uma guilda de aventureiros de fantasia medieval, desenvolvido como projeto para as **aulas de programação**, com foco em **HTML e CSS**. A página apresenta os membros de destaque, o mural de missões, as raças e classes aceitas, perguntas frequentes e uma ficha de inscrição.

Todo o site é feito **só com HTML e CSS, sem nenhuma linha de JavaScript**. As interações (modais, cards que viram, acordeão, validação do formulário e animações na rolagem) usam recursos nativos do navegador.

## Seções

| Seção | O que tem |
| --- | --- |
| **Abertura** | Título, chamadas para ação e números da guilda |
| **Membros de destaque** | Os cinco aventureiros de maior nível. Cada card abre uma ficha completa com história e atributos |
| **Mural de missões** | Contratos do rank S ao D, com recompensa e nível mínimo |
| **Raças aceitas** | Cards que viram ao passar o cursor (ou ao receber foco) e mostram os traços raciais |
| **Classes disponíveis** | Guerreiro, Mago, Arqueiro, Clérigo e Ladino, cada um com sua cor |
| **Perguntas frequentes** | Acordeão em que só uma pergunta fica aberta por vez |
| **Entrar na guilda** | Formulário de inscrição com validação nativa |

## Como rodar

Não é preciso instalar nada. Basta abrir o arquivo `index.html` no navegador.

Se preferir um servidor local, use a extensão **Live Server** do VS Code (botão direito no `index.html` → *Open with Live Server*).

## Estrutura de pastas

```
projeto-guilda/
├── index.html          # Página única com todas as seções
├── assets/             # Retratos dos membros e ícones do site
│   ├── favicon.svg
│   ├── apple-touch-icon.png
│   └── *.jpg           # Retratos (thalindra, yssa, bromm, dravyn, doran)
└── css/
    ├── global.css      # Variáveis do tema, reset, base e componentes compartilhados
    ├── header.css
    ├── hero.css
    ├── members.css
    ├── member-sheet.css
    ├── quests.css
    ├── races.css
    ├── classes.css
    ├── faq.css
    ├── join.css
    └── footer.css
```

O CSS é dividido em uma folha por seção. O `global.css` é carregado primeiro e define o que todas as outras usam: cores, fontes, botões, títulos das seções e animações comuns.

## Recursos de HTML e CSS usados

### Interação sem JavaScript

- **Popover API** (`popover` e `popovertarget`): abre e fecha as fichas dos membros como modais.
- **`<details name="...">`**: acordeão exclusivo no FAQ (abrir uma pergunta fecha a outra).
- **`:has()`**: trava a rolagem da página enquanto uma ficha está aberta e estiliza os cards e opções do formulário a partir do estado dos campos.
- **Cards 3D**: `transform-style: preserve-3d` e `backface-visibility` fazem os cards de raça virarem.

### Formulário

- Validação nativa com `required`, `pattern`, `minlength`, `maxlength`, `min` e `max`.
- **`:user-valid` e `:user-invalid`**: os erros só aparecem depois que a pessoa mexe no campo, e não assim que a página carrega.
- Botões de rádio estilizados como cards com `:has(input:checked)`.

### Layout e tema

- **Custom properties** para as cores, fontes e para a cor de cada classe (`--class-color`), reaproveitada nos membros, nos cards de classe e no formulário.
- **`color-mix()`** para gerar o brilho de cada classe a partir da sua cor.
- **Grid** com `repeat(auto-fit, minmax(...))` para grades responsivas sem media queries.
- **`clamp()`** para tamanhos de fonte e espaçamentos fluidos.
- **Scroll snap** no carrossel de membros em telas pequenas.
- `1rem = 10px` (`font-size: 62.5%` no `html`) para facilitar as contas.

### Animações

- **Scroll-driven animations** (`animation-timeline: view()`): elementos com a classe `.reveal` surgem conforme entram na tela.
- **`@starting-style`**: transição de entrada das fichas ao abrir o popover.
- Todas as animações ficam dentro de `@media (prefers-reduced-motion: no-preference)`, respeitando quem pediu menos movimento no sistema.

### Acessibilidade

- Link "Pular para o conteúdo" que aparece ao navegar pelo teclado.
- HTML semântico (`header`, `nav`, `main`, `section`, `article`, `footer`) e seções ligadas aos títulos com `aria-labelledby`.
- Classe `.sr-only` para textos lidos só por leitores de tela.
- Contorno visível em `:focus-visible` e cards de raça acessíveis por teclado (`tabindex="0"`).
- Dicas de preenchimento ligadas aos campos com `aria-describedby`.

## Compatibilidade

O site foi pensado para navegadores atuais. Alguns recursos são recentes:

- **Popover API**, **`@starting-style`**, **`:user-invalid`** e **`<details name>`** funcionam nas versões atuais de Chrome, Edge, Firefox e Safari.
- **Scroll-driven animations** ainda não estão em todos os navegadores. Onde não há suporte, o conteúdo aparece normalmente, só sem a animação (a regra fica dentro de `@supports`).

## Créditos

- Fontes: Cinzel, Cinzel Decorative e Alegreya (Google Fonts)
- Ícones: RPG Awesome

---

Projeto desenvolvido para as aulas de programação (módulo de CSS).
