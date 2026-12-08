# wiki-vinhedo-codex — Memória de IA da Alma Gerais

Base de conhecimento viva da vinícola **Alma Gerais** (sul de Minas Gerais), mantida
pelo Codex e inspirada no padrão [LLM Wiki do Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

O objetivo é dar aos nossos agentes uma **memória persistente e interligada** sobre tudo o que
acontece no cultivo das uvas e na produção dos vinhos — para que eles consigam *ligar os pontos*
ao longo do tempo e apoiar as decisões do time de campo, do enólogo e dos consultores.

Este repositório, `almagerais-dev/wiki-vinhedo-codex`, é uma **cópia independente** de
`almagerais-dev/wiki-vinhedo`. Sua operação e evolução acontecem aqui, sem sincronização
automática ou alterações no repositório original. O conhecimento importado permanece preservado.

As skills do Codex ficam em `.agents/skills/`; os arquivos em `.cursor/skills/`
encaminham para os mesmos procedimentos canônicos. Consulte o [guia de uso no Codex](docs/uso-no-codex.md).
Os registros de campo são informados pelo operador diretamente no chat. Não há coleta diária
nem busca de transcrições; o fluxo anterior do Granola foi encerrado.

## Locais de cultivo

- **Macaia** (foco atual)
- _São Geraldo — expansão futura. A estrutura já é multi-local; basta adicionar a página em `wiki/locais/` quando entrar._

## A ideia central

Não é um RAG que redescobre tudo a cada pergunta. É uma **wiki que o agente constrói e mantém**:
ele lê as fontes, extrai o essencial, cria/atualiza páginas, cruza referências e sinaliza
contradições. Você cura as fontes e faz as perguntas; o agente faz todo o fichamento.

## As camadas

| Camada | Pasta | Quem escreve | O que é |
|---|---|---|---|
| Fontes brutas | `raw/` | Humanos + rotinas | Fonte local, imutável após a entrada. Novas fontes são acrescentadas; as existentes nunca são alteradas. |
| Wiki | `wiki/` | Agente | Conhecimento gerado: entidades, temas, eventos, correlações, hipóteses. |
| Dados vivos | `dados-vivos/` | Humanos + agente | *Como acessar* as APIs (WS Clima e InnoVint). Não guarda dados crus. |
| Schema | `AGENTS.md` | Humanos + agente | As regras e workflows que o agente segue. |

Navegação: `index.md` (catálogo de páginas) e `log.md` (histórico cronológico).

## Como usar (resumo)

- **Registrar pelo chat**: relate o que aconteceu, quando e em quais setores. O agente esclarece
  dúvidas no chat, preserva a mensagem como fonte e atualiza eventos e históricos da wiki.
- **Outras fontes**: coloque documentos em `raw/` e peça ao agente para processá-los.
- **Pesquisar**: quando solicitado explicitamente, o agente pode pesquisar fora da wiki,
  priorizando estudos de viticultura em clima tropical.
- **Consultar setores**: o agente usa históricos mensais para localizar os eventos pertinentes, sem
  carregar todo o histórico quando a pergunta não exige.
- **Perguntar**: desde a primeira pergunta, o agente consulta o checkout e cita os arquivos que
  sustentam a resposta. Documentos vinculados à sessão ficam fora da consulta.
- **Revisar**: peça periodicamente uma revisão (contradições, dados vencidos, lacunas).

As convenções detalhadas estão em `AGENTS.md`.
