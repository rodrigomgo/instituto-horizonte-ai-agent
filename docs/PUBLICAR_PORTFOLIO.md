# Publicar versão independente do Instituto Horizonte

Este é um roteiro de **preparação**. Não transforme o repositório acadêmico original em público: o histórico antigo preserva identificadores acadêmicos que foram retirados apenas dos arquivos atuais.

## Situação verificada em 14/12/2026

- O professor autorizou o uso dos 12 documentos e dez cenários acadêmicos (confirmação informada pelo responsável pelo projeto).
- O repositório original permanece privado.
- CI no repositório original passou com testes automatizados sem API externa, após o PR #2.
- A versão pública **ainda não foi validada nem publicada**.

## 1. Preparar uma cópia sem histórico antigo (PowerShell, Windows)

> Substitua os dois caminhos pelos diretórios reais do seu computador. A pasta de destino deve ser nova e não conter outros arquivos.

```powershell
$origem  = 'C:\SEU_CAMINHO\instituto-horizonte-agente'
$destino = 'C:\SEU_CAMINHO\instituto-horizonte-ai-agent'
$zip     = Join-Path $env:TEMP 'instituto-horizonte-portfolio.zip'

# Sincronize a branch main e exporte somente os arquivos versionados atuais.
git -C $origem switch main
git -C $origem pull --ff-only
git -C $origem archive --format=zip --output="$zip" HEAD

# Extraia os arquivos sem copiar o diretório .git nem seu histórico.
New-Item -ItemType Directory -Path $destino -ErrorAction Stop | Out-Null
Expand-Archive -LiteralPath $zip -DestinationPath $destino
Set-Location $destino

# Prepare um repositório completamente independente.
git init -b main
git add .
git diff --cached --stat
```

**Antes do commit:** revise o conteúdo de `git status --short` e a lista de arquivos; confirme que não existem `.env`, credenciais, logs reais, dados pessoais, índices locais nem arquivos de terceiros não autorizados. Recomenda-se varredura de segredos, por exemplo com gitleaks em `git` e arquivos. Não confie apenas em padrões de texto conhecidos.

```powershell
git status --short
# Faça o commit somente depois da revisão e da validação.
git commit -m "feat: publica agente academico demonstrativo"
git log --oneline
```

O `git log --oneline` do diretório novo deverá mostrar somente o commit inicial (antes de novos commits seus). **Não** use `git clone` com histórico, importação automática do GitHub ou `git push --mirror` para o repositório público.

## 2. Validar em ambiente limpo

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest -q -p no:cacheprovider
.\.venv\Scripts\python.exe scripts/init_db.py
.\.venv\Scripts\python.exe scripts/index_documents.py
```

Depois, crie seu arquivo local `.env` a partir de `.env.example`, insira uma chave Groq própria **válida e nunca versionada**, e execute `python -m instituto_horizonte --chat` no ambiente para verificar RAG, consulta de protocolos e escrita condicionada a confirmação.

## 3. Criar e testar o repositório no GitHub

1. Crie manualmente no GitHub um novo repositório **privado e vazio**, sugestão: `instituto-horizonte-ai-agent`, sem README ou .gitignore inicial.
2. Do diretório independente, adicione o remote e publique a branch. Substitua USER pelo seu usuário GitHub.

```powershell
git remote add origin https://github.com/USER/instituto-horizonte-ai-agent.git
git push -u origin main
```

3. Confirme o sucesso do GitHub Actions no **novo** repositório.
4. Verifique a lista de arquivos e o histórico recém-iniciado; confirme que os materiais publicados são fictícios e autorizados e que nenhuma chave está exposta.
5. Só depois mude a visibilidade do novo repositório para **Public** nas configurações do GitHub.

O repositório original permanece privado, preservando o histórico de aprendizagem e as evidências da pós-graduação.

## 4. Evidências para entrevista

- README com instalação e fluxos de RAG, SQLite e confirmação de escrita;
- Documento `docs/02_ARQUITETURA.md` e decisões `docs/06_ADR.md`;
- Resultado da nova execução da suíte offline e da demonstração real;
- Limitações históricas honestamente registradas na TSK-012 (o consolidado 9/10 veio de execuções separadas);
- Explicação das decisões do projeto, inclusive onde o LLM é usado e onde prevalecem regras determinísticas.
