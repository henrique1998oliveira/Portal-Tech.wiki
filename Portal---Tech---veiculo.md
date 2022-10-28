rodas = int(input("digite a quantidade de rodas "))
peso = float(input("digite o peso do veiculo "))
pessoas = int(input("digite a quantidade de pessoas "))
if rodas == 2 or rodas == 3:
  print("categoria A")
elif rodas == 4 and pessoas <= 8 and peso <= 3.500:
  print("categoria B")
elif rodas >= 4 and peso >= 3.500 and peso <= 6.000:
  print("categoria C")
elif rodas >= 4 and pessoas > 8:
  print("categoria D")
elif rodas >= 4 and peso >  6.000:
  print("categoria E")