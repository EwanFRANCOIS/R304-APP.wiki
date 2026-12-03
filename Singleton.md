# Singleton

Un Singleton est un modèle de création qui consiste à garantir qu’une classe n’ait qu’une seule instance, objet ou un membre d’un groupe. 

Prenons comme exemple le gouvernement d’un pays : il n’existe qu’un seul gouvernement dans un pays, indépendamment de l’identité des personnes qui le forment.

## Problème auquel répond ce modèle de conception :

Le singleton répond à 2 problèmes. Le premier est de garantir qu’une classe ne possède qu’une seule instance. Le deuxième est de donner un point d’accès global à cette unique instance afin que toutes les autres classes utilisent cette instance uniquement quand elle est nécessaire. On peut donner l’exemple d’un point d’accès à une base de données : on utilise une seule connexion à celle-ci pour l’ensemble de l’application.

## Avantage et inconvénient :

L’un des principaux avantages est le fait que, comme mentionné plus haut, un singleton garantit qu’une classe ne possède qu’une seule instance, initialisée uniquement lorsqu’elle est appelée pour la première fois. Il permet également de donner un accès global à cette instance.

Cependant, le Singleton comprend plusieurs défauts, comme le fait que son utilisation viole le Principe de responsabilité unique, principe qui stipule qu’une classe Java ne doit avoir qu’une seule raison de changer. Ici, un Singleton oblige une classe à gérer deux tâches distinctes : son propre cycle de vie et sa logique métier.

Un Singleton peut également cacher une mauvaise architecture ou une mauvaise conception. Bien qu’un Singleton soit facile à implémenter pour accéder à une ressource, son utilisation peut générer des problèmes de structure, notamment au niveau du **multithreading**, des couplages forts et des dépendances cachées, ou bien des tests unitaires qui peuvent devenir difficiles et imprévisibles.

De plus, ce défaut nécessite de réaliser des traitements spéciaux dans des environnements **multithreadés** pour éviter la création de plusieurs Singletons par des fils.

Enfin, un singleton apporte de lourds problèmes vis-à-vis des tests comme indiqué précédemment, notamment lorsqu’il faut unifier les tests du code client du Singleton. Cela est dû au fait que plusieurs frameworks se focalisent principalement sur l'héritage et qu’en raison du constructeur privé du Singleton, cela rend parfois très difficile l’implémentation de tests.

## Structure :

```mermaid
classDiagram
    class Singleton {
        -Singleton instance$
        -Singleton()
        +getInstance()$ Singleton
    }

    class Client

    Client --> Singleton
    Singleton --> Singleton
```

## Implémentation :
 
Pour implémenter le singleton, il faut d’abord créer un champ statique privé dans la classe afin de stocker l’instance du Singleton.
Ensuite, il faut déclarer une méthode de création statique publique pour obtenir l'instance singleton.

Mettre en œuvre « l’initialisation paresseuse » à l’intérieur de la méthode statique. Il devrait créer un nouvel objet lors de son premier appel et le mettre dans le champ statique. La méthode doit toujours renvoyer cette instance sur tous les appels ultérieurs.

Rendez le constructeur de la classe privée. La méthode statique de la classe sera encore capable d'appeler le constructeur, mais pas les autres objets.

Passez en revue le code client et remplacez tous les appels directs vers le constructeur du singleton par des appels vers sa méthode de création statique.


## Sources :
- [Gamma, Helm, Johnson, Vlissides. Design Patterns, Catalogue des modèles de conception réutilisables](https://sl1nk.com/deociw9)
- [Refactoring Guru - Singleton](https://refactoring.guru/design-patterns/singleton)
