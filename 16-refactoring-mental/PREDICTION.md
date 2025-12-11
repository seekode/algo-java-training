# Ma prédiction - Exercice 16

## Fonction `estPositif`

**Version actuelle :** 5 lignes

**Ma version simplifiée :**
```java
public static boolean estPositif(int n) {
	return n>=0
}
```

---

## Fonction `valeurAbsolue`

**Version actuelle :** 7 lignes

**Ma version simplifiée :**
```java
public static int valeurAbsolue(int n) {
	return n>0? n:n*-1
}
```

---

## Fonction `estPair`

**Version actuelle :** 7 lignes

**Ma version simplifiée :**
```java
public static boolean estPair(int n) {
	return n%2==0?true:false
}
```

---

## Fonction `max`

**Version actuelle :** 8 lignes

**Ma version simplifiée :**
```java
public static int max(int a, int b) {
    if (a > b) {
            return a;
        } else {
            return b;
        }
}
```

---

## Fonction `signe`

**Version actuelle :** 12 lignes

**Ma version simplifiée :**
```java
public static String signe(int n) {
    if (n > 0) {
		return "positif";
	} else if (n < 0) {
		return "negatif";
	} else {
		return "zero";
	}
}
```
