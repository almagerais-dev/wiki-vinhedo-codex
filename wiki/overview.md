---
tipo: overview
titulo: Visão geral do vinhedo
locais: [macaia]
fontes:
  - raw/mapa-plantio/2026-08-29-mapa-de-plantio-alma-gerais-vivert.json
  - raw/mapa-plantio/2026-08-29-plantio-vivert.geojson
  - raw/mapa-plantio/2026-08-29-confirmacao-doze-setores.md
  - raw/mapa-plantio/2026-08-29-mapa-rotulado-setores.png
  - dados-vivos/estacao-meteorologica.md
  - dados-vivos/gestao-vinicola.md
atualizado_em: 2026-12-19
---

# Visão geral — Vinhedo Alma Gerais

Página de síntese de mais alto nível. O agente mantém aqui um panorama curto do estado atual do
vinhedo, com links para os hubs principais. Deve caber "de olhada" e sempre apontar para o detalhe.

## Locais

- [[macaia]] (ativo)
- _São Geraldo: expansão futura._

## Como navegar

- Perguntas sobre **um período** → comece pela safra: [[safra-2026]] e [[safra-2027]].
- Perguntas sobre **uma área** → páginas de setor em `wiki/setores/`.
- Perguntas sobre **uma casta** → páginas de variedade em `wiki/variedades/` (ex.: [[syrah]]).
- Perguntas sobre **"por que aconteceu"** → `wiki/correlacoes/` e `wiki/hipoteses/` (sempre com
  evidência datada; correlação não é causalidade).

## Retrato documentado e limites de atualização

- **Clima:** em 2026-07-14, a estação WS Clima `966` estava online e o histórico retornou zero
  linhas nos intervalos consultados. Isso não comprova o estado atual nem ausência de fenômenos.
  Não houve nova consulta nesta revisão; ver [[clima]].
- **Safra:** o InnoVint registrava 19.645,7 kg de recebimentos da safra 2026 até 2026-07-14. Ver
  [[safra-2026]].
- **Adega:** única vinícola no escopo é `Alma Gerais`; origens cadastradas incluem áreas próprias e
  fornecedores. Ver [[operacao-de-adega]].
- **Mapa de plantio:** doze setores georreferenciados (10,7374 ha) com ruas, variedades e 35.921
  plantas no cadastro de 2026-08-29. Ver [[macaia]] e as páginas [[setor-01]] a [[setor-12]].
- **Campo:** há registros de preparo, poda, Dormex, fertirrigação, pulverização e desbrote,
  além de início de brotação em parte dos setores. Consulte [[safra-2027]], [[poda-desfolha]],
  [[irrigacao]], [[fitossanidade]] e [[fenologia]]. Os eventos de campo registrados chegam a
  2026-09-18; isso não descreve a situação do vinhedo em 2026-10-26.
- **Registro:** novos relatos são recebidos diretamente no chat e preservados como fontes.
- **Pendências:** datas, produtos, doses, estágios e relações cadastrais ainda exigem
  esclarecimentos; ver [[pendencias]].

## Consulta de 19/12/2026

A estação 966 estava online às 11h (Brasília), com 29,7 °C, umidade de 64% e sem chuva no instante da leitura. O InnoVint permitiu ler a conta Alma Gerais, lotes e recebimentos. A consulta foi amostral e não atualiza a fenologia.

- WS Clima, `dados-vivos/estacao-meteorologica.md`, GET /stations/966/details e /stations/966/data/current.
- InnoVint, `dados-vivos/gestao-vinicola.md`, GET /api/v1/wineries e, na vinícola wnry_V901KQJ58M316DV7NDEP64ZW, /lots?limit=1 e /actions/receiveFruitActions?limit=1.
