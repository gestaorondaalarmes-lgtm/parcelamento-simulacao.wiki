<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gerador de Parcelas</h1>
<p>Ferramenta única em HTML (sem instalação, sem dependências de backend) para gerar a relação de parcelas de um parcelamento, pronta para copiar e colar em planilhas ou no Nibo.</p>
<p><strong>Acesse em:</strong> https://gestaorondaalarmes-lgtm.github.io/parcelamento-simulacao/</p>
<h2>O que ela faz</h2>
<p>A partir do valor total, número de parcelas, competência e vencimento inicial, gera uma tabela com:</p>

Referência | Valor da Parcela | Competência | Vencimento | Descrição
| -- | -- | -- | -- | -- |

<ul>
<li><strong>Valor da parcela</strong>: divisão exata em centavos (sem erro de arredondamento) — se sobrar centavo, ele é distribuído nas primeiras parcelas.</li>
<li><strong>Competência</strong>: fixa em todas as linhas (é uma parcela de uma compra, não uma recorrência mensal).</li>
<li><strong>Vencimento</strong>: avança um mês por parcela a partir da data inicial, ajustando automaticamente o dia em meses mais curtos (ex.: dia 31 → último dia de fevereiro) e virando o ano corretamente.</li>
<li><strong>Referência</strong>: <code>PARC. X/X</code>, com prefixo opcional de Nota Fiscal (ex.: <code>NFe 999 PARC. 1/12</code>).</li>
<li><strong>Descrição</strong>: <code>Fatura Mensal Ref. MM/AAAA</code>, com o número da parcela ao final quando habilitado (ex.: <code>Fatura Mensal Ref. 01/2026 - 01/12</code>).</li>
</ul>
<h2>Campos do formulário</h2>
<ul>
<li><strong>Valor total</strong> — com máscara de moeda automática.</li>
<li><strong>Nº de parcelas</strong></li>
<li><strong>Competência</strong> — data completa; define o mês fixo usado na tabela e no período.</li>
<li><strong>Vencimento inicial</strong></li>
<li><strong>Nota Fiscal</strong> (Sim/Não) — se Sim, abre Tipo (NFe / NFS / Outros) e o número da nota, que passam a compor a Referência.</li>
<li><strong>Nº da parcela na descrição</strong> (Sim/Não) — controla se a Descrição traz o <code>X/X</code> no final.</li>
<li><strong>Período</strong> — calculado automaticamente a partir da Competência (1º ao último dia do mês, ex.: <code>Periodo: 01/12/2026 a 31/12/2026</code>). Clique no texto para copiar.</li>
<li><strong>Botão Gerar</strong> — dispara a geração da tabela.</li>
</ul>
<h2>Registro parcial</h2>
<p>Abaixo da tabela principal, um seletor <strong>"Considerar a partir da parcela"</strong> monta uma segunda tabela somente com a parcela escolhida em diante (ex.: da 7ª à última), com o <strong>total somado</strong> dessas parcelas e botão para copiar esse valor.</p>
<h2>Copiar e colar</h2>
<ul>
<li>Clique em qualquer célula (ou no ícone de cópia em Referência/Descrição) para copiar só aquele valor.</li>
<li>Botão <strong>Copiar tabela</strong> copia todas as linhas em formato TSV (compatível com Excel/Nibo), com ou sem cabeçalho.</li>
</ul>
<h2>Publicação</h2>
<p>Arquivo hospedado via GitHub Pages a partir da raiz do repositório (<code>main</code> / <code>root</code>). Como o Pages serve automaticamente o arquivo <code>index.html</code>, o deploy exige que o arquivo principal tenha exatamente esse nome, em minúsculas.</p></body></html><!--EndFragment-->
</body>
</html>
