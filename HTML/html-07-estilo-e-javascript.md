---
tags: [html, estudo, bloco-7]
aliases: [HTML - Bloco 7]
---

# Bloco 7 — Estilo e JavaScript

Voltar ao [[html-00-indice]] · Anterior: [[html-06-semantica-e-layout]]

**Neste bloco:**
- Estilo básico: CSS inline, interno e externo
- Incluindo JavaScript: `script`, `defer`, `async`, `type="module"`

**Ao terminar, você será capaz de:** ligar CSS e JavaScript ao HTML da forma correta, prever qual regra de CSS vence em um conflito e escolher onde e como carregar um script sem travar a página.

> [!tip] A ideia central do bloco
> As três linguagens da web têm papéis separados:
> - **HTML:** estrutura e significado (o quê).
> - **CSS:** aparência (como parece).
> - **JavaScript:** comportamento (o que acontece).
> Este bloco ensina a **conectar** as três. Aprofundar CSS e JavaScript são tópicos próprios da trilha.

---

## 7.1 CSS em 2 minutos

Uma regra de CSS tem **seletor** e **declarações** (`propriedade: valor;`):

```css
p {
  color: crimson;
  font-size: 1.1rem;
}
```

### Seletores essenciais

| Seletor | Exemplo | Seleciona |
|---------|---------|-----------|
| Elemento | `p` | Todos os `<p>` |
| Classe | `.aviso` | Elementos com `class="aviso"` |
| `id` | `#topo` | O elemento com `id="topo"` |
| Descendente | `nav a` | Links **dentro** de `nav` |
| Agrupamento | `h1, h2` | Todos os `h1` **e** `h2` |
| Pseudo-classe | `a:hover`, `input:invalid` | Elementos em certo **estado** |

> [!note] Lembra do Bloco 2?
> `class` e `id` são justamente os "ganchos" do HTML para o CSS. Prefira **classes** para estilizar; `id` fica para âncoras e identificação.

---

## 7.2 As três formas de incluir CSS

### 1) CSS inline: atributo `style`

```html
<p style="color: crimson; font-size: 20px;">Texto vermelho</p>
```

- Vale **só para aquele elemento**.
- Tem a **prioridade mais alta** (vence quase tudo), o que causa dor de cabeça depois.
- Não reaproveita nada, mistura estrutura com aparência.
- **Quando usar:** testes rápidos ou valores calculados por JavaScript.

### 2) CSS interno: elemento `<style>`

```html
<head>
  <style>
    body { font-family: system-ui, sans-serif; }
    .aviso { color: crimson; }
  </style>
</head>
```

- Fica no `head` e vale **para aquela página**.
- **Quando usar:** protótipos, páginas únicas, e-mails em HTML.

### 3) CSS externo: arquivo `.css` + `<link>`

```html
<head>
  <link rel="stylesheet" href="css/estilo.css">
</head>
```

- O CSS vive em **arquivo separado**, compartilhado por **várias páginas**.
- O navegador **guarda em cache**: o arquivo é baixado uma vez e reaproveitado.
- Separa estrutura de aparência: o jeito **padrão e recomendado** para projetos reais.

### Comparação

| | Inline | Interno | Externo |
|---|--------|---------|---------|
| Escopo | 1 elemento | 1 página | Site inteiro |
| Reuso | Nenhum | Só na página | Total |
| Cache | Não | Não | **Sim** |
| Manutenção | Péssima | Média | **Boa** |
| Compatível com CSP rígida (Bloco 4) | **Não** | **Não** | **Sim** |
| Uso ideal | Exceções | Protótipo | **Projetos reais** |

> [!warning] Conexão com a CSP do Bloco 4
> Com `default-src 'self'` (sem `'unsafe-inline'`), o navegador **bloqueia** o atributo `style` e o elemento `<style>`. Esse é mais um bom motivo para usar **CSS externo**.

> [!note] `@import` e `media`
> Dentro de um arquivo CSS existe `@import url("outro.css")`, mas ele atrasa o carregamento: prefira vários `<link>`. O `<link>` também aceita `media` (por exemplo, `media="print"` para estilos de impressão).

---

## 7.3 Cascata, herança e especificidade

Quando duas regras mexem na mesma propriedade do mesmo elemento, **qual vence?** O "C" de CSS (*Cascading*) responde:

### Regra 1: a mais específica vence

| Seletor | Peso (do maior ao menor) |
|---------|--------------------------|
| `style="..."` inline | 🥇 Maior |
| `#id` | 🥈 |
| `.classe`, `[atributo]`, `:pseudo-classe` | 🥉 |
| `elemento` (`p`, `div`) | Menor |

```html
<div id="topo">
  <p class="aviso">Que cor eu tenho?</p>
</div>
```

```css
p            { color: blue; }    /* elemento              */
.aviso       { color: green; }   /* classe                */
#topo p      { color: red; }     /* id + elemento         */
```

**Resultado:** vermelho. `#topo p` tem um `id` na conta, e **um `id` pesa mais que qualquer quantidade de classes**. Se o `<p>` tivesse `style="color: purple"`, o roxo venceria.

### Regra 2: em empate, vale a **última** regra escrita

Mesma especificidade → a que aparece **depois** no arquivo (ou depois do `<link>`) vence.

### Regra 3: `!important` vence quase tudo

```css
p { color: blue !important; }
```

> [!warning] Evite `!important`
> Ele é um "último recurso" e vira bola de neve: para vencer um `!important`, você precisa de outro. Se está precisando dele, normalmente o problema é de organização dos seletores.

### Herança

Algumas propriedades são **herdadas** pelos filhos; outras não.

| Herdam | Não herdam |
|--------|-----------|
| `color`, `font-*`, `line-height`, `text-align` | `margin`, `padding`, `border`, `background`, `width` |

Por isso basta definir `font-family` no `body` para a página inteira usar a fonte.

---

## 7.4 Propriedades essenciais para começar

| Grupo | Propriedades |
|-------|--------------|
| Texto | `color`, `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `text-decoration` |
| Fundo | `background-color`, `background-image` |
| **Caixa** | `width`, `max-width`, `padding`, `border`, `margin` |
| Exibição | `display` (`block`, `inline`, `none`, `flex`, `grid`) |

### O modelo de caixa (*box model*)

Todo elemento é uma caixa com 4 camadas, de dentro para fora:

```
┌──────────────── margin (espaço de fora) ────────────────┐
│  ┌──────────── border (borda) ───────────────────────┐  │
│  │  ┌──────── padding (espaço de dentro) ─────────┐   │  │
│  │  │            conteúdo                          │   │  │
│  │  └──────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

> [!tip] `box-sizing: border-box`
> Por padrão, `width` mede **só o conteúdo**, e `padding` e `border` **somam por fora**, o que bagunça cálculos. Com `box-sizing: border-box`, a largura **já inclui** padding e borda. Quase todo projeto começa com isso.

### Unidades

| Unidade | Significado | Uso |
|---------|-------------|-----|
| `px` | Pixel (fixo) | Bordas finas, detalhes |
| `rem` | Múltiplo do tamanho de fonte da raiz | **Fontes e espaçamentos** (respeita a configuração do usuário) |
| `%` | Percentual do pai | Larguras flexíveis |
| `vw` / `vh` | % da largura/altura da janela | Seções de tela cheia |

### Ponto de partida (base para o seu `estilo.css`)

```css
*, *::before, *::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  line-height: 1.6;
}

img, video {
  max-width: 100%;
  height: auto;
}
```

### Responsividade em uma regra

```css
.cartoes {
  display: grid;
  gap: 1rem;
}

/* A partir de 700px de largura, duas colunas */
@media (min-width: 700px) {
  .cartoes { grid-template-columns: 1fr 1fr; }
}
```

> [!note] Mobile first
> Escreva o estilo para **telas pequenas** e use `@media (min-width: ...)` para **acrescentar** ajustes em telas maiores. Lembra do `<meta name="viewport">` do Bloco 1? Sem ele, nada disso funciona direito no celular.

---

## 7.5 Incluindo JavaScript

O elemento `<script>` carrega JavaScript de **duas formas**:

```html
<!-- Inline: código escrito direto -->
<script>
  console.log("Olá do JavaScript!");
</script>

<!-- Externo: arquivo .js -->
<script src="js/script.js"></script>
```

**Mesma conclusão do CSS:** prefira **arquivo externo** (cache, reuso, organização e compatível com CSP rígida, pois `script-src` cai em `default-src 'self'`; scripts inline seriam bloqueados).

### O problema: quando o script roda?

O navegador lê o HTML de cima para baixo. Ao encontrar um `<script>` comum, **para tudo**, baixa e executa o script, e só depois continua. Isso causa dois problemas:

1. A página **demora a aparecer** (bloqueio).
2. O script pode rodar **antes** dos elementos que ele procura existirem (erro de `null`).

### Soluções: `defer`, `async` e `type="module"`

| Forma | Download | Execução | Ordem garantida? |
|-------|----------|----------|------------------|
| `<script src>` (padrão) | **Bloqueia** o HTML | Imediata | Sim |
| `<script src defer>` | Em paralelo | **Depois** de o HTML ser lido | **Sim** |
| `<script src async>` | Em paralelo | **Assim que baixa** (pode interromper o HTML) | **Não** |
| `<script type="module" src>` | Em paralelo | Como `defer` | Sim |

```html
<head>
  <link rel="stylesheet" href="css/estilo.css">
  <script src="js/script.js" defer></script>
</head>
```

> [!tip] A recomendação padrão hoje
> **`<script src="..." defer></script>` no `head`.** O download começa cedo, a execução espera o HTML terminar, a ordem é preservada e o código já encontra os elementos. (A prática antiga era colocar o `<script>` no fim do `body`; o `defer` é mais limpo.)

**`async`** serve para scripts **independentes** (como medição de audiência), que não dependem do HTML nem de outros scripts.

**`type="module"`** ativa os módulos do JavaScript (`import`/`export`), com escopo próprio por arquivo, e já se comporta como `defer`.

### `<noscript>`

Conteúdo mostrado **só se o JavaScript estiver desligado**:

```html
<noscript>Esta página funciona melhor com JavaScript ativado.</noscript>
```

---

## 7.6 Primeiro contato: JavaScript falando com o HTML

O navegador transforma o HTML no **DOM** (Bloco 1), e o JavaScript consegue **ler e alterar** essa árvore.

### HTML

```html
<button type="button" id="botao-tema" aria-pressed="false">Tema escuro</button>

<footer>
  <p>© <span id="ano">2026</span> Maria Silva</p>
</footer>

<script src="js/script.js" defer></script>
```

### `js/script.js`

```javascript
// 1) Atualiza o ano do rodapé automaticamente
document.querySelector("#ano").textContent = new Date().getFullYear();

// 2) Alterna o tema ao clicar no botão
const botao = document.querySelector("#botao-tema");

botao.addEventListener("click", () => {
  const escuro = document.body.classList.toggle("tema-escuro");
  botao.setAttribute("aria-pressed", String(escuro));
});
```

### CSS correspondente

```css
body.tema-escuro {
  background: #111;
  color: #eee;
}
```

### O que cada pedaço faz

| Código | Função |
|--------|--------|
| `document.querySelector("#ano")` | Encontra um elemento com **seletor CSS** (o mesmo da seção 7.1) |
| `.textContent = ...` | Troca o **texto** do elemento |
| `addEventListener("click", ...)` | Reage a um **evento** (clique, tecla, envio de formulário...) |
| `classList.toggle("tema-escuro")` | Liga/desliga uma **classe** (e devolve `true`/`false`) |
| `setAttribute("aria-pressed", ...)` | Informa o estado a leitores de tela |

> [!note] Conexões com os blocos anteriores
> - O botão tem **`type="button"`** (Bloco 5): fora de formulário não enviaria nada, mas é um bom hábito.
> - O JavaScript **liga e desliga uma classe** e quem decide a aparência é o **CSS**: cada linguagem no seu papel.
> - Os atributos **`data-*`** (Bloco 2) existem justamente para o JavaScript ler informação guardada no HTML (`elemento.dataset.nome`).
> - A **validação de formulários** (Bloco 5) pode ser customizada com `setCustomValidity()`, mas isso fica para o estudo de JavaScript.

### Segurança em duas linhas

- Para inserir texto vindo do usuário, use **`textContent`**, **nunca `innerHTML`** (um `<script>` digitado pelo usuário seria executado: ataque XSS).
- Scripts de **terceiros** (CDN): se possível, use **SRI** (*Subresource Integrity*) e inclua a origem na CSP.

```html
<script
  src="https://cdn.exemplo.com/biblioteca.js"
  integrity="sha384-HASH_DO_ARQUIVO"
  crossorigin="anonymous"
  defer></script>
```

*(`integrity` é um hash do arquivo: se alguém adulterar o arquivo no CDN, o navegador se recusa a executá-lo.)*

---

## 7.7 Organização do projeto

```
portfolio/
├── index.html
├── css/
│   └── estilo.css
├── js/
│   └── script.js
└── img/
    ├── foto.jpg
    └── projeto1.jpg
```

Caminhos **relativos** (`css/estilo.css`, não `C:\...`) e nomes **em minúsculas** (lembra do problema de maiúsculas e minúsculas do Bloco 1).

---

## 7.8 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| `style` inline em tudo | Manutenção impossível; bloqueado por CSP rígida | Classes + CSS externo |
| CSS que "não pega" | Outra regra mais específica ou posterior vence | DevTools → aba Estilos mostra o que foi aplicado e riscado |
| Uso de `!important` para resolver conflito | Bola de neve | Revisar seletores e ordem |
| `<script>` comum no `head`, mexendo no DOM | Erro: elemento ainda não existe | `defer` |
| `async` em scripts com dependência de ordem | Executam fora de ordem | `defer` |
| Esquecer o `<meta name="viewport">` | `@media` não funciona direito no celular | Colocar no `head` |
| Caminho com maiúsculas/minúsculas erradas | Funciona local, quebra no servidor | Padronizar em minúsculas |
| Usar `innerHTML` com texto de usuário | XSS | `textContent` |
| Script inline com CSP rígida | Bloqueado, sem aviso na página | Mover para arquivo `.js` |
| `link` do CSS no `body` ou `@import` em cadeia | Carregamento lento | `link` no `head` |

---

## 7.9 Resumo rápido (cheat sheet)

- **CSS:** `seletor { propriedade: valor; }`. Três formas: inline (`style`), interno (`<style>`), **externo** (`<link rel="stylesheet">`, o padrão).
- **Quem vence:** inline > `#id` > `.classe`/pseudo-classe > `elemento`; empate → o **último** escrito; evite `!important`.
- **Herança:** texto/fonte herdam; caixa/fundo não.
- **Caixa:** `margin` → `border` → `padding` → conteúdo; comece com `box-sizing: border-box`.
- **Responsivo:** viewport + `max-width: 100%` + `@media (min-width: ...)`.
- **JavaScript:** `<script src="..." defer>` no `head`. `async` só para independentes; `type="module"` para módulos.
- **DOM:** `querySelector`, `textContent`, `addEventListener`, `classList.toggle`.
- **Segurança:** arquivos externos (CSP), `textContent` em vez de `innerHTML`, SRI em scripts de terceiros.

---

## 7.10 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. Qual cor tem o texto, e por quê? E se acrescentarmos `style="color: purple"` ao `<p>`?

```html
<div id="topo">
  <p class="aviso">Texto</p>
</div>
```
```css
p       { color: blue; }
.aviso  { color: green; }
#topo p { color: red; }
```

2. Você tem dois scripts: `biblioteca.js` e `app.js`, e o segundo usa funções do primeiro e mexe em elementos da página. Quais atributos você usa nos dois `<script>` e por quê? E `async` seria boa ideia?

3. Você adicionou `<meta http-equiv="Content-Security-Policy" content="default-src 'self'">` e, de repente, os estilos escritos em `<style>` e os `onclick="..."` pararam de funcionar. Por quê, e o que você faz?

### Parte B: Projeto contínuo, passo 7

**Estilize e dê vida** ao portfólio.

**Requisitos**
1. Criar `css/estilo.css` e `js/script.js`, ligados ao `index.html` (`<link>` no `head` e `<script defer>`).
2. **Migrar todo CSS** que estava em `style` inline e `<style>` para o `estilo.css`. Ao final, o HTML não deve ter **nenhum** `style`, `<style>` ou script inline.
3. Começar com o ponto de partida da seção 7.4 e acrescentar: tipografia, cores, espaçamento, e o layout do `header` com `nav` em linha (pode usar `display: flex`).
4. Estilizar: cartões de projeto (`article`), a tabela de habilidades (bordas e `border-collapse`), o link "Pular para o conteúdo" (visível **só quando recebe foco**) e os estados dos campos do formulário (`:focus`, `:invalid`/`:user-invalid`).
5. Pelo menos **uma `@media`** que muda o layout em telas maiores (por exemplo, cartões em duas colunas).
6. No JavaScript: atualizar o **ano do rodapé** e um **botão de alternar tema** (com `aria-pressed`).
7. Manter a **CSP** do Bloco 4 **sem `'unsafe-inline'`**.

**Critérios de conclusão**
- Console (F12) **sem erros** de CSP ou de JavaScript.
- Em DevTools, inspecione um elemento e identifique, na aba **Estilos**, uma regra que foi **sobrescrita** (riscada) e explique por quê.
- Teste no modo celular do DevTools (ícone de dispositivo) e confirme que não há rolagem horizontal da página.
- Rode o **Lighthouse** e compare a nota de acessibilidade com a do passo 6.
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- Commit descritivo no Git.

**Entrega:** cole o código (HTML, CSS e JS) e as respostas da Parte A. Eu reviso priorizando o que mais impacta.

---

Próximo: Bloco 8 — Acessibilidade e SEO
