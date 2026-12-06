# Visiteur

Un Visiteur est un design pattern qui a pour objectif d’effectuer une tâche précise. Il est implémenté comme une classe. Ce design pattern permet d’agir en tant qu’acteur extérieur pour effectuer une action spécifique sur un ensemble de classes sans modifier leur structure. Pour ce faire, il visite ces classes une par une afin d’appeler un algorithme qui lui est spécifique.

Prenons pour exemple le cas des impôts et la manière dont on calcule le total dû. Selon si les impôts affectent un logement ou bien un commerce, ils ne seront pas calculés de la même manière mais rempliront tout de même le même rôle et le même besoin. Le Visiteur appelle le logement puis le commerce pour pouvoir calculer le nécessaire.

## Problème auquel répond ce modèle de conception :

Le visiteur permet d’effectuer une tâche qui nécessite un ensemble de classes sans modifier ou alourdir leur code. Il le fait en extériorisant et en adaptant cette tâche dans une classe à part. Cette classe va “visiter” chacune des classes nécessaires à sa fonction en appelant leur méthode dédiée. On peut donner l’exemple d’un export dans un format PDF : la classe Texte et la classe Tableau n’a pas besoin de savoir comment s’exporter en JSON, c’est son Visiteur Export JSON qui s’en occupe. De ce fait, la classe Tableau devient plus propre et n’essaye pas d'implémenter une action extérieure à son rôle dans l’application. L’exemple des impôts précédent le montrent un individu qui souhaite calculer le total de ses impôts aura besoin de récupérer plusieurs données : le total des taxes de son logement mais aussi de son commerce. Comme les deux algorithmes sont différents, le Visiteur s’occupe d'aller chercher les données une par une.

## Avantage et inconvénient

Un avantage à l’utilisation du design pattern du visiteur est le fait qu’il est possible d’ajouter un nouveau comportement à l’ensemble des classes visées par le visiteur sans pour autant changer aucune des classes. De plus, par son effet sur de multiples classes, le visiteur peut obtenir un grand nombre d’informations utiles, pour des structures de données plus complexes comme un arbre d’objet, venant de plusieurs objets différents et les rassembler dans un seul endroit.

En revanche, le principal inconvénient du visiteur réside dans le fait qu’il faut toujours le mettre à jour dès l’ajout d’une nouvelle classe dans le processus de la tâche à laquelle le visiteur a été affecté. De plus, il est aussi possible que le visiteur n’ait pas tous les accesseurs nécessaires des classes qu’il utilise.

## Structure

![Diagramme de structure du Visiteur](https://docs.google.com/drawings/u/0/d/1Yw7vlBMDTqYpdR5HuCZ6m_cUe9ObxZEef_rK2MBS37SzlBRYfocuuKUooQuFFM_8QafngGSGUdp1NZVRTAqdSdxYqq1AzDhjsTBxGCB35dKma8u8kXxiwQ/image?w=361&h=358&rev=1&drawingRevisionAccessToken=N7wAJRGz8dbVVw&ac=1&fmt=svg&parent=1VLUEnxm1ME2IbvFcW3kEMZzYOuCOa97xzYcjRL7rINA)

## Implementation

Le Visiteur est une classe qui doit suivre un certain rôle tout en appelant de multiples classes. De ce fait, on instancie la classe avec une méthode pour chaque classe qu’elle doit affecter.

```java
public class Visitor {

    public double calculImpotsMaison();

    public double calculImpotsCommerce();

}
```

```java
public class Class {

    public double accept(Visitor);

}
```

## Sources :
- [Gamma, Helm, Johnson, Vlissides. Design Patterns, Catalogue des modèles de conception réutilisables](https://sl1nk.com/deociw9)
- [Refactoring Guru - Visiteur](https://refactoring.guru/design-patterns/visitor)