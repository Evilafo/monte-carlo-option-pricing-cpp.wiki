# Introduction

Ce projet implémente la méthode de Monte Carlo pour le **pricing d'options européennes** en utilisant le langage **C++**. L'objectif est de calculer le prix d'une option **Call** européenne en simulant plusieurs trajectoires de prix d'actifs sous-jacents selon un modèle de **mouvement brownien géométrique**.

### Objectif

Le projet a pour objectif de démontrer l'utilisation de la méthode de Monte Carlo pour l'estimation du prix d'options en finance. Ce modèle est largement utilisé en raison de sa flexibilité et de sa capacité à résoudre des problèmes complexes.

### Fonctionnement

Le programme simule des trajectoires de prix d'actifs et calcule le **payoff** de l'option (la différence entre le prix de l'actif sous-jacent et le prix d'exercice, si celui-ci est positif). Ensuite, le programme retourne le prix moyen de l'option sur un grand nombre de simulations.

