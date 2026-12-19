# Álgebra Linear — Matriz Transposta e Simetria

Trabalho em grupo desenvolvido para a faculdade de Engenharia de Software (Universidade São Judas Tadeu). O projeto consiste em um programa em linguagem C que recebe uma matriz quadrada, calcula a sua transposta e verifica se ela é simétrica.

## Demonstração Online

Para facilitar a visualização e o teste sem precisar rodar o código no terminal, o projeto conta com uma interface web publicada no GitHub Pages:

https://aikepinheiro.github.io/algebra-linear-matriz/

## Sobre o Desenvolvimento

A lógica principal e toda a estrutura do algoritmo foram desenvolvidas pelo grupo em linguagem C (`c/matriz.c`). 
A interface web em HTML/JavaScript (`index.html`) foi feita com o auxílio do Gemini, apenas para transformar o programa em uma página interativa mais fácil de testar e apresentar.

## O que o programa faz

- Valida se a ordem `n` da matriz é maior que zero.
- Lê os elementos da matriz principal `Ma[l][c]`.
- Gera a matriz transposta invertendo linhas e colunas (`MaT[l][c] = Ma[c][l]`).
- Compara a matriz principal com a transposta e informa se ela é simétrica ou não.

## Estrutura de Arquivos

- `c/matriz.c` — Código-fonte original em linguagem C.
- `index.html` — Interface web interativa publicada no GitHub Pages.
- `.gitignore` — Arquivos ignorados pelo Git (executáveis e temporários).