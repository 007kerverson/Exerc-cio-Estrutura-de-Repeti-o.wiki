nome = input("Informe seu Nome:")

while len(nome) < 3:

nome = input("Informe seu Nome : ")

idade =int(input("Informe sua Idade:"))

while (idade <= 0 or idade >= 150):

idade = int(input("Informe sua Idade:"))

salario = eval(input("Informe o seu Salário: "))

while (salario <= 0):

salario = eval(input("Informe seu Salário:"))

sexo = input("Informe seu Gênero Sexual:")

while sexo != "f" and sexo != "m":

sexo = input("Informe seu Gênero Sexual m = masculino ou f = feminino:")

estadoCivil = input("Informe seu Estado Civil:")

while estadoCivil != "s" and estadoCivil != "c" and estadoCivil != "v" and estadoCivil != "d":

estadoCivil = input("digite seu estado civil s ­ solteiro, c ­ casado, v ­ viuvo ou d = divorciado:

")

print("Todos os seus dados são validos!")