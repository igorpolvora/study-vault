---
tags: [html, estudo, bloco-4]
aliases: [HTML - Bloco 4]
---

# Bloco 4 — Mídia incorporada

Voltar ao [[html-00-indice]] · Anterior: [[html-03-listas-e-tabelas]]

**Neste bloco:**
- CSP (*Content Security Policy*)
- `iframe`
- `audio` e `video`
- Imagens: `img` vs `figure` e Priority Hints (`fetchpriority`)

**Ao terminar, você será capaz de:** incorporar imagem, áudio, vídeo e conteúdo externo de forma **acessível, rápida e segura**, e controlar de onde sua página aceita carregar recursos.

> [!tip] A ideia central do bloco
> Toda mídia é um **recurso externo**: um arquivo separado que o navegador precisa baixar. Isso traz três preocupações que atravessam o bloco inteiro:
> 1. **Acessibilidade:** quem não vê ou não ouve também precisa do conteúdo.
> 2. **Desempenho:** mídia é o que mais pesa na página.
> 3. **Segurança:** carregar coisa de fora é abrir uma porta.

---

## 4.1 Imagens: `<img>`

Elemento vazio (sem tag de fechamento) que insere uma imagem.

```html
<img src="img/foto-perfil.jpg" alt="Maria sorrindo em frente a um computador" width="400" height="300">
```

### Atributos essenciais

| Atributo | Função |
|----------|--------|
| `src` | Caminho ou URL da imagem (**obrigatório**) |
| `alt` | **Texto alternativo**, lido por leitores de tela e exibido se a imagem falhar (**obrigatório**) |
| `width` / `height` | Dimensões em pixels, **sem unidade** |
| `loading` | `lazy` adia o carregamento até a imagem se aproximar da tela |
| `decoding` | `async` permite decodificar sem travar a renderização |
| `fetchpriority` | Dica de prioridade de download (veja 4.2) |

### Texto alternativo (`alt`): como escrever

| Situação | O que fazer | Exemplo |
|----------|-------------|---------|
| Imagem **informativa** | Descrever o conteúdo/função em uma frase curta | `alt="Gráfico de barras: Python lidera com 60 horas de estudo"` |
| Imagem **decorativa** (enfeite) | `alt=""` vazio, para o leitor de tela pular | `<img src="linha.png" alt="">` |
| Imagem dentro de **link** | Descrever o **destino** | `alt="Ir para a página inicial"` |

> [!warning] Regras do `alt`
> - **Nunca omita** o atributo. Sem `alt`, o leitor de tela pode ler o nome do arquivo ("IMG underline 2043 ponto jpg").
> - Não comece com "imagem de" ou "foto de" (o leitor de tela já avisa que é imagem).
> - `alt=""` (vazio) é **diferente** de sem `alt`: o primeiro diz "ignore", o segundo é um erro.

### Por que `width` e `height`?

Com as dimensões declaradas, o navegador **reserva o espaço antes da imagem chegar**. Sem elas, a página "pula" quando a imagem carrega (*layout shift*), o que irrita o usuário e prejudica métricas de qualidade. As proporções informadas permitem que o CSS (`max-width: 100%; height: auto;`) deixe a imagem responsiva sem perder a reserva.

### Formatos

| Formato | Quando usar |
|---------|-------------|
| JPEG | Fotos |
| PNG | Imagens com transparência ou texto nítido |
| WebP / AVIF | Substitutos modernos, bem menores para a mesma qualidade |
| SVG | Ícones e logos (vetorial, escala sem perder qualidade) |

---

## 4.2 `img` vs `figure`, e Priority Hints

### `figure` e `figcaption`

`<figure>` representa um **conteúdo autocontido** que é referenciado pelo texto principal, mas que poderia ser movido (para um apêndice, por exemplo) sem prejudicar o sentido. Pode ser imagem, diagrama, trecho de código, citação. O `<figcaption>` é a **legenda** dele.

```html
<figure>
  <img src="img/arquitetura.png" alt="Diagrama com três caixas: navegador, servidor e banco de dados, ligadas por setas" width="600" height="320">
  <figcaption>Figura 1: Fluxo básico de uma requisição web.</figcaption>
</figure>
```

### Quando usar cada um

| | `<img>` sozinha | `<figure>` + `<img>` |
|---|---|---|
| Quando | A imagem é parte do fluxo do texto ou decorativa | A imagem é um item **referenciável** e tem legenda |
| Legenda | Não | Sim, com `figcaption` |
| Exemplos | Logo, ícone, foto em um cartão | Gráfico numerado, diagrama, foto com crédito |

> [!note] `alt` e `figcaption` não são a mesma coisa
> - `alt` = **substitui** a imagem para quem não a vê. 
> - `figcaption` = **complementa** a imagem para todos.
> Não repita o mesmo texto nos dois.

### Priority Hints: `fetchpriority`

O navegador decide sozinho a ordem de download dos recursos. O atributo `fetchpriority` é uma **dica** (não uma ordem) para ajustar essa ordem.

| Valor | Efeito |
|-------|--------|
| `high` | Este recurso é mais importante que o normal |
| `low` | Este recurso pode esperar |
| `auto` | Deixa o navegador decidir (padrão) |

```html
<!-- Imagem principal, visível logo na abertura: prioridade alta -->
<img src="img/hero.jpg" alt="Capa do portfólio" width="1200" height="600" fetchpriority="high">

<!-- Imagem lá embaixo na página: carrega só quando chegar perto e com prioridade baixa -->
<img src="img/projeto3.jpg" alt="Captura de tela do projeto 3" width="600" height="400"
     loading="lazy" fetchpriority="low">
```

**Regras de ouro:**

- Use `fetchpriority="high"` **só na imagem mais importante da primeira tela** (geralmente o maior elemento visível ao abrir a página, que influencia a métrica LCP). Se tudo é prioridade, nada é.
- **Nunca use `loading="lazy"` em imagem que aparece na primeira tela.** Atrasar justamente a imagem principal piora a experiência.
- Funciona em `img`, `link` e `script`. Navegadores que não suportam simplesmente ignoram, sem quebrar nada.

---

## 4.3 Áudio: `<audio>`

```html
<audio controls>
  <source src="audio/apresentacao.mp3" type="audio/mpeg">
  <source src="audio/apresentacao.ogg" type="audio/ogg">
  Seu navegador não suporta áudio. <a href="audio/apresentacao.mp3">Baixe o arquivo</a>.
</audio>
```

- Sem o atributo `controls`, **o player não aparece**.
- Vários `<source>`: o navegador usa o **primeiro formato que consegue tocar**. O texto dentro do `<audio>` é o *fallback* para navegadores sem suporte.
- Formatos comuns: MP3 (`audio/mpeg`), OGG (`audio/ogg`), WAV (`audio/wav`), AAC/M4A.

### Atributos

| Atributo | Função |
|----------|--------|
| `controls` | Mostra os controles do navegador |
| `autoplay` | Toca sozinho ao carregar |
| `loop` | Repete ao terminar |
| `muted` | Começa sem som |
| `preload` | `none` (não baixa nada), `metadata` (só duração e informações), `auto` (pode baixar tudo) |

> [!warning] Autoplay
> Navegadores **bloqueiam** áudio com autoplay sem interação do usuário, e áudio automático atrapalha quem usa leitor de tela. Evite.

> [!note] Acessibilidade
> Para áudio com fala, ofereça uma **transcrição em texto** perto do player.

---

## 4.4 Vídeo: `<video>`

```html
<video controls width="640" height="360" poster="img/capa-video.jpg" preload="metadata">
  <source src="video/apresentacao.mp4" type="video/mp4">
  <source src="video/apresentacao.webm" type="video/webm">
  <track kind="subtitles" src="video/legendas-pt.vtt" srclang="pt-BR" label="Português" default>
  Seu navegador não suporta vídeo. <a href="video/apresentacao.mp4">Baixe o arquivo</a>.
</video>
```

### Atributos

| Atributo | Função |
|----------|--------|
| `controls` | Mostra os controles |
| `width` / `height` | Dimensões (reservam espaço, como na imagem) |
| `poster` | Imagem exibida **antes** de dar play |
| `preload` | `none` / `metadata` / `auto`: quanto baixar antes do play |
| `autoplay` | Só funciona de forma confiável com `muted` |
| `muted` | Sem som (necessário para autoplay) |
| `loop` | Repete |
| `playsinline` | Em iPhones, toca na própria página em vez de abrir em tela cheia |

### Legendas com `<track>`

| Atributo | Função |
|----------|--------|
| `kind` | `subtitles`, `captions` (inclui sons e falas, para surdos), `descriptions` etc. |
| `src` | Arquivo de legenda em formato **WebVTT** (`.vtt`) |
| `srclang` | Idioma da legenda |
| `label` | Nome exibido no menu |
| `default` | Liga esta legenda automaticamente |

### Boas práticas

- **Formatos:** MP4 (codec H.264) tem compatibilidade quase universal; WebM é alternativa moderna e leve.
- **Peso:** vídeo é o recurso mais pesado. Use `preload="metadata"` e comprima o arquivo. Para vídeos longos, hospedar em plataforma e incorporar via `iframe` costuma ser melhor.
- **Autoplay com som é má prática.** Se precisar de vídeo decorativo automático: `autoplay muted loop playsinline`.
- **Acessibilidade:** forneça legendas (`track`) e, quando fizer sentido, transcrição.

---

## 4.5 `<iframe>`: incorporar outra página

O `iframe` (*inline frame*) mostra **outra página web dentro da sua**. É como os vídeos do YouTube e mapas do Google Maps são embutidos.

```html
<iframe
  src="https://www.youtube-nocookie.com/embed/ID_DO_VIDEO"
  title="Apresentação do meu portfólio em vídeo"
  width="560"
  height="315"
  loading="lazy"
  allowfullscreen>
</iframe>
```

*(Troque `ID_DO_VIDEO` pelo identificador real do vídeo.)*

### Atributos

| Atributo | Função |
|----------|--------|
| `src` | URL da página incorporada |
| `title` | **Obrigatório na prática**: descreve o conteúdo para leitores de tela |
| `width` / `height` | Dimensões |
| `loading="lazy"` | Só carrega quando se aproxima da tela |
| `allow` | Libera recursos do navegador para o conteúdo (câmera, tela cheia etc.) |
| `allowfullscreen` | Permite tela cheia |
| `referrerpolicy` | Controla qual informação de origem é enviada |
| `sandbox` | **Restringe** o que o conteúdo incorporado pode fazer |
| `srcdoc` | HTML escrito direto no atributo, em vez de `src` |

### Segurança

Incorporar conteúdo de terceiros significa **rodar código que não é seu dentro da sua página**. Por isso:

- Incorpore apenas **fontes confiáveis**, preferindo `https`.
- Use **`sandbox`** em conteúdo não confiável. Sem valor, o `sandbox` bloqueia tudo (scripts, formulários, popups); você libera só o necessário:

```html
<iframe src="https://exemplo.com/widget" title="Widget de exemplo"
        sandbox="allow-scripts allow-forms"></iframe>
```

> [!warning] Combinação perigosa
> `allow-scripts` + `allow-same-origin` **no mesmo `sandbox`** de conteúdo da sua própria origem permite que o conteúdo remova o próprio sandbox. Evite essa combinação.

- **Nem todo site aceita ser incorporado.** Muitos enviam cabeçalhos (`X-Frame-Options` ou a diretiva `frame-ancestors` de CSP) proibindo isso, para impedir *clickjacking* (enganar o usuário para clicar em algo escondido). Se o iframe aparece em branco, esse é um dos motivos mais comuns; confira o console do navegador.

---

## 4.6 CSP: *Content Security Policy*

A **CSP** é uma regra que **sua página declara ao navegador** dizendo: "só aceite carregar recursos destas origens". Ela reduz o estrago de ataques como **XSS** (injeção de script malicioso): mesmo que alguém consiga injetar um `<script>` de um site atacante, o navegador recusa carregá-lo.

### Como declarar

**1) Por cabeçalho HTTP (forma preferida, configurada no servidor):**

```
Content-Security-Policy: default-src 'self'; img-src 'self' https://imagens.exemplo.com; media-src 'self'; frame-src https://www.youtube-nocookie.com
```

**2) Por `<meta>` (quando você não controla o servidor, como em hospedagens estáticas simples):**

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; img-src 'self' https://imagens.exemplo.com; media-src 'self'; frame-src https://www.youtube-nocookie.com">
```

> [!note] Limitações do `<meta>`
> Algumas diretivas **não funcionam** via `<meta>`, como `frame-ancestors` (quem pode incorporar **você**) e `sandbox`. Para elas é preciso usar o cabeçalho HTTP.

### Diretivas principais

| Diretiva | Controla a origem de... |
|----------|-------------------------|
| `default-src` | Tudo que não tiver diretiva específica (a "regra geral") |
| `img-src` | Imagens |
| `media-src` | `audio` e `video` |
| `frame-src` | O que **sua página** pode incorporar em `iframe` |
| `frame-ancestors` | Quem pode incorporar **sua página** em iframe (só por cabeçalho) |
| `script-src` | Scripts |
| `style-src` | CSS |
| `font-src` | Fontes |
| `connect-src` | Requisições feitas por JavaScript (`fetch`, etc.) |

### Valores de origem

| Valor | Significado |
|-------|-------------|
| `'self'` | A mesma origem da página (com aspas simples) |
| `'none'` | Nada permitido |
| `https://dominio.com` | Aquele domínio específico |
| `https:` | Qualquer origem HTTPS |
| `data:` | Recursos embutidos como `data:` URI |
| `'unsafe-inline'` | Permite `<script>`/`style` inline (**enfraquece muito a proteção**) |

### Como depurar

Se algo **sumiu** depois de adicionar uma CSP (imagem, vídeo, fonte), o navegador bloqueou. A causa aparece no **Console** das Ferramentas do Desenvolvedor (F12), com mensagem do tipo *"Refused to load ... because it violates the following Content Security Policy directive..."*. Existe também o modo **Report-Only** (`Content-Security-Policy-Report-Only`), que só relata violações sem bloquear, útil para testar antes de aplicar.

> [!warning] Conexão com os próximos blocos
> Uma CSP rígida bloqueia **scripts e estilos inline** (o `style="..."` e `<script>` direto no HTML). Isso é mais um motivo para, a partir do Bloco 7, preferir **arquivos externos** de CSS e JavaScript.

---

## 4.7 Acessibilidade e desempenho: tabela-resumo

| Mídia | Acessibilidade | Desempenho |
|-------|----------------|-----------|
| `img` | `alt` descritivo (ou `alt=""` se decorativa) | `width`/`height`, formato moderno, `loading="lazy"` abaixo da dobra |
| `audio` | Transcrição | `preload="metadata"` ou `none` |
| `video` | Legendas (`track`) e controles | `poster`, `preload="metadata"`, arquivo comprimido |
| `iframe` | `title` obrigatório | `loading="lazy"` |

---

## 4.8 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| `<img>` sem `alt` | Leitor de tela lê o nome do arquivo | `alt` descritivo ou `alt=""` |
| `alt` repetindo a legenda | Informação duplicada | `alt` descreve, `figcaption` complementa |
| Sem `width`/`height` | Página "pula" ao carregar | Declarar dimensões |
| `loading="lazy"` na imagem principal | Primeira tela demora | Lazy só abaixo da dobra |
| `fetchpriority="high"` em várias imagens | Perde o efeito | Só na imagem mais importante |
| `<audio>`/`<video>` sem `controls` | Player invisível | Adicionar `controls` |
| Autoplay com som | Bloqueado e irritante | `muted` ou sem autoplay |
| `iframe` sem `title` | Inacessível | Descrever o conteúdo |
| `iframe` em branco | Site proíbe incorporação | Ver console; usar o link de embed oficial |
| CSP muito rígida sem testar | Recursos somem | Testar com Report-Only e conferir o console |
| `'unsafe-inline'` por conveniência | Anula a proteção | Mover scripts e estilos para arquivos |
| Dependência de `<meta>` para `frame-ancestors` | Não funciona | Usar cabeçalho HTTP |

---

## 4.9 Resumo rápido (cheat sheet)

- `img`: `src` + `alt` obrigatórios; `width`/`height` evitam salto; `loading="lazy"` abaixo da dobra.
- `figure` + `figcaption` para conteúdo **legendado e referenciável**; `alt` ≠ legenda.
- `fetchpriority`: `high` só na imagem principal da primeira tela, `low` para o que pode esperar. É dica, não ordem.
- `audio`/`video`: `controls`, vários `source`, texto de fallback, `preload`, `poster`, `track` para legendas.
- Autoplay: só `muted`; evite.
- `iframe`: `title` obrigatório, `loading="lazy"`, `sandbox` para conteúdo não confiável.
- CSP: lista de origens permitidas (`default-src`, `img-src`, `media-src`, `frame-src`...); por cabeçalho (ideal) ou `<meta>` (limitado); depure pelo console.

---

## 4.10 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. Qual o problema de cada imagem?

```html
<img src="logo.png">
<img src="enfeite.png" alt="imagem de uma linha decorativa azul">
<img src="hero.jpg" alt="Capa" loading="lazy">   <!-- é a imagem principal da página -->
```

2. Você incorporou um mapa por `iframe` e ele aparece **em branco**. Cite duas causas possíveis e onde você investigaria.

3. Sua página tem esta CSP e uma imagem de `https://cdn.exemplo.com/foto.jpg` não aparece. Por quê?

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'">
```

### Parte B: Projeto contínuo, passo 4

Evolua o `index.html` do portfólio.

**Requisitos**
1. Uma **imagem principal** (sua foto ou uma ilustração) na primeira tela, com `alt` adequado, `width`/`height` e `fetchpriority="high"`.
2. Pelo menos **duas imagens** de projetos (capturas de tela), com `loading="lazy"`, e uma delas dentro de `figure` com `figcaption`.
3. Uma imagem **decorativa** com `alt=""` (se não tiver nenhuma, escolha um enfeite simples).
4. Um **vídeo de apresentação**: pode ser um arquivo curto e leve em `video` (com `controls`, `poster` e `preload="metadata"`) **ou** um `iframe` de um vídeo seu (com `title` e `loading="lazy"`). Se não tiver vídeo ainda, grave 30 segundos se apresentando.
5. Uma **CSP via `<meta>`** no `head`, liberando só `'self'` e as origens que você realmente usa (por exemplo, o domínio do embed do vídeo em `frame-src`).
6. Organizar os arquivos nas pastas `img/` (e `video/`, se usar).

**Critérios de conclusão**
- Abra o **Console (F12)** e confirme que **não há erros de CSP**.
- Na aba **Rede (Network)**, verifique que as imagens abaixo da dobra só carregam ao rolar a página.
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- Nenhuma imagem sem `alt`.
- Commit descritivo no Git (atenção: evite arquivos de vídeo muito grandes no repositório).

**Entrega:** cole o código e as respostas da Parte A. Eu reviso priorizando o que mais impacta.

---

Próximo: Bloco 5 — Formulários
