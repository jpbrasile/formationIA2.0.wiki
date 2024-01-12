# Les fonctions en Python

## Introduction
Une fonction est un bloc de code réutilisable qui effectue une action spécifique. En Python, vous pouvez définir vos propres fonctions à l'aide du mot-clé `def`.

## Définition d'une fonction
Voici comment vous pouvez définir une fonction simple en Python :

```python
def dire_bonjour():
    print("Bonjour, monde !")
```

Cette fonction, appelée `dire_bonjour`, affiche la chaîne de caractères "Bonjour, monde !" lorsqu'elle est appelée.

## Appel d'une fonction
Pour appeler une fonction que vous avez définie, vous utilisez simplement son nom suivi de parenthèses. Par exemple :

```python
dire_bonjour()
```

Cela affichera `Bonjour, monde !` dans la console.

## Fonctions avec paramètres
Les fonctions peuvent également prendre des paramètres, qui sont des valeurs que vous pouvez passer à la fonction. Par exemple :

```python
def saluer(nom):
    print(f"Bonjour, {nom} !")
```

Ici, `saluer` est une fonction qui prend un paramètre `nom`. Lorsque vous appelez cette fonction avec une chaîne de caractères, elle affiche une salutation personnalisée. Par exemple, `saluer("Alice")` affichera `Bonjour, Alice !`.

## Conclusion
Les fonctions sont un outil puissant en Python qui vous permet de réutiliser du code et de le structurer de manière plus lisible et gérable. Continuez à explorer et à vous amuser avec elles !

[BACK](https://github.com/jpbrasile/formationIA2.0/wiki/02%E2%80%90-Quand-un-homme-a-faim,-il-vaut-mieux-lui-apprendre-%C3%A0-p%C3%AAcher-que-lui-donner-du-poisson)