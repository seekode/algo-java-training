# Ma prédiction - Exercice 17

## Fonction `moyenneInef`

**Problème identifié :** 2 boucles sont utilisées alors qu'une seule est suffisante
                                                        n-1
**Nombre d'opérations actuelles (pour n éléments) :** n* ∑ k
                                                        k=0
**Version optimisée :**
```java
public static double moyenneEff(int[] t) {
    int somme = 0;
    for(int i = 0; i < t.length; i++) {
        somme = somme +t[i]
    }
    double moyenne = (double) somme / (t.length)
    return moyenne
}
```

---

## Fonction `contientDoublonInef`

**Problème identifié :** la deuxième boucle parcours tous le tableau

**Version optimisée :**
```java
public static boolean contientDoublonEff(int[] t) {
    for (int i = 0; i < t.length; i++) {
        for (int j = 0; j < i; j++) {
            if (i != j && t[i] == t[j]) {
                return true;
            }
        }
    }
    return false;
}
```

---

## Fonction `premierEtDernierInef`

**Problème identifié :** des boucles sont utilisées alors qu'elles sont inutiles

**Version optimisée :**
```java
public static String premierEtDernierEff(int[] t) {
    return t[0]+" et "+t[t.length-1]
}
```

---

## Fonction `rechercheInef`

**Problème identifié :** l'index n'est pas retourné dès qu'il est trouvé

**Version optimisée :**
```java
public static int rechercheEff(int[] t, int val) {
    for (int i = 0; i < t.length; i++) {
        if (t[i] == val) {
            return i;
        }
    }
    return -1;
}
```
