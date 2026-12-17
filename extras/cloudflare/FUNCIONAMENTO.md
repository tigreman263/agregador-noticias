# Worker do Cloudflare: como funciona

Este ficheiro explica o que faz o `worker.js` (e o `wrangler.toml`) no Agregador de Notícias. Para a instalação passo a passo, ver a secção 2.8 do `README.md`.

## Em resumo

O Worker faz duas coisas:

1. **Despertador:** de 15 em 15 minutos pede ao GitHub uma execução do workflow `agregador.yml`. Não verifica as notícias: só acorda o workflow.
2. **Bot do Telegram:** recebe os botões e os comandos do Telegram, grava as decisões de fontes no `config.yaml` e responde às mensagens.

A recolha de notícias fica no GitHub, não no Cloudflare. O plano gratuito dos Workers tem 10 ms de CPU e 50 pedidos por invocação, o que não chega para ler dezenas de fontes.

## Despertador (Cron Trigger)

- **Quando corre:** `*/15 * * * *` (definido no `wrangler.toml` ou no painel do Cloudflare).
- **O que faz:** chama a API do GitHub (`workflow_dispatch`) no ramo `main` com `acao=agendada`.
- **O que acontece depois:** o workflow corre o `.github/ja_e_altura.py`, que decide se é altura. Se não for, o trabalho é saltado. A decisão de quais pesquisas e páginas verificar é feita pelo agregador, não pelo Worker.
- **Se falhar:** o erro fica no registo do Worker (**Workers → agregador-noticias → Logs**). Uma vez por dia, por volta das 9h de Lisboa, o bot avisa no Telegram.

## Bot do Telegram (webhook)

Na raiz do Worker (`GET /`), ou em `/instalar`, o Worker:
- regista o endereço `/telegram` como webhook do bot, com uma palavra-passe calculada a partir do token (`segredoWebhook`);
- regista a lista de comandos do bot;
- testa se o token do bot e o token do GitHub funcionam.

Só o `POST /telegram` com a palavra-passe certa é aceite. Todas as outras chamadas recebem `403`. As respostas são sempre `200`, para o Telegram não repetir a mesma mensagem.

O bot só responde ao chat id de `TELEGRAM_CHAT_ID`. Quem não for esse chat é ignorado.

### Botões das mensagens

Cada sugestão de fonte tem três botões. Os dados são `f|<letra>|<domínio>`:

| Botão | Letra | Efeito |
|---|---|---|
| ⭐ Confiável | `c` | Põe o domínio em `fontes.confiaveis`. Se a sugestão tiver feed, junta-o também a `fontes.feeds`. |
| 😐 Neutra | `n` | Põe o domínio em `fontes.neutras`. |
| 🚫 Bloquear | `b` | Põe o domínio em `fontes.bloqueadas`. |

A gravação é feita linha a linha, só dentro da secção `fontes:` do `config.yaml`, para não estragar os comentários nem o resto do ficheiro. Se a lista não estiver numa só linha, o Worker recusa e pede para decidir no painel.

Cada gravação é um commit no GitHub com a mensagem `telegram: <domínio> em <lista>`. Se o ficheiro mudar entretanto (erro 409 ou 422), o Worker tenta outra vez, até 3 vezes.

Os botões têm de caber em 64 bytes. Depois de decidir, a mensagem passa a mostrar `✅ <domínio> → <lista>`.

### Comandos e teclado

| Comando | Botão do teclado | O que faz |
|---|---|---|
| `/resumo` | 📰 Resumo | Mostra as notícias à espera do próximo resumo. Se estiver vazio, mostra o último resumo enviado. |
| `/verificar` | 🔄 Verificar | Pede ao GitHub uma execução normal do workflow. As notícias chegam em 2 a 3 minutos. |
| `/estado` | 📊 Estado | Mostra a última verificação, os alertas, as falhas e o que está à espera. |
| `/fontes` | 🗂 Fontes | Envia até 10 fontes sugeridas por decidir, cada uma com os três botões. |
| `/painel` | 🖥 Painel | Responde com um botão que abre o painel do GitHub Pages. |
| `/ajuda` | — | Mostra a explicação do bot. |

`/start` e `/id` respondem a qualquer pessoa com o chat id dela. É assim que se descobre o `TELEGRAM_CHAT_ID`.

## Segredos e configuração

Definidos em **Settings → Variables and secrets** do Worker, todos do tipo *Secret*:

| Nome | Para quê |
|---|---|
| `GITHUB_TOKEN` | Token fine-grained só deste repositório, com Contents e Actions em Read and write. Lê e grava o `config.yaml` e corre o workflow. |
| `TELEGRAM_BOT_TOKEN` | Token do bot (BotFather). |
| `TELEGRAM_CHAT_ID` | O chat id do utilizador. |

Opcional, como texto: `REPO`, com o valor por omissão `tigreman263/agregador-noticias`.

O `wrangler.toml` define o nome do Worker (`agregador-noticias`), o ficheiro principal (`worker.js`), o endereço `workers_dev` e o Cron `*/15 * * * *`.

## Pontos de atenção

- **Token do GitHub:** se expirar ou for revogado, o despertador deixa de funcionar. O bot avisa uma vez por dia, às 9h, e o painel mostra o estado a vermelho em **Início → Frequência**.
- **Repositório público:** o Worker só lê e grava o que está no repositório, por isso o que fica público no `config.yaml` e no `estado.json` também fica público.
- **Dependência do GitHub:** se o GitHub Actions estiver em baixo, o Worker não consegue acordar o agregador, e o bot também não consegue correr verificações.
- **Limites do plano gratuito:** 100 000 pedidos por dia. O Worker usa cerca de 100.
- **Só um chat:** o bot só obedece a um chat. Para o partilhar com outra pessoa, seria preciso mudar o código.

## Ficheiros relacionados

- `extras/cloudflare/worker.js`: o código do Worker.
- `extras/cloudflare/wrangler.toml`: a configuração usada quando o Cloudflare publica a partir do GitHub, ou com o Wrangler.
- `.github/workflows/agregador.yml`: o workflow que o despertador chama.
- `.github/ja_e_altura.py`: decide se é altura de correr.
- `config.yaml`: onde o Worker grava as decisões de fontes.
