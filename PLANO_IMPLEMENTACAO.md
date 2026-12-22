# Manifesta: plano de implementação

## Decisões
- HTML, CSS e JavaScript puros, sem build nem servidor de aplicação. A PWA só precisa de hospedagem estática em https.
- Dados ficam no aparelho: localStorage (`manifesta-v1`) e IndexedDB (`manifesta-media`, store `f`) para arquivos.
- Uma função `render()` refaz a aba atual; o player fica fora dela para não parar ao trocar de aba.
- Service worker: rede primeiro, cache como reserva. Nome do app e logo: `NOME` e `LOGO` (e também `<title>`, manifesto e ícones).

## Modelo de dados
- `manifs`: `{id, emoji, text, method: robo|supo|vision, meta, photo?}`
- `logs["AAAA-MM-DD"]`: `{c: {idManif: contagem}, g: "estado final"}`
- `media`: `{id, title, type: link|file, url?, kind: audio|video}`
- `diary`: `{id, t, text}`
- `sub` (opções do gerador), `loop`, `dd` (rascunho)

Robótica conta como feita quando a contagem chega à meta; as outras, com 1. O progresso dos dias passados usa a lista atual de manifestações.

## Abas
Agenda, Contador, Mídias, Criar, Diário e Lista.

## Limites conhecidos
- O gerador roda ao vivo e não exporta áudio.
- YouTube, Spotify e a fonte precisam de internet.
- Voz, vibração e tela sempre ligada dependem do navegador.
- Limpar os dados do navegador apaga tudo.

## Ideias futuras
Backup em JSON, lembretes diários, modelos 369 e 55x5, playlists de subliminais e timer para desligar.
