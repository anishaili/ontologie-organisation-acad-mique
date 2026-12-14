
[README_ontologie_academique.md](https://github.com/user-attachments/files/36350233/README_ontologie_academique.md)
# Ontologie pour l’organisation académique et l’aide à l’orientation universitaire et professionnelle

## Présentation

Ce projet porte sur la conception d’une ontologie décrivant l’organisation pédagogique et académique du département d’informatique de l’Université Mouloud Mammeri de Tizi-Ouzou (UMMTO).

L’objectif est de structurer les connaissances relatives aux formations et de mettre en relation les parcours universitaires, les prérequis, les centres d’intérêt, les compétences et les débouchés professionnels. Cette représentation peut servir de base à un système d’aide à l’orientation universitaire et professionnelle.

## Contenu du modèle

L’ontologie représente notamment :

- les départements et les spécialités ;
- les semestres, unités d’enseignement (UE) et modules ;
- les enseignants, responsables et étudiants ;
- les projets et les soutenances ;
- les prérequis et les centres d’intérêt ;
- les compétences, diplômes et métiers.

Elle décrit les relations entre ces entités : spécialités proposées par un département, modules composant une UE, compétences développées par les modules et métiers associés aux spécialités.

## Technologies et outils

- **Protégé** : conception et édition de l’ontologie ;
- **OWL** : formalisation des classes, propriétés, individus et restrictions ;
- **RDF** : représentation et échange des données ;
- **HermiT** : vérification de la cohérence logique et inférence ;
- **SPARQL** : interrogation des connaissances ;
- **Apache Jena Fuseki** : mise à disposition d’un endpoint SPARQL ;
- **Wikidata** : interconnexion avec des ressources externes du Web sémantique.

## Structure suggérée du dépôt

```text
ontologie-organisation-academique/
├── README.md
├── ontology/
│   ├── ontologie.owl
│   └── ontology.rdf
├── sparql/
│   └── README.md
├── documentation/
│   └── rapport.pdf
└── screenshots/
```

Adaptez les noms de fichiers à ceux effectivement déposés. Ajoutez dans `sparql/` les requêtes SPARQL réellement utilisées et dans `screenshots/` quelques captures utiles de Protégé et des résultats.

## Utilisation

1. Téléchargez le fichier `.owl` ou `.rdf` depuis le dépôt.
2. Ouvrez **Protégé**.
3. Sélectionnez `File > Open` et chargez le fichier de l’ontologie.
4. Explorez les classes, les propriétés, les individus et les axiomes.
5. Lancez le raisonneur **HermiT** pour vérifier la cohérence de l’ontologie.
6. Pour interroger les données avec SPARQL, chargez le fichier dans un dataset Apache Jena Fuseki, puis exécutez vos requêtes depuis l’interface de Fuseki.

L’endpoint utilisé pendant les tests locaux était :

```text
http://localhost:3030/ontology/query
```

Cette adresse est locale à la machine sur laquelle Fuseki est lancé ; elle ne constitue pas un endpoint public.

## Interconnexion avec Wikidata

Le projet présente une démarche d'alignement de ressources locales avec Wikidata, ainsi qu'une interrogation fédérée pour enrichir certaines informations à partir de sources externes.

## Perspectives d’amélioration

- enrichir et actualiser les informations sur les formations et leurs prérequis ;
- étendre les connaissances sur les métiers et les compétences recherchées ;
- développer un mécanisme de recommandation fondé sur les centres d’intérêt et les acquis des étudiants ;
- créer une interface Web permettant aux étudiants d’explorer les parcours et les débouchés.

## Auteur

**Anis HAILI**

Master 2 – Systèmes Informatiques Intelligents  
Département Informatique, Faculté du Génie Électrique et de l’Informatique  
Université Mouloud Mammeri de Tizi-Ouzou (UMMTO)

Projet réalisé dans le cadre du module **Ontologie et Web sémantique**, sous l’encadrement de Mme Aït Yakoub.

## Remarque sur les données

Ce dépôt présente un projet académique et un modèle de connaissances à vocation pédagogique. Les informations représentées sont limitées au périmètre et aux données exploités pendant sa réalisation.

Avant de rendre le dépôt public, vérifiez les fichiers OWL/RDF et le rapport afin d'identifier d'éventuelles données personnelles ou confidentielles (noms d'étudiants, matricules, coordonnées ou informations internes). Anonymisez ou retirez les informations qui ne doivent pas être diffusées.
