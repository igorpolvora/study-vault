---
tags: [html, estudo, bloco-1]
aliases: [HTML - Bloco 1]
---

# Bloco 1 — Fundamentos do HTML

Voltar ao [[html-00-indice]]

**Neste bloco:** tags e atributos, case insensitivity, entidades, comentários, whitespace e a estrutura básica de um documento (`!DOCTYPE`, `html`, `head`, `body`, `meta`).

**Ao terminar, você será capaz de:** escrever do zero um documento HTML válido, explicar por que o navegador mostra o que mostra e evitar os erros mais comuns de iniciante.

---

## 1.1 O que é HTML

**HTML** (*HyperText Markup Language*) é uma **linguagem de marcação**. Ela **descreve a estrutura e o significado** do conteúdo de uma página: isto é um título, isto é um parágrafo, isto é um link.

> [!warning] HTML não é linguagem de programação
> Ela não tem variáveis, condições nem laços. Quem decide a *aparência* é o CSS; quem dá *comportamento* é o JavaScript. O HTML fica com a **estrutura**.

**Como funciona na prática:**

1. O navegador baixa o arquivo `.html` (texto puro).
2. Ele lê o texto e constrói uma árvore de objetos chamada **DOM** (*Document Object Model*).
3. A partir do DOM, desenha a página na tela.

Por isso um erro de HTML raramente "quebra" a página: o navegador tenta corrigir e seguir em frente. Isso é conveniente, mas esconde problemas, e é um dos motivos para validar o código.

---

## 1.2 Tags, elementos e atributos

### Anatomia de um elemento

```html
<p class="aviso">Olá, mundo!</p>
```

| Parte | No exemplo | Papel |
|-------|-----------|-------|
| Tag de abertura | `<p class="aviso">` | Começa o elemento |
| Atributo | `class="aviso"` | Informação extra sobre o elemento |
| Conteúdo | `Olá, mundo!` | O que o elemento envolve |
| Tag de fechamento | `</p>` | Termina o elemento |
| **Elemento** | tudo junto | Abertura + conteúdo + fechamento |

> [!note] Tag ≠ elemento
> *Tag* é só a marcação (`<p>`, `</p>`). *Elemento* é o conjunto completo. No dia a dia as pessoas misturam os termos, mas é útil saber a diferença.

### Atributos

Ficam **sempre na tag de abertura**, no formato `nome="valor"`:

```html
<a href="https://example.com" target="_blank">Visitar</a>
```

- Use **aspas** em volta do valor. O HTML tolera sem aspas em alguns casos, mas valores com espaço quebram.
- Há **atributos booleanos**: a simples presença já significa "ligado".

```html
<input type="checkbox" checked>
<button disabled>Enviar</button>
```

### Elementos vazios (void elements)

Alguns elementos **não têm conteúdo nem tag de fechamento**: `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`.

```html
<img src="foto.jpg" alt="Minha foto">
<br>
```

### Aninhamento

Elementos podem conter outros, mas **precisam fechar na ordem inversa da abertura**:

```html
<!-- Correto -->
<p>Texto <strong>importante</strong></p>

<!-- Errado: tags cruzadas -->
<p>Texto <strong>importante</p></strong>
```

---

## 1.3 Case insensitivity

Nomes de **tags** e de **atributos** em HTML **não diferenciam maiúsculas de minúsculas**:

```html
<P CLASS="x">Funciona</P>
<p class="x">Funciona igual</p>
```

> [!tip] Convenção
> Escreva tudo em **minúsculas**. É o padrão da comunidade e facilita a leitura.

**Onde a diferença de caixa importa:**

| Item | Diferencia maiúsculas? |
|------|------------------------|
| Nome de tag e de atributo | Não |
| Valor de `id` e `class` | **Sim** (`Menu` ≠ `menu`) |
| Caminhos e URLs de arquivos | **Sim**, em muitos servidores (Linux) |
| Nomes de entidades (`&eacute;` vs `&Eacute;`) | **Sim** |

Isso explica um erro clássico: a imagem funciona no seu computador (Windows) e some depois de publicar no servidor, porque o arquivo é `Foto.jpg` e o código pede `foto.jpg`.

---

## 1.4 Entidades HTML (HTML entities)

Alguns caracteres têm **significado especial** para o HTML (por exemplo `<` abre uma tag). Para mostrá-los como texto, usa-se uma **entidade**.

**Formas de escrever:**

- Por nome: `&nome;`
- Por número decimal: `&#169;`
- Por número hexadecimal: `&#xA9;`

**Entidades mais usadas:**

| Entidade | Resultado | Para que serve |
|----------|-----------|----------------|
| `&lt;` | `<` | Menor que |
| `&gt;` | `>` | Maior que |
| `&amp;` | `&` | E comercial |
| `&quot;` | `"` | Aspas duplas |
| `&apos;` | `'` | Apóstrofo |
| `&nbsp;` | (espaço) | Espaço que **não quebra linha** |
| `&copy;` | © | Copyright |
| `&euro;` | € | Euro |

**Exemplo: mostrar código dentro da página**

```html
<p>Para criar um parágrafo use &lt;p&gt;texto&lt;/p&gt;.</p>
```

Resultado no navegador: *Para criar um parágrafo use `<p>texto</p>`.*

> [!warning] Cuidados
> - Se escrever `<p>` direto no texto, o navegador interpreta como tag e o texto some.
> - **Não use `&nbsp;` para "empurrar" layout** (vários `&nbsp;` seguidos). Para espaçamento use CSS.
> - Com `<meta charset="UTF-8">`, acentos e `ç` podem ser escritos direto, sem entidade.

---

## 1.5 Comentários

```html
<!-- Isto é um comentário: não aparece na página -->
<p>Texto visível</p>
```

**Usos:**

- Explicar uma decisão do código.
- Desativar temporariamente um trecho.
- Marcar seções (`<!-- Início do menu -->`).

> [!warning] Regras
> - O comentário **fica visível no código-fonte** (qualquer pessoa vê com "Exibir código-fonte"). Nunca coloque senhas, chaves ou informações sensíveis.
> - Comentários **não podem ser aninhados**.
> - Comente o *porquê*, não o óbvio.

---

## 1.6 Whitespace (espaços em branco)

O navegador **colapsa** qualquer sequência de espaços, tabs e quebras de linha em **um único espaço**.

```html
<p>Linha    com     muitos
espaços e
quebras.</p>
```

Resultado: *Linha com muitos espaços e quebras.*

**Consequências:**

- A **indentação** do código serve só para humanos. Indente à vontade (convenção: 2 ou 4 espaços).
- Para controlar espaço de verdade:

| Necessidade | Solução |
|-------------|---------|
| Quebra de linha dentro do texto | `<br>` |
| Preservar espaços e quebras exatamente | `<pre>` (Bloco 2) |
| Espaço fixo pontual | `&nbsp;` |
| Espaçamento de layout | CSS (Bloco 7) |

---

## 1.7 Estrutura básica de um documento

Todo documento HTML segue este esqueleto:

```html
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Portfólio de um estudante de Engenharia de Software.">
    <title>Meu Portfólio</title>
  </head>
  <body>
    <h1>Olá, mundo!</h1>
    <p>Minha primeira página.</p>
  </body>
</html>
```

### `<!DOCTYPE html>`

- Declaração (não é uma tag HTML comum) que diz ao navegador para usar o **modo padrão** (*standards mode*).
- Sem ela, o navegador entra em **quirks mode** e pode renderizar de forma inconsistente.
- Deve ser a **primeira linha** do arquivo.

### `<html>`

- É a **raiz** do documento: tudo fica dentro dela.
- O atributo `lang="pt-BR"` informa o idioma. Ele ajuda **leitores de tela** (pronúncia correta), **tradutores automáticos** e **SEO**.

### `<head>`

- Guarda **metadados** e recursos de apoio. **Nada dentro dele aparece na página** (exceto o `<title>` na aba do navegador).
- Costuma conter: `meta`, `title`, `link` (CSS), `style`, `script`.

### `<meta>`

Elemento vazio que descreve o documento. Os três essenciais:

| Meta | Função |
|------|--------|
| `<meta charset="UTF-8">` | Codificação de caracteres. Coloque logo no início do `head`; evita acentos quebrados ("PortfÃ³lio") |
| `<meta name="viewport" content="width=device-width, initial-scale=1.0">` | Faz a página se ajustar à largura de celulares |
| `<meta name="description" content="...">` | Resumo da página, usado por buscadores (veja SEO, Bloco 8) |

### `<body>`

- Contém **tudo o que o usuário vê**: textos, imagens, links, formulários.

### Resumo visual da árvore

```
html
├── head
│   ├── meta (charset)
│   ├── meta (viewport)
│   ├── meta (description)
│   └── title
└── body
    ├── h1
    └── p
```

---

## 1.8 Erros comuns

| Erro | Sintoma | Correção |
|------|---------|----------|
| Esquecer `<!DOCTYPE html>` | Layout estranho (quirks mode) | Primeira linha do arquivo |
| Sem `<meta charset="UTF-8">` | Acentos viram símbolos | Adicionar no `head` |
| Esquecer `lang` | Leitor de tela lê com sotaque errado | `<html lang="pt-BR">` |
| Tags fechadas fora de ordem | Comportamento imprevisível | Fechar na ordem inversa |
| Maiúsculas/minúsculas no nome de arquivo | Imagem some após publicar | Padronizar em minúsculas |
| `<` solto no texto | Texto desaparece | Usar `&lt;` |
| Informação sensível em comentário | Vazamento no código-fonte | Nunca comentar segredos |

---

## 1.9 Resumo rápido (cheat sheet)

- HTML = **estrutura e significado**, interpretado pelo navegador em uma árvore (DOM).
- Elemento = abertura + conteúdo + fechamento; atributos `nome="valor"` na abertura.
- Elementos vazios: `br`, `hr`, `img`, `input`, `meta`, `link`.
- Tags e atributos **não** diferenciam caixa; `id`, `class`, caminhos e entidades **diferenciam**.
- Entidades: `&lt;` `&gt;` `&amp;` `&quot;` `&nbsp;`.
- Comentário: `<!-- -->` (visível no código-fonte).
- Whitespace é colapsado; use `<br>`, `<pre>` ou CSS.
- Esqueleto: `DOCTYPE` → `html[lang]` → `head` (`meta charset`, `meta viewport`, `title`) → `body`.

---

## 1.10 Prática do bloco

### Parte A: prever a saída (sem rodar o código)

Para cada trecho, escreva o que o navegador mostra e **por quê**:

```html
<!-- 1 -->
<p>Eu     amo
programar.</p>

<!-- 2 -->
<p>Use a tag <p> para parágrafos.</p>

<!-- 3 -->
<p>Preço: 5 &lt; 10 &amp; 10 &gt; 5</p>
```

Depois abra no navegador e compare com a sua previsão.

### Parte B: Projeto contínuo, passo 1

Crie a pasta `portfolio/` com um arquivo `index.html` que atenda:

**Requisitos**
1. `<!DOCTYPE html>` na primeira linha.
2. `<html>` com o idioma correto.
3. No `head`: charset UTF-8, viewport, uma `description` de uma frase e um `title` com o seu nome.
4. No `body`: apenas um texto de boas-vindas (as tags de texto entram no Bloco 2).
5. Pelo menos **dois comentários** explicando decisões (não o óbvio).
6. Uma frase que mostre `<p>` como texto usando entidades.

**Critérios de conclusão**
- Abre sem acentos quebrados.
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- Está em um repositório Git com um commit descritivo.

**Entrega:** cole aqui o código e eu reviso, priorizando o que for mais importante.

---

Próximo: Bloco 2 — Texto e agrupamento
