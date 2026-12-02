---
tags: [html, estudo, bloco-6]
aliases: [HTML - Bloco 6]
---

# Bloco 6 — Semântica e layout

Voltar ao [[html-00-indice]] · Anterior: [[html-05-formularios]]

**Neste bloco:**
- Destacar mudanças: `del`, `s`, `ins`
- Citação e referência: `abbr`, `cite`, `dfn`, `address`, `blockquote`, `q`
- Tags de layout: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`

**Ao terminar, você será capaz de:** estruturar uma página inteira com tags que **dizem o que cada parte é**, em vez de uma pilha de `div`, e de escolher a tag certa entre opções parecidas (`s` × `del`, `section` × `article` × `div`, `cite` × `blockquote` × `q`).

> [!tip] A ideia central do bloco
> **Semântica = significado.** Uma tag semântica diz **o que** o conteúdo é, não **como** ele deve parecer. Um bom teste: se você **remover todo o CSS**, a estrutura da página ainda faz sentido?

---

## 6.1 Por que a semântica importa

| Benefício | Como |
|-----------|------|
| **Acessibilidade** | Leitores de tela permitem pular direto para "navegação", "conteúdo principal", "rodapé" (os chamados *landmarks*) |
| **SEO** | Buscadores entendem melhor o que é conteúdo principal, o que é navegação, o que é complementar |
| **Manutenção** | `<nav>` diz mais ao próximo desenvolvedor (ou a você, daqui a seis meses) do que `<div class="n1">` |
| **Recursos nativos do navegador** | Modo leitura, tradução e extensões dependem da estrutura |

### Comparação: "sopa de div" × semântico

```html
<!-- Sopa de div: funciona, mas não diz nada -->
<div class="topo">
  <div class="logo">Maria Silva</div>
  <div class="menu">
    <a href="#sobre">Sobre</a>
    <a href="#contato">Contato</a>
  </div>
</div>
<div class="conteudo">
  <div class="texto">...</div>
</div>
<div class="base">© 2026</div>

<!-- Semântico: a estrutura se explica sozinha -->
<header>
  <p>Maria Silva</p>
  <nav>
    <a href="#sobre">Sobre</a>
    <a href="#contato">Contato</a>
  </nav>
</header>
<main>
  <section>...</section>
</main>
<footer>© 2026</footer>
```

---

## 6.2 Destacando mudanças: `del`, `s`, `ins`

| Tag | Significado | Aparência padrão |
|-----|-------------|------------------|
| `<ins>` | Conteúdo **inserido** (adicionado) | Sublinhado |
| `<del>` | Conteúdo **removido** (excluído) | Riscado |
| `<s>` | Conteúdo que **já não é correto ou relevante**, mas **não foi "editado"** | Riscado |

### `del` e `ins`: registro de edição

Indicam que o documento **foi alterado**. Aceitam dois atributos opcionais:

- `datetime`: quando a mudança ocorreu (formato `2026-12-02` ou data e hora).
- `cite`: URL que explica o motivo da mudança.

```html
<p>
  A reunião será às
  <del datetime="2026-12-02">14h</del>
  <ins datetime="2026-12-02">15h</ins>.
</p>
```

### `s`: o que perdeu a validade

```html
<p>
  <s>Promoção: R$ 199,00</s> Promoção encerrada.
</p>
```

> [!note] Como escolher entre `s` e `del`
> - **Alguém corrigiu o texto** (e você quer mostrar a edição): `del` (+ `ins`).
> - **O texto ficou desatualizado**, mas ninguém o "editou": `s`.
> - Só quer o **visual** de riscado: CSS (`text-decoration: line-through`).

---

## 6.3 Citação e referência

### `abbr`: abreviação

```html
<p>O <abbr title="HyperText Markup Language">HTML</abbr> define a estrutura da página.</p>
```

- O `title` guarda a **forma completa**, exibida como dica ao passar o mouse.
- Por padrão, aparece com sublinhado pontilhado.
- Boa prática: **explicar a abreviação na primeira vez** no texto (por extenso, com a sigla entre parênteses), e usar `abbr` nas demais, porque `title` não funciona bem no celular nem para todos os leitores de tela.

### `dfn`: o termo sendo definido

Marca a **ocorrência em que um termo é definido**. O parágrafo (ou frase) que o contém deve trazer a definição.

```html
<p>
  Uma <dfn>API</dfn> é um conjunto de regras que permite que um programa converse com outro.
</p>
```

Pode combinar com `abbr` quando o termo é uma sigla:

```html
<p><dfn><abbr title="Document Object Model">DOM</abbr></dfn> é a árvore que o navegador monta a partir do HTML.</p>
```

### `cite`: título de uma obra

Marca o **título de uma obra** citada: livro, filme, artigo, música, site, publicação.

```html
<p>Aprendi bastante lendo <cite>Código Limpo</cite>.</p>
```

> [!warning] `cite` não é para nome de pessoa
> Na especificação atual do HTML, `<cite>` é para **títulos de obras**, não para o nome do autor. Aparece em itálico por padrão.

### `q`: citação curta (em linha)

Para trechos curtos dentro do parágrafo. **O navegador adiciona as aspas sozinho**, no estilo do idioma da página (`lang`).

```html
<p>Como diz o ditado: <q>a pressa é inimiga da perfeição</q>.</p>
```

> [!warning] Não escreva as aspas manualmente
> Dentro de `<q>`, as aspas já são automáticas. Escrever de novo duplica.

### `blockquote`: citação longa (em bloco)

Para citações **maiores**, que formam um bloco próprio.

```html
<blockquote cite="https://exemplo.com/artigo">
  <p>Programas devem ser escritos para que pessoas leiam e, apenas incidentalmente, para que máquinas executem.</p>
</blockquote>
```

- O atributo `cite` guarda a **URL da fonte** (é metadado; **não aparece** na tela).
- A **atribuição visível** (quem disse, de onde) fica **fora** do `blockquote`. O padrão é combinar com `figure` + `figcaption` (Bloco 4):

```html
<figure>
  <blockquote cite="https://exemplo.com/artigo">
    <p>Programas devem ser escritos para que pessoas leiam...</p>
  </blockquote>
  <figcaption>Fonte: <cite>Estrutura e Interpretação de Programas de Computador</cite></figcaption>
</figure>
```

### Resumo: `q` × `blockquote` × `cite`

| Tag | Uso | Tipo |
|-----|-----|------|
| `<q>` | Citação **curta**, no meio da frase | Em linha |
| `<blockquote>` | Citação **longa**, bloco próprio | Bloco |
| `<cite>` | **Título da obra** citada | Em linha |

### `address`: informação de contato

Representa o **contato do autor ou responsável** pela página (ou do artigo em que está inserida).

```html
<address>
  Maria Silva<br>
  <a href="mailto:maria@exemplo.com">maria@exemplo.com</a><br>
  <a href="https://github.com/maria">github.com/maria</a>
</address>
```

> [!warning] `address` não é para qualquer endereço
> Ele não serve para o endereço de um restaurante citado no seu texto, por exemplo; é para **contato de quem é responsável** pelo conteúdo. Para endereços comuns, use `p` com `br`. Também não deve conter títulos nem seções. Costuma ficar dentro do `footer` ou do `article`.

---

## 6.4 Tags de layout (seções semânticas)

### Visão geral

```
┌──────────────────────────────────────┐
│ header  (logo, título, nav)          │
├───────────────────────┬──────────────┤
│ main                  │ aside        │
│  ├─ section           │ (relacionado)│
│  │   └─ article       │              │
│  └─ section           │              │
├───────────────────────┴──────────────┤
│ footer  (autoria, contato, direitos) │
└──────────────────────────────────────┘
```

### `header`

Conteúdo **introdutório** da página ou de uma seção: logo, título, navegação, busca.

- Pode existir **mais de um** por página: um para a página inteira e outros dentro de `article` ou `section`.
- Cabeçalho "da página" (filho direto do `body`) é reconhecido por leitores de tela como o *banner*.

### `nav`

Bloco de **navegação principal**: menu do site, índice do artigo, paginação.

```html
<nav aria-label="Principal">
  <ul>
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#projetos">Projetos</a></li>
    <li><a href="#contato">Contato</a></li>
  </ul>
</nav>
```

- **Nem todo grupo de links** precisa de `nav`: só os blocos de navegação **principais**. (Links no rodapé, por exemplo, geralmente ficam sem.)
- Com **mais de um** `nav` na página, dê a cada um um nome com `aria-label` ("Principal", "Rodapé"), para que o leitor de tela os diferencie.

### `main`

O **conteúdo principal e único** da página, aquilo que a torna diferente de outras páginas do mesmo site.

- Use **um único `main` visível** por página.
- **Não** coloque `main` dentro de `header`, `nav`, `aside`, `footer` ou `article`.
- Leitores de tela oferecem um atalho "ir para o conteúdo principal", e é o ponto onde o link "Pular para o conteúdo" costuma levar.

### `section`

Agrupamento **temático** de conteúdo, **normalmente com um título** (`h2`–`h6`).

```html
<section id="projetos">
  <h2>Projetos</h2>
  <p>...</p>
</section>
```

> [!tip] Regra prática
> Se o bloco **tem um título natural**, é `section`. Se você só precisa de uma caixa para aplicar CSS, é `div`.

### `article`

Conteúdo **autocontido**, que faz sentido sozinho e poderia ser **distribuído ou reaproveitado em outro lugar**: post de blog, notícia, comentário, cartão de produto, **cartão de projeto**.

```html
<article>
  <header>
    <h3>Gerenciador de tarefas</h3>
  </header>
  <p>Aplicação de terminal em Python com persistência em arquivo.</p>
  <footer>
    <a href="#">Ver código</a>
  </footer>
</article>
```

- Pode ter o **próprio** `header` e `footer`.
- Pode conter `section`s, e `section` pode conter `article`s (cada um no seu papel).

### `aside`

Conteúdo **tangencialmente relacionado** ao ao redor, que poderia ser removido sem prejudicar o essencial: barra lateral, links relacionados, nota de destaque, citação em destaque, anúncios.

```html
<aside>
  <h2>Links úteis</h2>
  <ul>
    <li><a href="https://developer.mozilla.org">MDN Web Docs</a></li>
  </ul>
</aside>
```

### `footer`

Rodapé da página **ou** da seção/artigo mais próximo: autoria, direitos autorais, contato, links relacionados.

```html
<footer>
  <p>© 2026 Maria Silva</p>
  <address>
    <a href="mailto:maria@exemplo.com">maria@exemplo.com</a>
  </address>
</footer>
```

- Não precisa estar **visualmente** no fim da página; o que define é o **papel** (conteúdo de fechamento da seção a que pertence).

---

## 6.5 Qual escolher? Guia de decisão

| Dúvida | Pergunta que decide | Resposta |
|--------|---------------------|----------|
| `section` × `div` | Tem **título/tema** próprio? | Sim → `section`. Não (só estilo) → `div` |
| `section` × `article` | Faz sentido **sozinho**, fora da página? | Sim → `article`. Não → `section` |
| `aside` × `section` | É **essencial** ao conteúdo principal? | Não, é complementar → `aside` |
| `nav` × `ul` solta | É um bloco de **navegação principal**? | Sim → `nav` com `ul` dentro |
| `header` × `h1` | É um **conjunto** introdutório (título + logo + menu)? | Sim → `header`; título sozinho → só o `h1` |
| `blockquote` × `q` | Citação **longa** ou **curta**? | Longa → `blockquote`; curta → `q` |

---

## 6.6 Landmarks: o mapa para leitores de tela

Muitas tags de layout viram **pontos de referência** (*landmarks*) que usuários de leitor de tela usam para navegar:

| Tag | Landmark | Observação |
|-----|----------|-----------|
| `header` (filho do `body`) | banner | Dentro de `article`/`section`, **não** é landmark |
| `nav` | navigation | Nomear com `aria-label` quando houver mais de um |
| `main` | main | Um por página |
| `aside` | complementary | |
| `footer` (filho do `body`) | contentinfo | Dentro de `article`/`section`, **não** é landmark |
| `section` | region | Só se tiver **nome acessível** (por exemplo, um título vinculado com `aria-labelledby`) |
| `form` | form | Só se tiver nome acessível |

```html
<section aria-labelledby="titulo-projetos">
  <h2 id="titulo-projetos">Projetos</h2>
</section>
```

---

## 6.7 Esqueleto completo de uma página semântica

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Maria Silva | Portfólio</title>
</head>
<body>

  <header>
    <p>Maria Silva</p>
    <nav aria-label="Principal">
      <ul>
        <li><a href="#sobre">Sobre</a></li>
        <li><a href="#projetos">Projetos</a></li>
        <li><a href="#contato">Contato</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h1>Maria Silva, estudante de Engenharia de Software</h1>

    <section id="sobre" aria-labelledby="t-sobre">
      <h2 id="t-sobre">Sobre mim</h2>
      <p>...</p>
    </section>

    <section id="projetos" aria-labelledby="t-projetos">
      <h2 id="t-projetos">Projetos</h2>

      <article>
        <h3>Gerenciador de tarefas</h3>
        <p>...</p>
      </article>

      <article>
        <h3>API de cadastro</h3>
        <p>...</p>
      </article>
    </section>

    <aside>
      <h2>Links úteis</h2>
      <ul>...</ul>
    </aside>

    <section id="contato" aria-labelledby="t-contato">
      <h2 id="t-contato">Contato</h2>
      <form>...</form>
    </section>
  </main>

  <footer>
    <p>© 2026 Maria Silva</p>
    <address><a href="mailto:maria@exemplo.com">maria@exemplo.com</a></address>
  </footer>

</body>
</html>
```

> [!note] Onde fica o `h1`?
> Aqui o `h1` está dentro do `main`, descrevendo o assunto da página. Uma alternativa também válida é colocá-lo no `header`. O importante é **haver um `h1` claro** e uma hierarquia de títulos sem saltos.

---

## 6.8 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| "Sopa de div" onde existe tag semântica | Sem estrutura para leitores e buscadores | Usar `header`, `nav`, `main`... |
| Mais de um `main` visível | Conflito de landmark | Um por página |
| `main` dentro de `article`/`header`/`footer` | Estrutura inválida | `main` fora deles |
| `section` sem título, só para estilo | Uso errado | `div` |
| `article` para qualquer bloco | Perde o significado de "autocontido" | `section` ou `div` |
| Vários `nav` sem nome | Leitor de tela não os distingue | `aria-label` |
| `nav` em todo grupo de links | Poluição de landmarks | Só nos blocos principais |
| `address` para endereço qualquer | Semântica errada | `p` com `br` |
| `cite` com nome de pessoa | Errado na especificação atual | `cite` só para título de obra |
| Aspas manuais dentro de `q` | Aspas duplicadas | Deixar o navegador colocar |
| Usar `s` ou `del` só pelo visual | Significado incorreto | CSS `text-decoration` |
| Escolher tags pelo tamanho/aparência padrão | Mistura estrutura e estilo | Tag pelo significado; aparência no CSS |

---

## 6.9 Resumo rápido (cheat sheet)

- **Semântica** = significado. Teste: sem CSS, a estrutura ainda faz sentido?
- **Mudanças:** `ins` (adicionado), `del` (removido), `s` (já não vale, sem edição). `datetime` e `cite` são opcionais.
- **Citações:** `q` (curta, em linha) · `blockquote` (longa, em bloco, `cite` = URL) · `cite` (título da obra).
- **Outros:** `abbr[title]` (abreviação) · `dfn` (termo definido) · `address` (contato do responsável).
- **Layout:** `header` · `nav` · `main` (um por página) · `section` (tema com título) · `article` (autocontido) · `aside` (complementar) · `footer`.
- **Decisão:** título próprio → `section`; faz sentido sozinho → `article`; só estilo → `div`.
- Mais de um `nav`: use `aria-label`.

---

## 6.10 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. Reescreva a estrutura abaixo com tags semânticas, explicando cada escolha:

```html
<div id="topo">
  <div class="titulo">Meu Blog</div>
  <div class="menu"><a href="/">Início</a> <a href="/sobre">Sobre</a></div>
</div>
<div id="corpo">
  <div class="post">
    <div class="post-titulo">Aprendendo HTML</div>
    <div class="texto">...</div>
  </div>
  <div class="lateral">Posts relacionados...</div>
</div>
<div id="rodape">© 2026</div>
```

2. Uma loja mostra o preço antigo riscado ao lado do novo. Qual tag você usa para o preço antigo, `del` ou `s`? Justifique.

3. Um site de notícias tem várias matérias na página inicial. Cada matéria deve ser `section`, `article` ou `div`? E o agrupamento "Esportes", que reúne várias matérias?

### Parte B: Projeto contínuo, passo 6

**Reestruture** o `index.html` do portfólio usando semântica.

**Requisitos**
1. Trocar os `div` estruturais por `header`, `nav` (com `aria-label`), `main`, `section`, `aside` e `footer`.
2. Apenas **um** `main` e **um** `h1`; hierarquia de títulos sem saltos.
3. Cada **projeto** da seção Projetos como um `article`, com seu título e, se tiver imagem, `figure` + `figcaption`.
4. Um `aside` com conteúdo complementar (por exemplo, "Links úteis" ou "Tecnologias em estudo").
5. No `footer`: direitos autorais e um `address` com seu contato.
6. Pelo menos **um** uso real de cada: `abbr` (por exemplo, HTML, CSS, API), `dfn` (definindo um termo em "Sobre mim") e `q` **ou** `blockquote` com `cite` (uma citação que te inspire).
7. Uma pequena seção "Atualizações" usando `ins`/`del` com `datetime` (por exemplo, para registrar a mudança de uma tecnologia da lista) **e** um `s` onde algo ficou desatualizado sem ter sido editado.
8. Um link **"Pular para o conteúdo"** no início do `body`, apontando para o `id` do `main`.

**Critérios de conclusão**
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- No Chrome, rode a auditoria **Lighthouse** (F12 → Lighthouse → Accessibility) e anote a nota; vamos aprofundar isso no Bloco 8.
- Sem `section` sem título e sem `div` onde uma tag semântica cabia.
- Commit descritivo no Git.

**Entrega:** cole o código e as respostas da Parte A. Eu reviso priorizando o que mais impacta.

---

Próximo: Bloco 7 — Estilo e JavaScript
