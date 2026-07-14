# Tarifário — Parque do Caracol / Serra Gaúcha (protótipo v2)

Protótipo de dashboard de tarifário para a região Serra Gaúcha (Canela/Gramado, RS),
com o Parque do Caracol como atrativo próprio do Grupo Iter.

## Novidades da v2

- Os **24 atrativos mapeados** da região aparecem no dropdown (antes só 6
  apareciam) — os que ainda não têm preço coletado aparecem esmaecidos,
  marcados como "sem preço coletado", em vez de ficarem de fora da lista ou
  ganharem um número inventado.
- Gráfico de "Revisão de Previsão" reconstruído com **preço real e móvel**:
  além do caso do Bondinho Aéreo (preço muda pela data de COMPRA), foi
  adicionado o caso do Alpen Park (preço muda pela **data de VISITA**
  escolhida no calendário — R$158,90 até 02/ago, R$148,90 depois).
- Duas abas novas com visualizações temporais "fora da caixa":
  - **Calendário de Preços**: heatmap estilo GitHub para o preço dinâmico
    diário do Olivas de Gramado (padrão semanal + exceções de D0 e evento).
  - **Comparativo entre Concorrentes**: ranking horizontal do maior preço
    observado por atrativo.

## O que tem aqui

- `index.html` — dashboard estático (React + Recharts + Tailwind via CDN, sem build step),
  com 4 abas: Visão Geral, Calendário de Preços, Revisão de Previsão e
  Comparativo entre Concorrentes. Segue o mesmo padrão do dashboard já em
  produção para o Rio de Janeiro (repositório do projeto principal
  `projeto_tarifario`).
- Identidade visual: fonte **Archivo** (Google Fonts) e cores extraídas das
  CSS custom properties reais do site
  [parquecaracol.com.br/pt/comprar-ingresso](https://parquecaracol.com.br/pt/comprar-ingresso)
  (inspecionadas via `getComputedStyle` em 14/07/2026):
  - `--primary: #056e39`
  - `--primary-light: #259348`
  - `--primary-hover: #055e32`
  - `--secondary: #fa8316`
  - `--success: #39b44a`
  - `--error: #ec1943`
  - `--attention: #facc15`

  A fonte "Americane" (HVD Fonts/Adobe Fonts) foi cogitada mas descartada:
  não é a fonte real usada no site do Caracol hoje (que usa Archivo, confirmado
  via CSS computado) e exigiria licença paga do Adobe Fonts para embutir num
  site público.

- Dados: amostra de preços reais coletados manualmente durante o mapeamento
  da região (jul/2026) — **esta região ainda não tem coletor automatizado**
  rodando (só o Rio de Janeiro coleta hoje). Ver `CONHECIMENTO.md` do
  repositório principal (`projeto_tarifario`) para o detalhe de cada
  mecanismo por concorrente. Dos 24 atrativos/variantes mapeados, **8 já têm
  preço real observado**; os demais 16 têm o mecanismo de coleta já
  resolvido em `config_atrativos.py`, mas nenhum valor foi registrado ainda
  — aparecem na tabela como "sem preço coletado", não com número inventado.
- Um protótipo de "gráfico de vintages" (revisão de previsão de preço),
  usando o caso real do Bondinho Aéreo (Parques da Serra), cujo reajuste de
  R$120 para R$130 em junho/2026 foi retroativo a todo o calendário futuro.
  Esse gráfico só fica genuinamente útil com 3+ coletas semanais reais no
  histórico — aqui está ilustrado com as duas datas de consulta conhecidas.

## Como rodar localmente

Não precisa de build nem de servidor especial:

```
python -m http.server 8000
```

E abrir `http://localhost:8000` no navegador.

## Próximos passos (fora do escopo desta v1)

- Conectar um coletor automatizado real para a Serra Gaúcha (hoje só existe
  a configuração/mapeamento em `regioes/config_atrativos.py` do projeto
  principal, sem coletor implementado).
- Uma vez existindo histórico semanal real, o gráfico de vintages passa a
  usar dados de verdade em vez do exemplo ilustrativo.
