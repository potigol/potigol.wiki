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

## Jogo Maior-Menor

Agora pense em um número para o computador adivinhar

```python
escreva "Jogo Maior Menor"
escreva "Pense em um número entre 1 e 100."
var menor := 1
var maior := 100
escreva "O número é maior, menor ou igual a 50?"
var resposta := leia_texto
enquanto resposta  <> "igual" faça
  metade = (maior + menor) div 2
  se resposta == "maior" então
    menor := metade
  senãose resposta == "menor" então
    maior := metade
  senão
    escreva "Não entendi."
  fim
  escreva "O número é maior, menor ou igual a {(maior + menor) div 2}?"
  resposta := leia_texto
fim
escreva "Consegui!"
```