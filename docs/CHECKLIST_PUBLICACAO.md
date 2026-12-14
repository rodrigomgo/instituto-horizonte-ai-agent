# Checklist para publicar uma versão de portfólio do Instituto Horizonte

Este documento registra as exigências **antes** de divulgar o repositório. Não é atestado de segurança nem autorização para publicação.

## 1. Segredos e privacidade

- [ ] Revogar/rotacionar qualquer chave Groq anteriormente compartilhada ou exposta (se houver).
- [ ] Fazer varredura automática de segredos no snapshot e no histórico que será divulgado.
- [ ] Confirmar que `.env`, logs, bancos, índices e artefatos não entram no pacote.
- [ ] Remover identificação acadêmica pessoal (ex.: número de matrícula) de todos os arquivos públicos.
- [ ] Preferir **novo repositório com histórico novo**, pois mudanças no HEAD não apagam o histórico antigo.
- [ ] Não publicar dumps de testes ou mensagens reais que possam conter dados sensíveis.

## 2. Origem de dados e licença

- [x] Autorização para redistribuir os 12 documentos e 10 cenários fornecidos pelo professor: confirmada pelo responsável pelo projeto em 14/12/2026.
- [x] Não é necessário substituir o corpus e os cenários do professor; os dados são fictícios e sua reutilização foi confirmada pelo responsável pelo projeto.
- [ ] Declarar licença de código apenas para o material que o autor pode licenciar.
- [ ] Não afirmar que a aplicação está implantada ou sendo utilizada por uma instituição real.

## 3. Reprodutibilidade

- [ ] Reinstalar Python 3.12 em ambiente limpo e executar `pip install -e ".[dev]"`.
- [ ] Executar `python -m pytest -q -p no:cacheprovider` e registrar resultado/datas.
- [ ] Rodar `python scripts/init_db.py` duas vezes (seed idempotente).
- [ ] Rodar `python scripts/index_documents.py` duas vezes (índice idempotente).
- [ ] Executar CLI com chave da Groq **própria** e validar RAG, consulta e confirmação da escrita.
- [ ] Verificar limites de cota/requisição e erros controlados.
- [ ] Confirmar que a demonstração pública usa exclusivamente os dados fictícios autorizados.
- [x] CI do repositório privado validada em 14/12/2026: GitHub Actions executou a suíte automatizada offline com sucesso no merge do PR #2.
- [ ] Revalidar CI no novo repositório; a aprovação anterior não garante que uma futura publicação passe.

## 4. Apresentação profissional

- [ ] Capturar uma demonstração sem chave, ID pessoal nem dados internos.
- [ ] Documentar arquitetura, decisões, trade-offs, limitações e histórico honesto dos testes.
- [ ] Confirmar os links do README, ambiente e comandos em Windows e Linux.
- [ ] Tornar público somente após concluir os itens anteriores.
