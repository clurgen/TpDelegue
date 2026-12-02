# TpDelegue — délégués et événements en C#

> TP de BTS SIO sur les **délégués** (delegates) et les événements : un livre qui notifie ses abonnés quand son prix change, et une interface Windows Forms qui réagit.

![C#](https://img.shields.io/badge/C%23-WinForms-239120?logo=csharp&logoColor=white)

## Contexte

Travail pratique de **BTS SIO** (avril 2019).

## Fonctionnalités

- Classe `Livre` (titre, prix HT, taux de TVA, prix TTC calculé, hausse annuelle) qui déclenche un **délégué** `ChangementPrixPrototype` à chaque changement de prix.
- `ChangementPrixEventArgs` : arguments d'événement (ancien prix, nouveau prix, nouveau prix TTC).
- Formulaires `FMain`, `FLivre`, `FHistorique` : l'historique des changements de prix s'alimente automatiquement par abonnement au délégué.
- Diagrammes de classes dans le dépôt.

## Notions mises en œuvre

Délégués, événements, `EventArgs` personnalisés, abonnement/désabonnement, Windows Forms.

## Lancement

Ouvrir dans Visual Studio, compiler, exécuter (`Program.cs`). [À COMPLÉTER : fichier solution absent du dépôt]

## Ce que ce projet m'a appris

- Le patron *Observateur* via les délégués et la communication entre formulaires sans couplage fort.

## Pistes d'amélioration

- Utiliser `event` et `EventHandler<T>` (plutôt qu'un champ délégué public), des types `decimal` cohérents, des tests.
- Dépôt pédagogique : candidat à l'**archivage**.
