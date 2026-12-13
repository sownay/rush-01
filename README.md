# Rush 01

> Projet réalisé durant mon passage à la Piscine de **42 Paris**.

## Présentation

Rush 01 est un exercice de programmation en langage C dont l'objectif est de résoudre un problème de placement de tours sur une grille de 4 × 4.

## Le problème

Le principe consiste à placer 16 tours de différentes hauteurs sur une grille, tout en respectant les règles suivantes :

- Chaque ligne doit contenir les hauteurs de 1 à 4, sans doublon.
- Chaque colonne doit également contenir les hauteurs de 1 à 4, sans doublon.
- Les indices situés autour de la grille indiquent le nombre de tours visibles depuis chaque direction.
- Une tour cache toutes les tours plus petites placées derrière elle.

Le programme doit trouver une configuration valide et afficher la solution.

## Compilation

```bash
make
````

## **Exécution**

```
./rush-01 "4 3 2 1 1 2 2 2 4 3 2 1 1 2 2 2"
```

## **Technologies**

- C — Langage de programmation
- Makefile — Compilation du projet

## **Contexte**

Ce projet a été réalisé dans le cadre de mon passage à 42 Paris.

*42 Paris · Piscine · Rush 01*
