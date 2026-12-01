---
tags: [html, estudo, bloco-3]
aliases: [HTML - Bloco 3]
---

# Bloco 3 — Listas e tabelas

Voltar ao [[html-00-indice]] · Anterior: [[html-02-texto-e-agrupamento]]

**Neste bloco:**
- Listas ordenadas (`ol`), não ordenadas (`ul`), de definição (`dl`) e aninhadas.
- Tabelas: `table`, `caption`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td`, `colspan` e `rowspan`.

**Ao terminar, você será capaz de:** escolher o tipo certo de lista para cada conteúdo, aninhar listas sem erro de estrutura e montar tabelas de dados acessíveis.

> [!tip] A pergunta que decide tudo
> Lista ou tabela? **Lista** organiza itens em **uma dimensão** (uma sequência de coisas). **Tabela** organiza dados em **duas dimensões** (linhas × colunas, onde cada célula se relaciona com um cabeçalho de linha e um de coluna).

---

## 3.1 Listas não ordenadas: `ul`

Usada quando a **ordem dos itens não importa**. Cada item é um `<li>` (*list item*).

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

**Regras de estrutura:**
- Os **filhos diretos** de `ul` devem ser apenas `<li>`. Texto solto ou outras tags diretamente dentro do `ul` são erro.
- O conteúdo do `li` pode ser qualquer coisa: texto, links, imagens, até outras listas.

**Usos reais:** itens de menu (um `nav` com `ul` é o padrão da web), lista de recursos, tags, links relacionados.

---

## 3.2 Listas ordenadas: `ol`

Usada quando a **ordem importa**: passos de uma receita, ranking, instruções.

```html
<ol>
  <li>Criar a pasta do projeto</li>
  <li>Criar o arquivo index.html</li>
  <li>Abrir no navegador</li>
</ol>
```

**Atributos úteis:**

| Atributo | Em quem | O que faz | Exemplo |
|----------|---------|-----------|---------|
| `type` | `ol` | Estilo da numeração: `1`, `a`, `A`, `i`, `I` | `<ol type="A">` → A, B, C |
| `start` | `ol` | Número inicial | `<ol start="5">` → 5, 6, 7 |
| `reversed` | `ol` | Contagem regressiva (atributo booleano) | `<ol reversed>` → 3, 2, 1 |
| `value` | `li` | Força o número de **um item** | `<li value="10">` |

```html
<!-- Top 3 em contagem regressiva -->
<ol reversed>
  <li>Terceiro lugar</li>
  <li>Segundo lugar</li>
  <li>Primeiro lugar</li>
</ol>
```

> [!note] Estilo é com CSS
> Para trocar bolinhas, numeração ou removê-las, o caminho moderno é a propriedade CSS `list-style`. Mesmo sem as bolinhas visíveis, o HTML continua dizendo "isto é uma lista", e leitores de tela anunciam a quantidade de itens.

---

## 3.3 Listas de definição: `dl`, `dt`, `dd`

Para pares **termo → descrição**: glossários, perguntas e respostas, metadados (rótulo e valor).

| Tag | Papel |
|-----|-------|
| `<dl>` | A lista (*description list*) |
| `<dt>` | O **termo** (*description term*) |
| `<dd>` | A **descrição** (*description details*) |

```html
<dl>
  <dt>HTML</dt>
  <dd>Linguagem de marcação que define a estrutura da página.</dd>

  <dt>CSS</dt>
  <dd>Linguagem que define a aparência da página.</dd>
</dl>
```

- Um termo pode ter **várias descrições** (`dt` seguido de dois `dd`).
- Vários termos podem compartilhar **uma descrição** (dois `dt` seguidos de um `dd`).
- Para facilitar o estilo, é permitido envolver cada grupo `dt` + `dd` em um `<div>` dentro do `dl`.

```html
<dl>
  <div>
    <dt>Formação</dt>
    <dd>Engenharia de Software</dd>
  </div>
  <div>
    <dt>Foco</dt>
    <dd>Desenvolvimento e IA</dd>
  </div>
</dl>
```

---

## 3.4 Listas aninhadas

Uma lista dentro de outra, para representar **hierarquia**.

> [!warning] O erro mais comum de listas
> A lista interna vai **dentro de um `<li>`**, nunca diretamente dentro do `ul`/`ol`.

```html
<!-- Correto -->
<ul>
  <li>Front-end
    <ul>
      <li>HTML</li>
      <li>CSS</li>
    </ul>
  </li>
  <li>Back-end
    <ul>
      <li>Python</li>
    </ul>
  </li>
</ul>

<!-- Errado: ul diretamente dentro de ul -->
<ul>
  <li>Front-end</li>
  <ul>
    <li>HTML</li>
  </ul>
</ul>
```

Você pode **misturar tipos**: uma `ol` com `ul` dentro de um passo, por exemplo.

```html
<ol>
  <li>Instalar as ferramentas
    <ul>
      <li>Editor de código</li>
      <li>Git</li>
    </ul>
  </li>
  <li>Criar o repositório</li>
</ol>
```

---

## 3.5 Tabelas: a estrutura

Tabela serve para **dados tabulares**: informação que só faz sentido em linhas e colunas.

### Peças principais

| Tag | Significado |
|-----|-------------|
| `<table>` | A tabela |
| `<tr>` | Uma linha (*table row*) |
| `<th>` | Célula de **cabeçalho** (*table header*): negrito e centralizada por padrão |
| `<td>` | Célula de **dado** (*table data*) |
| `<caption>` | **Título** da tabela (primeiro filho de `table`) |
| `<thead>` | Agrupa as linhas de cabeçalho |
| `<tbody>` | Agrupa as linhas do corpo |
| `<tfoot>` | Agrupa a linha de rodapé (totais, resumos) |

### Tabela completa

```html
<table>
  <caption>Minhas habilidades por nível</caption>
  <thead>
    <tr>
      <th scope="col">Tecnologia</th>
      <th scope="col">Nível</th>
      <th scope="col">Horas de estudo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">HTML</th>
      <td>Básico</td>
      <td>20</td>
    </tr>
    <tr>
      <th scope="row">Python</th>
      <td>Intermediário</td>
      <td>60</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td></td>
      <td>80</td>
    </tr>
  </tfoot>
</table>
```

### Detalhes importantes

- **`<caption>`** descreve a tabela para todos, e leitores de tela anunciam o título antes de ler os dados.
- **`scope`** diz ao leitor de tela a que o cabeçalho se refere: `scope="col"` (coluna) ou `scope="row"` (linha). Sem isso, quem não enxerga perde a relação entre dado e rótulo.
- Cada `tr` deve ter o **mesmo número de células** (somando `colspan`), senão a tabela fica torta.
- Por padrão, a tabela **não tem bordas**. Bordas, espaçamento e cores são feitos com CSS (`border`, `padding`, `border-collapse: collapse`). Atributos antigos como `border` e `cellpadding` na tag estão **obsoletos**.

---

## 3.6 Mesclando células: `colspan` e `rowspan`

| Atributo | O que faz |
|----------|-----------|
| `colspan="n"` | A célula ocupa **n colunas** |
| `rowspan="n"` | A célula ocupa **n linhas** |

```html
<table>
  <caption>Horário de estudos</caption>
  <thead>
    <tr>
      <th scope="col">Turno</th>
      <th scope="col" colspan="2">Dias</th>
    </tr>
    <tr>
      <th scope="col"></th>
      <th scope="col">Segunda</th>
      <th scope="col">Terça</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" rowspan="2">Noite</th>
      <td>HTML</td>
      <td>Python</td>
    </tr>
    <tr>
      <td>Revisão</td>
      <td>Projeto</td>
    </tr>
  </tbody>
</table>
```

> [!warning] Cuidado com a contagem
> Ao mesclar, as células "engolidas" **não devem ser escritas**. No exemplo, a segunda linha do corpo tem só 2 `td` porque `Noite` (`rowspan="2"`) já ocupa a primeira coluna.

> [!note] Tabelas complexas
> Quando há várias camadas de cabeçalho, `scope` pode não bastar. Existe o atributo `headers` (lista de `id` dos cabeçalhos relacionados), mas, se a tabela exigir isso, considere se não dá para simplificá-la ou dividi-la em duas.

---

## 3.7 Tabela não é ferramenta de layout

No passado, páginas inteiras eram montadas com tabelas para posicionar menu, conteúdo e rodapé. **Hoje isso é erro**: quebra a acessibilidade (leitores de tela leem como dados), não se adapta ao celular e dificulta a manutenção. Layout é trabalho do CSS (Flexbox e Grid, no Bloco 7 e na trilha de CSS).

**Tabelas largas no celular:** envolva a tabela em um contêiner com rolagem horizontal, para que a página não estoure:

```html
<div class="tabela-rolavel">
  <table> ... </table>
</div>
```

```css
.tabela-rolavel { overflow-x: auto; }
```

---

## 3.8 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| `ul` dentro de `ul` sem `li` | HTML inválido | Lista interna dentro de um `<li>` |
| Texto solto dentro de `ul`/`ol` | HTML inválido | Todo item em `<li>` |
| `ol` quando a ordem não importa (ou `ul` quando importa) | Semântica errada | Perguntar: "se eu embaralhar, muda o sentido?" |
| Usar `<br>` ou `•` digitado para "fazer uma lista" | Leitor de tela não reconhece lista | Usar `ul` com `li` |
| Tabela sem `th` | Cabeçalhos viram células comuns | Usar `th` com `scope` |
| Sem `caption` | Tabela sem título | Adicionar `caption` |
| Linhas com número diferente de células | Tabela torta | Contar células e `colspan` |
| Tabela para posicionar elementos da página | Inacessível e não responsiva | CSS Flexbox/Grid |
| Borda via atributo `border` | Obsoleto | CSS |

---

## 3.9 Resumo rápido (cheat sheet)

- **Lista:** sequência de itens (1D). **Tabela:** dados em linhas e colunas (2D).
- `ul` (sem ordem) · `ol` (com ordem; `type`, `start`, `reversed`, `li[value]`) · `dl` (`dt` termo + `dd` descrição).
- Filhos diretos de `ul`/`ol` = só `li`. **Lista aninhada vai dentro de um `li`.**
- Tabela: `table` > `caption`, `thead`/`tbody`/`tfoot` > `tr` > `th`/`td`.
- `th` com `scope="col"`/`"row"`; `caption` como título.
- `colspan` mescla colunas; `rowspan` mescla linhas (não escreva as células engolidas).
- Aparência (bordas, espaçamento) é com CSS. **Nunca** tabela para layout.

---

## 3.10 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. Qual o problema da estrutura abaixo, e como corrigir?

```html
<ul>
  <li>Frutas</li>
  <ul>
    <li>Maçã</li>
  </ul>
</ul>
```

2. Para cada conteúdo, qual tipo de lista você usaria (`ul`, `ol` ou `dl`) e **por quê**?
   - a) Passos para instalar o Git
   - b) Glossário de termos de programação
   - c) Itens do menu do site

3. Uma tabela de notas tem uma coluna "Aluno" e colunas de "Prova 1", "Prova 2". Quais células devem ser `th` e qual `scope` cada uma deve ter?

### Parte B: Projeto contínuo, passo 3

Evolua o `index.html` do portfólio.

**Requisitos**
1. Na seção **Projetos**: uma lista (`ul` ou `ol`, justifique a escolha em um comentário) com pelo menos 3 projetos. Pelo menos **um item** deve ter uma **lista aninhada** (por exemplo, as tecnologias usadas).
2. Na seção **Sobre mim**: uma lista de definição (`dl`) com pelo menos 3 pares (por exemplo: Formação, Objetivo, Tecnologias em estudo).
3. Uma **tabela de habilidades** com `caption`, `thead`, `tbody`, `th` com `scope` correto e pelo menos 4 linhas e 3 colunas (por exemplo: tecnologia, nível, tempo de estudo).
4. Em algum ponto, usar `colspan` **ou** `rowspan` com sentido real (por exemplo, uma linha de total ou um cabeçalho agrupado).
5. Transformar o menu de âncoras do passo 2 em uma lista (`ul` com `li` e links).
6. Envolver a tabela em um `div` com a classe `tabela-rolavel`.

**Critérios de conclusão**
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- Nenhum `ul`/`ol` com filho que não seja `li`.
- Todas as linhas da tabela somam o mesmo número de colunas.
- Commit descritivo no Git.

**Entrega:** cole o código e as respostas da Parte A. Eu reviso priorizando o que mais impacta.

---

Próximo: Bloco 4 — Mídia incorporada
