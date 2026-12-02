---
tags: [html, estudo, bloco-5]
aliases: [HTML - Bloco 5]
---

# Bloco 5 — Formulários

Voltar ao [[html-00-indice]] · Anterior: [[html-04-midia-incorporada]]

**Neste bloco:**
- Labels e inputs
- Upload de arquivos
- Validação de formulários
- Limitações

**Ao terminar, você será capaz de:** montar formulários acessíveis, escolher o tipo de campo certo, validar dados no navegador e, principalmente, entender **o que o HTML consegue e o que não consegue fazer sozinho**.

> [!tip] A ideia central do bloco
> O HTML define **a interface** do formulário e **coleta** os dados. Mas **processar** esses dados (guardar, enviar e-mail, salvar no banco) exige um **servidor**. O HTML, sozinho, só empacota e envia.

---

## 5.1 A tag `<form>`

```html
<form action="/enviar" method="post">
  <!-- campos aqui -->
  <button type="submit">Enviar</button>
</form>
```

### Atributos do `form`

| Atributo | Função |
|----------|--------|
| `action` | URL que **recebe** os dados |
| `method` | Como enviar: `get` ou `post` |
| `enctype` | Formato de codificação (importante no upload de arquivos, veja 5.4) |
| `autocomplete` | `on`/`off`: permite o navegador sugerir valores |
| `novalidate` | Desativa a validação automática do navegador |

### `GET` ou `POST`?

| | `GET` | `POST` |
|---|-------|--------|
| Onde vão os dados | **Na URL** (`?nome=Ana&idade=20`) | No **corpo** da requisição |
| Visível/guardável | Sim: histórico, favoritos, logs | Não |
| Uso típico | **Buscas** e filtros (idempotentes) | **Criar/alterar** dados, login, upload |
| Limite de tamanho | Pequeno | Grande |

> [!warning] Nunca envie senha por `GET`
> Ela apareceria na URL, no histórico e nos logs do servidor.

---

## 5.2 Labels e inputs

### A dupla essencial: `<label>` + `<input>`

```html
<label for="nome">Nome completo</label>
<input type="text" id="nome" name="nome">
```

- O `for` do `label` aponta para o **`id`** do campo (lembra do `id` único do Bloco 2?).
- Alternativa: **envolver** o campo no label (não precisa de `for`/`id`).

```html
<label>
  Nome completo
  <input type="text" name="nome">
</label>
```

**Por que o `label` é obrigatório na prática:**
1. **Leitores de tela** anunciam o rótulo ao focar o campo.
2. **Clicar no texto** do label foca o campo (e marca checkbox/radio): alvo de clique maior, ótimo no celular.
3. Dá **significado** ao campo mesmo quando o placeholder some.

> [!warning] `placeholder` não substitui `label`
> O placeholder desaparece quando você digita, tem pouco contraste por padrão e nem sempre é lido por leitores de tela. Use-o só como **exemplo de formato** (`placeholder="ex.: 73 99999-9999"`), nunca como rótulo.

### `name`: a chave que vai para o servidor

```html
<input type="text" id="email" name="email">
```

O navegador envia pares **`name=valor`**. **Campo sem `name` não é enviado.** O `id` serve para o `label` e para CSS/JS; o `name` serve para o envio.

### Tipos de `<input>`

| `type` | Para quê | Ganho |
|--------|----------|-------|
| `text` | Texto curto | Padrão |
| `email` | E-mail | Teclado com `@` no celular + validação básica |
| `password` | Senha | Esconde os caracteres |
| `number` | Número | Setas de incremento, `min`/`max`/`step` |
| `tel` | Telefone | Teclado numérico no celular |
| `url` | Endereço web | Validação de URL |
| `search` | Busca | Botão de limpar em alguns navegadores |
| `date` / `time` / `datetime-local` | Datas e horas | Seletor nativo |
| `checkbox` | Opções **múltiplas** (liga/desliga) | |
| `radio` | **Uma** opção entre várias | |
| `range` | Controle deslizante | |
| `color` | Seletor de cor | |
| `file` | Envio de arquivo | Veja 5.4 |
| `hidden` | Valor invisível enviado junto | |
| `submit` / `reset` / `button` | Botões | Prefira o elemento `<button>` |

### Atributos comuns dos campos

| Atributo | Função |
|----------|--------|
| `value` | Valor inicial (ou valor enviado, em checkbox/radio) |
| `placeholder` | Dica de formato |
| `required` | Obrigatório |
| `disabled` | Desativado e **não enviado** |
| `readonly` | Só leitura, **mas enviado** |
| `autofocus` | Foco ao carregar (use com parcimônia) |
| `autocomplete` | Dica de preenchimento (`name`, `email`, `tel`, `current-password`...) |
| `min` / `max` / `step` | Limites em `number`, `date`, `range` |
| `minlength` / `maxlength` | Tamanho do texto |
| `pattern` | Expressão regular de validação |
| `inputmode` | Teclado sugerido (`numeric`, `decimal`, `email`...) |

### Radio e checkbox

```html
<!-- Radio: mesmo name = grupo; só um pode ser marcado -->
<fieldset>
  <legend>Como prefere ser contatado?</legend>

  <label><input type="radio" name="contato" value="email" checked> E-mail</label>
  <label><input type="radio" name="contato" value="telefone"> Telefone</label>
</fieldset>

<!-- Checkbox: cada um independente -->
<label>
  <input type="checkbox" name="aceite" value="sim" required>
  Concordo com o uso dos meus dados para retorno do contato
</label>
```

- Em **radio**, o que une o grupo é o **mesmo `name`**; o `value` diferencia as opções.
- `<fieldset>` agrupa campos relacionados e `<legend>` dá o título do grupo (leitores de tela anunciam a legenda).

### Outros controles

```html
<!-- Texto longo -->
<label for="mensagem">Mensagem</label>
<textarea id="mensagem" name="mensagem" rows="5" maxlength="500"></textarea>

<!-- Lista suspensa -->
<label for="assunto">Assunto</label>
<select id="assunto" name="assunto" required>
  <option value="">Selecione...</option>
  <option value="estagio">Oportunidade de estágio</option>
  <option value="projeto">Projeto</option>
  <option value="outro">Outro</option>
</select>
```

- `textarea` tem tag de fechamento e o texto inicial vai **entre** as tags (não em `value`).
- Em `select`, `option` tem `value` (o que é enviado) e texto (o que aparece). `selected` pré-seleciona; `multiple` permite várias; `optgroup` agrupa opções.

### Botões

```html
<button type="submit">Enviar</button>
<button type="reset">Limpar</button>
<button type="button">Ação sem enviar</button>
```

> [!warning] O padrão do `<button>` dentro de um form é `submit`
> Um botão sem `type` **envia o formulário**. Para botões que só disparam uma ação (com JavaScript), use sempre `type="button"`.

---

## 5.3 Estrutura recomendada de um formulário de contato

```html
<form action="#" method="get">
  <fieldset>
    <legend>Fale comigo</legend>

    <p>
      <label for="nome">Nome</label>
      <input type="text" id="nome" name="nome" required autocomplete="name">
    </p>

    <p>
      <label for="email">E-mail</label>
      <input type="email" id="email" name="email" required autocomplete="email">
    </p>

    <p>
      <label for="mensagem">Mensagem</label>
      <textarea id="mensagem" name="mensagem" rows="5" required minlength="10"></textarea>
    </p>

    <button type="submit">Enviar</button>
  </fieldset>
</form>
```

---

## 5.4 Upload de arquivos

```html
<form action="/upload" method="post" enctype="multipart/form-data">
  <label for="curriculo">Anexar currículo (PDF)</label>
  <input type="file" id="curriculo" name="curriculo" accept=".pdf,application/pdf">

  <button type="submit">Enviar</button>
</form>
```

### Os três requisitos para o upload funcionar

1. `<input type="file">`.
2. `method="post"` (arquivo não vai na URL).
3. **`enctype="multipart/form-data"`**: sem isso, o navegador envia só o **nome** do arquivo, não o conteúdo.

### Atributos do `input type="file"`

| Atributo | Função |
|----------|--------|
| `accept` | Sugere tipos aceitos: extensões (`.pdf`), MIME (`image/png`) ou grupos (`image/*`) |
| `multiple` | Permite escolher vários arquivos |
| `capture` | Em celulares, sugere usar a câmera (`user` / `environment`) |
| `required` | Obriga escolher um arquivo |

> [!warning] `accept` é só uma dica, não segurança
> O usuário pode trocar o filtro no seletor ou enviar qualquer arquivo por outras ferramentas. O **servidor** é quem precisa validar tipo, **tamanho** e conteúdo (e tratar o arquivo como não confiável, nunca executá-lo). O HTML **não tem atributo para limitar o tamanho**; isso exige JavaScript (UX) e validação no servidor (segurança).

---

## 5.5 Validação de formulários

### Validação nativa do HTML

O navegador valida **ao tentar enviar**, bloqueia o envio e mostra uma mensagem no primeiro campo inválido. Você ativa regras só com atributos:

| Regra | Como |
|-------|------|
| Obrigatório | `required` |
| Formato de e-mail / URL | `type="email"` / `type="url"` |
| Tamanho do texto | `minlength` / `maxlength` |
| Faixa numérica ou de datas | `min` / `max` / `step` |
| Padrão personalizado | `pattern="regex"` |

```html
<label for="telefone">Telefone</label>
<input
  type="tel"
  id="telefone"
  name="telefone"
  pattern="[0-9]{2} [0-9]{5}-[0-9]{4}"
  title="Formato: 73 99999-9999"
  placeholder="73 99999-9999">
```

- No `pattern`, o `title` vira parte da mensagem de erro: use-o para **explicar o formato esperado**.
- O `pattern` precisa casar com **o valor inteiro** do campo.

### Estilizando estados com CSS

O navegador marca campos com **pseudo-classes** que o CSS pode usar:

| Pseudo-classe | Quando |
|---------------|--------|
| `:required` / `:optional` | Campo obrigatório / opcional |
| `:valid` / `:invalid` | Valor válido / inválido |
| `:user-invalid` | Inválido **depois que o usuário interagiu** (evita campo vermelho antes de digitar) |
| `:focus` | Com foco |
| `:disabled` | Desativado |

### Desligar a validação

- `novalidate` no `form`: desliga tudo (usado quando você valida com JavaScript próprio).
- `formnovalidate` em um botão: aquele botão envia **sem validar** (útil para "Salvar rascunho").

### Validação com JavaScript

Quando as regras nativas não bastam (por exemplo, "confirmar senha"), usa-se a **Constraint Validation API** (`checkValidity()`, `setCustomValidity()`). Ela entra no Bloco 7 e nos estudos de JavaScript.

---

## 5.6 Limitações

> [!warning] O ponto mais importante do bloco
> **Validação no navegador é conveniência para o usuário, não segurança.** Qualquer pessoa consegue contorná-la (Ferramentas do Desenvolvedor, `curl`, scripts). O **servidor sempre precisa validar de novo**.

| Limitação | Detalhe |
|-----------|---------|
| **HTML não processa nem envia sozinho** | Precisa de um servidor (backend) ou serviço terceiro que receba os dados. Hospedagens **estáticas** (como o GitHub Pages) não recebem envios de formulário |
| **Validação burlável** | Só melhora a experiência; a defesa real é no servidor |
| **Validação básica** | `type="email"` aceita valores como `a@b`; `pattern` é limitado; não há validação **entre campos** (senha × confirmação) sem JavaScript |
| **Mensagens de erro** | Texto e aparência variam entre navegadores e idiomas, com pouca customização sem JavaScript |
| **Seletores de data/hora** | Aparência e comportamento diferem por navegador/sistema |
| **`type="number"`** | Aceita `e`, pode mudar de valor com a roda do mouse e não serve para dados que **não são quantidades** (CPF, CEP, telefone): use `type="text"` ou `tel` com `inputmode="numeric"` |
| **Upload** | `accept` é dica; não há limite de tamanho em HTML puro |
| **Spam e robôs** | Formulário público recebe lixo; mitigação (CAPTCHA, campo isca, limitação de envios) fica no servidor |
| **Dados sensíveis** | Exigem **HTTPS**; nunca por `GET`; coletar o mínimo necessário |

> [!note] Dados pessoais
> Se o formulário coleta dados de pessoas (nome, e-mail, telefone), vale seguir o princípio de **coletar só o necessário** e informar a finalidade. No Brasil, a LGPD regula esse tratamento; para projetos reais, vale estudar o tema com mais profundidade.

---

## 5.7 Acessibilidade de formulários: checklist

- Todo campo tem **`label`** associado.
- Grupos de radio/checkbox em **`fieldset` + `legend`**.
- Campos obrigatórios **indicados também em texto** (não só pela cor ou por um asterisco sem explicação).
- Use o **`type` certo** (teclado adequado no celular) e **`autocomplete`** (menos digitação).
- Mensagens de erro **claras**, dizendo **como corrigir**.
- Ordem de tabulação natural (a ordem do HTML).
- Botão com texto descritivo ("Enviar mensagem", não "Ok").

---

## 5.8 Erros comuns

| Erro | Problema | Correção |
|------|----------|----------|
| Campo sem `name` | Não é enviado | Sempre definir `name` |
| `label` sem `for`/`id` correspondente | Não associa ao campo | Conferir `for` = `id` |
| Só `placeholder`, sem `label` | Inacessível, some ao digitar | Usar `label` |
| `id` duplicado | Label associa ao campo errado | `id` único |
| Radio com `name` diferentes | Permite marcar vários | Mesmo `name` no grupo |
| Upload sem `enctype="multipart/form-data"` | Só o nome do arquivo é enviado | Adicionar `enctype` |
| `<button>` sem `type` em ação auxiliar | Envia o form sem querer | `type="button"` |
| Senha por `GET` | Aparece na URL | `POST` + HTTPS |
| Confiar só na validação do navegador | Burlável | Validar também no servidor |
| `type="number"` para CPF/telefone | Quirks e perda de zeros à esquerda | `text`/`tel` + `inputmode` |
| Esperar que o form "funcione" no GitHub Pages | Site estático não recebe dados | Backend ou serviço de formulários |

---

## 5.9 Resumo rápido (cheat sheet)

- `form`: `action` (para onde), `method` (`get` busca / `post` altera), `enctype` (`multipart/form-data` no upload).
- `label[for]` ↔ `input[id]`; **`name` é o que é enviado**.
- Tipos: `text`, `email`, `password`, `number`, `tel`, `url`, `date`, `checkbox`, `radio`, `file`, `range`, `color`, `hidden`; também `textarea`, `select`/`option`, `button`.
- Radio: mesmo `name`; grupos em `fieldset` + `legend`.
- Botão em form é `submit` por padrão; use `type="button"` quando não for enviar.
- Validação nativa: `required`, `type`, `minlength`/`maxlength`, `min`/`max`, `pattern` + `title`; CSS com `:valid`, `:invalid`, `:user-invalid`.
- **Validação do navegador não é segurança**; o servidor valida sempre.
- HTML não processa o envio: precisa de backend ou serviço.

---

## 5.10 Prática do bloco

### Parte A: diagnóstico (sem rodar o código)

1. O formulário abaixo "não envia o e-mail digitado". Cite dois problemas que você enxerga.

```html
<form action="/contato" method="post">
  <input type="email" id="email" placeholder="Seu e-mail">
  <button>Enviar</button>
</form>
```

2. Você precisa de um campo para **CPF**. Por que `type="number"` é má escolha e o que você usaria?

3. Um colega diz: "Coloquei `required` e `type="email"`, então não preciso validar no servidor." O que você responde?

### Parte B: Projeto contínuo, passo 5

Evolua o `index.html` do portfólio com a seção **Contato**.

**Requisitos**
1. **Formulário de contato** com `method="get"` e `action="#"` (para você enxergar na URL os pares `name=valor`; o envio real fica para quando houver backend).
2. Campos: nome, e-mail, telefone (com `pattern` e `title`), assunto (`select` com opção vazia inicial), mensagem (`textarea` com `minlength`) e um `radio` de "forma de contato preferida" dentro de `fieldset` + `legend`.
3. Um `checkbox` obrigatório de concordância com o uso dos dados para retorno.
4. **Todos** os campos com `label` associado, `name` correto e `autocomplete` onde fizer sentido.
5. Um **segundo formulário** "Enviar currículo" com `method="post"`, `enctype="multipart/form-data"` e `input type="file"` com `accept="application/pdf"`. Deixe um comentário no código explicando por que ele ainda não funciona de verdade (sem backend).
6. Um pouco de CSS (pode ser em `<style>` por enquanto) usando `:invalid`/`:user-invalid` e `:focus` para destacar o estado dos campos.

**Critérios de conclusão**
- Tentar enviar com campos vazios mostra a validação do navegador.
- Ao enviar o formulário de contato, a URL mostra `?nome=...&email=...`.
- Todos os campos são alcançáveis com **Tab** e clicar no texto do label foca o campo.
- Passa no [Validador do W3C](https://validator.w3.org/) sem erros.
- Console sem erros de CSP (lembre da política definida no Bloco 4: se você usar `<style>` inline, ela pode bloquear; ajuste ou mova o CSS para um arquivo).
- Commit descritivo no Git.

**Entrega:** cole o código e as respostas da Parte A. Eu reviso priorizando o que mais impacta.

---

Próximo: Bloco 6 — Semântica e layout
