# Comandos

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Rake (`Rakefile`)

| Tarefa            | O que faz                                                         | Local                   |
|-------------------|-------------------------------------------------------------------|-------------------------|
| `rake` / `rake spec` | Roda RSpec; default em CI e local.                              | `Rakefile:30-34,47-48`  |
| `rake features`   | Cucumber em `features --format progress --strict`.                | `Rakefile:41-45`        |
| `rake docs`       | Apaga `doc/` e roda YARD com `--quiet`.                            | `Rakefile:53-56`        |
| `rake docs:deploy`| Reconstrói docs, troca para branch `gh-pages`, copia em `reference/`, commita e push para `origin/gh-pages`. Aborta se `git status` mostrar alterações pendentes. | `Rakefile:58-82`        |

`rake docs:deploy` é definido apenas em ambiente não-CI (envolvido em
`unless ENV['CI']`). (`Rakefile:50-83`)

## Executável (`bin/twitter-ads`)

REPL para testes manuais. Carrega `~/.twurlrc` se existir e instancia uma
constante `CLIENT` com a configuração do perfil default; depois inicia
`Pry` (se instalado) ou `IRB`. (`bin/twitter-ads:18-46`)

## Build / release

| Comando                                          | O que faz                                        |
|--------------------------------------------------|--------------------------------------------------|
| `gem build twitter-ads.gemspec`                  | Constrói a gem; se `private.pem` existe, assina. (`twitter-ads.gemspec:26-31`) |
| `gem install twitter-ads-<version>.gem`          | Instala localmente.                              |

## Gemfile groups relevantes

- `:development, :test` — `cucumber`, `faker ~> 1.0`, `rspec`,
  `rubocop ~> 0.50.0`, `simplecov ~> 0.13`, `webmock`. (`Gemfile:6-13`)
- `:development` — `guard-bundler`, `guard-rspec`, `pry-nav`, `pry-rescue`,
  `rb-fchange`/`rb-fsevent`/`rb-inotify`, `terminal-notifier-guard`,
  `ruby-prof`. (`Gemfile:15-25`)
- `:release` — `colorize`, `git`, `redcarpet`, `yard`. (`Gemfile:27-32`)

## Lacunas conhecidas

- TBD: `rake docs:deploy` assume permissão de push em `origin/gh-pages`. Para
  o fork em `buzzmonitor/twitter-ruby-ads-sdk`, esse fluxo ainda é válido?
- TBD: `.travis.yml` está versionado mas o CI atual está em
  `.github/workflows/` — duas pipelines coexistem?
