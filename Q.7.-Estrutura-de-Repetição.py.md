contador = 0

MNumero = ­1

while (contador < 5):

ent = eval(input("Digite um Número :"))

if(ent > MNumero):

MNumero = ent

contador = contador + 1

print("O maior Número é:" , MNumero)