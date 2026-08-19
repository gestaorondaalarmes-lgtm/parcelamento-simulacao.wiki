# Documentação Técnica — Gerador de Parcelas / Ficha de Parcelamento

> Objetivo deste documento: permitir que **qualquer pessoa**, sem ter acompanhado o desenvolvimento, entenda o arquivo `index.html`, saiba onde mexer com segurança e não precise "adivinhar" nenhuma regra de negócio. Mitiga o risco de dependência de uma única pessoa (fator ônibus).

- **Arquivo único:** `index.html`
- **Tecnologia:** HTML + CSS + JavaScript puro (vanilla), sem build, sem framework, sem dependência de backend.
- **Dependência externa:** apenas fontes do Google Fonts (`IBM Plex Sans` e `IBM Plex Mono`), carregadas via `<link>` no `<head>`. Sem essa conexão, o navegador usa as fontes de fallback definidas (`-apple-system, Segoe UI, Roboto...`) e a ferramenta continua funcionando normalmente.
- **Hospedagem:** GitHub Pages, servido a partir da raiz do repositório (`main` / `root`). Por isso o arquivo **precisa se chamar `index.html`**, exatamente em minúsculas — é o nome que o GitHub Pages busca automaticamente na URL raiz.

---

## 1. O que a ferramenta faz (visão de negócio)

Duas telas em uma:

1. **Gerador de parcelas** — a partir de valor total, nº de parcelas, competência e vencimento, monta a tabela de parcelamento (Referência, Valor, Competência, Vencimento, Descrição), pronta para copiar e colar em planilha/Nibo.
2. **Ficha de Parcelamento — Fornecedores (PDF)** — a partir da mesma tabela gerada, monta um documento formal (cabeçalho RONDA ALARMES, dados do fornecedor, período, tabela completa e totalizador), paginado em A4, para impressão/exportação em PDF.

Não existe passo 3: **tudo acontece dentro deste único arquivo**, sem envio de dados para nenhum servidor. Tudo é processado no navegador do usuário.

---

## 2. Estrutura do arquivo

```
<head>           -> fontes + <style> (todo o CSS do documento)
<body>
  .wrap          -> formulário + tabela principal + registro parcial
  #toast         -> aviso flutuante "Copiado"
  #pdfOverlay    -> tela cheia da Ficha de Parcelamento (prévia + impressão)
  <script>       -> toda a lógica (sem funções externas, um único bloco)
</body>
```

Não há separação em arquivos `.js`/`.css` — é proposital, para manter a ferramenta como **um único arquivo copiável/hospedável** sem pipeline de build.

---

## 3. Mapa de elementos (IDs) e para que servem

### 3.1 Formulário principal

|ID|Campo|Observação|
|---|---|---|
|`valor`|Valor total|Máscara de moeda; fonte da verdade é a variável `totalCents` (em centavos), não o texto exibido|
|`parcelas`|Nº de parcelas|Número inteiro|
|`competencia`|Competência|`<input type="date">` — é a data **fixa** usada em todas as linhas|
|`vencimento`|Vencimento inicial|`<input type="date">` — avança 1 mês por parcela|
|`nfSelect`|Nota Fiscal (Sim/Não)|Controla exibição de `nfTipoField`/`nfNumField`|
|`nfTipo`|Tipo da NF (NFe/NFS/Outros)|Só visível se `nfSelect = sim`|
|`nfNum`|Número da NF|Só visível se `nfSelect = sim`|
|`descParc`|Nº da parcela na descrição (Sim/Não)|Controla se a Descrição termina com `- X/X`|
|`fornecedor`|Fornecedor (opcional)|Só aparece na Ficha PDF, se preenchido|
|`cnpjForn`|CNPJ (opcional)|Máscara automática `00.000.000/0000-00`; só aparece na Ficha PDF, se preenchido|
|`periodo`|Texto do período (somente leitura, calculado)|Clicável para copiar|
|`gerarBtn`|Botão **Gerar**|Único gatilho que popula a tabela principal|

### 3.2 Tabela principal e registro parcial

|ID|Papel|
|---|---|
|`withHeader`|Checkbox — inclui cabeçalho ao copiar a tabela (TSV)|
|`copyBtn`|Copia a tabela inteira em TSV|
|`pdfBtn`|Abre a prévia da Ficha de Parcelamento|
|`rows`|`<tbody>` da tabela principal|
|`summary`|Resumo "N parcelas · Total R$ ..."|
|`note`|Aviso de arredondamento (quando sobra centavo)|
|`startSelect`|Seletor "a partir da parcela X" (registro parcial)|
|`partialRows`|`<tbody>` da tabela de registro parcial|
|`partialSummary`|Resumo do intervalo selecionado|
|`totalBox` / `partialTotal` / `copyTotalBtn`|Caixa com o total do intervalo selecionado e botão de copiar|

### 3.3 Ficha de Parcelamento (overlay de PDF)

|ID|Papel|
|---|---|
|`pdfOverlay`|Contêiner de tela cheia (mostrado ao clicar em `pdfBtn`)|
|`pdfCanvas`|Área rolável que contém as páginas — **tem `scrollTop` resetado a cada abertura**, ver seção 6.6|
|`pdfPages`|Onde as `.pdf-page` (uma por página A4) são injetadas via `innerHTML`|
|`pdfCloseBtn`|Fecha o overlay sem imprimir|
|`pdfPrintBtn`|Define o nome do arquivo e dispara `window.print()`|

---

## 4. Estado da aplicação (variáveis JS)

Não há framework de estado (Redux, Vue, etc.) — o estado é um punhado de variáveis no topo do `<script>`:

- **`totalCents`** (number): valor total em **centavos**, inteiro. É a fonte da verdade financeira — nunca se usa ponto flutuante para dinheiro, exatamente para evitar erro de arredondamento (ex.: `0.1 + 0.2 !== 0.3` em JS).
- **`currentRows`** (array de objetos): populada pelo `render()`. Cada item:
    
    ```js
    { ref, val, comp, venc, desc, cents }
    ```
    
    - `ref`, `val`, `comp`, `venc`, `desc` → strings já formatadas para exibição/cópia.
    - `cents` → valor da parcela em centavos (inteiro), usado para somar o total do registro parcial e da Ficha PDF.
    - **`currentRows` é a única fonte de dados para**: tabela principal, registro parcial e Ficha PDF. Não existe recomputação separada em nenhum desses três lugares — todos leem daqui.

Não há `localStorage`/`sessionStorage`/cookies. Ao recarregar a página, tudo é perdido — comportamento intencional (ferramenta de uso pontual, sem dados sensíveis retidos).

---

## 5. Regras de negócio (a parte que mais importa)

Cada regra abaixo existe por uma decisão específica tomada ao longo do desenvolvimento — documentado aqui para não ser "redescoberto" ou revertido por engano.

### 5.1 Dinheiro sempre em centavos inteiros

`valorInput` guarda apenas dígitos (`replace(/\D/g,'')`) e monta `totalCents` como inteiro. Toda formatação para exibição (`centsToBR`, `brl`) converte centavos → string, nunca o contrário. **Nunca fazer contas com o valor de string/float.**

### 5.2 Divisão exata da parcela, sem sobra

```js
base = Math.floor(totalCents / n)
rem  = totalCents - base * n
```

As primeiras `rem` parcelas recebem `base + 1` centavos; as demais recebem `base`. Isso garante que a soma das parcelas bate **exatamente** com o valor total, sempre. Quando `rem > 0`, aparece o aviso "Para fechar o total exato, 1 centavo foi somado em...".

### 5.3 Competência é fixa, não recorrente

A Competência informada no formulário é uma **data única** (parcela de uma compra), repetida em todas as linhas da tabela (`compStr` calculado uma vez, fora do laço). **Não é** um contador de meses — isso já foi corrigido explicitamente numa iteração anterior; não reintroduzir incremento de competência por engano.

### 5.4 Vencimento avança 1 mês por parcela, com ajuste de fim de mês

Função `addMonthsDate(y, m1, d, add)`: soma meses e ajusta o dia se o mês de destino for mais curto (ex.: dia 31 de janeiro + 1 mês → 28 ou 29 de fevereiro, conforme o ano). Também trata virada de ano corretamente (`total = y*12 + (m1-1) + add`, depois `Math.floor`/`%`).

### 5.5 Referência: `PARC. X/X`, com prefixo opcional de Nota Fiscal

```
Sem NF: PARC. 1/12
Com NF: NFe 999 PARC. 1/12
```

Só aplica o prefixo se `nfSelect.value === 'sim'` **e** `nfNum` estiver preenchido — regra em `render()`, variável `nfPrefix`.

### 5.6 Descrição: nº da parcela é opcional, mas a competência nunca some

```
descParc = Sim: Fatura Mensal Ref. 09/2025 - 07/10
descParc = Não: Fatura Mensal Ref. 09/2025
```

Importante: a opção "Não" tira **apenas** o `- X/X` final. Nunca remove `Fatura Mensal Ref. MM/AAAA` — isso foi pedido explicitamente pelo usuário ("Não retira a informação da Parcela").

### 5.7 Período: sempre 1º ao último dia do mês da Competência

```js
last = new Date(y, m, 0).getDate()   // truque: dia 0 do mês seguinte = último dia do mês atual
```

Formato fixo: `Periodo: 01/MM/AAAA a DD/MM/AAAA` (sem acento em "Periodo", conforme pedido original). Recalculado a cada alteração do campo Competência (`compInput.addEventListener('input', ...)`), **não depende do botão Gerar**.

### 5.8 CNPJ: máscara brasileira progressiva

`00.000.000/0000-00`, aplicada caractere a caractere conforme o usuário digita (regex progressivas em `cnpjForn`). Fornecedor/CNPJ são **opcionais** e só entram na Ficha PDF se pelo menos um dos dois estiver preenchido (`pdfFornecedorHTML()`).

### 5.9 Botão Gerar é o único gatilho da tabela principal

Nenhum campo do formulário recalcula a tabela sozinho (isso mudou numa iteração — antes recalculava a cada tecla). Hoje só dois listeners disparam algo automaticamente sem o botão Gerar:

- `valorInput` → só reformata a máscara de moeda, não gera tabela.
- `compInput` → só atualiza o texto do Período.

### 5.10 Registro parcial é sempre "da parcela N até a última"

Não é um intervalo livre (não existe "de X até Y no meio"). `renderPartial()` faz `currentRows.slice(start - 1)`. Se essa regra mudar (ex.: passar a aceitar um intervalo fechado), é só trocar o `slice` por `slice(start-1, end)` e adicionar um segundo `<select>`.

### 5.11 Nome do arquivo do PDF é gerado a partir do próprio Período e Total

```js
document.title = ('Parcelamento Fornecedor_' + periodoStr().replace(':', '') + '_' + brl(totalCents)).replace(/\//g, '-');
```

Exemplo real: `Parcelamento Fornecedor_Periodo 01-11-2025 a 30-11-2025_R$ 22.013,27`. Isso funciona porque, ao usar "Salvar como PDF" no diálogo de impressão do Chrome, o navegador sugere `document.title` como nome do arquivo. O título original da aba é restaurado 500ms depois (`setTimeout`), para não deixar a aba "grudada" com esse nome.

**Importante:** as barras (`/`) das datas são trocadas por hífen (`-`) **somente nessa string do nome do arquivo** — o texto exibido no campo Período da tela continua com `/` normalmente. Isso existe porque `/` é o separador de pastas em qualquer sistema operacional; usá-lo dentro de um nome de arquivo faz o navegador cortar ou descartar o nome no primeiro `/`, fazendo a estrutura do nome sumir ao salvar o PDF (bug relatado e corrigido — ver seção 9).

---

## 6. Como cada bloco de código funciona

### 6.1 Máscara de moeda (`valorInput`)

Estratégia "digitar da direita para a esquerda": pega só os dígitos do campo, converte para inteiro (centavos), reformata o campo inteiro a cada tecla. Isso evita qualquer parsing de vírgula/ponto decimal do texto — o texto exibido é sempre **derivado** de `totalCents`, nunca a fonte.

### 6.2 `render()` — motor da tabela principal

1. Lê `parcelas`, `competencia`, `vencimento`.
2. Se algo obrigatório faltar (`totalCents<=0`, `n<1`, sem competência/vencimento) → limpa tudo, desabilita botões, sai.
3. Calcula `compStr` (fixo) e `descBase` (mês/ano fixo da descrição).
4. Laço `for i in [0, n)`: calcula centavos da parcela (5.2), vencimento (5.4), referência (5.5), descrição (5.6); empilha em `currentRows`; monta HTML da linha.
5. Escreve `rowsBody.innerHTML`, religa os cliques de cópia (`bindCells()`), atualiza resumo, aviso de arredondamento e habilita `copyBtn`/`pdfBtn`.
6. Chama `populateFilter()` no final — é isso que mantém o registro parcial sempre sincronizado com a tabela principal.

### 6.3 Cópia de célula (`cell`, `cellCopy`, `bindCellsIn`)

- `cell(cls, value)`: célula simples, clicável, copia o próprio texto (usado em Valor/Competência/Vencimento).
- `cellCopy(cls, value, label)`: célula com **botão de ícone dedicado** (usado em Referência/Descrição, que também têm o texto clicável).
- `bindCellsIn(container)`: liga o evento de clique em **qualquer** elemento com atributo `data-copy` dentro do container passado — por isso funciona igual na tabela principal (`bindCells()`) e na tabela de registro parcial (chamada direta com `partialRows`).
- Todo texto vai por `escapeHtml`/`escapeAttr` antes de virar HTML — proteção simples contra quebra de layout se algum campo (ex.: nome do fornecedor) tiver `<`, `>`, `&` ou aspas.

### 6.4 Copiar para a área de transferência (`copyText`)

Tenta `navigator.clipboard.writeText` (API moderna). Se falhar (ex.: página aberta via `file://` sem HTTPS, ou navegador antigo), cai para o método legado: cria um `<textarea>` invisível, seleciona o texto e usa `document.execCommand('copy')`. Isso é o que garante que a cópia funcione mesmo fora do GitHub Pages (ex.: testando o arquivo localmente).

### 6.5 Registro parcial (`populateFilter`, `renderPartial`)

- `populateFilter()`: reconstrói as opções do `<select>` (1ª em diante, 2ª em diante...) toda vez que a tabela principal é gerada. Preserva a seleção anterior se ainda for válida (ex.: se o usuário tinha escolhido "7ª em diante" com 10 parcelas e gera de novo com 12, a seleção "7ª" continua).
- `renderPartial()`: fatia `currentRows` a partir da posição escolhida, soma os `cents` de cada linha (`sumCents`) e escreve a tabela + o total copiável.

### 6.6 Ficha de Parcelamento / PDF — pipeline completo

Esta é a parte mais complexa do arquivo. Passo a passo:

1. **`pdfBtn` clicado → `openPdfPreview()`**
2. **`measurePdfMetrics()`**: cria uma página de teste **fora da tela** (`position:fixed;left:-9999px`), com o cabeçalho completo + 1 linha de tabela, mede em pixels reais do navegador do usuário:
    
    - `contentH` — altura útil de uma página A4 (já descontando o padding via `.pdf-page-inner{height:100%}`)
    - `headerH` — altura do bloco de cabeçalho (RONDA ALARMES + título + fornecedor + info + "Fluxo de Pagamento")
    - `theadH` — altura da linha de cabeçalho da tabela
    - `rowH` — altura de uma linha de dado
    
    Essa medição é feita **no navegador de quem está usando**, não é um valor fixo hardcoded — por isso a paginação se ajusta corretamente a diferentes zooms de tela, fontes carregadas ou não, etc.
3. **`paginateRows(rows, m)`**: com as medidas acima, calcula quantas linhas cabem na página 1 (`contentH - headerH - theadH`) e quantas cabem nas páginas seguintes (`contentH - theadH`, já que elas só repetem o cabeçalho da tabela, não o bloco RONDA ALARMES). Distribui `currentRows` em "fatias" (uma por página) e, por fim, tenta encaixar a linha de total (`TOTAL_MARK`) na última página; se não couber, cria uma página extra só para o total.
4. **Montagem do HTML**: para cada página, monta uma `<div class="pdf-page">`. Só a **primeira** (`i === 0`) recebe `pdfDocBlockHTML()` (cabeçalho completo). Todas recebem `<thead>` da tabela e o rodapé `Página X de Y`.
5. **`pdfCanvas.scrollTop = 0`**: garante que a prévia sempre abra do topo (bug corrigido — sem isso, se o usuário tivesse rolado a tela numa visualização anterior, a próxima abertura mantinha a posição de rolagem antiga, escondendo o cabeçalho).
6. **`pdfPrintBtn` clicado**: troca `document.title` pelo nome do arquivo (5.11), chama `window.print()`, e restaura o título 500ms depois.

**Por que a paginação é feita em JavaScript e não só em CSS de impressão?** Porque o requisito "Página X de **Y**" (o total de páginas) não é algo que o CSS de impressão dos navegadores consiga expor de forma confiável (a Paged Media spec que permitiria isso não é implementada no Chrome). Medindo e paginando manualmente em JS, o total de páginas é sempre conhecido antes de renderizar, e o rodapé pode mostrá-lo com precisão.

**CSS de impressão (`@media print`)**: esconde tudo (`body * { visibility:hidden }`) exceto o `#pdfOverlay`, remove sombra/margens das páginas e força quebra de página entre cada `.pdf-page` (`page-break-after: always`, exceto na última). `@page { size:A4; margin:0 }` porque as margens já são simuladas via `padding` de cada `.pdf-page` (16mm/14mm/18mm/14mm) — isso dá controle total sobre o layout, em vez de depender da margem de impressão do navegador (que varia por SO/impressora).

---

## 7. Guia rápido de manutenção

### 7.1 Quero mudar o nome/CNPJ da empresa no cabeçalho da Ficha

Editar a string fixa dentro de `pdfDocBlockHTML()`:

```js
'<div class="pdf-doc-company">RONDA ALARMES <span>CNPJ 07.501.719/0001-55</span></div>'
```

e também a mesma informação no rodapé, dentro de `openPdfPreview()`:

```js
'<span>RONDA ALARMES — CNPJ 07.501.719/0001-55</span>'
```

(propositalmente hardcoded, já que é uma única empresa usando a ferramenta — se um dia precisar virar campo editável, seguir o padrão do campo `fornecedor`/`cnpjForn`.)

### 7.2 Quero adicionar uma nova coluna na tabela

Precisa mexer em 4 lugares (todos redundantes de propósito, por ser HTML puro sem templating):

1. `<thead>` da tabela principal (HTML estático, por volta da linha ~456)
2. `<thead>` da tabela de registro parcial (HTML estático, por volta da linha ~493)
3. Dentro de `render()`: adicionar o novo campo ao objeto empurrado em `currentRows.push({...})` e à célula HTML montada no laço
4. Dentro de `renderPartial()`: adicionar a célula correspondente
5. Se a coluna também deve aparecer na Ficha PDF: `pdfTheadHTML()` e `pdfRowHTML(r)`

### 7.3 Quero mudar a regra de quantas parcelas cabem por página no PDF

Não mexer em números fixos — a lógica já é dinâmica (seção 6.6). Se a página estiver "apertada" ou "sobrando" espaço, o ajuste correto é no **CSS** (`.pdf-page` padding, `.pdf-table td` padding, `.pdf-doc-block` margins), porque `measurePdfMetrics()` vai automaticamente medir e recalcular a partir do CSS.

### 7.4 Quero permitir editar uma parcela individualmente (hoje é só leitura)

Hoje `currentRows` é sempre reconstruída do zero a cada `render()`. Para permitir edição manual, seria necessário: (a) tornar as células da tabela editáveis (`contenteditable` ou trocar `<td>` por `<input>`), (b) sincronizar de volta para `currentRows[i]` em vez de recalcular tudo via `render()`. Mudança estrutural — avaliar com cuidado antes de implementar, pois `renderPartial()` e a Ficha PDF dependem de `currentRows` estar sempre consistente com o que a tabela mostra.

---

## 8. Limitações conhecidas (por desenho, não por bug)

- **Sem persistência**: recarregar a página apaga tudo. Não há autosave.
- **Sem validação de CNPJ (dígito verificador)**: a máscara só formata a digitação; não valida se o CNPJ é matematicamente válido.
- **Impressão depende do navegador**: o fluxo "Imprimir → Salvar como PDF" foi desenhado e testado para o **Chrome/Edge** (motor Blink). Em outros navegadores, o nome de arquivo sugerido a partir de `document.title` pode não funcionar da mesma forma.
- **Um único vencimento inicial**: todas as parcelas avançam a partir da mesma data-base; não há suporte a vencimentos com dias diferentes por parcela.
- **Um único vendedor/empresa fixo no cabeçalho da Ficha** (RONDA ALARMES) — ver 7.1 se isso precisar virar multiempresa.

---

## 9. Histórico resumido de decisões (para não "desfazer" correções já feitas)

|Decisão|Por quê|
|---|---|
|Divisão em centavos inteiros, não float|Evitar erro de arredondamento de ponto flutuante|
|Competência fixa (não incrementa por parcela)|É parcela de uma única compra, não recorrência mensal — bug relatado e corrigido|
|Correção do ano no vencimento (`v.y` em vez de `v.year`)|Bug histórico que gerava `undefined` no ano ao virar de 2025→2026|
|Nº da parcela na descrição virou opcional, mas a competência nunca some|Pedido explícito do usuário|
|Botão "Gerar" como único gatilho da tabela|Antes recalculava a cada tecla; trocado para reduzir "flicker" e permitir preencher todos os campos (incluindo NF/CNPJ) antes de gerar|
|Reset de `scrollTop` da prévia do PDF|Bug em que a prévia reabria rolada, escondendo o cabeçalho da Ficha|
|Paginação do PDF calculada em JS, não em CSS puro|CSS de impressão não expõe "total de páginas" de forma confiável nos navegadores|
|Barras (`/`) trocadas por hífen só no nome do arquivo do PDF|`/` é separador de pastas; usá-lo no `document.title` fazia o navegador cortar o nome sugerido ao salvar como PDF|

---

_Este documento deve ser atualizado sempre que uma regra de negócio mudar — é a fonte de verdade para quem não participou do desenvolvimento original._