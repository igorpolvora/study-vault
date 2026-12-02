---
tags: [html, estudo, bloco-2]
aliases: [HTML - Bloco 2]
---

# Bloco 2 — Texto, agrupamento e atributos padrão

Voltar ao [[html-00-indice]] · Anterior: [[html-01-fundamentos]]

**Neste bloco:**
- Tags de texto: `h1`–`h6`, `title`, `p`, `hr`, `br`, `b`/`strong`, `i`/`em`, `pre`, `mark`, `sub`, `sup` e links.
- Agrupamento: `span` e `div`.
- Atributos padrão: `id`, `class`, `data-*` e `style`.

**Ao terminar, você será capaz de:** estruturar o texto de uma página escolhendo cada tag pelo **significado** (e não pela aparência), criar links corretos e usar `id`, `class` e `data-*` com critério.

> [!tip] Regra de ouro do HTML
> Escolha a tag pelo **que o conteúdo significa**, nunca pelo **jeito que ele aparece por padrão**. A aparência é trabalho do CSS.

---

## 2.1 Antes de tudo: elementos de bloco e em linha

Quase todo elemento de texto se comporta de um destes dois jeitos por padrão:

| Tipo | Comportamento | Exemplos |
|------|---------------|----------|
| **Bloco** (*block*) | Começa em uma nova linha e ocupa toda a largura disponível | `h1`–`h6`, `p`, `div`, `hr`, `pre` |
| **Em linha** (*inline*) | Flui dentro do texto, ocupando só o espaço do conteúdo | `a`, `span`, `strong`, `em`, `mark`, `sub`, `sup`, `b`, `i` |

```html
<p>Este parágrafo é um bloco, e <strong>este trecho</strong> é inline: não quebra a linha.</p>
```

> [!warning] Não coloque bloco dentro de `<p>`
> O `<p>` só aceita conteúdo "em linha". Se você colocar um `<div>` ou outro `<p>` dentro dele, o navegador **fecha o parágrafo automaticamente** e a estrutura sai diferente do que você escreveu.

---

## 2.2 Títulos: `h1` a `h6`

Seis níveis de título, do mais importante (`h1`) ao menos importante (`h6`).

```html
<h1>Meu Portfólio</h1>
  <h2>Projetos</h2>
    <h3>Gerenciador de tarefas</h3>
  <h2>Contato</h2>
```

**Para que servem:** criam o **esqueleto (outline)** da página. Leitores de tela permitem navegar de título em título, e buscadores usam os títulos para entender o assunto.

**Boas práticas:**
- Use **um único `h1` por página**, descrevendo o assunto principal.
- **Não pule níveis** (de `h2` direto para `h4`).
- **Não escolha o título pelo tamanho da fonte.** Se `h3` ficou pequeno demais, ajuste no CSS; não troque por `h1`.

---

## 2.3 `title`: o título do documento

Fica dentro do `<head>` (visto no Bloco 1) e **não aparece na página**:

```html
<head>
  <title>Meu Portfólio | Maria Silva</title>
</head>
```

Aparece na **aba do navegador**, nos **favoritos** e como **título do resultado nas buscas**.

| `title`                                                         | `h1`                                |
| --------------------------------------------------------------- | ----------------------------------- |
| Está no `head`                                                  | Está no `body`                      |
| Identifica a página **de fora** (aba, buscador)                 | Título visível **dentro** da página |
| Deve ser **único por página** e curto (aprox. 50–60 caracteres) | Um por página                       |

---

## 2.4 Parágrafo, linha horizontal e quebra de linha

### `<p>`: parágrafo

```html
<p>Primeiro parágrafo.</p>
<p>Segundo parágrafo.</p>
```

O navegador coloca um espaço automático entre parágrafos. **Não use `<p></p>` vazio** para criar espaço; use CSS.

### `<hr>`: quebra temática

Elemento vazio que representa uma **mudança de assunto** dentro da página. Visualmente é uma linha, mas o significado é "aqui o tema muda".

```html
<p>Fim da introdução.</p>
<hr>
<p>Começa outro assunto.</p>
```

### `<br>`: quebra de linha

Elemento vazio que força uma nova linha **dentro do mesmo texto**. É para casos em que a quebra faz parte do conteúdo, como endereços e versos.

```html
<p>Rua das Flores, 100<br>Centro<br>Itabuna - BA</p>
```

> [!warning] `br` não é espaçamento
> Vários `<br>` seguidos para "dar espaço" é um erro comum. Para separar blocos de texto, use parágrafos e CSS.

---

## 2.5 Ênfase e importância: `strong`, `b`, `em`, `i`

Quatro tags que parecem negrito/itálico, mas **têm significados diferentes**:

| Tag | Significado | Aparência padrão | Exemplo de uso |
|-----|-------------|------------------|----------------|
| `<strong>` | **Importância** forte, urgência ou seriedade | Negrito | `<strong>Atenção:</strong> não apague o arquivo` |
| `<b>` | Chamar atenção **sem** dar importância extra | Negrito | Nome de produto, palavra-chave |
| `<em>` | **Ênfase** de entonação (muda o sentido da frase) | Itálico | `Eu <em>nunca</em> disse isso` |
| `<i>` | Voz alternativa: termo estrangeiro, termo técnico, pensamento | Itálico | `a palavra <i lang="en">deploy</i>` |

**Por que `em` muda o sentido:** compare em voz alta.

```html
<p>Eu <em>não</em> disse que ela roubou.</p>   <!-- ênfase em "não" -->
<p>Eu não disse que <em>ela</em> roubou.</p>   <!-- ênfase em "ela" -->
```

> [!note] Se só quer visual, use CSS
> Quando o objetivo for puramente estético (texto em negrito sem significado), o correto é `font-weight: bold` no CSS.

---

## 2.6 `pre`: texto pré-formatado

Preserva **espaços e quebras de linha exatamente como escritos** (lembra do whitespace colapsado do Bloco 1?) e usa fonte monoespaçada.

```html
<pre>
Linha 1
    Linha 2 com recuo
        Linha 3 com mais recuo
</pre>
```

Para **código**, combine com `<code>`:

```html
<pre><code>def saudacao(nome):
    return f"Olá, {nome}!"
</code></pre>
```

> [!warning] Entidades continuam valendo dentro de `pre`
> Para exibir `<p>` como texto dentro de um `pre`, escreva `&lt;p&gt;`.

---

## 2.7 `mark`, `sub` e `sup`

| Tag | Função | Exemplo | Resultado |
|-----|--------|---------|-----------|
| `<mark>` | Destaca um trecho **relevante no contexto** (como o termo buscado em uma página de resultados) | `Procure por <mark>HTML</mark>` | fundo amarelo no trecho |
| `<sub>` | **Subscrito** | `H<sub>2</sub>O` | H₂O |
| `<sup>` | **Sobrescrito** | `x<sup>2</sup>`, `1<sup>º</sup>` | x², 1º |

`sup` também é usado para **notas de rodapé** e ordinais.

---

## 2.8 Links: `<a>`

O que torna a web uma "teia": o elemento **âncora** com o atributo `href` (*hypertext reference*).

```html
<a href="https://developer.mozilla.org">Documentação do MDN</a>
```

### Tipos de destino

| Tipo | Exemplo | Quando usar |
|------|---------|-------------|
| URL absoluta | `href="https://github.com/usuario"` | Outro site |
| URL relativa | `href="projetos.html"` ou `href="../index.html"` | Páginas do **seu** site |
| Âncora interna | `href="#contato"` | Pula para o elemento com `id="contato"` na mesma página |
| E-mail | `href="mailto:voce@exemplo.com"` | Abre o programa de e-mail |
| Telefone | `href="tel:+5573999999999"` | Liga em celulares |
| Download | `<a href="curriculo.pdf" download>` | Baixa o arquivo |

### Abrir em nova aba

```html
<a href="https://exemplo.com" target="_blank" rel="noopener noreferrer">Abrir</a>
```

- `target="_blank"` abre em nova aba.
- `rel="noopener noreferrer"` é boa prática de **segurança**: impede que a página aberta tenha acesso à sua (`window.opener`) e evita enviar a origem da visita. Navegadores modernos já aplicam `noopener` por padrão em `_blank`, mas manter o `rel` explícito é um bom hábito.

### Texto do link: escreva para quem não vê a página

```html
<!-- Ruim: leitores de tela listam só "clique aqui, clique aqui..." -->
<a href="projetos.html">Clique aqui</a>

<!-- Bom: o texto sozinho explica o destino -->
<a href="projetos.html">Ver meus projetos</a>
```

---

## 2.9 Agrupamento: `div` e `span`

São **contêineres genéricos, sem significado semântico**. Servem para agrupar elementos e dar um "ponto de apoio" ao CSS e ao JavaScript.

| Tag | Tipo | Agrupa |
|-----|------|--------|
| `<div>` | Bloco | Seções inteiras de conteúdo |
| `<span>` | Em linha | Um trecho **dentro** do texto |

```html
<div class="cartao-projeto">
  <h3>Gerenciador de tarefas</h3>
  <p>Feito em <span class="destaque">Python</span> com arquivos JSON.</p>
</div>
```

> [!tip] Última opção, não primeira
> Se existir uma tag com o significado certo (`header`, `nav`, `section`, `article`... no Bloco 6), use-a. `div` e `span` entram quando **nenhuma tag semântica serve**. Um "mar de divs" (*div soup*) é difícil de ler, de manter e prejudica a acessibilidade.

---

## 2.10 Atributos padrão (globais)

Alguns atributos funcionam em **qualquer elemento**. Os quatro mais importantes agora:

### `id`: identificador único

```html
<h2 id="contato">Contato</h2>
<a href="#contato">Ir para contato</a>
```

- Deve ser **único na página** (nunca dois elementos com o mesmo `id`).
- **Diferencia maiúsculas de minúsculas** (lembra do Bloco 1?) e **não pode ter espaços**.
- Convenção: letras minúsculas, números e hífen (`secao-contato`).
- Usos: âncoras internas, ligar `label` a `input` (Bloco 5), localizar o elemento no JavaScript (`document.getElementById("contato")`).

### `class`: grupo reutilizável

```html
<p class="aviso importante">Prazo até sexta.</p>
<p class="aviso">Reunião às 10h.</p>
```

- Pode se repetir em **vários elementos**.
- Um elemento pode ter **várias classes**, separadas por espaço.
- É a principal forma de ligar o HTML ao **CSS** e ao **JavaScript**.

> [!note] `id` ou `class`?
> `id` = identifica **um** elemento (como um CPF). `class` = marca **um grupo** (como "aluno"). Para estilizar, prefira `class`.

### `data-*`: dados personalizados

```html
<button data-produto-id="42" data-categoria="livros">Comprar</button>
```

- Você cria o nome depois de `data-`: letras minúsculas e hífens.
- Não aparecem na tela; servem para **guardar informação** que o JavaScript lê depois.
- No JavaScript: `botao.dataset.produtoId` (o hífen vira *camelCase*).
- **Não coloque dados sensíveis**: qualquer pessoa vê no código-fonte.

### `style`: CSS direto no elemento

```html
<p style="color: crimson; font-size: 20px;">Texto vermelho</p>
```

- Funciona, mas **mistura estrutura com aparência**, dificulta manutenção e tem prioridade alta sobre o CSS externo (cria dor de cabeça depois).
- Use para testes rápidos ou valores calculados por JavaScript. Para o resto, prefira classes (veremos CSS no Bloco 7).

---

## 2.11 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| Mais de um `h1` / pular níveis de título | Outline confuso | Um `h1`; sequência `h1`→`h2`→`h3` |
| `h3` usado só porque "tem o tamanho certo" | Semântica errada | Título pelo nível, tamanho pelo CSS |
| `<br><br><br>` para espaçamento | Código frágil | Parágrafos e CSS |
| `<p></p>` vazios | Marcação sem sentido | CSS (`margin`, `padding`) |
| `<strong>`/`<em>` só para visual | Leitores de tela anunciam como importante | CSS |
| Link "clique aqui" | Inacessível e ruim para SEO | Texto descritivo |
| `target="_blank"` sem `rel` | Prática de segurança omitida | `rel="noopener noreferrer"` |
| `id` repetido | Âncoras e JS imprevisíveis | `id` único; `class` para repetir |
| `div` dentro de `p` | Navegador fecha o `p` sozinho | Usar `div` para agrupar, `p` só com texto |
| Dados sensíveis em `data-*` | Visíveis a todos | Nunca guardar segredos no HTML |

---

## 2.12 Resumo rápido (cheat sheet)

- **Bloco vs. inline:** bloco quebra linha; inline flui no texto.
- **Títulos:** `h1` (um por página) a `h6`, sem pular níveis. `title` identifica a página na aba e no buscador.
- **Texto:** `p` parágrafo; `hr` mudança de tema; `br` quebra dentro do texto; `pre` preserva espaços.
- **Significado:** `strong` importante · `em` entonação · `b` destaque neutro · `i` voz alternativa · `mark` relevante · `sub`/`sup` subscrito/sobrescrito.
- **Links:** `a[href]`; absoluto, relativo, `#id`, `mailto:`, `tel:`; `_blank` com `rel="noopener noreferrer"`; texto descritivo.
- **Agrupamento:** `div` (bloco) e `span` (inline), só quando não existir tag semântica.
- **Atributos globais:** `id` único · `class` reutilizável · `data-*` dados para JS · `style` CSS direto (usar pouco).

---

## 2.13 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. O que está errado na estrutura abaixo, e como corrigir?

```html
<h1>Meu site</h1>
<h4>Sobre mim</h4>
<h1>Contato</h1>
```

2. Qual a diferença de **significado** entre estas duas frases?

```html
<p>Eu <em>nunca</em> disse isso.</p>
<p>Eu nunca disse <em>isso</em>.</p>
```

3. Por que o resultado abaixo pode surpreender quem escreveu?

```html
<p>
  Texto antes
  <div>Caixa</div>
  Texto depois
</p>
```

### Parte B: Projeto contínuo, passo 2

Evolua o `index.html` do portfólio.

**Requisitos**
1. Um `h1` com o seu nome e `h2` para as seções **Sobre mim**, **Projetos** e **Contato** (sem pular níveis).
2. Em **Sobre mim**: dois parágrafos, com pelo menos uma palavra em `strong` e um termo técnico em `i` (com `lang="en"` se estiver em inglês).
3. Uma `hr` separando a introdução do restante.
4. Um trecho de código curto (qualquer um que você já escreveu) com `pre` + `code`.
5. Pelo menos um uso de `mark`, `sub` **ou** `sup` com sentido real.
6. Em **Contato**: link `mailto:`, link para o seu GitHub e link para o seu LinkedIn, abrindo em nova aba com `rel` correto, e textos de link descritivos. Use os **seus links reais**.
7. Um menu simples no topo com links âncora (`#sobre`, `#projetos`, `#contato`) apontando para `id` nas seções.
8. Cada seção agrupada em um `div` com uma `class`, e um `data-*` em pelo menos um elemento.
9. No máximo **um** `style` inline, e comentário dizendo por que ele está ali.

**Critérios de conclusão**
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- Os links âncora rolam até a seção certa.
- Nenhum `id` repetido.
- Commit descritivo no Git.

**Entrega:** cole o código e as respostas da Parte A. Eu reviso priorizando o que mais impacta.

---

Próximo: Bloco 3 — Listas e tabelas
