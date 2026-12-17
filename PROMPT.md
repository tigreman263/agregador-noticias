# Prompt de execução

## Objetivo

Agregador de notícias que procura os temas escolhidos, avisa por Telegram e vigia páginas (editais, concursos, apoios) à procura de mudanças. Corre sozinho no GitHub Actions, acordado por um Worker gratuito do Cloudflare, sem servidor e sem custos. Geste tudo num painel (computador ou telemóvel).

## Fonte

- Repositório: https://github.com/tigreman263/agregador-noticias
- Painel publicado: https://tigreman263.github.io/agregador-noticias/painel/

## Estado atual

- Projeto já publicado e a correr sozinho (GitHub Actions + Cloudflare Worker).
- Os três tokens do GitHub (Worker, painel no computador, painel no telemóvel) estão sem validade ("No expiration") — não há nada a renovar.
- Ficheiros principais: `agregador.py` (lógica), `config.yaml` (pesquisas), `painel/` (interface), `estado.json` (histórico).

## O que fazer agora

1. Ler `README.md` (secções 1 a 5) e `CONTEXTO.md` para recuperar o estado completo do projeto.
2. Confirmar que o GitHub Actions ainda está a correr sem erros (ver separador "Actions" do repositório).
3. Abrir o painel (`Abrir Painel.bat` ou o link do GitHub Pages) e confirmar que as pesquisas e fontes configuradas continuam a fazer sentido.
4. Se o utilizador pedir uma pesquisa nova ou mudança de fonte, editar `config.yaml` e testar localmente antes de publicar (`python agregador.py`).
5. Nunca mexer nos tokens sem necessidade — já estão corretamente configurados sem expiração.
