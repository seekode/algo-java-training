# Ma prédiction - Exercice 14

## BUG 1 : fonction `moyenne`

**Ligne suspecte :** 28

**Description du bug :** on utilise <= au lieu de <

**Ce qui va se passer :** ereur index out of bound

**Correction proposée :** remplacé <= par <

---

## BUG 2 : fonction `estTrie`

**Ligne suspecte :** 37

**Description du bug :** dans la boucle va jusqu'au dernier index de la liste

**Ce qui va se passer :** ereur index out of bound

**Correction proposée :** mettre -1 après t.length à la ligne 36

---

## BUG 3 : fonction `inverse`

**Ligne suspecte :** 46

**Description du bug :** toute la liste est parcourue

**Ce qui va se passer :** la liste ne change pas

**Correction proposée :** mettre /2 après t.length ligne 46

---

## BUG 4 : fonction `compter`

**Ligne suspecte :** 59

**Description du bug :** la fonction est retourné

**Ce qui va se passer :** la fonction s'arrète prématurément

**Correction proposée :** effacé la ligne 59
