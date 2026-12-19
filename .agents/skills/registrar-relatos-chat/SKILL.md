---
name: registrar-relatos-chat
description: Registra operações e observações de campo relatadas pelo agrônomo ou operador da Alma Gerais por texto ou ditado no chat. Use ao receber relatos, esclarecimentos e correções, mesmo sem pedido explícito de registro. Confirme nomes de produtos ambíguos e cadastre produtos novos confirmados.
---

# Registrar relatos pelo chat

Leia `AGENTS.md` inteiro. Trabalhe no checkout de `almagerais-dev/wiki-vinhedo-codex`.
O agrônomo ou operador envia o relato diretamente no chat, digitado ou pelo modo de transcrição
de voz. Trabalhe com o texto recebido durante o atendimento. O fluxo anterior do Granola foi encerrado.

## 1. Entender e esclarecer

Acione esta skill ao reconhecer um relato de campo, mesmo numa mensagem que também faça uma
pergunta. Em uma conversa em que o agrônomo se apresentou ou foi identificado explicitamente, use
essa atribuição nos relatos seguintes enquanto o falante permanecer claro, sem pedir nova identificação.
Aplique “Perfis de atendimento” de `AGENTS.md` para ajustar a linguagem. Distinga quem relata
de quem executou a operação. Se a autoria estiver ambígua, pergunte quem fez o relato ou a observação. Preserve a
mensagem enquanto aguarda a confirmação e deixe `operador` sem preencher quando desconhecido.
O texto da transcrição, por si só, não autentica o falante. Separe quem enviou o relato de quem
executou a operação quando forem pessoas diferentes. Aceite relatos dos demais operadores.

Distinga fato ocorrido de intenção, pergunta ou recomendação. Extraia data do fato, local,
setores, operação/observação, produtos, doses, unidades e estágio quando declarados. Pergunte
pelos campos essenciais ausentes no próprio chat, sem exigir que o operador preencha um formulário.
Resolva “hoje” e “ontem” pela data da mensagem em `America/Sao_Paulo`, preservando a expressão
original e explicitando a data usada. Se a data da mensagem não for conhecida, pergunte.
Não deduza variedades do cadastro, setores da ordem de polígonos, produtos de relatos vizinhos
ou estágio apenas pela proximidade com a poda. A convenção vigente de safra é o ano da colheita
(poda de agosto de 2026 → safra 2027), ainda pendente de confirmação; sinalize essa convenção.
Estágio incerto fica `null`, com pendência. Contradições exigem esclarecimento do operador.

### Conferir todos os produtos citados

1. Preserve o nome como recebido na fonte. Para cada produto, busque em `wiki/produtos/`, no
   índice e, quando necessário, nas fichas de `raw/fichas-tecnicas/`. Compare nome comercial,
   variantes de grafia, formulação, concentração e fabricante quando informados. Uma correspondência
   inequívoca permite reutilizar a página canônica.
2. Se o nome for abreviado, parecido, mal transcrito ou compatível com mais de uma ficha, pergunte
   qual é o produto. Cite o termo recebido e as opções plausíveis do catálogo. Exemplo:
   “Quando você disse ‘Karate Zeon’, era o 50 CS, o 250 CS ou outro produto? Qual é o nome completo
   no rótulo?” Mesmo um único candidato parecido exige confirmação. Não complete pela semelhança,
   pelo ingrediente ativo ou por outras aplicações.
3. Se a pessoa disser que é outro produto ou não houver candidato, confirme o nome comercial
   completo conforme o rótulo. Peça concentração, formulação ou fabricante quando forem necessários
   para distinguir variantes. Registre a resposta como nova fonte ligada ao relato, mesmo que venha
   por ditado. Enquanto a identidade estiver em aberto, registre a pendência com a grafia original.
   Registre os fatos independentes já confirmados, sem atribuir o produto incerto ao evento.
4. Para cada produto confirmado, reutilize a página correta ou crie uma única página em
   `wiki/produtos/` com o gabarito `_modelo-produto.md`. Busque de novo antes de criar para evitar
   duplicatas. Cite a fonte da confirmação e os documentos técnicos locais disponíveis. Sem ficha
   técnica, cadastre a identificação já confirmada, deixe campos técnicos desconhecidos como
   `null` ou listas vazias, mantenha `registrado_para_videira: indeterminado` e anote a lacuna.
   Uma dose relatada descreve a operação e permanece no evento.
5. Adicione cada página nova à seção Produtos de `index.md` e ligue o evento à ficha confirmada
   quando houver uso relatado. Resolva pendências no log e no painel, atualizando o evento original
   quando ele já existir. O registro está completo quando cada produto citado tem uma ficha
   canônica confirmada ou uma pendência explícita de identificação.

## 2. Preservar a fonte e evitar duplicações

Antes de criar arquivos, confira `raw/registros-*/`, eventos e `log.md` para identificar relatos
já registrados, repetições e pendências. O mesmo fato repetido não gera outro evento; uma nova
mensagem que o confirme pode ser preservada como fonte adicional.

Salve as mensagens relevantes literalmente, sem substituir pelo resumo do agente, em uma fonte
nova em `raw/registros-manejo/` ou `raw/registros-ciclos-videira/`. Uma mensagem mista tem uma
única fonte. Nome: `AAAA-MM-DD-macaia-relato-chat-<identificador>.md`, pela data de recebimento.
Use `origem: chat`, `registro_chat_id`, `recebido_em`, `ingerido_em`, `local` e `operador` quando
conhecido. Para um relato ditado, preserve literalmente o texto recebido, inclusive palavras
incertas. Registre que veio por transcrição de voz somente quando isso for conhecido.
Preserve IDs/links da conversa e das mensagens se disponíveis; na ausência deles,
gere um UUID local uma única vez (`python3 -c 'import uuid; print(uuid.uuid4())'`) e identifique-o
como ID local, sem inventar link ou ID da plataforma. Não exija `granola_id`.

Fontes existentes nunca são editadas nem apagadas. Esclarecimentos viram outra fonte com seu
próprio ID e referência à anterior. Relacione ambas em `fontes` no evento e registre a resolução
no log, preservando a pendência antiga. Fonte sem dado essencial pode ficar sem evento.

## 3. Criar eventos e indexar

Copie `wiki/eventos/_modelo-evento.md`; repita o `registro_chat_id` da fonte primária e cite todas
as fontes usadas. Separe fatos por data, operação e estágio. Uma operação idêntica na mesma data
em vários setores pode ter um único evento com `setores` e nome
`AAAA-MM-DD-macaia-setores-<a>-<b>-<descricao>.md`. Períodos têm `data` inicial e `data_inicio`/`data_fim`.
Não altere silenciosamente fatos contraditos: esclareça e documente a correção e suas fontes.

Atualize histórico mensal de cada setor (uma linha por evento), links de volta dos setores,
linha do tempo da safra, temas e variedades afetados. Inclua históricos novos no `index.md`;
eventos atômicos não entram no índice raiz. Acrescente `ingest` no `log.md` com ID/caminho da fonte,
eventos e índices afetados; registre `pendencia` para ambiguidades e a resolução quando respondida.
Atualize também `wiki/pendencias.md` ao abrir ou resolver dúvidas, citando a evidência da resolução.
Não proponha relações causais durante o registro factual.

## 4. Validar e responder

Rode `python3 tools/validar-wiki.py` e revise `git diff` e arquivos novos.
Confira que nenhuma fonte preexistente de `raw/` foi alterada ou apagada e que cada evento cita
sua fonte. Confira a cobertura dos produtos citados, os links para as fichas e o índice de produtos.
O utilitário legado `tools/granola-ingeridos.py` não é necessário para registros de chat.
Responda com os fatos registrados, datas e setores, links das fichas novas ou confirmadas e perguntas pendentes.
Siga o protocolo de sincronização, publicação e merge delegado ao Codex em `AGENTS.md`.
Inclua a validação e as alterações no resumo de gestão do PR. Para o operador, siga a seção
“Atendimento aos operadores de campo” e confirme o resultado sem termos de Git.
