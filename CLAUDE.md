# twitter-ruby-ads-sdk — Diretrizes para o agente

Este arquivo restringe o comportamento do Claude neste repositório. Leia-o no
início de toda sessão. Em caso de dúvida, pergunte — não infira a partir de
conhecimento prévio nem assuma convenções locais.

Este é um fork mantido pela Buzzmonitor do SDK Ruby da Twitter Ads API
(`xdevplatform/twitter-ruby-ads-sdk`, atualmente arquivado). O upstream está
imóvel; mudanças vivem aqui.

## Índice de documentação

- `README.md` — visão geral do gem e exemplos básicos de uso (herdado do upstream).
- `CONTRIBUTING.md` — fluxo de contribuição original do upstream (mantido como
  referência histórica; as regras deste `CLAUDE.md` prevalecem).
- `examples/` — scripts de exemplo executáveis para chamadas comuns da API.

Ainda não há um diretório `docs/`. Quando uma área do código merecer
documentação dedicada, crie `docs/<area>.md` e adicione a entrada aqui.

## Regras centrais de fluxo

### Antes de começar

- Procure por implementações existentes antes de escrever código novo.
  Duplicação é um problema maior do que reuso ligeiramente subótimo.
- Se a documentação (este arquivo ou qualquer coisa em `docs/`) contradisser o
  que está no código, **pergunte** antes de agir. Não reconcilie em silêncio:
  a discrepância costuma esconder um bug real ou um requisito esquecido.
- Para mudanças não-triviais, exponha o plano antes de implementar.

### Durante o trabalho

- Siga as convenções já presentes no arquivo que você está editando. Se o
  arquivo tem um estilo, siga-o.
- **Sem falhas silenciosas, sem hacks de fallback.** Coisas quebradas devem ser
  barulhentas para serem consertadas. Não capture-e-ignore exceções; não
  mascare configuração faltante com defaults; não envolva código em
  `rescue` que engole erros.
- **Postura de TDD: pragmática.** Escreva testes para qualquer mudança de
  comportamento não-trivial em `lib/twitter-ads/`. Exceções aceitáveis sem
  cobertura nova:
  - Constantes, mapeamentos de enum e arquivos de versão.
  - Scripts em `examples/` (são demonstrações executáveis, não código de
    produção).
  - Mudanças cosméticas (rename, reformatação) que o RuboCop já valida.
- Os specs ficam em `spec/twitter-ads/` espelhando a estrutura de
  `lib/twitter-ads/`. Use o `spec_helper.rb` existente e os fixtures em
  `spec/fixtures/`. WebMock está configurado — não faça requisições HTTP
  reais nos testes.
- Toda string literal precisa do magic comment `# frozen_string_literal: true`
  no topo (regra do RuboCop já aplicada ao projeto).
- Use aspas simples para strings exceto quando interpolação for necessária
  (regra `Style/StringLiterals` do `.rubocop.yml`).

### Antes de concluir uma tarefa

- Rode `bundle exec rubocop` e garanta que passa. O projeto roda 0 ofensas
  hoje; mantenha assim.
- Rode `bundle exec rake spec` e garanta que passa. Se algum teste falhar por
  motivos não relacionados à mudança, exponha isso — não faça bypass.
- Quando o PR `chore/bootstrap-quality-gates` (#1) tiver sido mergeado, o
  atalho equivalente passa a ser `bundle exec rake precommit` (encadeia
  `rubocop` + `spec`). Até lá, rode os dois comandos manualmente.
- Se você alterou código referenciado em `examples/` ou no `README.md`,
  atualize esses arquivos na mesma mudança.
- Se você adicionou uma regra nova de processo ou convenção, atualize
  este arquivo.

### Commits e PRs

- **Conventional commits** — `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`,
  `test:`. Linha de assunto ≤72 caracteres, modo imperativo.
- **Sempre crie uma branch a partir de `master`.** Nunca commite direto em
  `master` e nunca empilhe PRs no GitHub contra outra branch de feature — todo
  PR deve ter `master` como base.
- Se sua branch foi cortada a partir de outra branch de feature local, faça
  `git rebase --onto master <branch-pai>` antes de abrir o PR para descartar
  commits que não pertencem a este PR.
- Faça stage por caminho explícito (`git add CLAUDE.md`, `git add lib/...`).
  Nunca `git add .` nem `git add -A` — eles arrastam estado sujo não
  relacionado.
- Um PR por mudança lógica. Não misture refatorações não relacionadas com
  trabalho de feature.
- Títulos e descrições de PR em **português brasileiro**, no mesmo formato
  de conventional commits. Inclua um "Plano de testes" como checklist
  markdown.
- Não adicione `Co-Authored-By:` aos commits (a configuração do harness
  rejeita). O rodapé `Gerado com [Claude Code]` é aceitável.
- Acesso de escrita ao remote `origin` (`buzzmonitor/twitter-ruby-ads-sdk`)
  é restrito. Faça push para o remote `fork`
  (`naroga/twitter-ruby-ads-sdk`) e abra o PR a partir de lá. Não toque
  no remote `upstream` (`xdevplatform/twitter-ruby-ads-sdk`).

### Quando encontrar documentação desatualizada

Se você encontrar docs que não batem com a realidade, não atualize em
silêncio. Pergunte qual lado está certo: a doc ou o código. A
discrepância frequentemente esconde um bug real ou um requisito perdido.

### Atualizando este arquivo

Quando adicionar uma regra, processo ou convenção que sessões futuras
precisem seguir, adicione neste arquivo. Quando criar `docs/<area>.md`,
registre no índice acima. Mantenha este arquivo como fonte única de
verdade para o comportamento do agente.

## Comandos da stack

- Instalar dependências: `bundle install`
- Testes (RSpec): `bundle exec rake spec`
- Lint (RuboCop 0.50.0, fixado no `Gemfile`): `bundle exec rubocop`
- Precommit (encadeia lint + specs): `bundle exec rake precommit` — disponível
  após o merge do PR #1 (`chore/bootstrap-quality-gates`). Até lá, rode os
  dois comandos acima manualmente.
- Cobertura: gerada por SimpleCov em `coverage/` ao rodar specs (não é
  parte do gate).
- Cucumber/features: `bundle exec rake features` — **não roda na CI nem no
  precommit** (a `task default` em `Rakefile` já as exclui). Use apenas se
  estiver explicitamente investigando suítes de integração; não introduza
  novas features sem alinhar com o time.
- Console interativo: `bundle exec bin/twitter-ads` (executável do gem).

## Contexto do projeto

- **Maturidade:** produção. O gem é consumido por sistemas internos. Preserve
  compatibilidade retroativa da API pública (módulos sob `TwitterAds::`,
  assinaturas de método em `lib/twitter-ads/`) a menos que receba ordem
  explícita para quebrar.
- **Versão de Ruby:** o gemspec declara `>= 2.4.0`. A CI fixa em **2.6.x**
  (a última verde da matriz histórica do `.travis.yml` e a maior versão que
  ainda funciona com as dependências fixadas). Não use sintaxe que exija
  Ruby >= 2.7 (e.g. argumentos posicionais beginless, `case/in` pattern
  matching).
- **Upstream arquivado:** `xdevplatform/twitter-ruby-ads-sdk` está congelado.
  Não tente sincronizar contra ele nem abrir PRs lá. Mudanças vivem em
  `buzzmonitor/twitter-ruby-ads-sdk`.
- **Proteção de branch:** trate `master` como protegida por convenção do time
  mesmo se o GitHub permitir push direto. Sempre passe por PR.
