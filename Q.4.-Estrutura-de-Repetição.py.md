P_A = 80000

P_B = 200000

TX_A = 3.0

TX_B = 1.5

anos = 1

while P_A <= P_B:

P_A = P_A*(1 + TX_A)

P_B = P_B*(1 + TX_B)

anos = anos + 1

print ("População A : " , round(P_A))

print ("População B : " , round(P_B))

print ("Anos : " , anos)