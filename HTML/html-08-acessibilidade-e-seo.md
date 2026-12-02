---
tags: [html, estudo, bloco-8]
aliases: [HTML - Bloco 8]
---

# Bloco 8 — Acessibilidade e SEO básico

Voltar ao [[html-00-indice]] · Anterior: [[html-07-estilo-e-javascript]]

**Neste bloco:**
- Acessibilidade: princípios, teclado, contraste, ARIA e testes
- SEO básico: o que o HTML faz pelos buscadores
- **Fechamento da trilha:** publicação e entrega do projeto final

**Ao terminar, você será capaz de:** auditar uma página quanto à acessibilidade com ferramentas **e** com teclado/leitor de tela, preparar o `head` para buscadores e redes sociais, e publicar o portfólio.

> [!tip] A ideia central do bloco
> Acessibilidade e SEO têm a **mesma raiz**: um HTML **bem estruturado e descritivo**. Quem ajuda o leitor de tela a entender a página ajuda também o buscador, e quase tudo o que você aprendeu nos blocos 1 a 7 já era isso. Este bloco **fecha as lacunas** e ensina a **verificar**.

---

## PARTE 1: ACESSIBILIDADE

## 8.1 O que é e por que importa

**Acessibilidade web** é garantir que **qualquer pessoa** consiga perceber, navegar e usar o seu site, inclusive quem tem deficiência visual, auditiva, motora ou cognitiva, e também quem está em situação temporária (braço engessado, sol forte na tela, internet lenta, celular em uma mão).

| Por quê | Detalhe |
|---------|---------|
| **Pessoas** | Uma parcela grande da população tem alguma deficiência; barreiras no site excluem essas pessoas de serviços e oportunidades |
| **Qualidade** | Páginas acessíveis costumam ser mais rápidas, mais claras e melhores para buscadores |
| **Mercado e lei** | Empresas e órgãos públicos têm obrigações (no Brasil, a LBI, Lei nº 13.146/2015, e o eMAG para governo); vale conhecer o tema com mais profundidade em projetos profissionais |
| **Portfólio** | Em processo seletivo, mostrar que você pensa em acessibilidade é diferencial |

### O padrão de referência: WCAG

As **WCAG** (*Web Content Accessibility Guidelines*) são o padrão internacional. Elas se organizam em **4 princípios (POUR)** e **3 níveis de conformidade** (A, AA, AAA). O alvo usual de projetos é o **nível AA**.

| Princípio | Significa | Exemplos |
|-----------|-----------|----------|
| **P**erceptível | A informação pode ser percebida por mais de um sentido | `alt` em imagens, legendas em vídeo, contraste |
| **O**perável | Dá para usar sem mouse e sem pressa | Navegação por teclado, foco visível, sem armadilhas |
| **C**ompreensível | Conteúdo e comportamento são previsíveis | `lang`, rótulos claros, erros que explicam a correção |
| **R**obusto | Funciona com tecnologias assistivas e navegadores diferentes | HTML válido, semântica, ARIA correto |

---

## 8.2 O que você já tem (e onde viu)

Boa parte da acessibilidade vem de **usar HTML corretamente**:

| Prática | Onde foi visto |
|---------|----------------|
| `lang` no `<html>` | Bloco 1 |
| Hierarquia de títulos sem saltos, links com texto descritivo | Bloco 2 |
| `caption` e `th`/`scope` em tabelas | Bloco 3 |
| `alt`, `title` no `iframe`, legendas, transcrição | Bloco 4 |
| `label`, `fieldset`/`legend`, erros claros | Bloco 5 |
| Landmarks (`header`, `nav`, `main`...), link "Pular para o conteúdo" | Bloco 6 |
| CSS responsivo, `button type="button"` | Bloco 7 |

---

## 8.3 Teclado: o teste mais barato e mais revelador

Muita gente **não usa mouse**: usuários de leitor de tela, pessoas com limitação motora, quem usa teclado por preferência.

| Tecla | Função |
|-------|--------|
| `Tab` / `Shift+Tab` | Avança / volta entre elementos interativos |
| `Enter` | Ativa link e botão |
| `Espaço` | Ativa botão e marca checkbox |
| `Setas` | Troca opção de radio, `select`, menus |
| `Esc` | Fecha diálogos e menus |

**Regras:**

- Tudo que é clicável deve ser **alcançável e acionável pelo teclado**. Links (`a[href]`) e `button` já são por padrão; **`div` clicável não é**.
- **O foco precisa ser visível.** Nunca faça `outline: none` sem colocar outro indicador no lugar:

```css
:focus-visible {
  outline: 3px solid #1a73e8;
  outline-offset: 2px;
}
```

(`:focus-visible` mostra o foco principalmente para quem navega por teclado.)

- A ordem do `Tab` deve seguir a **ordem visual e lógica**, que é a ordem do HTML. Evite `tabindex` positivo (`tabindex="3"`).
- `tabindex="0"` coloca no fluxo um elemento que não é focável; `tabindex="-1"` permite foco **só por JavaScript** (útil para mover o foco). Use o mínimo possível.
- **Sem "armadilhas de teclado":** o usuário não pode ficar preso em um componente.

### Link "Pular para o conteúdo"

Já foi pedido no passo 6. Ele permite que quem usa teclado **pule o menu** a cada página:

```html
<body>
  <a class="pular" href="#principal">Pular para o conteúdo</a>
  <!-- header, nav... -->
  <main id="principal">...</main>
</body>
```

```css
.pular {
  position: absolute;
  left: -9999px;
}
.pular:focus {
  left: 1rem;
  top: 1rem;
  background: #fff;
  padding: 0.5rem 1rem;
}
```

---

## 8.4 Contraste e cor

| Elemento | Contraste mínimo (WCAG AA) |
|----------|----------------------------|
| Texto normal | **4,5 : 1** |
| Texto grande (a partir de ~24px, ou ~18,7px em negrito) | **3 : 1** |
| Componentes de interface (bordas de campos, ícones) | **3 : 1** |

- **Nunca use só a cor** para transmitir informação ("os campos em vermelho têm erro"). Combine com texto, ícone ou forma.
- Teste com ferramentas: aba **Estilos** do DevTools (mostra a razão de contraste ao inspecionar a cor) ou o *WebAIM Contrast Checker*.
- Cinza claro sobre branco (como `#999` sobre `#fff`) é um clássico **reprovado**.
- O texto deve **poder ser ampliado até 200%** sem quebrar o layout (use `rem`, não `px` fixo, para fontes).
- **Alvos de toque:** botões e links pequenos demais são difíceis de acertar. O mínimo da WCAG 2.2 (AA) é 24×24 px CSS; o recomendado para dedos é ~44×44 px.

### Movimento

Respeite quem configurou o sistema para **reduzir animações**:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
  }
}
```

---

## 8.5 ARIA: usar pouco e bem

**ARIA** (*Accessible Rich Internet Applications*) é um conjunto de atributos que **complementa** o HTML para tecnologias assistivas.

> [!warning] A primeira regra do ARIA
> **Se existe um elemento HTML nativo com o comportamento que você precisa, use-o em vez de ARIA.** ARIA **não** adiciona comportamento (teclado, foco): só **muda o que o leitor de tela anuncia**. Um ARIA errado é **pior** que nenhum.

```html
<!-- Ruim: precisa de role, tabindex, tratamento de Enter e Espaço, estilo de foco... -->
<div role="button" tabindex="0">Enviar</div>

<!-- Bom: tudo isso já vem pronto -->
<button type="button">Enviar</button>
```

### Os três tipos de atributo

| Tipo | Exemplos | Função |
|------|----------|--------|
| **Role** (papel) | `role="dialog"`, `role="alert"`, `role="status"` | Diz **o que o elemento é** quando não há tag nativa |
| **Propriedade** | `aria-label`, `aria-labelledby`, `aria-describedby` | Dá **nome e descrição** |
| **Estado** | `aria-expanded`, `aria-pressed`, `aria-current`, `aria-hidden`, `aria-live` | Informa **como está agora** (muda com JavaScript) |

### Os atributos mais úteis no dia a dia

| Atributo | Para quê | Exemplo |
|----------|----------|---------|
| `aria-label` | Nome quando **não há texto visível** | `<button aria-label="Fechar menu">✕</button>` |
| `aria-labelledby` | Nome a partir de **outro elemento** (pelo `id`) | `<section aria-labelledby="t-projetos">` |
| `aria-describedby` | Descrição adicional (ex.: ajuda/erro de campo) | `<input aria-describedby="ajuda-senha">` |
| `aria-expanded` | Menu/acordeão aberto (`true`) ou fechado (`false`) | `<button aria-expanded="false">` |
| `aria-pressed` | Botão de alternância ligado/desligado | O botão de tema do Bloco 7 |
| `aria-current` | Item atual de um conjunto | `<a href="/" aria-current="page">` |
| `aria-live` | Anuncia **mudanças dinâmicas** | `<p aria-live="polite">` |
| `aria-hidden="true"` | **Esconde** de leitores de tela | Ícones decorativos |

```html
<label for="senha">Senha</label>
<input type="password" id="senha" aria-describedby="ajuda-senha">
<p id="ajuda-senha">Use pelo menos 8 caracteres.</p>
```

> [!warning] Cuidados
> - **Nunca** coloque `aria-hidden="true"` em elemento focável (ficaria no teclado, mas "invisível" para o leitor).
> - `aria-label` **sobrescreve** o texto visível para o leitor de tela; mantenha-os coerentes.
> - Teste: se você tirar o ARIA e o HTML nativo já resolvia, **tire**.

### Texto só para leitores de tela

Quando um texto faz sentido para leitor de tela, mas visualmente é redundante, use uma classe utilitária:

```css
.so-leitor {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
```

```html
<a href="https://github.com/usuario">
  <img src="img/github.svg" alt="" width="24" height="24">
  <span class="so-leitor">GitHub de Maria Silva</span>
</a>
```

---

## 8.6 Como testar acessibilidade

Nenhuma ferramenta automática substitui os testes manuais: elas pegam apenas **parte** dos problemas.

| Camada | Como | O que revela |
|--------|------|--------------|
| **Automática** | **Lighthouse** (F12), extensão **axe DevTools**, **WAVE** | Contraste, `alt` ausente, `label` faltando, ARIA inválido, `lang` |
| **Teclado** | Desconecte o mouse mentalmente: percorra a página só com `Tab` | Foco invisível, ordem ilógica, armadilhas |
| **Zoom** | Amplie a 200% e teste no celular | Layout quebrado, rolagem horizontal |
| **Leitor de tela** | **NVDA** (gratuito, Windows), VoiceOver (Mac/iOS), TalkBack (Android) | O que realmente é anunciado, landmarks, títulos, nomes de botões |

### Sobrevivendo ao primeiro teste com NVDA

| Ação | Tecla (NVDA) |
|------|--------------|
| Iniciar/parar a leitura | `Ctrl` interrompe a fala |
| Lista de **títulos** | `H` (próximo título), `Shift+H` (anterior) |
| Lista de **landmarks** | `D` (próximo marco) |
| Lista de **links** | `K` |
| Lista de **formulários** (campos) | `F` |
| Todos os elementos (lista) | `NVDA+F7` |

Um bom teste de 5 minutos: feche os olhos, ligue o NVDA, navegue **só por títulos (`H`) e landmarks (`D`)** e veja se você entende a estrutura do seu portfólio.

---

## PARTE 2: SEO BÁSICO

## 8.7 O que é SEO

**SEO** (*Search Engine Optimization*) é o conjunto de práticas para que buscadores **encontrem, entendam e recomendem** suas páginas.

Os buscadores fazem três coisas:

1. **Rastrear** (*crawl*): robôs seguem links e baixam páginas.
2. **Indexar**: processam o conteúdo e o guardam.
3. **Ranquear**: decidem a ordem dos resultados para cada busca.

> [!note] O que o HTML controla
> O HTML ajuda muito nos dois primeiros passos (e dá **sinais** para o terceiro). O ranking depende também da **qualidade do conteúdo**, da **reputação do site** (links vindos de outros sites) e da **experiência de uso**. Ninguém controla a posição final e o resultado leva **semanas**, não minutos.

---

## 8.8 O `head` para buscadores

### `title` e `meta description`

```html
<title>Maria Silva | Estudante de Engenharia de Software e IA</title>
<meta name="description" content="Portfólio de Maria Silva: projetos em Python e desenvolvimento web, em busca de estágio na área de tecnologia.">
```

| Elemento | Boas práticas |
|----------|---------------|
| `title` | **Único por página**, descritivo, palavra importante no início, ~50–60 caracteres (acima disso o buscador corta) |
| `meta description` | Resumo **atraente** de ~150–160 caracteres. Não é fator direto de ranking, mas **influencia o clique** no resultado |

### `canonical`, `robots` e favicon

```html
<link rel="canonical" href="https://usuario.github.io/portfolio/">
<meta name="robots" content="index, follow">
<link rel="icon" href="img/favicon.svg" type="image/svg+xml">
```

| Elemento | Função |
|----------|--------|
| `rel="canonical"` | Informa a **URL oficial** da página (evita conteúdo duplicado quando há várias URLs para o mesmo conteúdo) |
| `meta robots` | `index`/`noindex` (aparecer ou não nos resultados) e `follow`/`nofollow` (seguir ou não os links). O padrão já é `index, follow` |
| `rel="icon"` | Ícone da aba e dos resultados; evita requisição de favicon inexistente |

### Compartilhamento em redes sociais: Open Graph

Controla a **prévia** (título, descrição, imagem) quando o link é compartilhado no LinkedIn, WhatsApp, etc.

```html
<meta property="og:type" content="website">
<meta property="og:title" content="Maria Silva | Portfólio">
<meta property="og:description" content="Projetos em Python e desenvolvimento web.">
<meta property="og:url" content="https://usuario.github.io/portfolio/">
<meta property="og:image" content="https://usuario.github.io/portfolio/img/capa.jpg">
<meta name="twitter:card" content="summary_large_image">
```

- A URL de `og:image` precisa ser **absoluta**.
- Imagem recomendada: cerca de **1200×630 px**.
- Dica de ouro para portfólio: **o link do seu portfólio aparece no LinkedIn com esta prévia**. Vale caprichar.

### Dados estruturados (JSON-LD)

Uma forma de dizer ao buscador, em linguagem de máquina, **o que a página representa**. O formato recomendado é **JSON-LD** com o vocabulário *schema.org*:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Maria Silva",
  "jobTitle": "Estudante de Engenharia de Software",
  "url": "https://usuario.github.io/portfolio/",
  "sameAs": [
    "https://github.com/usuario",
    "https://www.linkedin.com/in/usuario"
  ]
}
</script>
```

> [!note] Dados estruturados
> O bloco `application/ld+json` é **dado**, não código executável, e serve a buscadores. Você pode validar em ferramentas como o *Rich Results Test* e o validador do schema.org. Não garante destaque nos resultados, mas ajuda o buscador a entender a página.

---

## 8.9 SEO no corpo da página

| Prática | Por quê | Onde foi visto |
|---------|---------|----------------|
| Um `h1` claro e hierarquia lógica de títulos | Buscadores usam os títulos para entender os tópicos | Bloco 2 |
| Estrutura semântica (`main`, `article`, `nav`...) | Distingue conteúdo principal de navegação e complemento | Bloco 6 |
| `alt` descritivo nas imagens | Imagens podem aparecer na busca de imagens | Bloco 4 |
| Links com texto descritivo (nada de "clique aqui") | O texto do link diz do que trata a página de destino | Bloco 2 |
| `lang` correto | Ajuda o buscador a servir a página ao público certo | Bloco 1 |
| URLs legíveis (`/projetos/gerenciador-de-tarefas`) | Mais claras para pessoas e buscadores | Este bloco |
| Conteúdo **original e útil**, escrito para pessoas | É o que mais pesa no longo prazo | Este bloco |

> [!warning] Mitos e armadilhas
> - A `meta keywords` é **ignorada** pelos buscadores atuais.
> - **Encher o texto de palavras-chave** (*keyword stuffing*) prejudica: escreva naturalmente.
> - **Esconder texto** só para buscadores é considerado manipulação.
> - Ninguém garante "primeira posição". Desconfie de quem promete.

---

## 8.10 Desempenho e experiência: o elo com o Bloco 4

Os buscadores consideram a **experiência de uso**. As métricas centrais, chamadas **Core Web Vitals**, medem:

| Métrica | Mede | O que ajuda (já visto) |
|---------|------|------------------------|
| **LCP** (*Largest Contentful Paint*) | Quando o maior elemento da primeira tela aparece | `fetchpriority="high"` na imagem principal, imagens otimizadas, sem `lazy` na primeira tela |
| **CLS** (*Cumulative Layout Shift*) | Quanto a página "pula" ao carregar | `width` e `height` em imagens e vídeos |
| **INP** (*Interaction to Next Paint*) | Quão rápido a página responde a cliques e toques | Pouco JavaScript, `defer` |

Além disso: **HTTPS**, página **responsiva** (`viewport`) e **sem erros** no console.

---

## 8.11 `robots.txt` e `sitemap.xml`

Dois arquivos na **raiz** do site que conversam com os robôs.

**`robots.txt`**: diz o que pode ser rastreado e onde está o mapa do site:

```
User-agent: *
Allow: /

Sitemap: https://usuario.github.io/portfolio/sitemap.xml
```

**`sitemap.xml`**: lista as páginas que você quer que sejam encontradas:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://usuario.github.io/portfolio/</loc>
    <lastmod>2026-12-02</lastmod>
  </url>
</urlset>
```

> [!note] Avisar o Google
> Crie uma conta no **Google Search Console**, comprove que o site é seu e envie o `sitemap.xml`. Lá você vê se a página foi indexada, com quais buscas ela aparece e quais erros foram encontrados. (Em um site com poucas páginas, a indexação pode levar de dias a semanas.)

---

## 8.12 Ferramentas de verificação

| Ferramenta | Verifica |
|------------|----------|
| **Lighthouse** (F12 → Lighthouse) | 4 categorias: Performance, Accessibility, Best Practices, **SEO** |
| **axe DevTools** / **WAVE** | Acessibilidade em detalhe |
| [Validador HTML do W3C](https://validator.w3.org/) | HTML válido (também ajuda acessibilidade e SEO) |
| **Rich Results Test** | Dados estruturados |
| **Google Search Console** | Indexação e desempenho nas buscas |
| Depurador de compartilhamento (LinkedIn Post Inspector, por exemplo) | Prévia do Open Graph |

---

## 8.13 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| `<div>`/`<span>` clicáveis em vez de `button`/`a` | Sem teclado, sem papel para leitor de tela | Elemento nativo |
| `outline: none` sem substituto | Foco invisível | `:focus-visible` com estilo próprio |
| Contraste fraco (cinza claro no branco) | Ilegível para muita gente | Mínimo 4,5:1 (texto normal) |
| Informação só por cor | Daltônicos e leitores de tela perdem | Texto/ícone junto |
| ARIA em excesso ou errado | Anúncios confusos | Primeiro tente HTML nativo |
| `aria-hidden` em elemento focável | Foco "fantasma" | Não esconder o que é focável |
| Confiar só no Lighthouse | Ele cobre parte dos problemas | Teclado + leitor de tela |
| Mesmo `title` em todas as páginas | Buscador não diferencia | `title` único por página |
| Sem `meta description` | Buscador monta um trecho aleatório | Escrever um resumo atraente |
| `og:image` com caminho relativo | Prévia não aparece | URL absoluta |
| `meta keywords` / texto escondido / keyword stuffing | Inútil ou punido | Conteúdo natural e útil |
| Esquecer o `viewport` | Experiência ruim no celular | Bloco 1 |
| Imagens sem `width`/`height` | CLS alto | Bloco 4 |

---

## 8.14 Resumo rápido (cheat sheet)

**Acessibilidade**
- Alvo: **WCAG AA** (Perceptível, Operável, Compreensível, Robusto).
- HTML semântico primeiro; `lang`, títulos, `alt`, `label`, links descritivos.
- **Teclado:** tudo acionável por `Tab`/`Enter`/`Espaço`; **foco visível** (`:focus-visible`); link "Pular para o conteúdo".
- **Contraste:** 4,5:1 (texto normal), 3:1 (texto grande e componentes); nunca só cor.
- **ARIA:** só quando o HTML nativo não resolve; `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-expanded`, `aria-pressed`, `aria-current`, `aria-live`.
- **Teste:** Lighthouse/axe + teclado + zoom 200% + NVDA.

**SEO**
- `title` único, `meta description`, `canonical`, ícone, Open Graph, JSON-LD.
- Estrutura: `h1`, semântica, `alt`, links descritivos, `lang`.
- Experiência: LCP, CLS, INP, HTTPS, responsivo.
- `robots.txt` + `sitemap.xml` + Search Console.
- Sem atalhos: conteúdo útil, paciência e nenhuma promessa de posição.

---

## 8.15 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. O que falta (e o que está de sobra) neste "botão"? Reescreva do jeito certo.

```html
<div class="botao" onclick="enviar()" role="button">Enviar</div>
```

2. O texto `#999` sobre fundo `#fff` passa no contraste AA para texto normal? Como você verificaria sem calcular à mão? E o que você faria se reprovasse?

3. Um site tem 20 páginas, todas com `<title>Meu Site</title>` e sem `meta description`. Que problemas isso causa para quem busca e para quem encontra o resultado?

### Parte B: Projeto contínuo, passo 8 (final)

**Rodada final de acessibilidade e SEO**, e publicação.

**Requisitos de acessibilidade**
1. Navegue pelo portfólio **só com o teclado**: foco sempre visível, ordem lógica, nenhuma armadilha, link "Pular para o conteúdo" funcionando.
2. Verifique o **contraste** de todas as combinações de cor (inclusive no tema escuro) e corrija o que reprovar o AA.
3. Adicione `:focus-visible` e `prefers-reduced-motion` ao CSS.
4. Revise o uso de ARIA: **liste no README 2 lugares** em que você escolheu o elemento nativo em vez de ARIA, e confirme que não há ARIA desnecessário.
5. **Teste com o NVDA por 5 minutos** (navegando por títulos com `H` e landmarks com `D`) e registre no README **3 achados** (o que funcionou e o que melhorou).

**Requisitos de SEO**
6. `head` completo: `title` e `description` únicos, `canonical`, `favicon`, Open Graph (com imagem absoluta de ~1200×630) e **JSON-LD** do tipo `Person` com os seus dados reais.
7. Criar `robots.txt` e `sitemap.xml` na raiz.

**Publicação**
8. Publicar no **GitHub Pages**: no repositório, *Settings → Pages → Deploy from a branch → `main` / root*. O endereço sai no formato `https://seu-usuario.github.io/nome-do-repositorio/`.
9. Atualizar as URLs absolutas (`canonical`, `og:url`, `og:image`, `sitemap`) para o endereço real.

---

## 8.16 Fechamento da trilha: a entrega final

### Estrutura final esperada

```
portfolio/
├── index.html
├── robots.txt
├── sitemap.xml
├── README.md
├── css/
│   └── estilo.css
├── js/
│   └── script.js
└── img/
    ├── favicon.svg
    ├── capa.jpg
    └── ...
```

### O `README.md`

Parte do portfólio: é a **primeira coisa que um recrutador abre** no GitHub.

- Título e **uma frase** sobre o projeto.
- **Link do site publicado** e captura de tela (desktop e celular).
- **O que você aplicou**, organizado por tema (semântica, formulários, mídia, CSP, acessibilidade, SEO).
- Os **3 achados do teste com NVDA** e os **2 usos de HTML nativo no lugar de ARIA**.
- **Notas do Lighthouse** (antes e depois, se tiver).
- Limitações conhecidas (por exemplo, "o formulário ainda não envia por falta de backend") e **próximos passos**.

### Critérios de aprovação da trilha

- [ ] Site **publicado** e abrindo sem erros
- [ ] Passa no **Validador HTML do W3C** (sem erros)
- [ ] Console (F12) **sem erros** de CSP ou JavaScript, e **sem** `style`, `<style>` ou script inline
- [ ] **Lighthouse** (modo celular): Acessibilidade ≥ 95, SEO ≥ 95, Boas práticas ≥ 90, Desempenho ≥ 90. Se algum não chegar, **documente o motivo** no README
- [ ] Navegável **só por teclado**, com foco visível
- [ ] Todos os campos do formulário com `label`; todas as imagens com `alt` correto
- [ ] Histórico de **commits descritivos** (idealmente um por bloco)
- [ ] `README.md` completo

### O que entregar para a revisão

- O **link do site publicado** e o **link do repositório** (se for público; eu tento abrir, mas, caso não consiga, cole os arquivos principais: `index.html`, `estilo.css`, `script.js` e `README.md`).
- As respostas das **Partes A** que você ainda não tiver mandado (dos blocos 1 a 8).
- Uma lista curta: **o que foi mais difícil** e **o que você faria diferente**.

Eu faço a revisão completa, priorizando o que mais impacta, e fechamos a trilha de HTML.

---

Fim do livro. Voltar ao [[html-00-indice]].
