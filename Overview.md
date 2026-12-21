# Introduction
This is the page of the Complex Networks course at ENS de Lyon., in the Complex System option, for the year **2026/2027**

# Content
The class covers two main parts 

A) Fundamentals of Network Science -- static properties of graphs (Rémy Cazabet and Pierre Borgnat)
-  Classic random graph models
-  Definition and use of centrality metrics
-  Small-world phenomenon
-  Etc.

B) Dynamic processes on networks (Alexandre Nicolas)
- Microscopic rules on the network: from physical interactions to individual decisions
- Theoretical approaches on simple networks: mean-field approach, percolation, etc.
- Flow networks: notion of capacity constraint, user vs. system equilibrium, basics of game theory
- Stochastic dynamics on networks: transition matrix, equation of evolution, mixing time, spectral properties

  
## Objectives
This class is thought to provide a broad overview of current topics in Network Science. It is grounded in research.


## Overview of the course
There are 24h of lectures and 8h of practicals. The course is given in English, unless all students are French speakers.

-----

# Program, classes and content

## Lectures

| Class | Date | Time       | Topic        | Teachers | Content |
|----|------|-------------|-------------|------------|------------|
| 1 | 10/09  | 10h15-12h15     | Lecture: Introduction, Describing Networks, Centralities          | Rémy Cazabet     | [CheatSheet_intro](https://cazabetremy.fr/Teaching/CN/Definitions.pdf) - [CheatSheet_matrices](https://cazabetremy.fr/Teaching/CN/Matrices.pdf) - [CheatSheet_centralities](https://cazabetremy.fr/Teaching/CN/Centralities.pdf) - [Slides](https://cazabetremy.fr/Teaching/CN/2026/Description_centrality.pdf)|
| 2 | 17/09 | 10h15-12h15     | Experiments: Gephi, networkx intro           | Rémy Cazabet      | [TP1](https://cazabetremy.fr/Teaching/CN/XPgephi.pdf) - [TP2](https://cazabetremy.fr/Teaching/CN/XPnetworkx.pdf) |
| 3 | 24/09 | 10h15-12h15    | Lecture: Random Graphs and Communities         | Rémy Cazabet      | [CheatSheet_RandomGraphs](https://cazabetremy.fr/Teaching/CN/CheatSheetsOLD/RandomGraphs.pdf) - [CheatSheet communities](https://cazabetremy.fr/Teaching/CN/CheatSheetsOLD/Communities.pdf) - [Lecture](https://cazabetremy.fr/Teaching/CN/2026/RandomAndCommunities.pdf) |
| 4 | 01/10 | 10h15-12h15    | Experiments: Random Graphs and Communities         | Rémy Cazabet     | [TP](https://cazabetremy.fr/Teaching/CN/2026/XP_NULL_COM.pdf) |
| 5 | 08/10 | 10h15-12h15    | -         | Pierre Borgnat       |  |
| 6 | 15/10  | 10h15-12h15    | -         | Pierre Borgnat        |  |
| 7 | 24/11 | 10h15-12h15 | Lecture: Spin networks + beginning of tutorial 1 (spin network)        | Alexandre Nicolas       | [Slides B1](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/ComplexNetworks_B1.pdf) [TD_B1](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/TD/TD_B1_spin_networks.ipynb) (Jupyter lab) |
| 8 | 01/12 | 15h45-17h45 | Tutorial 2: Propagation of an epidemic on a network + Flow networks 1        | Alexandre Nicolas       |  [Slides B2](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/CoursB2.pdf) [TD_B2](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/TD/TD_B2_epidemics.ipynb)|
| 9 | 17/12 | 13h30-15h00 |  Lecture: Flow networks 2 + Tutorial 3    | Alexandre Nicolas      |  [TD_B3](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/TD/TD_B3.pdf) (QGIS) [Données pour le TD B3](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/TD/TD_B3_Donnees.zip)|
| 10-11 | 17/12 | 15h15-17h00 |  Lecture: Stochastic  dynamics on networks         | Alexandre Nicolas        | [Slides B3](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/CoursB3.pdf)  |


## Practicals
The practical sessions will mostly be dedicated to work on a project related to network analysis. You are strongly advised to choose the topic (question) of your project early on, so as to have time to identify and collect relevant data.

| Day | Time | Room | Teacher | Topic | Resources |
|-----|------|------|---------|-------|-----------|
| 17/09 | 15h45-17h45  | F |  | [data-collection notebook(optional)](https://cazabetremy.fr/Teaching/CN/2026/webscrapping.ipynb), [Scientometric guided exercise(optional)](https://cazabetremy.fr/Teaching/CN/TPs/sciento.pdf) + [Project](https://github.com/Yquetzal/ComplexNetworksENS/blob/main/Project.md) | |
| 01/10 | 13h30-15h30 | F |  | Project |  |
| 22/10  | 10h15-12h15  | F |  | Project |  |
| 08/12 | 15h45-17h45 | F |  | Project |  |

| Day | Time | Room | Teacher | Topic | Resources |
|-----|------|------|---------|-------|-----------|
| 07/01 | 13h30-16h25 | F |  | Presentations of the projects | 10-minute presentation, followed by a 10-minute question (Q&A) time  |


-----
# DATA

## Toy Networks

- small network: [**Game of Thrones** (`.graphml`)](https://cazabetremy.fr/Teaching/CN2021/dataset/GOT.graphml)
- medium network: [**Airports** with location and country (`.graphml`)](https://cazabetremy.fr/Teaching/CN2020/airportsAndCoord.graphml)


More generally, if you want to find data of interest, I provide here some [tips](http://cazabetremy.fr/Teaching/DatasetSearching.html) to find them.


-------
## Exams

There will be two grades given in this class:

* **A network analysis project  (40%)**

Your report must be handed in before December 13 , 23h59 (update: extended deadline!).
You can work in groups of 2 or 3 students. You must clarify what each student has done (grades can be personalized).
You can find some examples of previous years' projects [there](https://cazabetremy.fr/Teaching/CN/example_projects), but this year you will be asked to favour open questions. Therefore, for this year (2026-2027), your work and your presentation should be articulated around a guiding question.
The defences will take place in the afternoon of **January, 7**, with 10-minute presentations, followed by 10 minutes of questions. In the question time, you are encouraged to give concise, to-the-point answers. 

* **A final Exam (60%)** (January, 7th in the morning)
  
2 double-sided printed or hand-written pages are allowed during the exam (no computers, smartphones, etc.). The scope of the exam covers all classes by all teachers. You can find an exam from a previous year [there](http://cazabetremy.fr/Teaching/CN/Exams_2022.pdf), but this may not reflect the updated contents covered this year: the program was not exactly the same; still, it gives an idea of the kind of questions you can have on my part.

------

## Project defense
Schedule of defense on Thursday, January 7, 2027
Each slot is composed of 10 minutes of presentation (with slides) + 10 minutes of questions

- 13h30 — Clément Beau, Simon Genevaux et Martin Guérin — Propagation des feux de forêt près de Bordeaux.
- 13h55 — Esther Aubin-Leoni, Camille-Lucia Cathalan et Ambre Lesurtel — Modélisation de la propagation des feux en France.
- 14h20 — Mathieu Absolut de La Gastine, Valentin Duda--Jouan et Agathe Saloux — Connectivité du réseau cyclable français.
- 14h45 — Leïla Morard et Pauline Picard — Détection de communautés chez les éléphants de mer.
- 15h10 — Noé Bugaud et Jean Schmitt — Réseaux d’interactions entre protéines et cancer du rein.
- 15h35 — Paul Bouchaud — Détection de communautés de jeux vidéo à partir des avis Steam.
- 16h00 — Ilan Bénichou et Marc-Antoine Carpentier — Reconstruction des flux origine-destination dans les réseaux de vélos en libre-service.


