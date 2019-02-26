# Semaine 1

> Comment représentez vous ces vecteurs ?

Avec une classe `Vector3D`.

> Comment sont-ils organisés : quels attributs ?

Les paramètres sont représentés comme triplet de doubles `x`, `y`, `z`.

On a préféré cela à l'utilisation de tableaux, moins intuitifs et qu'en 3D (fixées tout au long du projet), il n'est pas nécessaire de rendre la classe généralisable à `n` dimensions.

> Quelles méthodes ?

- Getters: `get<Variable>`
- Setters: `set<Variable>`
- Méthodes de surcharge: `__<methode>__` (à la python)
- Surcharge des opérateurs: en utilisant les méthodes `__<methode>__`
- Méthodes publiques
- Méthodes statiques

Voir la page

> Quels droits d'accès ?

Toutes les méthodes de surcharge et les paramètres du vecteur sont en privée (aucune raison pour que l'utilisateur veuille y accéder, sachant que l'on a surchargé les opérateurs).

Le reste est en public.