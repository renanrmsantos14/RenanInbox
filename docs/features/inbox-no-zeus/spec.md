# Spec: Inbox no Zeus

## Objetivo
Substituir o WhatsApp Inbox (Electron/Tauri + servidor Rust próprio) por um fork do Zeus (`renanrmsantos14/RenanInbox`), cliente nativo em Rust e egui com as funções do Inbox que o Renan escolheu. O Inbox atual segue em uso até a paridade, como aparelho conectado separado.

## Escopo (21 itens, numeração da lista de 14/12/2026)
- **Já tem no Zeus (8)**: 4 rascunho, 16 envio rico, 18 enquete, 21 resposta em particular, 24 contatos, 25 grupos, 26 bloqueio, 27 fixar/arquivar/silenciar/não lida. Só conferir no fork.
- **Parcial (7)**: 8 atalhos, 19 contato enviado, 23 eventos e convites, 28 busca sem acento, 31 aviso de atualização, 32 faixa "Atualizando", 34 versão/release/instalador.
- **Falta (6)**: 1 status, 6 respostas rápidas, 11 transcrição Groq (prioridade), 12 MCP leitura, 13 MCP propor, 14 MCP envio.
- Detalhe por item e prova no código: `estado.md`, "Auditoria".

## Fora de escopo
Etiquetas, adiar, notas e lembretes, classificação e rascunho por IA, voucher, itens 2, 3, 5, 7, 9, 10, 15, 17, 20, 22, 29, 30, 33. Sem pareamento nem envio real nos testes. O `whatsapp-inbox` não muda.

## Decisões de desenho
1. **Isolamento**: código do Inbox em `src/inbox/` (API local, MCP, transcrição, status, respostas rápidas); o Zeus recebe poucas linhas em `backend.rs` (`Command`/`Event`), `main.rs` (modo `mcp`) e `ui/`. Assim as atualizações do Zeus entram por `git merge upstream/main` sem conflito grande.
2. **Dados**: tudo no `archive.db` (SQLCipher) da conta, em tabelas novas no padrão de `src/archive/drafts.rs` (`chat_status`, `transcripts`, `quick_replies`, marca "proposto" em `drafts`). Nada de arquivo solto com conteúdo de conversa.
3. **Segredos**: chave do Groq e token da API local no keyring/pasta de estado do SO, nunca em settings JSON nem no repo.
4. **MCP**: mesmo desenho do Inbox: o executável com argumento `mcp` (stdio) fala com a API HTTP local em 127.0.0.1 com token; portado de `rust/inbox-server/src/mcp_server.rs`. Escrita só por rascunho proposto (13) ou prévia + código (14); nenhum envio em lote.
5. **Divergência do upstream**: o AGENTS.md do Zeus proíbe automação e envio de conteúdo a terceiros. O fork ganha a seção "Exceções do fork" explicando que 11–14 são intencionais, opt-in e com confirmação humana. Risco aceito pelo Renan: a WhatsApp pode restringir contas com uso automatizado.
6. **Identidade**: nome, id, AppId do instalador e chave de atualização próprios (instala ao lado do Zeus); atualização por releases do fork; release automático a cada merge na `main` (PATCH +1).
7. **Regra do CI do Zeus**: só dependências do crates.io (o `policy` barra git dependency de fora); nada de screenshot no repositório (vão no PR).

## Telas novas (a prototipar depois do Go, no `--demo-shot`)
Chip e seletor de status na lista e no cabeçalho da conversa; botão "Transcrever" e texto na bolha de áudio; lista de respostas rápidas ao digitar `/`; faixa "Proposto pelo Claude" no composer; cartão de evento e de convite de grupo; faixa "Atualizando…"; versão e data no canto; Configurações: Groq, MCP (registrar no Claude Code), atualização.

## Verificação e limites
CI do fork: `ci.yml` (policy, audit, testes) e `zeus-build.yml` (Windows MSVC, Linux x86_64/aarch64, macOS). Testes em Rust no padrão do Zeus (`tests/`, feature `demo`, arquivo em memória, Groq falso em servidor local, `Command`s falsos) e prints do demo (`--demo-shot`). **Não verificável sem o Renan**: WhatsApp real (envio, mídia, sincronização), Groq real, MCP dentro do Claude Code, instalador e atualização em máquina real, build Linux/macOS em uso.

## Tarefas e provas
Tabela completa e ordem em `estado.md`, "Tarefas e provas": 0 fundação, 1 transcrição, 2–4 MCP (leitura, propor, enviar), 5 status + atalho + busca sem acento, 6 respostas rápidas, 7 contato e eventos, 8 "Atualizando", 9 conferência dos "já tem". Estimativa grosseira: 4–8 semanas.
