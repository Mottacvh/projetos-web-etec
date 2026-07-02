# 🎮 Labirinto Interativo

Jogo de labirinto feito em **HTML, CSS e JavaScript puro**, onde o jogador precisa levar o mouse do início ao fim seguindo o caminho certo, sem passar pelas células erradas.

## Como funciona

- O labirinto é montado como uma tabela HTML, onde cada célula tem um evento `onmouseover`.
- Células do caminho certo chamam funções específicas (`p1()`, `p2()`, ...) que avançam o jogador.
- Células erradas chamam `errado()`, que reinicia o progresso e soma uma tentativa.
- Ao chegar ao fim, toca um efeito sonoro de comemoração (aleatório entre vários áudios).
- Contador de tentativas mostra quantas vezes o jogador errou o caminho.

## Tecnologias

- HTML5 (estrutura em tabela)
- CSS3 (estilização e fontes customizadas via Google Fonts)
- JavaScript (manipulação de DOM por eventos de mouse, `Audio()` para efeitos sonoros)

## Como rodar

Basta abrir o arquivo `index.html` em qualquer navegador. Não precisa de servidor nem de instalação.

## Possíveis melhorias futuras

- Trocar `onmouseover` por navegação via teclado (acessibilidade)
- Gerar labirintos diferentes aleatoriamente
- Adicionar cronômetro e ranking de melhores tentativas

---
Projeto desenvolvido durante o curso técnico em Desenvolvimento de Sistemas — ETEC Pedro D'Arcádia Neto.
