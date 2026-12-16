# Publicação do portfólio — Instituto Horizonte

## Estado atual (16/12/2026)

- Repositório de portfólio: [instituto-horizonte-ai-agent](https://github.com/rodrigomgo/instituto-horizonte-ai-agent) (**privado**, aguardando verificações finais).
- Repositório acadêmico original: **mantido privado** e separado.
- Importação: 70 arquivos versionados foram copiados para um histórico Git novo, sem importar o histórico original.
- Testes em GitHub Actions: [230 aprovados, 1 ignorado, 1 aviso](https://github.com/rodrigomgo/instituto-horizonte-ai-agent/actions/runs/49365023200).
- Demonstração real dos três fluxos informada pelo responsável em 16/12/2026: [registro manual](evidencias_sdd/VALIDACAO_MANUAL_2026-12-16.md).
- Permissão para utilizar o material acadêmico do professor: confirmada pelo responsável pelo projeto.
- Auditoria heurística: nenhum token real reconhecível ou identificador acadêmico anteriormente removido foi detectado no snapshot. **Isso não garante a inexistência de segredos.**

## Pendências antes da mudança para público

- [x] Chave Groq anterior excluída; nova chave testada em execução local (informado pelo responsável).
- [x] Demonstração interativa real dos três fluxos, registrada em [evidência manual](evidencias_sdd/VALIDACAO_MANUAL_2026-12-16.md).
- [x] Gitleaks 8.30.1 executado pelo responsável em 16/12/2026 no histórico Git: **9 commits**, aproximadamente **464,71 KB**, `no leaks found`. A análise precedeu os commits de atualização documental, que devem ser incluídos em uma última verificação antes da publicação.
- [ ] Revisar checklist de privacidade e definir a política de licença do código (não há `LICENSE` no repositório).
- [ ] Opcional, recomendado: contagem direta de linhas SQLite para assegurar ausência de duplicações após confirmações repetidas.

### Executar Gitleaks localmente (Windows / PowerShell)

Utilize somente a pasta **`instituto-horizonte-ai-agent`**, não o repositório acadêmico antigo. No PowerShell:

```powershell
winget install --id Gitleaks.Gitleaks --exact
gitleaks version
cd C:\RMGOSistemas\instituto-horizonte-ai-agent
git fetch origin
gitleaks git --redact=100 --log-opts="--all" .
```

O comando `git` verifica o histórico Git; `--redact=100` evita imprimir os valores dos segredos nos resultados. Se o executável não for reconhecido após a instalação, abra um terminal novo.

A execução de 16/12/2026 não encontrou achados. Após sincronizar os novos commits de documentação, repetir o comando antes de alterar a visibilidade. Ausência de achados não é garantia absoluta, mas reduz um risco relevante. **Não copie valores de segredos, linhas com tokens completos nem arquivos `.env` para chats ou issues.** Se o scanner encontrar resultados, compartilhe apenas caminhos, tipos de detecção, quantidades e status, sem valores secretos.

## Teste funcional local (Windows / PowerShell)

No computador de desenvolvimento, usando Python 3.12:

```powershell
git clone https://github.com/rodrigomgo/instituto-horizonte-ai-agent.git
cd instituto-horizonte-ai-agent
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest -q -p no:cacheprovider
Copy-Item .env.example .env
```

Preencha `.env` **apenas no seu computador**, em editor local, com sua própria `GROQ_API_KEY`. Nunca envie a chave por chat, e-mail nem commit.

```powershell
.\.venv\Scripts\python.exe scripts/init_db.py
.\.venv\Scripts\python.exe scripts/index_documents.py
.\.venv\Scripts\python.exe -m instituto_horizonte --chat
```

Confira, nesta ordem:

- Pergunte o prazo de emissão da declaração de matrícula para acionar a busca nas normas.
- Consulte o protocolo fictício `SOL-1001` para validar a Tool de leitura do SQLite.
- Solicite a segunda via de certificado, informe os dados pedidos, confira o resumo e envie `CONFIRMAR` em **um novo turno**, para validar a escrita autorizada.

A saída real do LLM e a aprovação dos cenários podem variar; mantenha as limitações da [TSK-012](evidencias_sdd/TSK-012.md) visíveis. A suíte local com mocks não substitui essa demonstração.

## Visibilidade no GitHub

Com todas as verificações concluídas, use **Settings → General → Danger Zone → Change repository visibility → Make public**. Confirme a alteração só depois de revisar os arquivos, o histórico, a segurança e a licença.
