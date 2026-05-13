# Creative

> **Baseline** — gerado a partir do código em 2026-05-13.
> Reviewed-by: TBD. Refine antes de tratar como autoritativo.

## Propósito

Entidades de criativos publicitários: tweets promovidos, mídia, cards (image/
video/poll/conversation/website/app-download) e ferramentas relacionadas
(preview, scheduled tweet, draft tweet, lookup de tweets).

Todas as classes ficam sob `module TwitterAds::Creative`
(ex.: `lib/twitter-ads/creative/promoted_tweet.rb:5`).

## Entidades

### Aggregates de campanha

| Classe              | Arquivo                                              | Endpoint base                          |
|---------------------|------------------------------------------------------|----------------------------------------|
| `PromotedTweet`     | `lib/twitter-ads/creative/promoted_tweet.rb`         | `accounts/<id>/promoted_tweets`        |
| `PromotedAccount`   | `lib/twitter-ads/creative/promoted_account.rb`       | `accounts/<id>/promoted_accounts`      |
| `MediaCreative`     | `lib/twitter-ads/creative/media_creative.rb`         | `accounts/<id>/media_creatives`        |

`PromotedTweet`, `PromotedAccount` e `MediaCreative` herdam de `Analytics`
(`promoted_tweet.rb:7`, `promoted_account.rb:7`, `media_creative.rb:7`).

### Mídia

| Classe         | Arquivo                                       | Endpoint base                       |
|----------------|-----------------------------------------------|-------------------------------------|
| `AccountMedia` | `lib/twitter-ads/creative/account_media.rb`   | `accounts/<id>/account_media`       |
| `MediaLibrary` | `lib/twitter-ads/creative/media_library.rb`   | `accounts/<id>/media_library`       |

### Cards

| Classe                    | Arquivo                                                       | Endpoint                                         |
|---------------------------|---------------------------------------------------------------|--------------------------------------------------|
| `WebsiteCard`             | `lib/twitter-ads/creative/website_card.rb`                    | `accounts/<id>/cards/website`                    |
| `VideoWebsiteCard`        | `lib/twitter-ads/creative/video_website_card.rb`              | `accounts/<id>/cards/video_website`              |
| `ImageAppDownloadCard`    | `lib/twitter-ads/creative/image_app_download_card.rb`         | `accounts/<id>/cards/image_app_download`         |
| `VideoAppDownloadCard`    | `lib/twitter-ads/creative/video_app_download_card.rb`         | `accounts/<id>/cards/video_app_download`         |
| `ImageConversationCard`   | `lib/twitter-ads/creative/image_conversation_card.rb`         | `accounts/<id>/cards/image_conversation`         |
| `VideoConversationCard`   | `lib/twitter-ads/creative/video_conversation_card.rb`         | `accounts/<id>/cards/video_conversation`         |
| `PollCard`                | `lib/twitter-ads/creative/poll_cards.rb`                      | `accounts/<id>/cards/poll`                       |
| `CardsFetch`              | `lib/twitter-ads/creative/cards_fetch.rb`                     | `accounts/<id>/cards/all[/<id>]`                 |

### Tweets e helpers

| Classe              | Arquivo                                            | Endpoint                              |
|---------------------|----------------------------------------------------|---------------------------------------|
| `ScheduledTweet`    | `lib/twitter-ads/creative/scheduled_tweet.rb`      | `accounts/<id>/scheduled_tweets`      |
| `DraftTweet`        | `lib/twitter-ads/creative/draft_tweet.rb`          | `accounts/<id>/draft_tweets`          |
| `TweetPreview`      | `lib/twitter-ads/creative/tweet_previews.rb`       | `accounts/<id>/tweet_previews`        |
| `Tweets`            | `lib/twitter-ads/creative/tweets.rb`               | `accounts/<id>/tweets`                |

## Sobrescritas notáveis

- `PromotedTweet#save` força POST (não permite PUT): se `@id` presente, levanta
  `TwitterAds::NotFound("Method PUT not allowed.", 404)`. Converte `tweet_id` em
  `tweet_ids` (array) antes do POST. (`lib/twitter-ads/creative/promoted_tweet.rb:45-60`)
- `PromotedTweet#validate` (privado) garante `@line_item_id` e `@tweet_id`,
  senão levanta `TwitterAds::ClientError` com detalhes estruturados.
  (`lib/twitter-ads/creative/promoted_tweet.rb:64-80`)
- `MediaLibrary` usa `media_key` em vez de `id` para `add`/`update`/`delete!`/
  `reload`. (`lib/twitter-ads/creative/media_library.rb:40-66`)
- `CardsFetch#load(account, card_uris, card_id, with_deleted, opts)` —
  `card_uris` e `card_id` são mutuamente exclusivos; levanta `ArgumentError` se
  ambos ou nenhum forem fornecidos.
  (`lib/twitter-ads/creative/cards_fetch.rb:84-87`)
- `CardsFetch#all` (sobrescrita) levanta `ArgumentError` — endpoint não suporta.
  (`lib/twitter-ads/creative/cards_fetch.rb:79`)
- `TweetPreview#load(account, tweet_ids:, tweet_type:)` — keyword args
  obrigatórios; junta `tweet_ids` com vírgula.
  (`lib/twitter-ads/creative/tweet_previews.rb:20`)
- `Tweets.all` — retorna `Cursor` com `klass = nil` (itens crus, não instâncias).
  (`lib/twitter-ads/creative/tweets.rb:43-48`)

## Invariantes visíveis

- `MediaLibrary` declara `property :created_at, type: :bool, read_only: true`
  (`media_library.rb:17`) — provável typo; deveria ser `:time`. Marcar como
  bug-watch.
- `CardsFetch` declara `property :id` duas vezes (`cards_fetch.rb:34` e `:72`).
- `CardsFetch` tem `:fouth_choice`, `:fouth_cta` etc. (typo de "fourth")
  preservados para compatibilidade com a API.
  (`lib/twitter-ads/creative/cards_fetch.rb:28-31`)

## Lacunas conhecidas

- TBD: por que `Tweets.all` instancia `Cursor` com `klass = nil` em vez de
  `Tweet`? Os itens retornam como hashes — confirmar se é o contrato esperado.
- TBD: `PromotedTweet#save` levanta `NotFound` (404) em vez de um erro mais
  semântico (`NotImplementedError`?) quando update não é suportado.
- TBD: existe `WebsiteCard`/`ImageAppDownloadCard` etc. mas nenhum método
  customizado — são auto-suficientes pelos mixins padrão (DSL+Resource+Persistence).

## Testes

- `spec/twitter-ads/creative/media_creative_spec.rb`
- `spec/twitter-ads/creative/promoted_account_spec.rb`
- `spec/twitter-ads/creative/promoted_tweet_spec.rb`
- `spec/twitter-ads/creative/tweet_previews_spec.rb`
