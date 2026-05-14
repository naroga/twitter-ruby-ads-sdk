---
name: create-story
description: "Cria uma story local em `.claude/stories/<id>.md` a partir de uma descrição curta. Faz uma entrevista guiada (escopo, casos de borda, critérios de aceite), explora a base em paralelo para enraizar a story no código real, e materializa o arquivo. Use quando o usuário pedir 'cria uma story para X', 'abrir um card para Y', ou quando `/implement-feature` precisar de uma story que ainda não existe."
---

# create-story

Stories deste projeto vivem em **arquivos locais de memória** dentro de `.claude/stories/`. O diretório é ignorado pelo git (entrada em `.gitignore`) — é uma lista de trabalho privada, não um sistema público de tickets. Toda story tem um `id` curto, kebab-case, único.

## Argumento

Descrição curta da feature/bug em uma linha (ex.: `adicionar suporte ao endpoint X`).

## Fluxo

### Fase 1 — Explorar a base (em paralelo, leitura)

Use até 3 agentes `Explore` em paralelo, focando em:
1. **Módulo/área alvo:** localize o(s) arquivo(s) sob `lib/twitter-ads/` mais relevantes (ex.: `lib/twitter-ads/campaign/`, `lib/twitter-ads/http/`, `lib/twitter-ads/resources/`).
2. **Features similares já existentes:** procure por padrões análogos no mesmo módulo ou em módulos irmãos para extrair o "shape" canônico.
3. **Specs e fixtures correspondentes:** o que existe em `spec/twitter-ads/` e `spec/fixtures/` que pode ser reusado/copiado como base.

Não escreva código nesta fase. Só leitura.

### Fase 2 — Entrevistar o usuário (pt-BR)

Use `AskUserQuestion` para coletar as decisões que faltam. Não rode um checklist fixo — pergunte só o que importa para esta story específica. Categorias possíveis:

- **História do usuário** — como dev consumindo o gem, o que se ganha?
- **Escopo** — o que está dentro e fora? Há endpoints adjacentes que ficam fora desta story?
- **Casos de borda** — paginação, ausência de campos, erros de API, rate-limit.
- **Integração** — esta mudança afeta `Client`, `Cursor`, `Resource` ou apenas um endpoint específico?
- **Modelagem** — novo `Resource`, atributo em resource existente, helper utilitário?
- **Compatibilidade** — Ruby 2.4+ (gemspec). Quebra de API pública? Se sim, justifique.
- **Critérios de aceite** — em bullets verificáveis (`bundle exec rake spec` cobre Y; comportamento Z visível via método público W).
- **Importância / urgência** — opcional; serve para priorizar entre stories pendentes.

Sempre confirme com o usuário antes de gravar a story.

### Fase 3 — Escolher o ID da story

Formato: `<slug-kebab-case>` curto e único (ex.: `add-video-app-download-card`, `fix-cursor-pagination-bug`). Cheque colisão:

```
ls .claude/stories/<slug>.md 2>/dev/null
```

Se já existir, peça um sufixo discriminador ao usuário ou anexe a data (`<slug>-2026-05-14`).

### Fase 4 — Materializar o arquivo

Crie `.claude/stories/<id>.md` com a estrutura abaixo, em pt-BR:

```markdown
---
id: <id>
status: open
created: <YYYY-MM-DD>
type: <feature|bug|chore|refactor>
---

# <Título curto, imperativo, ≤ 72 chars>

## Contexto

<1-3 parágrafos: por que essa story existe, qual problema resolve, qual área do gem é afetada.>

## História do usuário

Como **<persona — dev consumindo o gem / mantenedor / etc.>**, eu quero **<o quê>** para **<por quê>**.

## Escopo

### Dentro
- <bullet>
- <bullet>

### Fora (explicitamente)
- <bullet>

## Arquivos prováveis a modificar

- `lib/twitter-ads/<...>` — <papel>
- `spec/twitter-ads/<...>` — <papel>
- `spec/fixtures/<...>` — <papel>
- `examples/<...>` — <se aplicável>

## Casos de borda a cobrir

- <bullet>
- <bullet>

## Critérios de aceite

- [ ] <critério verificável 1>
- [ ] <critério verificável 2>
- [ ] `bundle exec rubocop` continua com 0 ofensas
- [ ] `bundle exec rake spec` 100% verde
- [ ] (se PR #1 já mergeado) `bundle exec rake precommit` verde

## Notas

<Decisões, links para issues do upstream arquivado, screenshots de docs da Twitter Ads API, etc.>
```

### Fase 5 — Reportar

Mostre ao usuário o caminho criado e o conteúdo final. Não abra branch nem PR — isso é trabalho do `/implement-feature`.

## Regras gerais

- **Saída sempre em pt-BR.** Identificadores de código, comandos e caminhos ficam em inglês — apenas a prosa traduz.
- **Nunca invente comandos** que não existam no `Rakefile`. Os comandos válidos hoje são `bundle exec rake spec`, `bundle exec rake features` (não rodado por default), `bundle exec rubocop`, e — após PR #1 — `bundle exec rake precommit`.
- **Nunca crie uma story sem confirmar com o usuário.** O arquivo final deve ser revisado antes de ser escrito.
- **Sem `Co-Authored-By:`** em nada que esta skill produzir.
- **Não toque em `origin` nem `upstream`.** Esta skill só escreve arquivos locais.
