# Checklist para publicar uma versão de portfólio do Instituto Horizonte

Este documento registra as exigências **antes** de divulgar o repositório. Não é atestado de segurança nem autorização para publicação.

## 1. Segredos e privacidade

- [x] Chave Groq anterior excluída/revogada pelo responsável, com nova credencial configurada no ambiente local (informado em 16/12/2026). O erro de autenticação HTTP 401 foi resolvido após corrigir a precedência de variáveis de ambiente do Windows.
- [ ] Consultar Usage/Logs do **projeto Groq original** para identificar consumo suspeito, se houver registros disponíveis. O responsável não conseguiu localizar logs associados à chave antiga, já excluída; isso **não comprova ausência de uso indevido**.
- [x] Revisão heurística dos 70 arquivos textuais da versão de portfólio e de seu histórico novo (dois commits iniciais), sem identificar chaves reais reconhecíveis ou a matrícula anteriormente removida (16/12/2026). **Limite:** revisão por padrões não equivale a um scanner especializado.
- [x] Gitleaks 8.30.1 executado localmente pelo responsável em 16/12/2026: `gitleaks git --redact=100 --log-opts="--all" .`; **9 commits**, ~464,71 KB, **`no leaks found`**. Resultado informado via saída do terminal (sem log anexado). A varredura não substitui a revisão manual e pode não identificar todos os tipos de dados sensíveis.
- [x] Confirmado que `.env`, logs, bancos, índices e artefatos locais não integram os 70 arquivos versionados. O `.gitignore` exclui esses caminhos.
- [x] Verificada a ausência da matrícula acadêmica anteriormente presente no relatório e de padrões evidentes de identificação pessoal no snapshot (16/12/2026).
- [x] Novo repositório independente `rodrigomgo/instituto-horizonte-ai-agent` criado com histórico novo; o repositório acadêmico original continua privado.
- [x] Nenhum dump, artefato de avaliação ou mensagem de execução real está entre os arquivos versionados. Manter este controle nas próximas alterações.

## 2. Origem de dados e licença

- [x] Autorização para redistribuir os 12 documentos e 10 cenários fornecidos pelo professor: confirmada pelo responsável pelo projeto em 14/12/2026.
- [x] Não é necessário substituir o corpus e os cenários do professor; os dados são fictícios e sua reutilização foi confirmada pelo responsável pelo projeto.
- [ ] Definir se será publicada uma licença de código; não licenciar materiais além dos direitos efetivos do autor. **Não há licença definida atualmente.**
- [ ] Não afirmar que a aplicação está implantada ou sendo utilizada por uma instituição real.

## 3. Reprodutibilidade

- [ ] Reinstalar Python 3.12 em ambiente limpo e executar `pip install -e ".[dev]"`.
- [x] Testes executados no GitHub Actions em 14/12/2026: **230 passed, 1 skipped, 1 warning**; instalação em Python 3.12 bem-sucedida.
- [ ] Rodar `python scripts/init_db.py` duas vezes (seed idempotente).
- [ ] Rodar `python scripts/index_documents.py` duas vezes (índice idempotente).
- [x] Execução real da CLI na máquina do responsável (16/12/2026): RAG com fonte ACAD-001, consulta SOL-1001, gravação após confirmação e consulta SOL-1002 com status `aberto`. Evidências informadas pelo responsável: [VALIDACAO_MANUAL_2026-12-16.md](evidencias_sdd/VALIDACAO_MANUAL_2026-12-16.md).
- [ ] Verificar limites de cota/requisição e erros controlados.
- [ ] Confirmar que a demonstração pública usa exclusivamente os dados fictícios autorizados.
- [x] CI do repositório privado validada em 14/12/2026: GitHub Actions executou a suíte automatizada offline com sucesso no merge do PR #2.
- [x] CI da cópia independente aprovada: [execução #49365023200](https://github.com/rodrigomgo/instituto-horizonte-ai-agent/actions/runs/49365023200), 14/12/2026. Também aprovada em 16/12/2026 após documentação: [execução #49801799936](https://github.com/rodrigomgo/instituto-horizonte-ai-agent/actions/runs/49801799936).

## 4. Apresentação profissional

- [x] Registro textual de demonstração com dados fictícios, sem chave ou informações pessoais: [VALIDACAO_MANUAL_2026-12-16.md](evidencias_sdd/VALIDACAO_MANUAL_2026-12-16.md). Captura de vídeo ou tela permanece opcional.
- [x] README e documentação em `docs/02_ARQUITETURA.md`, `docs/06_ADR.md` e `docs/evidencias_sdd/TSK-012.md` explicam arquitetura, decisões, limites e resultados históricos da avaliação.
- [ ] Confirmar os links do README, ambiente e comandos em Windows e Linux.
- [ ] Tornar público somente após concluir os itens críticos, incluindo scanner Gitleaks, revisão de achados e licença. Ainda não foi publicada a versão de portfólio.
