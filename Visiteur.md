# Visiteur

Un Visiteur est un design pattern qui a pour objectif d’effectuer une tâche précise dans le code qui nécessite un grand nombre de classes. Il est implémenté lui même comme une classe. Ce design pattern permet d’agir en tant qu’acteur extérieur pour effectuer une action spécifique sur un ensemble de classes sans modifier leur structure. Pour ce faire, il visite ces classes une par une afin d’appeler un algorithme qui lui est spécifique.

Prenons pour exemple le cas des impôts et la manière dont on calcule le total dû. Selon si les impôts affectent un logement ou bien un commerce, ils ne seront pas calculés de la même manière mais rempliront tout de même le même rôle et le même besoin, mais sont aussi nécessaires l'un que l'autre pour pouvoir calculer son total des impôts. Le Visiteur appelle le logement puis le commerce pour pouvoir calculer le nécessaire, sans que les classes aient a interagir entre elles.

## Problème auquel répond ce modèle de conception :

Lorsque que l'on veut pouvoir implémenter une fonctionnalité qui demande un grand nombre de classes, il est assez compliqué de pouvoir faire en sorte de regrouper toutes ces classes entre elles dans la méthode d'une autre, sans parler du fait que ces classes gèrent probablement cette fonctionnalité de  manière différente individuellement : il est alors nécessaire d'en créer une nouvelle.
Le Visiteur permet justement d’effectuer une tâche qui nécessite un ensemble de classes sans modifier ou alourdir leur code. Il le fait en extériorisant et en adaptant cette tâche dans une classe à part. Cette classe va “visiter” chacune des classes nécessaires à sa fonction en appelant leur méthode dédiée. On peut donner l’exemple d’un export dans un format PDF : la classe Texte et la classe Tableau n’a pas besoin de savoir comment s’exporter en JSON, c’est son Visiteur Export JSON qui s’en occupe. De ce fait, la classe Tableau devient plus propre et n’essaye pas d'implémenter une action extérieure à son rôle dans l’application. L’exemple des impôts précédent le montrent un individu qui souhaite calculer le total de ses impôts aura besoin de récupérer plusieurs données : le total des taxes de son logement mais aussi de son commerce. Comme les deux algorithmes sont différents, le Visiteur s’occupe d'aller chercher les données une par une.

## Avantage et inconvénient :

Un avantage à l’utilisation du design pattern du visiteur est le fait qu’il est possible d’ajouter un nouveau comportement à l’ensemble des classes visées par le visiteur sans pour autant changer aucune des classes : le code est donc organisé et les classes gardent leur rôle précis sans ce perdre dans des fonctionnalités qui n'ont pas besoin de leur être attribuées. De plus, de par son effet sur de multiples classes, le visiteur peut obtenir un grand nombre d’informations utiles, pour des structures de données plus complexes comme un arbre d’objet, venant de plusieurs objets différents et les rassembler dans un seul endroit.

En revanche, le principal inconvénient du visiteur réside dans le fait qu’il faut toujours le mettre à jour dès l’ajout d’une nouvelle classe dans le processus de la tâche à laquelle le visiteur a été affecté. De plus, il est aussi possible que le visiteur n’ait pas tous les accesseurs nécessaires des classes qu’il utilise.

## Structure :

![Structure du Visiteur](https://github.com/EwanFRANCOIS/R304-APP/blob/main/images/Visiteur3.png)
Le Visiteur est relié aux classes qu'il utilise individuellement

## Implementation :

Le Visiteur est une classe qui doit suivre un certain rôle tout en appelant de multiples classes. De ce fait, on instancie la classe avec une méthode pour chaque classe qu’elle doit affecter.

Voici un exemple de classes que le Visiteur a généralement instancié dans sa classe :
```java
public class Visitor {

    public double calculImpotsMaison();

    public double calculImpotsCommerce();

}
```
Pour que le visiteur soit assuré d'effectuer la bonne méthode pour la bonne classe, les classes qui peuvent accepter les visiteurs doivent elles aussi s'assurer d'avoir une méthode accept(Visitor) présentées comme ci dessous :
```java
public class Class {

    public double accept(Visitor);

}
```
De cette manière, même lorsque que l'on cherche à boucler dans les objets instanciés afin que le Visiteur puisse faire son travail, il est redirigé vers la bonne porte d'entrée.

## Sources :
- [Gamma, Helm, Johnson, Vlissides. Design Patterns, Catalogue des modèles de conception réutilisables](https://sl1nk.com/deociw9)
- [Refactoring Guru - Visiteur](https://refactoring.guru/design-patterns/visitor)