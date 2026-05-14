---
name: implement-feature
description: "Orquestra a implementação de uma story (`.claude/stories/<id>.md`) em ondas (waves) de sub-tarefas paralelas, finalizando com um PR verde contra `master` no buzzmonitor. O orquestrador NUNCA edita código da aplicação — apenas coordena agentes (`backend-implementer`), faz git/`gh`, e monitora CI. Use quando o usuário disser `/implement-feature <story-id>` ou pedir 'toca essa story do começo ao fim'."
---

# implement-feature

Orquestrador wave-based para stories locais. Consome uma story em `.claude/stories/<id>.md`, quebra em sub-tarefas (uma por arquivo de propriedade), executa em ondas paralelas, e abre um PR contra `master`.

## Princípios duros

1. **O orquestrador não edita código da aplicação.** Só roda comandos git/`gh` e spawna agentes.
2. **Isolamento por arquivo.** Duas sub-tarefas na mesma onda nunca podem tocar no mesmo arquivo. Se houver conflito, mova uma para a onda seguinte.
3. **Agentes frescos por sub-tarefa.** Nunca reuse um agente entre ondas — abra Task novo a cada vez.
4. **PR sempre contra `master`.** Nunca empilhe PR em outra branch de feature. Se a branch corrente foi cortada de outra feature local, faça `git rebase --onto master <branch-pai>` antes de abrir.
5. **Push vai para `fork`** (`naroga/twitter-ruby-ads-sdk`). `origin` (`buzzmonitor/twitter-ruby-ads-sdk`) é read-only. `upstream` (`xdevplatform/twitter-ruby-ads-sdk`) é intocável.
6. **Sem `Co-Authored-By:` nos commits.** Rodapé `Gerado com Claude Code` é aceitável.

## Argumento

ID da story (ex.: `add-video-app-download-card`). Deve existir como `.claude/stories/<id>.md`. Se não existir, sugira ao usuário rodar `/create-story <descrição>` primeiro.

## Fluxo

### Fase 0 — Pré-condições

- Verifique que `bundle exec rubocop` e `bundle exec rake spec` rodam (`bundle install` se preciso).
- Verifique que o remote `fork` está configurado: `git remote -v | grep '^fork'`. Se não estiver, pare e instrua o usuário.
- Verifique que `gh auth status` está autenticado contra `github.com`.
- Verifique que o `CLAUDE.md` existe na branch corrente. Se não (PR #2 ainda não mergeado), avise o usuário — os agentes dependem dele para convenções.

### Fase 1 — Ler a story e planejar as ondas

- Leia `.claude/stories/<id>.md` por completo.
- Crie o plano de ondas. Heurística:
  - **Onda 1 — Fundações:** novas classes base, mudanças em `lib/twitter-ads/resources/`, helpers compartilhados, novos arquivos de erro. Nada que dependa de outra sub-tarefa nesta story.
  - **Onda 2+ — Features:** endpoints, métodos públicos novos, modificações em resources existentes. Cada sub-tarefa nessas ondas pode depender do código entregue em ondas anteriores.
  - **Onda final — Polimento:** atualizações de `README.md` / `examples/` / `docs/` (se existir) referenciando o comportamento novo. Sempre uma sub-tarefa solo na última onda para não competir com ninguém.
- Cada sub-tarefa lista explicitamente os arquivos de propriedade (`lib/twitter-ads/x.rb`, `spec/twitter-ads/x_spec.rb`, etc.). Dois subs na mesma onda NÃO podem compartilhar arquivo.
- Limite recomendado: até 6 sub-tarefas por story. Se passar disso, considere quebrar a story em duas via `/create-story`.

Mostre o plano ao usuário antes de continuar. Espere aprovação.

### Fase 2 — Criar branch e arquivos de sub-tarefa

Branch: `<story-id>` (mesmo slug da story). Crie a partir de `master` atualizado:

```bash
git checkout master
git pull --ff-only origin master
git checkout -b <story-id>
git push -u fork <story-id>
```

Para cada sub-tarefa, crie `.claude/stories/<story-id>/sub-<n>.md` com:

```markdown
---
parent: <story-id>
sub: <n>
wave: <n>
owner: backend-implementer
status: open
files:
  - lib/twitter-ads/...
  - spec/twitter-ads/...
---

# Sub-tarefa <n>: <título curto>

## Onda

Onda <n>. Esta sub-tarefa <pode|não pode> rodar em paralelo com: sub-<m>, sub-<k>.

## Arquivos de propriedade

- `lib/twitter-ads/...` — <papel>
- `spec/twitter-ads/...` — <papel>

> Não edite nenhum arquivo fora desta lista. Se precisar, sinalize ao orquestrador.

## Contexto

<O suficiente para o agente começar sem reler a story-pai inteira. Aponte a seção relevante da story para context completo.>

## Critérios de aceite

- [ ] <critério>
- [ ] `bundle exec rubocop` 0 ofensas
- [ ] `bundle exec rake spec` verde (specs novos cobrem os caminhos novos)

## Notas

<Dicas específicas para esta sub-tarefa: arquivos de fixture a copiar, padrões a seguir, etc.>
```

Commit esses arquivos de planejamento e push:

```bash
git add .claude/stories/<story-id>.md .claude/stories/<story-id>/
git commit -m "chore(planning): plano de ondas para <story-id>"
git push fork <story-id>
```

> NOTA: `.claude/stories/` está no `.gitignore`. Os arquivos de planejamento NÃO são commitados — eles são memória local do orquestrador. Pule este commit; mantenha os arquivos locais.

### Fase 3 — Executar ondas

Para cada onda, em ordem:

1. **Pull antes:** `git pull fork <story-id>`.
2. Para cada sub-tarefa na onda, dispare um `Task` em paralelo com o agente apropriado (hoje, sempre `backend-implementer`). Passe ao agente:
   - O caminho do arquivo da sub-tarefa: `.claude/stories/<story-id>/sub-<n>.md`.
   - O caminho da story-pai: `.claude/stories/<story-id>.md`.
   - O nome da branch: `<story-id>`.
3. **Aguarde TODAS as sub-tarefas da onda completarem** antes de passar para a próxima.
4. Após cada onda, faça `git pull fork <story-id>` para sincronizar commits dos teammates antes da onda seguinte começar a ler.

Se uma sub-tarefa falhar, pare a orquestração, mostre o erro ao usuário e peça orientação. Não tente "rolar para frente" silenciosamente.

### Fase 4 — Verificação local

Quando todas as ondas terminarem:

```bash
git pull fork <story-id>
bundle exec rubocop
bundle exec rake spec
# Se PR #1 já mergeado em master e o Rakefile já tem :precommit:
bundle exec rake precommit
```

Se algo falhar, spawne um `backend-implementer` para fix (cria sub-tarefa de fix no fluxo de "patches", sub-fix-<n>.md). Loop até verde.

### Fase 5 — Abrir o PR

Delegue para `/open-pull-request`. Não tente abrir PR a partir desta skill — a skill irmã sabe inferir labels, ler diff, formatar título/body em pt-BR.

### Fase 6 — Loop de CI

Após PR aberto:

```bash
gh pr checks <pr-number> --watch
```

Se CI falhar:
1. Leia o log da check falha (`gh run view <run-id> --log-failed`).
2. Spawne `backend-implementer` com sub-tarefa de fix.
3. Push.
4. Re-watch.

Se houver comentários de review acionáveis:
1. Leia (`gh pr view <pr-number> --comments` + `gh api repos/buzzmonitor/twitter-ruby-ads-sdk/pulls/<pr-number>/comments`).
2. Spawne agente de fix para cada feedback distinto.
3. Push.

### Fase 7 — Marcar story concluída

Quando o PR for mergeado (ou o usuário aprovar o fechamento manual):

- Edite `.claude/stories/<story-id>.md`: troque `status: open` por `status: done` no frontmatter.
- Adicione uma linha ao final: `## Histórico\n\n- <YYYY-MM-DD>: PR #<n> mergeado em master.`

## Anti-padrões

- **Editar código da aplicação a partir do orquestrador.** Spawne um teammate.
- **Empilhar PR contra outra feature branch.** Sempre `master`.
- **Sub-tarefas compartilhando arquivos na mesma onda.** Mova uma para depois.
- **`git add .`** — sempre por caminho explícito.
- **`Co-Authored-By:` no commit.** Proibido neste projeto.
- **Tocar em `origin` ou `upstream` para push.** Apenas `fork`.
- **Invocar skills inexistentes** (ex.: `/bootstrap-quality-gates`). Esta skill só chama `/open-pull-request`.
