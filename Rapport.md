# Introduction

Ce projet a consisté à développer une application web de gestion de budget, destinée à aider les utilisateurs à mieux planifier leurs finances. L’objectif principal est de permettre à chacun de suivre ses revenus et ses dépenses afin de visualiser son solde disponible et d’anticiper les éventuels écarts financiers.

L’application, construite avec Vue.js, ShadCN, AnimeJS et une API Node.js. (express.js), offre une interface simple et interactive, intégrant des animations pour améliorer l’expérience utilisateur.

Ce rapport présente les fonctionnalités principales, les technologies utilisées et les principales étapes du développement.

# Technologies utilisées

Pour le frontend, nous avons utilisé Vue.js, un framework imposé dans le cadre du projet. Il nous a permis de concevoir une interface dynamique et réactive tout en étant simple à manipuler.

Nous avons opté pour ShadCN, une librairie que nous avions déjà utilisée par le passé. Elle répondait parfaitement aux exigences du cahier des charges grâce à ses composants modernes et ses animations intégrées. Pour compléter ces animations, nous avons également utilisé Anime.js, une technologie étudiée en début de cours, qui nous a permis de créer des effets visuels supplémentaires.

Enfin, pour le backend, nous avons choisi Node.js, qui offre la possibilité de développer rapidement une API légère et performante. Cette technologie nous a permis d'assurer une communication fluide entre le frontend et la base de données.

## Utilisation de l’IA au sein du projet

L’intelligence artificielle a joué un rôle d’assistance dans ce projet, notamment à travers deux outils majeurs : **GitHub Copilot** et **ChatGPT**. Certains membres de l’équipe ont utilisé **GitHub Copilot** pour bénéficier d’une autocomplétion intelligente lors de l’écriture du code. Cet outil a permis d'accélérer le développement en suggérant des blocs de code cohérents en fonction du contexte, tout en aidant à respecter les bonnes pratiques de programmation.

Par ailleurs, **ChatGPT** a été utilisé pour générer des données factices afin de tester l'application dans un environnement réaliste. En fournissant la structure de notre base de données, nous avons pu obtenir des ensembles de données simulées, conformes aux formats et aux contraintes définis. Ces données nous ont permis d’effectuer des tests complets, couvrant les différents cas d’utilisation de l’application, tout en gagnant un temps précieux sur la phase de préparation.

# **Fonctionnalités principales**

L'application propose un aperçu global des finances de l'utilisateur, avec un graphique permettant de visualiser les revenus et les dépenses. Cet aperçu affiche le total des revenus, ainsi que les abonnements récurrents et les transactions récentes.

Une section de transactions permet de consulter toutes les opérations effectuées, avec un système de filtres pour trier les transactions par catégorie (ex : alimentation, loisirs, etc.).

Sur chaque page, un bouton permet d'ajouter une transaction, ce qui ouvre un formulaire pour saisir les informations nécessaires.

# **Flux de l'information**
![diagram](https://github.com/drutz-cpnv/awa-personal-budget/blob/develop/doc/flux.png?raw=true)

# **Conclusion**

Pour résumer, cette application permet de gérer facilement son budget au quotidien. Elle offre une interface claire et simple grâce à des technologies comme **Vue.js**, **ShadCN** et **Node.js**. Les principales fonctionnalités, telles que la visualisation des revenus et dépenses, l’ajout de transactions et le filtrage par catégories, permettent aux utilisateurs de suivre leurs finances de manière efficace.