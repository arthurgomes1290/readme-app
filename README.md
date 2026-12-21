# ReadMe

App de leitura para celular: um lugar simples para registrar seus livros, cronometrar as sessões de leitura, guardar anotações e receber um lembrete na hora de ler.

## O que dá para fazer

- **Ler:** timer de leitura com meta diária em minutos. Ao terminar, você informa a página em que parou e pode deixar uma anotação rápida. A tela mostra os dias seguidos de leitura, os minutos e as páginas da semana.
- **Estante:** cadastre um livro digitando só o título. O botão "Completar autor e páginas pelo título" preenche o resto. Cada livro aparece como uma lombada, com uma fita amarela mostrando o quanto já foi lido.
- **Anotações dentro de cada livro:** toque num livro da estante para ver o progresso e as anotações dele, em ordem de página. Dá para anotar também pela tela de leitura ou ao terminar uma sessão.
- **Lembrete:** escolha o horário, os dias e a meta. O lembrete vai para o Google Agenda ou para o calendário do iPhone e toca mesmo com o app fechado.

## Instalar no celular

1. Abra o link do app no navegador do celular: https://arthurgomes1290.github.io/readme-app/
2. **Android (Chrome):** menu ⋮ e depois "Instalar app" ou "Adicionar à tela inicial".
   **iPhone (Safari):** botão Compartilhar e depois "Adicionar à Tela de Início".
3. O ReadMe vira um ícone e abre em tela cheia, inclusive sem internet.

## Como funciona

É uma única página, `index.html`, com HTML, CSS e JavaScript puros, sem build. O `manifest.webmanifest` e o `sw.js` fazem dele um app instalável que funciona offline.

- Os dados ficam no próprio celular (`localStorage`). Use "Exportar backup" na aba Lembrete para guardar uma cópia ou levar os dados para outro aparelho.
- O preenchimento automático dos livros usa o Google Livros, com o Open Library como reserva.
- Quando o app roda como artifact no Claude, ele usa o Claude para completar os livros e sincroniza os dados com a conta.

Para testar no computador, rode `python3 -m http.server` nesta pasta e abra http://localhost:8000.
