## Jogo Maior - Menor
Tente adivinha um número entre 1 e 100.
``` python
escreva "Jogo Maior - Menor"

numero = aleatório(1, 100) 

escreva "Eu escolhi um número entre 1 e 100. Tente adivinhar."

var palpite := leia_inteiro

enquanto palpite  <> numero faça
  se palpite < numero então
    escreva "O número é maior do que {palpite}"
  senão
    escreva "O número é menor do que {palpite}"
  fim
  palpite := leia_inteiro
fim
escreva "Parabéns, você ganhou!"
```