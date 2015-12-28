````python
escreva "
        |Jogo Maior - Menor
        |"
        
tentativa(palpite, número: Inteiro): Unit
  se palpite <> número então
    se palpite < número então
      imprima "O número é maior do que {palpite}: "
    senão
      imprima "O número é menor do que {palpite}: "
    fim
    tentativa(leia_inteiro, número)
  fim
fim

imprima "Eu escolhi um número entre 1 e 100. Tente adivinhar: "
tentativa(leia_inteiro, aleatório(1, 100))
escreva "Parabéns, você ganhou!"
````