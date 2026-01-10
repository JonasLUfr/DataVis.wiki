# Document de cadrage – Projet de visualisation : Mix électrique français 🇫🇷

## Quel est le problème abordé ? À quel besoin répondez-vous ?

La consommation et la production d'électricité en France sont des phénomènes complexes, influencés par des facteurs saisonniers, économiques et environnementaux. Pourtant, les données de RTE (éco2mix) restent souvent peu accessibles au grand public, malgré leur richesse.

Notre projet vise à **rendre lisibles, interactives et pédagogiques ces données énergétiques** en proposant une plateforme de visualisation intuitive, permettant d’explorer les dynamiques journalières, mensuelles, saisonnières et transfrontalières. L’objectif est d’**aider à mieux comprendre le mix énergétique français** et ses évolutions quotidiennes.

---

## Public visé & tâches clés

Ce projet s’adresse principalement à un **public curieux, citoyen, étudiant ou enseignant**, ainsi qu’à toute personne souhaitant mieux comprendre les enjeux de production et de consommation électriques en France.

### Les tâches que notre projet permettra d’accomplir :
1. **Observer les variations quotidiennes et mensuelles de l’offre et de la consommation d’électricité en France.**, afin de comprendre la situation initiale de l’approvisionnement et de l’utilisation de l’électricité, et de fournir ainsi une base pour les analyses ultérieures des importations et des exportations.  
2. **Comparer la consommation électrique entre un jour ouvré et un week-end**, et identifier les pics de demande liés à l’activité économique.  
3. **Observer la variation saisonnière des profils de consommation**, et comprendre l’impact du chauffage ou de la météo sur le réseau.  
4. **Analyser les flux d’import/export d’électricité aux frontières** et **leur impact carbone** en temps réel.

Ces tâches sont cruciales pour décrypter le fonctionnement réel du réseau électrique, au-delà des moyennes annuelles, et mieux percevoir les interactions entre usages, météo et politique énergétique.

---

## Questions 
1. Équilibre offre VS demande:  
* À quel moment de la journée les pics de consommation / les déficits de production se produisent-ils ?  
* Y a-t-il un risque de coupures de courant momentanées ?  
* À quels moments le biais de prédiction est-il le plus important ?  
* L'erreur de prévision est-elle plus importante pendant certaines périodes de l'hiver et de l'été ?

2. Profil saisonnier  
* À quelles heures l’écart entre jour ouvré et week-end est-il le plus important ?  
* Les jours de grand froid, ces pics sont-ils systématiquement plus élevés que la moyenne saisonnière ?

3. Mix de production 
* Quelle proportion du mix électrique quotidien français est fournie par l'énergie nucléaire ? 
* Comment évolue la production électrique par filière au cours du temps (à l’échelle journalière ou mensuelle) et quelles filières dominent selon la période observée ?
* Quelle est la répartition du mix de production électrique par filière sur une période donnée et comment cette répartition évolue-t-elle en fonction des filières sélectionnées ?
* Comment la production des énergies renouvelables varie-t-elle selon les saisons (hiver, printemps, été, automne) ?
* Quelles filières renouvelables sont dominantes selon la saison et quelles tendances structurelles peut-on observer dans le mix renouvelable au fil de l’année ?

4. Interconnexions européennes & Impact Carbone  
* Quels sont les pays les plus dépendants de l'énergie nucléaire française ?  
* La France est-elle une île énergétique ou dépend-elle de ses voisins pour passer les pics de consommation ?
* Quel est le solde commercial (Export vs Import) de la France ?

---

## Sources de données utilisées

Nous utilisons les données publiques mises à disposition par RTE via la plateforme **éco2mix** :

- **Données de consommation et de production** : valeurs en pas de 15 minutes, par filière (nucléaire, hydraulique, éolien, etc.)
  - **Avantage** : précision temporelle très fine.
  - **Limite** : nettoyage important à effectuer.

- **Données d’échanges aux frontières et taux de CO₂** :
  - **Avantage** : permet une visualisation géographique et environnementale.
  - **Limite** : moins de documentation ; flux non disponibles pour certains jours.

### Fusion :
Les jeux de données sont **fusionnés et prétraités** dans un script Python commun, avec une sortie **JSON journalier standardisé** (`day_YYYY-MM-DD.json`).

### Plan de secours :
En cas de problème avec les données de CO₂ ou d’échange, nous nous recentrerons sur l’analyse interne du réseau (production/consommation nationale + saisonnalité).

---

## Travaux importants liés au projet

1. **Projet "eco2mix-explorer" (GitHub)**  
   - Propose une interface statique pour explorer les données RTE.
   - Intéressant pour le formatage JSON / structure.
   - Limites : pas d’interaction temporelle ni de carte.

2. **Datawrapper – Visualisations publiques sur l’énergie**  
   - Bonnes pratiques de design épuré.
   - Source d’inspiration pour les courbes lissées et annotations.
   - Limites : outil fermé, pas de contrôle sur les interactions JS.

3. **Article RTE sur le pic de consommation hivernal (Blog)**  
   - Donne des clés d’interprétation.
   - Nous aide pour l’analyse textuelle automatique (expliquer les pics).
   - Limites : pas d’implémentation, juste un point de vue expert.

---

## Organisation de l'équipe

### Communication
- **GitHub Projects & Issues** : suivi des tâches et bugs.
- **Groupe Discord** : communication rapide quotidienne en ligne.
- **Réunions Discord/présentielles** : 1-2 fois par semaine (mardi/samedi).

### Sessions prévues (hors cours)
- Sprints les week-ends : samedi après-midi ou dimanche.
- Codage pair à pair sur les modules JS et intégration finale prévue pendant les vacances NOEL.

### Répartition des rôles (flexibles pour l'instant)
- **Runnian Lu (Data & production/consommation journalier/mois)** 
  - Lancement du projet, préparation du dépôt GitHub
  - Traitement Python des données, génération JSON: chargement et nettoyage de dataset, calcul de la production totale et génération automatique de fichiers JSON journaliers (day_YYYY-MM-DD.json) utilisables par le front-end.  
  - Visualisation courbe interactive de production/consommation (D3.js): graphiques interactifs en mode journalier et mensuel (profil moyen), slider temporel, panneau d’analyse automatique, avec une structure modulaire et commentée.  
  - Construction structure HTML + CSS modulaire basique.

- **Xiang Yifan (Analyse profils saisonniers & Jour ouvré vs Week-end)**  
  - Construction des profils moyens par saison (hiver, printemps, été, automne).  
  - Calcul et visualisation de l’écart hiver–été et de l’écart global entre saisons.  
  - Mise en place de l’analyse dynamique liée à l’heure sélectionnée.  
  - Développement de la comparaison Jour ouvré vs Week-end (D3.js).  
  - Génération des profils horaires moyens à partir des fichiers JSON.  
  - Interpretation des pics de consommation (heures de pointe, usages domestiques et professionnels).  
  - Intégration et mise en forme dans les pages HTML dédiées.

- **Hugo Gouillon (Flux Transfrontaliers + CO₂)**  
  - Ajout des colonnes nécessaires dans le traitement.  
  - Carte D3.geo avec flèches dynamiques et couplage slider.  
  - Refactoring JavaScript (modularisation, compatibilité).
  - Interprétation dynamique du graphique (solde exportateur, partenaire commercial principal)

- Mohamad Zaytoun **(Analyse quotidienne par filière et analyse saisonnière du mix renouvelable)**

  - Préparation des données JSON dédiées aux visualisations : extraction depuis éCO2mix , sélection des colonnes nécessaires, création de JSON journaliers (valeurs horaires de production par filière pour la visualisation temporelle) et JSON saisonniers (filières renouvelables agrégées par saison pour la comparaison inter-saison). Optimisation de la structure des fichiers pour un chargement rapide dans D3.

  - L'étude " Production par filière ", qui prend la forme d’un graphique de type area chart multi-filières. Elle représente l’évolution temporelle de la production électrique et propose un filtre d’affichage Jour / Mois, un tooltip détaillé indiquant les valeurs précises par filière, ainsi qu’une légende interactive permettant, au clic, d’isoler une filière (les autres étant automatiquement masquées) ou de réinitialiser l’affichage. La sélection de la date est dynamique et permet d’explorer différentes périodes. Cette visualisation serait directement liée à un diagramme circulaire (Donut Chart) qui se met à jour automatiquement en fonction de la période affichée et des filières visibles dans le graphique principal. Il fournit une vue synthétique du mix énergétique en présentant la part relative de chaque filière ainsi que l’énergie totale produite sur la période sélectionnée.

  - L’étude " Comparaison par saison des énergies renouvelables " analyse la production des énergies renouvelables agrégée par saison (hiver, printemps, été, automne) à l’aide d’un graphique comparatif en barres. Elle permet d’observer les variations saisonnières des différentes filières renouvelables, d’identifier les filières dominantes selon la saison et de mettre en évidence les tendances structurelles du mix renouvelable. La visualisation intègre également l’affichage de la production totale des énergies renouvelables par saison facilitant la comparaison globale entre les périodes. Un storytelling analytique accompagne le graphique, en mettant en relation les comportements saisonniers avec les caractéristiques propres à chaque filière.

  - Intégration front-end : insertion des visualisations dans la structure HTML/CSS du projet, ajustements graphiques et harmonisation visuelle pour un rendu clair et professionnel.


Chacun participe également aux choix de design, à l’intégration commune, aux relectures et à la documentation sur GitHub.

---

## Esquisses finales

PNG  
*Vue des différentes courbes temporelles par type d’analyse*

PNG 
*Carte flux + co2 : Fond de map centrée sur la France, France qui change de couleur selon l'intensité du co2 dans sa production. Flèches vers les pays voisins (vertes sortantes/exportation et rouges entrantes/importation). Dynamique avec slider temporel*

PNG  
*Area chart multi-filières*

<img width="451" height="290" alt="image" src="https://github.com/user-attachments/assets/b2e0725b-c68d-4180-9aff-14acd0ca6195" />

PNG  
*étude de production par filière*

<img width="451" height="290" alt="image" src="https://github.com/user-attachments/assets/97e8bdef-fd19-4476-979e-e11daed29c42" />

PNG  
*bar chart production renouvlable par saison*

<img width="451" height="290" alt="image" src="https://github.com/user-attachments/assets/a9dfc4dc-7644-45c5-b013-a857ece748b1" />



...
---

## Lien GitHub Wiki

[Lien vers ce document sur notre GitHub Wiki](https://github.com/JonasLUfr/DataVis/wiki/Cadrage)  
[Feuille de suivi de projet](https://github.com/JonasLUfr/DataVis)

---
