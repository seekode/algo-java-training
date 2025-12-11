# Ma prédiction - Exercice 15

## Fonction `trouverMax`

```java
int max = ???;      // Trou 1 : int max
for (int i = ???;   // Trou 2 : 0
    if (t[i] ??? max)  // Trou 3 : >
        max = ???;     // Trou 4 : t[i]
```

**Raisonnement :**
- Trou 1 : ne pas intialisé la variable permet de prendre en compte tous les nombres même ce qui sont négatif
- Trou 2 : mettre à 0 permet de commencé au début du tableau
- Trou 3 : si t[i] est suppérieur à max, c est le nouveau maximum
- Trou 4 : max doit prendre la valeur de t[i] pour trouver le maximum

---

## Fonction `contient`

```java
if (??? == ???)     // Trou 1 et 2 : t[i] == val
    return ???;     // Trou 3 : true
return ???;         // Trou 4 : false
```

**Raisonnement :**
- Trous 1-2 : on doit vérifier que l élément du tableau est égal à val
- Trou 3 : dans ce cas val est dans t donc on renvoie true
- Trou 4 : dans ce cas val n est pas dans t donc on renvoie false

---

## Fonction `sommePairs`

```java
if (t[i] ??? 2 == ???)  // Trou 1 et 2 : % et 0
    somme = somme + ???; // Trou 3 : t[i]
```

**Raisonnement :**
- Trou 1 : on veux le modulo 2 de t[i]
- Trou 2 : si modulo 2 de t[i] est congrue à 0 alors t[i] est pair
- Trou 3 : on additionne donc t[i] s il est pair

---

## Fonction `dupliquer`

```java
int[] res = new int[t.length ??? 2];  // Trou 1 : *
res[i ??? 2] = t[i];                   // Trou 2 : *
res[i ??? 2 ??? 1] = t[i];              // Trou 3 et 4 : * et +
```

**Raisonnement :**
- Trou 1 : il faut créer un tableau avec 2 fois plus de place que celui en paramètre
- Trou 2 : on place un élément du tableau un première fois
- Trous 3-4 : puis un deuxième fois sur l index suivant
