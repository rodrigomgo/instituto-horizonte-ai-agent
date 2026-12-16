# Validação manual local — 16/12/2026

## Escopo e proveniência

O responsável pelo projeto executou o agente **localmente** na cópia independente `instituto-horizonte-ai-agent`, usando uma chave Groq substituída e dados fictícios. As respostas abaixo foram **copiadas do terminal e informadas pelo responsável** durante a revisão; não foram coletadas automaticamente pelo CI, nem são uma execução dos dez cenários oficiais em lote.

Ambiente informado: PowerShell, virtualenv Python, CLI `python -m instituto_horizonte --chat`. Antes dessa sessão, a autenticação HTTP 401 foi resolvida.

## Resultados relatados

| Fluxo | Entrada de teste | Resultado observado | Avaliação |
| --- | --- | --- | --- |
| Norma acadêmica/RAG | Qual é o prazo para emissão da declaração de matrícula? | Resposta: até 3 dias úteis após confirmação; fonte `ACAD-001`; status `respondida`. | Conforme o esperado |
| Consulta de protocolo | Qual é a situação do protocolo `SOL-1001`? | `em_analise`; status `respondida`; protocolo `SOL-1001`. | Conforme o esperado |
| Início de solicitação | Abra uma solicitação de segunda via do certificado para minha turma. | Solicitou `turma` e `justificativa`; status `pendente_dados`. | Conforme o esperado |
| Coleta e resumo | Turma fictícia `6001` e justificativa de segunda via. | Apresentou resumo; status `pendente_confirmacao`; pediu `CONFIRMAR`/`CANCELAR`. | Conforme o esperado |
| Confirmação de escrita | `CONFIRMAR` em novo turno | Solicitou e retornou `SOL-1002`; status `registrada`. | Conforme o esperado |
| Repetição da confirmação | `CONFIRMAR`, duas vezes adicionais | Reapresentou `SOL-1002` em ambas as tentativas. | Evidência comportamental de idempotência |
| Persistência/consulta | Qual é a situação do protocolo `SOL-1002`? | Status de protocolo `aberto`; resposta `respondida`. | Conforme o esperado |

## Limitações e verificações adicionais

- A gravação e a leitura subsequente evidenciam a persistência do protocolo, mas **não foi realizada contagem direta das linhas no SQLite** antes e depois das repetições. Essa verificação permanece recomendada para provar ausência de linhas duplicadas.
- A observação no terminal não fornece rastreio independente de cada chamada de Tool; consulte os logs operacionais estruturados ou execute o harness para inspecionar a instrumentação.
- Esses três fluxos básicos não substituem a avaliação de **dez cenários oficiais** documentada em [TSK-012](TSK-012.md). A execução completa histórica registrou **5/10**; o consolidado **9/10** resulta de reavaliações parciais, sem execução completa posterior. O caso T03 permanece pendente.
- Não foram incluídos valores de credenciais, mensagens de usuários reais ou dados institucionais privados.

## Próximas verificações

1. Rodar Gitleaks no histórico do repositório independente e revisar achados antes de alterar a visibilidade.
2. Conferir diretamente as linhas do SQLite para comprovar a ausência de duplicatas.
3. Decidir sobre licença e finalizar o checklist de publicação.
