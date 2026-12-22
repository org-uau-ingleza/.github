# Como contribuir

## Branches

Toda mudança sai de uma branch criada a partir da `main`, com um destes prefixos:

| Prefixo | Uso | Exemplo |
| --- | --- | --- |
| `feature/` | Funcionalidade nova | `feature/login-sso` |
| `fix/` | Correção de bug | `fix/timeout-relatorio` |
| `chore/` | Manutenção, dependências, configuração | `chore/atualiza-dependencias` |

Ninguém faz push direto na `main`.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/): `tipo(escopo opcional): descrição curta`.

Tipos mais usados: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`.

Exemplos:

```
feat(relatorios): adiciona exportação em CSV
fix: corrige cálculo de horas extras
chore(deps): atualiza biblioteca de PDF
```

## Pull requests

1. Abra o PR da sua branch para a `main` e preencha o template.
2. O PR precisa de aprovação de quem estiver no CODEOWNERS (2 aprovações nos repositórios críticos).
3. O CI precisa passar e a branch precisa estar atualizada com a `main`.
4. Resolva todas as conversas do review antes do merge.
5. O merge é feito com squash.

## Segurança

Nunca coloque senhas, tokens, chaves ou dados pessoais no código, em commits ou em issues. Use os secrets do GitHub Actions. Veja o SECURITY.md.
