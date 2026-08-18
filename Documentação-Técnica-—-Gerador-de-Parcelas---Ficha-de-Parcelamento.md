<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação Técnica — Gerador de Parcelas / Ficha de Parcelamento</h1>
<blockquote>
<p>Objetivo deste documento: permitir que <strong>qualquer pessoa</strong>, sem ter acompanhado o desenvolvimento, entenda o arquivo <code>index.html</code>, saiba onde mexer com segurança e não precise "adivinhar" nenhuma regra de negócio. Mitiga o risco de dependência de uma única pessoa (fator ônibus).</p>
</blockquote>
<ul>
<li><strong>Arquivo único:</strong> <code>index.html</code></li>
<li><strong>Tecnologia:</strong> HTML + CSS + JavaScript puro (vanilla), sem build, sem framework, sem dependência de backend.</li>
<li><strong>Dependência externa:</strong> apenas fontes do Google Fonts (<code>IBM Plex Sans</code> e <code>IBM Plex Mono</code>), carregadas via <code>&lt;link&gt;</code> no <code>&lt;head&gt;</code>. Sem essa conexão, o navegador usa as fontes de fallback definidas (<code>-apple-system, Segoe UI, Roboto...</code>) e a ferramenta continua funcionando normalmente.</li>
<li><strong>Hospedagem:</strong> GitHub Pages, servido a partir da raiz do repositório (<code>main</code> / <code>root</code>). Por isso o arquivo <strong>precisa se chamar <code>index.html</code></strong>, exatamente em minúsculas — é o nome que o GitHub Pages busca automaticamente na URL raiz.</li>
</ul>
<hr>
<h2>1. O que a ferramenta faz (visão de negócio)</h2>
<p>Duas telas em uma:</p>
<ol>
<li><strong>Gerador de parcelas</strong> — a partir de valor total, nº de parcelas, competência e vencimento, monta a tabela de parcelamento (Referência, Valor, Competência, Vencimento, Descrição), pronta para copiar e colar em planilha/Nibo.</li>
<li><strong>Ficha de Parcelamento — Fornecedores (PDF)</strong> — a partir da mesma tabela gerada, monta um documento formal (cabeçalho RONDA ALARMES, dados do fornecedor, período, tabela completa e totalizador), paginado em A4, para impressão/exportação em PDF.</li>
</ol>
<p>Não existe passo 3: <strong>tudo acontece dentro deste único arquivo</strong>, sem envio de dados para nenhum servidor. Tudo é processado no navegador do usuário.</p>
<hr>
<h2>2. Estrutura do arquivo</h2>
<pre><code>&lt;head&gt;           -&gt; fontes + &lt;style&gt; (todo o CSS do documento)
&lt;body&gt;
  .wrap          -&gt; formulário + tabela principal + registro parcial
  #toast         -&gt; aviso flutuante "Copiado"
  #pdfOverlay    -&gt; tela cheia da Ficha de Parcelamento (prévia + impressão)
  &lt;script&gt;       -&gt; toda a lógica (sem funções externas, um único bloco)
&lt;/body&gt;
</code></pre>
<p>Não há separação em arquivos <code>.js</code>/<code>.css</code> — é proposital, para manter a ferramenta como <strong>um único arquivo copiável/hospedável</strong> sem pipeline de build.</p>
<hr>
<h2>3. Mapa de elementos (IDs) e para que servem</h2>
<h3>3.1 Formulário principal</h3>

ID | Campo | Observação
-- | -- | --
valor | Valor total | Máscara de moeda; fonte da verdade é a variável totalCents (em centavos), não o texto exibido
parcelas | Nº de parcelas | Número inteiro
competencia | Competência | <input type="date"> — é a data fixa usada em todas as linhas
vencimento | Vencimento inicial | <input type="date"> — avança 1 mês por parcela
nfSelect | Nota Fiscal (Sim/Não) | Controla exibição de nfTipoField/nfNumField
nfTipo | Tipo da NF (NFe/NFS/Outros) | Só visível se nfSelect = sim
nfNum | Número da NF | Só visível se nfSelect = sim
descParc | Nº da parcela na descrição (Sim/Não) | Controla se a Descrição termina com - X/X
fornecedor | Fornecedor (opcional) | Só aparece na Ficha PDF, se preenchido
cnpjForn | CNPJ (opcional) | Máscara automática 00.000.000/0000-00; só aparece na Ficha PDF, se preenchido
periodo | Texto do período (somente leitura, calculado) | Clicável para copiar
gerarBtn | Botão Gerar | Único gatilho que popula a tabela principal


<hr>
<p><em>Este documento deve ser atualizado sempre que uma regra de negócio mudar — é a fonte de verdade para quem não participou do desenvolvimento original.</em></p></body></html><!--EndFragment-->
</body>
</html>