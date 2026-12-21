# ReadMe

App de leitura para celular: um lugar simples para registrar seus livros, cronometrar as sessões de leitura, guardar anotações e receber um lembrete na hora de ler.

## O que dá para fazer

- **Ler:** timer de leitura com meta diária em minutos. Ao terminar, você informa a página em que parou e pode deixar uma anotação rápida. A tela mostra os dias seguidos de leitura, os minutos e as páginas da semana.
- **Estante:** cadastre um livro digitando só o título. O botão "Completar autor e páginas pelo título" preenche o resto. Cada livro aparece como uma lombada, com uma fita amarela mostrando o quanto já foi lido.
- **Notas:** anotações por livro e por página, com busca.
- **Lembrete:** escolha o horário, os dias e a meta. O lembrete vai para o Google Agenda ou para o calendário do iPhone e toca mesmo com o app fechado.

## Como funciona

É uma única página, `index.html`, com HTML, CSS e JavaScript puros, sem build.

- Os dados ficam no navegador (`localStorage`). Quando o app roda como artifact no Claude, eles também são sincronizados com a conta do usuário, de forma privada.
- O preenchimento automático dos livros e o download do arquivo de calendário só aparecem quando o app roda dentro do Claude.

Para testar localmente, abra `index.html` no navegador.
