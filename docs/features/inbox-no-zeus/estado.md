# Inbox no Zeus (fork do Zeus com as funções do WhatsApp Inbox)

- Nível: 2 (projeto novo, várias telas, integração com IA e MCP)
- Etapa: 4 de 7 Spec e tarefas prontas, aguardando o Go
- Próximo passo: Renan responde o card do Go (e habilita o Actions do fork, 1 clique) · com você
- Branch e PR: fork `renanrmsantos14/RenanInbox` (nome assumido, ver Pendências), branch `feat/inbox-no-zeus`, PR #1 dentro do fork (https://github.com/renanrmsantos14/RenanInbox/pull/1) · aberto, sem checks (Actions do fork desligado)
- Protótipo: pendente (decidido na spec: telas de status e busca em egui, depois do Go)
- Go: pendente
- PROD: ainda não
- Atualizado: 14/12/2026 10:40

## Decisões
| Data | Decisão | Por quê | Quem decidiu |
|---|---|---|---|
| 14/12/2026 | Base do fork: Zeus (não o ZapFast direto) | escolha dele; atualizações do ZapFast chegam via Zeus | Renan |
| 14/12/2026 | Repo na conta pessoal (`renanrmsantos14/<nome>`) | escolha dele | Renan |
| 14/12/2026 | WhatsApp Inbox atual segue até a paridade; roda como aparelho conectado separado | não ficar sem atendimento na migração | Renan |
| 14/12/2026 | Plataformas: Windows e Linux | manter o AppImage, como hoje | Renan |
| 14/12/2026 | Itens a levar: 1, 4, 6, 8, 11, 12, 13, 14, 16, 18, 19, 21, 23, 24, 25, 26, 27, 28, 31, 32, 34 (lista na seção abaixo); 11 é o mais importante | escolha dele | Renan |
| 14/12/2026 | Nome do repo: `RenanInbox` (sessão local sem ninguém para perguntar; segue o padrão RenanDock, RenanDrop) | renomear depois é 1 comando, mas quebra as atualizações instaladas, então trocar antes da 1ª release | Claude (a confirmar) |

## Itens escolhidos (numeração da lista enviada em 14/12/2026)
1 status Aberta/Aguardando/Resolvida · 4 rascunho por conversa · 6 respostas rápidas · 8 atalhos · 11 transcrição de áudio (Groq) · 12 MCP leitura · 13 MCP `propor_*` com rascunho pendente · 14 MCP envio com dupla validação · 16 texto/anexos/voz/citar/@/formatação · 18 enquete com quem votou · 19 enviar localização e contato · 21 responder em particular no grupo · 23 eventos, convites, ligações e avisos legíveis · 24 agenda e contatos na conta · 25 administrar grupos · 26 bloquear contato · 27 fixar, arquivar, silenciar, não lida · 28 busca em todo o histórico sem acento · 31 aviso de atualização · 32 reconexão com "Atualizando" · 34 versão no canto, release automático, instalador

## Fatos levantados (14/12/2026, clone do fork, commit do `main` em 14/12)
- Zeus: Rust + egui (fork próprio do egui), pacote único, ~269 mil linhas em `src/`. `whatsapp-rust` por git (rev fixa, feature `voip`).
- Arquitetura (AGENTS.md): `src/ui/` emite `Action`s aplicadas em `src/app.rs`; `src/backend.rs` roda tokio em thread própria com `Command`/`Event`; um `Backend` por conta (`src/account.rs`). Por conta: `session.db` (SQLite) e `archive.db` (SQLCipher, chave no keyring). Tabelas novas seguem o padrão de `src/archive/*.rs` (ex.: `drafts.rs`).
- AGENTS.md do Zeus proíbe automação (bots, API, MCP) e envio de conteúdo a terceiros; os itens 11–14 divergem do upstream para sempre (seção "Exceções do fork" no AGENTS.md, ver tarefa 0).
- AGENTS.md manda trunk-based (commit direto na `main`, sem branch); aqui seguimos o pedido do Renan (branch + PR no fork) porque o fork é dele e a `main` publica release.
- Não há transcrição de áudio no Zeus (`voice.rs`, `voice_input.rs`, `audio.rs` são gravação, microfone, push to talk).
- Marca e identidade em `src/brand.rs` (`NAME`, `ID`, `APP_USER_MODEL_ID`); o fork precisa de nome, id, AppId do instalador (`packaging/windows/zeus.iss`) e chave de atualização próprios para não colidir com o Zeus instalado.
- Dependências: o CI `policy` falha com git dependency fora de `crmne/`/org (`.github/scripts/check-dependency-sources.py`); crates do crates.io são livres. `reqwest` 0.12 (blocking, rustls) e `ureq` 3 já existem; `tokio` com `net`.

## CI do fork (conferido em 14/12/2026)
- O fork nasceu com Actions habilitado na API (`actions/permissions` = enabled) mas com **0 workflows registrados e 0 runs**: PR #1 não disparou nada e `gh workflow run` dá 404 ("não está na branch padrão"). É o estado "workflows de fork desativados": só some com o botão "I understand my workflows, go ahead and enable them" em https://github.com/renanrmsantos14/RenanInbox/actions (não há endpoint de API; o navegador do agente não tem login no GitHub).
- Depois do clique: `gh workflow run zeus-build.yml --ref feat/inbox-no-zeus -R renanrmsantos14/RenanInbox` (build Windows MSVC, macOS e Linux x86_64/aarch64 em `zeus-build.yml`) e `ci.yml` (policy, audit, testes). Os dois têm `workflow_dispatch`; `ci.yml` também roda no PR.
- Segredos: `zeus-build.yml` roda sem eles (só o GIF picker fica sem chave). Release assinado (`zeus-release.yml`) precisa de `ZEUS_UPDATE_SIGNING_KEY` e opcionais SignPath/GPG: tarefa 0.
- Status: **não verificado** (nenhum build rodou).

## Auditoria dos 21 itens (código do fork, `src/`)
| # | Item | Situação | Prova no código |
|---|---|---|---|
| 1 | Status Aberta/Aguardando/Resolvida | falta | `ChatFilter` (`model.rs`) só tem Todas, Não lidas, Privadas, Favoritas, Grupos, Canais; `archive/labels.rs` é etiqueta do WhatsApp, não status |
| 4 | Rascunho por conversa | já tem | `archive/drafts.rs`, `Command::SaveDraft` (`backend/worker.rs:7783`), `Event::Drafts` |
| 6 | Respostas rápidas | falta | só `Action::ReplyInteractive` (botões do WhatsApp); nenhum texto salvo |
| 8 | Atalhos | parcial | `SHORTCUTS` em `ui/keys.rs:816` (Ctrl+K busca, Alt+↑/↓ conversa, `?` ajuda, Ctrl+E arquiva); falta o de resolver (depende do 1) |
| 11 | Transcrição de áudio (Groq) | falta | `Content::Audio` (`model.rs:977`) sem texto; `voice.rs`/`voice_input.rs` só gravam |
| 12 | MCP leitura | falta | nenhuma API local nem modo `mcp` em `main.rs`; AGENTS.md proíbe |
| 13 | MCP `propor_*` + rascunho pendente | falta | só rascunho de digitação (`drafts.rs`), sem marca de "proposto" |
| 14 | MCP envio com dupla validação | falta | nenhuma ponte externa para `Command::SendText` |
| 16 | Texto, anexos, voz, citar, @, formatação | já tem | `Action::SendText`, `SendFiles`, `StartRecording`/`SendRecording`, `Reply`, `InsertMention` (`app.rs:9622`), `FormatComposer` (`app.rs:9885`) |
| 18 | Enquete com quem votou | já tem | `Command::CreatePoll`/`VotePoll`, `archive/polls.rs` guarda voto por pessoa, `ui/polls.rs` (diálogo de resultados) |
| 19 | Enviar localização e contato | parcial | localização: `Command::SendLocation` (`backend/worker.rs:7748`); contato só chega (`Content::Contact`, `model.rs:1048`), sem comando de envio de vCard |
| 21 | Responder em particular no grupo | já tem | `Action::ReplyPrivately` (`model.rs`), `ui/conversation/composer.rs` |
| 23 | Eventos, convites, ligações, avisos | parcial | ligações: `Content::Call`, `backend/worker/calls.rs`, `archive/calls.rs`; evento e convite de grupo viram `Content::Unsupported` (`backend/worker.rs:13957-13961`); avisos de grupo não verificados |
| 24 | Agenda e contatos na conta | já tem | `Command::SaveContact`/`NewContact` (`worker.rs:8708`, `8748`) com `ContactAction` do app-state (`worker.rs:16590`) |
| 25 | Administrar grupos | já tem | `group_admin.rs`, `backend/worker/group_admin.rs`, `new_group.rs`, `Command::AddGroupMembers`/`SetGroupPermission`/`ChangeGroupMember`/`CreateGroup` |
| 26 | Bloquear contato | já tem | `blocking.rs`, `backend/worker/blocking.rs`, `Command::SetBlocked`/`FetchBlocklist` |
| 27 | Fixar, arquivar, silenciar, não lida | já tem | `SetPinned` (`worker.rs:9222`), `SetArchived` (`9106`), `SetMuted` (`9318`), `MarkUnread` (`7808`) |
| 28 | Busca em todo o histórico sem acento | parcial | busca no histórico arquivado já existe (`Command::SearchMessages`, `archive.rs:1940`, índice trigram em `archive/search_index.rs`), mas `SEARCHED_TEXT` só faz `lower()`: "reuniao" não acha "reunião" |
| 31 | Aviso de atualização | parcial | `updates.rs` + `ui/update.rs` funcionam, mas apontam para `ItIsNotKeshav/Zeus` e a chave `assets/zeus-update-public-key.hex` |
| 32 | Reconexão com "Atualizando" | parcial | `ui/mod.rs:725-790`: "Connecting to WhatsApp…", "Offline (…). Reconnecting…", "Loading chat history…"; sem o estado "Atualizando" do Inbox |
| 34 | Versão no canto, release automático, instalador | parcial | instalador Windows e AppImage existem (`zeus-release.yml`); versão só em Configurações (`ui/settings.rs:3159`) sem data/hora; release é manual (bump de `Cargo.toml` + `build-zeus.cmd publish`) |

Total: 8 já tem · 7 parcial · 6 falta.

## Onde encaixam os 4 itens críticos
- **11 Transcrição (Groq)**: `Command::Transcribe { chat, id }` → worker baixa o áudio pelo caminho já existente (`Command::Download`, cache de mídia), manda ao Groq (multipart, modelo e mensagens de erro em pt-BR) e devolve `Event::Transcript`. Texto guardado em tabela nova no `archive.db` (`archive/transcripts.rs`, padrão de `drafts.rs`), nunca em arquivo solto. UI: botão "Transcrever" e texto abaixo da bolha em `ui/conversation/` (bolha de `Content::Audio`). Chave do Groq no keyring (não no JSON de settings), desligado até haver chave. Reaproveitar de `rust/inbox-ai/src/groq.rs` (90 linhas: `transcribe_audio`, `audio_kind` mime→extensão, erros 401/429/25 MB), copiado e adaptado (não como dependência: outro workspace e o `policy` do CI). Precisa `reqwest` com `multipart` e `json`. **Conflito**: AGENTS.md diz que recursos nunca mandam conteúdo a terceiros; aqui o áudio vai ao Groq por escolha do Renan, opt-in e documentado.
- **12–14 MCP**: no Inbox o MCP é o mesmo executável com argumento `mcp` (stdio JSON-RPC, `rust/inbox-server/src/mcp_server.rs`, 1728 linhas) que fala com a API HTTP local do app com `x-inbox-token` (`http.rs`); registro no Claude Code e tratamento do AppImage em `mcp.rs`. No fork: (a) `src/inbox/api.rs`, API local em 127.0.0.1 (tokio, porta e token em arquivo na pasta de estado, checagem de Origin/Host), que traduz rotas em `Command`s do `Backend` da conta pedida (Zeus tem várias contas: mapear a `listar_contas` e `select` do Inbox para `AccountId`) e lê do `archive.db` por métodos novos de leitura; (b) `src/inbox/mcp.rs`, o servidor stdio portado de `mcp_server.rs` (usa só `ureq` e `serde_json`, que o Zeus já tem), ativado em `main.rs` por `mcp` antes de abrir janela, como `fastframe_update::intercept`; (c) 12 = ferramentas de leitura (`listar_conversas`, `ler_mensagens`, `buscar_mensagens`, `ler_midia`, `perfil_contato`, `participantes_grupo`); 13 = `propor_resposta`/`propor_midia` gravam rascunho com marca "proposto" (coluna nova em `drafts`) e o composer mostra "Proposto pelo Claude"; 14 = `enviar_*` só prepara prévia + código (`prepare`/`confirm`/`new_code` de `mcp_server.rs`, código preso à conta e ao número) e `confirmar_acao` chama `Command::SendText`/`SendFiles`. Tudo isolado em `src/inbox/` para as atualizações do Zeus entrarem sem conflito; só `backend.rs`, `main.rs` e `lib.rs` ganham poucas linhas. AGENTS.md do fork ganha a seção "Exceções do fork" (proibição de automação vale para o upstream, não para este fork). **Risco**: o motivo da proibição é real, a WhatsApp pode banir conta por uso automatizado; por isso envio só com confirmação humana (item 14) e nada de envio em lote.
- **28 Busca no histórico sem acento**: `archive/search_index.rs` (FTS5 trigram) e `SEARCHED_TEXT` em `archive.rs:399`. Opção recomendada: guardar e buscar texto normalizado (NFD sem marcas, minúsculo) numa coluna/tabela do índice, com migração em lote no mesmo mecanismo de preenchimento do índice atual (tick do worker). Reaproveitar a regra de `rust/inbox-core/src/js.rs:81` (nfd, remove `̀–ͯ`, minúsculas) com a crate `unicode-normalization`. A UI de busca já existe (`Action::Search`, `ChatSearch`); falta destacar o acerto sem acento e testar. "Todo o histórico" continua limitado ao que o arquivo local tem (o telefone manda o recente e o antigo sob pedido: `fetch_older`).

## Tarefas e provas (fatias verticais; spec em `spec.md`)
| # | Tarefa | Depende de | Cenário (ação → resultado) | Prova | Nível | Resultado |
|---|---|---|---|---|---|---|
| 0 | Fundação: habilitar Actions, rebrand (`brand.rs`, AppId, chave de atualização, repo em `updates.rs`), seção "Exceções do fork" no AGENTS.md, ambiente cloud, release automático por merge, versão `vX · dd/mm/aaaa HH:mm` no canto (34, 31) | clique no Actions | push → CI verde (Windows e Linux); app abre mostrando a versão; instalador instala ao lado do Zeus; aviso de atualização aponta ao fork | CI (`zeus-build`, `ci.yml`) + print do demo (`--demo-shot`) | — | pendente |
| 1 | Transcrição de áudio (11) | 0 | áudio recebido → "Transcrever" → texto abaixo da bolha; sem chave → mensagem clara; 2ª abertura lê do arquivo, sem nova chamada | teste com Groq falso (servidor local) + print do demo com áudio fictício | — | pendente |
| 2 | API local + MCP leitura (12) | 0 | Claude chama `listar_conversas`/`ler_mensagens` → recebe a conversa da conta certa; token errado → 401 | teste de contrato da API e do stdio (porta do Inbox: `mcp_server.rs` tests) | — | pendente |
| 3 | MCP `propor_*` e rascunho pendente (13) | 2 | `propor_resposta` → composer mostra o rascunho "Proposto pelo Claude"; nada é enviado | teste + print do demo | — | pendente |
| 4 | MCP envio com dupla validação (14) | 3 | `enviar_mensagem` → prévia e código; `confirmar_acao` com código certo envia, com código de outra conta/número não | teste (sem WhatsApp real: `WA_DISABLED` e fila de `Command` falsa) | — | pendente |
| 5 | Status por conversa (1), atalho de resolver (8) e busca sem acento (28) | 0 | mensagem nova → Aberta; resolver (Ctrl+Enter) → Resolvida e some do filtro; busca "reuniao" → abre "reunião" na mensagem | teste (arquivo em memória) + print do filtro e da busca | — | pendente |
| 6 | Respostas rápidas (6) | 0 | digitar `/` no composer → lista; escolher → texto entra no rascunho | teste + print | — | pendente |
| 7 | Enviar contato (19) e eventos/convites legíveis (23) | 0 | enviar vCard → bolha de contato; evento e convite de grupo → cartão legível em vez de "Unsupported" | teste de classificação (`classify()`) + print do demo | — | pendente |
| 8 | Reconexão com "Atualizando" (32) | 0 | queda de rede → faixa "Atualizando…" até sincronizar | teste do estado do banner + print do demo (`offline`, `connecting`) | — | pendente |
| 9 | Conferência dos 8 "já tem" no fork com demo (4, 16, 18, 21, 24, 25, 26, 27) | 0 | um cenário por item no `--demo` | prints do demo (`chat`, `info`, `settings`); WhatsApp real fica "não verificado" | — | pendente |

Ordem: 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 (1 antes porque 11 é o mais importante; 2–4 são a cadeia do MCP; 5–9 podem ir em paralelo depois da 0).

## Pendências e fora de escopo
- Fora de escopo (não escolhidos): 2 etiquetas, 3 adiar, 5 notas e lembretes, 7 responder primeiro, 9 classificação por IA, 10 rascunho e resumo por IA, 15 voucher, 17, 20, 22, 29, 30, 33 (Zeus já tem ou não foram pedidos).
- Habilitar o Actions do fork (1 clique, ver "CI do fork").
- Confirmar o nome `RenanInbox` antes da 1ª release (muda o `updates.rs`, o AppId e o domínio de download).
- O fork é público (herda do Zeus; fork público não vira privado). O código do MCP e do Groq ficará público; chaves nunca entram no repo.
- Cloud: sessões cloud só enxergam repos ligados a elas; ligar `renanrmsantos14/RenanInbox` e rodar `preparar-nuvem` (Zeus tem `AGENTS.md`, não tem a seção "Ambiente cloud" do Renan).
- Estimativa grosseira até a paridade: 4–8 semanas.

## Retro
-
