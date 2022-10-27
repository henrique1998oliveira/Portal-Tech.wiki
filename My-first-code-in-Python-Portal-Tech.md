print("Digite seu nome:")
nome = input()

falta = int(input("digite o numero de faltas"))
n1 = float(input("digite um valor inteiro: "))
n2 = float(input("digite um valor inteiro: "))
media = (n1 + n2)/2
print(media)
if media >= 7 and falta  <=3:
  print("O aluno",nome,"foi aprovado")
else:
  print("O aluno",nome,"foi reprovado")  
