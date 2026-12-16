# Publicação do portfólio — Instituto Horizonte

## Estado atual (16/12/2026)

- Repositório de portfólio: [instituto-horizonte-ai-agent](https://github.com/rodrigomgo/instituto-horizonte-ai-agent) (**privado**, aguardando verificações finais).
- Repositório acadêmico original: **mantido privado** e separado.
- Importação: 70 arquivos versionados foram copiados para um histórico Git novo, sem importar o histórico original.
- Testes em GitHub Actions: [230 aprovados, 1 ignorado, 1 aviso](https://github.com/rodrigomgo/instituto-horizonte-ai-agent/actions/runs/49365023200).
- Permissão para utilizar o material acadêmico do professor: confirmada pelo responsável pelo projeto.
- Auditoria heurística: nenhum token real reconhecível ou identificador acadêmico anteriormente removido foi detectado no snapshot. **Isso não garante a inexistência de segredos.**

## Pendências antes da mudança para público

1. **Revogar e substituir** quaisquer chaves Groq que tenham sido compartilhadas, expostas em commits ou incluídas em materiais acessíveis a outras pessoas, mesmo que já tenham sido removidas.
2. Executar uma verificação de segredos com uma ferramenta especializada, como Gitleaks, no histórico **deste** repositório independente.
3. Executar uma demonstração real de uso com uma chave Groq nova: recuperação de normas, consulta de protocolo e registro autorizado.
4. Rever o [checklist de publicação](CHECKLIST_PUBLICACAO.md), inclusive dados pessoais, arquivos versionados e decisão sobre licença do código.
5. Só então mudar a visibilidade deste repositório para **Public**, no GitHub. A alteração de visibilidade não foi realizada.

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
