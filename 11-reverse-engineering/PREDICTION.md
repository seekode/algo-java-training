# Ma prédiction - Exercice 11

## Analyse des fonctions

### Fonction `xxx(int[] t)`

**Que fait cette fonction ?**
- Analyse le code ligne par ligne :
  - r = t[0] → t[0]
  - Boucle : si t[i] > r alors r = t[i] → t[i]
  - return r → t[i]

**En une phrase, cette fonction :** renvoie la plus grande valeur du tableau

**xxx({3, 7, 2, 9, 1, 5}) = 9**

---

### Fonction `yyy(int[] t)`

**Que fait cette fonction ?**
- Analyse :
  - r = 0 → 0
  - Boucle : r = r + t[i] → r+t[i]
  - return r → r

**En une phrase, cette fonction :** additionne les valeurs du tableu

**yyy({3, 7, 2, 9, 1, 5}) = 27**

---

### Fonction `zzz(int[] t, int v)`

**Que fait cette fonction ?**
- Première boucle : compte les éléments où t[i] < v → boolean
- Crée un nouveau tableau de taille c → int[]
- Deuxième boucle : remplit le tableau avec les éléments < v → int[]

**En une phrase, cette fonction :** crée un tableau avec les valeurs plus petites que v

**zzz({3, 7, 2, 9, 1, 5}, 4) = {3,2,1}**

---

### Fonction `aaa(int[] t)`

**Que fait cette fonction ?**
- Double boucle imbriquée → ___
- Compare t[j] et t[j+1], échange si t[j] > t[j+1] → boolean

**En une phrase, cette fonction :** trie le tableau

**Après aaa({3, 7, 2, 9, 1, 5}) : {1,2,3,5,7,9}**


