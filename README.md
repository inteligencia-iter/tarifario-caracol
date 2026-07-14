# Tarifário — Parque do Caracol / Serra Gaúcha (protótipo v1)

Protótipo de dashboard de tarifário para a região Serra Gaúcha (Canela/Gramado, RS),
com o Parque do Caracol como atrativo próprio do Grupo Iter.

## O que tem aqui

- `index.html` — dashboard estático (React + Recharts + Tailwind via CDN, sem build step),
  seguindo o mesmo padrão do dashboard já em produção para o Rio de Janeiro
  (repositório do projeto principal `projeto_tarifario`).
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
  mecanismo por concorrente.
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
