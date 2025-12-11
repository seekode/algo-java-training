# Ma prédiction - Exercice 19

## Partie 1 : Comprendre l'existant

### Classe `Produit`

**Attributs (noms cryptiques) :**
- `n` représente : nom
- `p` représente : prix
- `q` représente : quantité

**Méthode `valeur()` :**
- Que calcule-t-elle ? le prix d'un produit multipliée par la quantité de ce produit

---

### Classe `Inventaire`

**Attributs :**
- `prods` représente : la liste des produits
- `nb` représente : le nombre de produit different

**Méthodes :**
- `ajouter(Produit p)` : ajoute un nouveau produit
- `chercher(String nom)` : recherche si un produit est dans l'inventaire
- `afficher()` : affiche tous les produits dans l'inventaire avec leur prix et leur quantité
- `valeurTotale()` : calcule la valeur de tous l'inventaire

---

## Partie 2 : Prédire la sortie actuelle

```
=== Inventaire ===
Pomme : 2.50 x 100
Pain : 1.20 x 50
Lait : 0.95 x 75
Beurre : 2.10 x 30

=== Recherche 'Pain' ===
Trouve : Pain a 1.20 euros

=== Valeur totale ===
Valeur : 444.25 euros
```

---

## Partie 3 : Ajouter la fonctionnalité

**Fonctionnalité demandée :** 
Ajouter une méthode `afficherCher(double seuil)` qui affiche les produits dont le prix est supérieur au seuil.

**Ma méthode :**
```java
public void afficherCher(double seuil) {
    
}
```

**Sortie attendue pour `afficherCher(2.0)` :**
```

```
