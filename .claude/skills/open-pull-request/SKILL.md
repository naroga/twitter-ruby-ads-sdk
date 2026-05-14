---
name: open-pull-request
description: "Abre um PR contra `buzzmonitor/twitter-ruby-ads-sdk:master` a partir da branch corrente no remote `fork`. Inspeciona `git diff`/`git log`, infere título e corpo em pt-BR no estilo conventional commits, e cria via `gh pr create`. Use no fim de uma feature, depois que `/implement-feature` deixou tudo verde, ou diretamente quando o usuário disser 'abra o PR'."
---

# open-pull-request

Cria o PR final contra `master`, no formato e idioma deste projeto. Não roda testes nem corrige código — só formula e cria.

## Pré-condições

- Branch atual NÃO é `master`.
- Branch atual já foi pushed para o remote `fork` (`git push -u fork <branch>` foi feito).
- `gh auth status` está autenticado contra `github.com`.
- `bundle exec rubocop` e `bundle exec rake spec` (ou `bundle exec rake precommit` após PR #1) estão verdes localmente. Se falharem, pare e instrua o usuário.

## Fluxo

### Fase 1 — Coletar contexto

```bash
git status
git log master..HEAD --oneline
git diff master...HEAD --stat
git diff master...HEAD
```

Se `master` local estiver desatualizado, faça `git fetch origin master` e use `origin/master` como base nos comandos acima.

### Fase 2 — Inferir referências de story

- Se a branch corrente bate com `<story-id>` e `.claude/stories/<story-id>.md` existe, leia para extrair título proposto, contexto e critérios de aceite. **Não cite o caminho `.claude/stories/...` no corpo do PR** — esses arquivos são privados/locais, não estão no remote.
- Se houver outros PRs abertos relacionados (ex.: este depende de outro), liste-os na seção "Depende de".

### Fase 3 — Inferir o título

- Modo imperativo, pt-BR, ≤ 72 caracteres.
- Prefixo conventional commits: `feat`, `fix`, `refactor`, `docs`, `chore`, `test`, `perf`.
- Escopo opcional entre parênteses, em inglês (espelhando os nomes de módulos do gem): `feat(campaign): ...`, `fix(http): ...`, `chore(ci): ...`.
- Sem número de issue. Sem ponto final.

### Fase 4 — Inferir o corpo

Use o template abaixo. Todas as seções em pt-BR.

```markdown
## Contexto

<1-3 parágrafos: o problema/objetivo. Não cole a story local literalmente — resuma para quem só lê o PR.>

## Mudanças

- <bullet por bloco lógico do diff. Não tente listar arquivo por arquivo se forem >10; agrupe por área.>

## Como testar

```
bundle exec rubocop
bundle exec rake spec
```

<Se houver passo manual extra — script em `examples/`, fixture nova, etc. — adicione aqui.>

## Depende de

<Liste PRs dos quais este PR depende para ser mergeado. Ex.: "Depende do PR #2 (`chore: adiciona CLAUDE.md`)". Omita a seção inteira se não houver dependência.>

## Riscos / pontos de atenção

<Quebras de compatibilidade, comportamento sutil de paginação, mudanças que afetam exemplos, etc. Omita se não houver.>

## Plano de testes

- [ ] `bundle exec rubocop` passa (0 ofensas).
- [ ] `bundle exec rake spec` passa 100%.
- [ ] (se PR #1 já mergeado) `bundle exec rake precommit` passa.
- [ ] Casos novos cobertos por spec específico (cite o arquivo).
- [ ] Exemplos em `examples/` continuam executáveis (se foram tocados).
```

### Fase 5 — Confirmar com o usuário

Mostre título + body finalizados e peça aprovação antes de criar. Se o usuário sugerir ajustes, refaça.

### Fase 6 — Push e criar

Garanta que a branch está pushed:

```bash
git push -u fork <branch>
```

Crie o PR via `gh`, com base explícita em `master` do `origin`:

```bash
gh pr create \
  --repo buzzmonitor/twitter-ruby-ads-sdk \
  --base master \
  --head naroga:<branch> \
  --title "<título>" \
  --body-file <(cat <<'EOF'
<corpo>
EOF
)
```

Não passe `--reviewer`. Não passe `--draft` a menos que o usuário tenha pedido.

### Fase 7 — Reportar

Imprima a URL do PR. Pronto.

## Regras

- **Saída em pt-BR.** Comandos e identificadores ficam em inglês.
- **Base sempre `master`** no repo `buzzmonitor/twitter-ruby-ads-sdk`. Nunca empilhe em outra branch de feature.
- **`--head` sempre é `naroga:<branch>`** (vem do remote `fork`).
- **Sem `Co-Authored-By:`** em parte alguma do corpo.
- **Sem reviewers** automáticos — humano decide.
- **Não invoque outras skills** a partir daqui. Esta skill termina ao reportar a URL.
- **Sem URLs hardcoded de issues/PRs externos** — referencie por número (`PR #1`, `PR #2`) quando necessário.
