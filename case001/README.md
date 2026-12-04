# ProBuild Operational Excellence | Case 001

Estudo demonstrativo DMAIC de uma operação fictícia em marketplace. Todos os dados são sintéticos e as melhorias são projetadas, não resultados observados. Não representa certificação ou afiliação ao Mercado Livre.

## Uso
Abra `index.html` em um navegador moderno. Nenhuma dependência externa, credencial ou instalação necessária. O dashboard calcula contribuição, margem, ROAS, ACOS, TACOS, logística/pedido e ROI de implantação.

## Publicação GitHub Pages
Crie um repositório público `probuild-operational-excellence`, envie os arquivos à raiz da branch `main`, selecione Settings → Pages → Deploy from a branch → main → /(root) → Save. Verifique a URL exibida pelo GitHub após o deploy. Não envie dados privados. O HTML possui metadados de indexação; indexação não é garantida.

## Modelagem
Contribuição = receita − CMV − tarifas − logística − Ads − tributos − operação variável. CMV 45%, tributos 6%, operação variável R$ 3.000. ROAS = receita atribuída / Ads; ACOS = Ads / receita atribuída; TACOS = Ads / receita total. Ganho normalizado = contribuição projetada − receita projetada × 8%. ROI de implantação no primeiro mês de resultados = (ganho normalizado − 3.000)/3.000. Pontualidade é uma meta, sem baseline observado. O Pareto é potencial estimado, não economia realizada.

A análise de campanhas assume margem pré-Ads de 25% para os SKUs anunciados; B e C estão no equilíbrio. Validar incrementalidade e custos antes de escalar. As taxas não representam tabela oficial. O cenário não estabelece causalidade entre verba e receita.

## Arquivos
- index.html: site responsivo, gráficos SVG e simulador local.
- dados-financeiros.csv: baseline e projeção.
- campanhas.csv: dados sintéticos de publicidade.
- pareto.csv: oportunidades de desperdício.
- robots.txt: referência para publicação na raiz de domínio (em GitHub Pages de projeto, robots.txt deve estar na raiz do host para ter efeito global).
