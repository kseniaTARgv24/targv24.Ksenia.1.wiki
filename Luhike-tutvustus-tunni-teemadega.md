# Python põhikontseptsioonid  

## If – Tingimuslause  
- Kontrollib, kas tingimus on tõene. Kui jah, siis käivitatakse koodiplokk.  
```python  
x = 10  
if x > 5:  
    print("X on suurem kui 5")  # Kui tingimus on tõene, see käsk täidetakse  

count = 0  
while count < 5:  # Tsükkel töötab, kuni count on väiksem kui 5  
    print(count)  
    count += 1  # Suurendab count väärtust igal sammul  

## While – Tsükkel
count = 0  
while count < 5:  
    print(count)  # Kuvab väärtuse  
    count += 1  # Suurendab count väärtust igal sammul  

## For – Tsükkel
for i in range(5):  
    print(i)  # Kuvab numbrid 0 kuni 4  

## Def – Funktsioonid
def tervitus(nimi):  
    print(f"Tere, {nimi}!")  # Kuvab tervituse  

tervitus("Kati")  # Kutsub funktsiooni välja nimega "Kati"  

