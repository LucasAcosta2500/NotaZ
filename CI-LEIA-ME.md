# Integração Contínua (CI) — NotaZ

Este pacote inclui a configuração inicial de GitHub Actions e Semgrep para a atividade de Teste de Software.

## Arquivos adicionados

- `.github/workflows/ci.yml`: executa dois jobs separados em `push` e `pull_request` direcionados à branch `main`.
  - `testes-unitarios`: configura Java 25, inicia um MySQL 8.4 temporário e executa `./mvnw -B test`.
  - `analise-sast`: executa Semgrep com `p/default` e a regra local.
- `.semgrep/rules.yml`: regra de exemplo para identificar credenciais literais em declarações de variáveis Java.

## Testar localmente no Windows

Com o MySQL iniciado pelo Docker Compose e Java 25 configurado:

```powershell
.\mvnw.cmd test
```

## Enviar ao GitHub

1. Copie as pastas ocultas `.github` e `.semgrep` e o arquivo `CI-LEIA-ME.md` para a raiz do repositório local, ao lado de `pom.xml`.
2. No GitHub, abra o repositório `MarlonReist/NotaZ` e envie os arquivos por commit na branch `main` (ou faça `git add`, `git commit` e `git push`).
3. Abra a aba **Actions** e confira os jobs `Testes unitários` e `Análise de segurança - Semgrep`.

## Observações importantes

- O workflow usa uma senha temporária exclusiva do serviço MySQL do GitHub Actions. Ela não é uma senha de produção.
- A regra local marca o achado com `impact: CRITICAL` nos metadados. Como o Semgrep CLI utiliza `ERROR`, `WARNING` e `INFO` como severidades de regra, a esteira lê o relatório JSON e falha somente quando encontra metadados `CRITICAL`.
- A regra personalizada é didática e cobre declarações Java de variáveis com nomes relacionados a senha/segredo/token. Ela não detecta todas as formas possíveis de vazamento de segredos. O ruleset `p/default` complementa a análise.
- O pacote mantém os arquivos de projeto e testes que já estavam no ZIP de entrada. A execução local relatada pelo usuário anteriormente terminou com `BUILD SUCCESS` e 6 testes aprovados; a execução no GitHub Actions ainda precisa ser confirmada após o envio.
