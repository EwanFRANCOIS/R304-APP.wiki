# Visiteur

Un Visiteur est un design pattern qui est implemente comme une classe. Il permet d’agir en tant qu’acteur extérieur pour effectuer une action spécifique sur un ensemble de classes sans modifier leur code.

## Problème auquel répond ce modèle de conception :

Le visiteur permet d’effectuer une tâche qui nécessite d’un ensemble de classes sans modifier ou alourdir leur code en extériorisant et adaptant cette tâche dans une classe à part qui va “visiter” chacunes des classes et effectuer son action. On peut donner l’exemple d’un export dans un format PDF : la classe Texte et la classe Tableau n’a pas besoin de savoir comment s’exporter en JSON, c’est son Visiteur Export JSON qui s’en occupe.

## Sources :
- [Gamma, Helm, Johnson, Vlissides. Design Patterns, Catalogue des modèles de conception réutilisables](https://sl1nk.com/deociw9)
- [Refactoring Guru - Visiteur](https://refactoring.guru/design-patterns/visitor)