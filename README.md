# esme26 3S5

## Présentation du projet

VITALIS est un projet de conception d'un système électronique connecté associant un bracelet intelligent et un hub centralisé.

Le projet vise à développer une solution capable de collecter, traiter et transmettre différentes données physiologiques et contextuelles grâce à un ensemble de capteurs embarqués et de technologies de communication sans fil.

L'architecture repose sur deux dispositifs complémentaires :

Le bracelet : dispositif portable intégrant plusieurs capteurs permettant de recueillir des données physiologiques, des informations de mouvement et de localisation.

Le hub : dispositif central intégrant un radar millimétrique et une unité de traitement pour compléter les informations collectées par le bracelet.

VITALIS associe électronique embarquée, acquisition de données, communication sans fil et conception d'interfaces matérielles.
# VITALIS — Système intelligent de suivi et d'accompagnement

> **VITALIS** est un projet de système connecté associant un bracelet intelligent, un hub domestique et une application mobile. L'objectif est d'assurer un suivi complémentaire de la personne lorsqu'elle est en déplacement et lorsqu'elle se trouve à son domicile.

Le système repose sur deux équipements complémentaires :
- Un **bracelet connecté**, porté pendant la journée, qui collecte des données physiologiques, de mouvement et de localisation.
- Un **hub domestique**, qui prend le relais lorsque le bracelet est déposé sur son support de recharge magnétique le soir. Il assure alors le suivi de l'environnement domestique à l'aide d'un radar 60 GHz.

L'ensemble est associé à une application mobile permettant de consulter les données, leur historique, les états des équipements et les informations accessibles aux proches autorisés.

---

## 1. Principe général de fonctionnement

VITALIS repose sur une alternance entre deux modes de fonctionnement.

### 1.1. Mode journée — Bracelet actif

Pendant la journée, la personne porte son bracelet.

Celui-ci assure la collecte des informations suivantes :

- Fréquence cardiaque (BPM).
- Estimation de la saturation en oxygène (SpO₂).
- Température mesurée par le capteur embarqué.
- Mouvements et activité grâce à l'IMU.
- Position géographique grâce au module GNSS.

Les données sont enregistrées et transmises selon une architecture de communication qui reste à définir.

### 1.2. Transition — Retour au domicile

Le soir, la personne dépose son bracelet sur un support magnétique intégré au hub.

Cette opération déclenche le changement de mode :

1. Détection de la présence du bracelet sur son support.
2. Synchronisation des données qui n'ont pas encore été transmises.
3. Confirmation de la bonne réception des données par le hub ou le système de synchronisation retenu.
4. Démarrage de la recharge.
5. Passage du bracelet en veille profonde.

Le bracelet arrête alors ses capteurs et ses fonctions de collecte. Seuls les circuits indispensables à la gestion de l'alimentation, à la recharge et à la détection du retrait restent opérationnels.

**Remarque :** l'aimant assure principalement le positionnement mécanique du bracelet. La technologie de recharge (contacts électriques ou induction), la détection de pose et le protocole de synchronisation restent à définir et à valider.

### 1.3. Mode nuit — Hub actif

Pendant la nuit, le hub prend le relais du bracelet pour le suivi à domicile.

Le hub utilise notamment son radar 60 GHz MR60BHA2 afin de recueillir les informations que permet son intégration : présence, mouvements et événements détectables.

Le hub transmet ensuite les données au backend pour qu'elles soient consultables depuis l'application mobile.

Le radar ne remplace pas automatiquement les capteurs physiologiques du bracelet : les mesures de BPM et de SpO₂ ne sont pas considérées comme disponibles pendant cette phase sans fonctionnalité spécifique validée.

### 1.4. Reprise — Retour au mode journée

Le matin, lorsque le bracelet est retiré de son support :

1. Détection du retrait.
2. Réveil du système embarqué.
3. Réinitialisation et vérification des capteurs.
4. Reprise de la collecte des données.
5. Reprise du fonctionnement en mode journée.

---

## 2. Architecture matérielle

Le système est organisé autour de deux équipements indépendants : le bracelet et le hub.

### 2.1. Bracelet connecté

Le bracelet repose sur une carte de développement STM32F429I-DISC1, équipée du microcontrôleur STM32F429ZIT6.

| Référence | Composant | Fonction |
|---|---|---|
| U1 | STM32F429I-DISC1 | Contrôle du bracelet et acquisition des capteurs |
| U2 | DFRobot SEN0344 V2.0 | Capteur optique MAX30102 : BPM et estimation SpO₂ |
| U3 | LSM6DSOX | Accéléromètre et gyroscope : mouvements et activité |
| U4 | TMP117 | Mesure de température |
| U5 | u-blox SAM-M8Q | Géolocalisation GNSS |
| U6 | HM-10 | Module de communication Bluetooth Low Energy |
| U7 | Seeed LoRa-E5 / Wio-E5 | Module de communication LoRa, option à valider |

**Responsabilités du STM32 :**
- Acquisition et traitement des données des capteurs.
- Gestion des différents modes de fonctionnement.
- Gestion de la consommation énergétique.
- Enregistrement temporaire des données en cas d'absence de connexion.
- Gestion de la synchronisation.
- Passage en veille profonde et réveil automatique.

Les interfaces et les connexions électriques sont documentées dans les schémas filaires du bracelet.

### 2.2. Hub domestique

Le hub repose sur une carte STM32F429I-DISC1 associée au kit radar Seeed MR60BHA2 et à son module XIAO ESP32C6.

| Référence | Composant | Fonction |
|---|---|---|
| U1 | STM32F429I-DISC1 | Contrôle et traitement des informations du hub |
| U2 | Seeed XIAO ESP32C6 | Microcontrôleur intégré au kit radar |
| U3 | Seeed MR60BHA2 | Radar 60 GHz pour la détection de présence et de mouvements |

**Responsabilités du hub :**
- Détection de la présence du bracelet sur son support.
- Gestion de la recharge du bracelet.
- Synchronisation des données du bracelet.
- Acquisition des informations issues du radar.
- Transmission des événements et données au backend.
- Gestion de l'état de connexion et de disponibilité du hub.

Le radar MR60BHA2 communique avec le XIAO ESP32C6 au sein du kit Seeed. La communication externe avec le STM32 et son firmware doivent être validés.

### 2.3. Support magnétique et recharge

Le support magnétique fait partie intégrante du hub.

Il doit assurer :
- Le maintien et le positionnement du bracelet.
- La détection de sa présence.
- La recharge de sa batterie.
- La synchronisation des données avant sa mise en veille.

La solution électronique de recharge et le mécanisme de détection restent à concevoir. Le dimensionnement de l'alimentation devra tenir compte de la consommation du radar, du STM32 et du circuit de recharge.

---

## 3. Architecture de communication

La communication entre le bracelet et le hub n'est pas encore définitivement choisie.

Les modules HM-10 et LoRa-E5 sont présents dans l'architecture matérielle du bracelet, mais leur rôle exact dans le fonctionnement global doit encore être déterminé.

Les possibilités étudiées sont :

- **Bluetooth Low Energy (BLE)** : communication de proximité entre le bracelet, le hub ou un téléphone.
- **LoRa** : transmission longue portée vers une passerelle compatible.
- **Architecture hybride** : utilisation de plusieurs moyens de communication selon les phases de fonctionnement.

Le choix devra tenir compte de la consommation énergétique, de la portée, du débit, de la fiabilité et de la complexité d'intégration.

### 3.1. Principe de synchronisation

La synchronisation doit permettre :
- De transmettre les données enregistrées pendant la journée.
- D'éviter la perte de données en cas de coupure de communication.
- D'éviter les doublons lors de la réception.
- De conserver les horodatages de mesure.
- De distinguer les données provenant du bracelet de celles provenant du hub.

Chaque donnée devra idéalement contenir un identifiant d'équipement, un identifiant de message, un horodatage de mesure et un horodatage de réception.

**Aucune technologie de communication bracelet-hub n'est considérée comme définitivement retenue à ce stade.**

---

## 4. Application mobile

L'application mobile constitue l'interface principale de consultation du système VITALIS.

Elle est destinée à la personne équipée du bracelet ainsi qu'aux proches ayant reçu une autorisation d'accès.

### 4.1. Technologies envisagées

| Technologie | Utilisation |
|---|---|
| React Native | Développement de l'application mobile |
| Expo | Environnement de développement et déploiement |
| TypeScript | Langage de programmation |
| Expo Router | Navigation entre les écrans |
| Supabase Auth | Authentification |
| PostgreSQL | Stockage des données |
| Supabase Realtime | Actualisation des informations |
| Supabase Edge Functions | Traitements et API côté serveur |

Ces technologies constituent la stack cible de développement. Leur intégration complète reste à réaliser.

### 4.2. Fonctionnalités prévues

**Tableau de bord**
- Affichage des dernières mesures disponibles.
- État du bracelet.
- État du hub.
- Dernière synchronisation.
- Indication de la fraîcheur des données.

**Suivi physiologique**
- Historique de la fréquence cardiaque.
- Historique de la SpO₂.
- Historique de la température.
- Visualisation sous forme de graphiques.

**Localisation**
- Affichage de la dernière position connue.
- Horodatage de la dernière localisation.
- Historique des positions, selon les autorisations et réglages.

**Suivi domestique**
- État du hub.
- Informations issues du radar.
- Historique des événements effectivement détectés et validés.

**Gestion des équipements**
- État de la batterie du bracelet.
- État de recharge.
- État de connexion.
- Dernière communication du bracelet et du hub.

**Gestion des proches**
- Ajout de contacts d'urgence.
- Autorisation d'accès aux données pour les proches.
- Gestion des droits de consultation.
- Possibilité de révoquer un accès.

Les contacts d'urgence et les personnes autorisées à consulter les données constituent deux catégories distinctes.

L'accès aux données personnelles doit faire l'objet d'une autorisation initiale explicite. Une session persistante peut ensuite éviter à un proche autorisé de devoir renouveler son autorisation à chaque ouverture de l'application.

---

## 5. Architecture logicielle et données

L'application et le backend doivent être conçus indépendamment du protocole de communication finalement retenu entre le bracelet et le hub.

### 5.1. Architecture générale

Le système est organisé en quatre niveaux :

1. **Acquisition** : bracelet et hub.
2. **Communication** : transmission et synchronisation des données.
3. **Backend** : réception, normalisation, stockage et gestion des accès.
4. **Application mobile** : consultation, historique et notifications.

Le backend devra distinguer les sources des données afin de ne pas confondre une mesure physiologique du bracelet avec un événement détecté par le radar du hub.

### 5.2. Modèle de données envisagé

| Table | Rôle |
|---|---|
| profiles | Informations des utilisateurs |
| devices | Équipements associés à un utilisateur |
| measurements | Mesures physiologiques |
| locations | Positions géographiques |
| hub_events | Événements détectés par le hub |
| device_connections | État des connexions |
| emergency_contacts | Contacts d'urgence |
| access_grants | Autorisations accordées aux proches |

Les données devront notamment contenir les informations nécessaires à leur traçabilité : identifiant du dispositif, source, date de mesure et date de réception.

Les droits d'accès seront contrôlés côté backend, notamment par les règles de sécurité de Supabase (Row Level Security).

### 5.3. Gestion des données indisponibles

Une absence de transmission ne doit jamais être interprétée comme une absence d'événement.

L'application doit différencier :
- Une donnée récente.
- Une donnée ancienne.
- Une donnée temporairement indisponible.
- Un équipement déconnecté.
- Un équipement en veille ou en recharge.

Les données de démonstration utilisées pendant le développement devront être identifiées comme fictives et ne jamais être présentées comme des mesures réelles.

---

## 6. Organisation logicielle envisagée

L'organisation du code devra séparer les responsabilités de l'application, du domaine métier et de l'accès aux données.

Une organisation cible possible pour le dépôt mobile :

```text
VITALIS/
├── app/
│   ├── (auth)/
│   ├── (tabs)/
│   ├── devices/
│   ├── history/
│   └── settings/
│
├── src/
│   ├── domain/
│   │   ├── models/
│   │   ├── repositories/
│   │   └── use_cases/
│   │
│   ├── data/
│   │   ├── models/
│   │   ├── repositories/
│   │   └── services/
│   │
│   ├── application/
│   │   ├── controllers/
│   │   └── state/
│   │
│   ├── ui/
│   │   ├── components/
│   │   ├── screens/
│   │   └── theme/
│   │
│   └── core/
│       ├── config/
│       ├── utils/
│       └── constants/
│
├── assets/
├── supabase/
│   ├── migrations/
│   └── functions/
│
├── tests/
├── app.json
├── package.json
└── README.md
```

Cette arborescence est une proposition d'organisation, et non la description d'un code déjà implémenté.

### Clean Architecture

- **domain** : modèles métier, règles et contrats de repositories, sans dépendance vers l'interface ou Supabase.
- **data** : implémentations des repositories, modèles de transfert et accès aux données.
- **application** : cas d'utilisation, contrôleurs et gestion des états.
- **ui** : écrans, composants visuels et navigation.
- **core** : configuration et utilitaires partagés.

Les règles métier ne doivent pas dépendre directement de l'interface graphique ni du fournisseur de stockage.

---

## 7. Sécurité et confidentialité

VITALIS traite des données personnelles, notamment physiologiques et de localisation. La sécurité doit donc être intégrée dès la conception.

Principes retenus :

- Authentification individuelle des utilisateurs.
- Autorisation explicite pour le partage des données.
- Gestion des droits par utilisateur et par proche.
- Possibilité de révoquer les accès.
- Séparation entre contacts d'urgence et personnes autorisées.
- Protection des données par les règles RLS de Supabase.
- Aucune clé privilégiée du backend intégrée dans l'application mobile.
- Conservation des horodatages et de la provenance des données.

L'application doit également indiquer clairement les limites des mesures et ne pas présenter les informations comme un diagnostic médical.

---

## 8. État d'avancement et points à valider

Le projet comporte plusieurs éléments en conception, en intégration et en validation. Les points suivants ne doivent pas être considérés comme finalisés sans essais matériels et logiciels.

| Élément | État |
|---|---|
| Architecture générale bracelet + hub | Définie dans son principe |
| Sélection des composants principaux | Définie |
| Schémas filaires du bracelet | Documentés, validation matérielle nécessaire |
| Schémas filaires du hub | Documentés, liaison externe à valider |
| Fonctionnement jour / nuit | Défini dans son principe |
| Support magnétique | À concevoir |
| Recharge du bracelet | Technologie à définir |
| Détection de pose et de retrait | À concevoir |
| Veille profonde et réveil | À implémenter et tester |
| Synchronisation bracelet-hub | Protocole à définir |
| Communication avec le backend | À implémenter |
| Application mobile | Développement à réaliser |
| Authentification et gestion des proches | À implémenter |
| Stockage et historique des données | À implémenter |
| Détection radar et événements | Intégration et validation à réaliser |

### Points techniques prioritaires

1. Définir la solution de recharge magnétique.
2. Définir le mécanisme de détection de présence du bracelet sur le support.
3. Concevoir les états de fonctionnement et de veille du STM32.
4. Valider le transfert des données avant la mise en veille.
5. Définir la communication bracelet-hub.
6. Valider les informations réellement exploitables du radar MR60BHA2.
7. Développer l'application et le backend indépendamment du protocole matériel.
8. Réaliser les essais d'autonomie, de synchronisation et de continuité des données.

---

## 9. Tests et validation

Les tests devront couvrir séparément les équipements et leur fonctionnement global.

### Bracelet
- Vérification des capteurs et des valeurs mesurées.
- Vérification de la géolocalisation.
- Vérification de la transmission des données.
- Vérification de l'autonomie.
- Vérification de la veille profonde et du réveil.

### Hub
- Vérification de la communication entre le XIAO ESP32C6 et le MR60BHA2.
- Vérification de la liaison externe avec le STM32.
- Vérification de la détection du bracelet sur son support.
- Vérification de la recharge.
- Vérification de la transmission des événements.

### Système complet
- Synchronisation des données du bracelet.
- Passage du mode journée au mode nuit.
- Reprise du mode journée après retrait du bracelet.
- Gestion des pertes de connexion.
- Absence de doublons.
- Cohérence des horodatages.
- Affichage correct des données anciennes ou indisponibles.

### Application
- Authentification.
- Gestion des droits d'accès.
- Affichage des données et de leur provenance.
- Historique.
- Gestion des équipements.
- Gestion des sessions et révocation des accès.

---

## 10. Objectif final

L'objectif de VITALIS est de proposer un système de suivi continu et complémentaire, reposant sur une alternance entre un équipement portable et un équipement domestique.

Le bracelet accompagne la personne pendant ses déplacements et collecte les données individuelles. Lorsqu'il est replacé sur le hub, il se recharge et passe en veille profonde. Le hub assure alors le suivi de l'environnement domestique grâce à son radar.

L'application mobile centralise les informations issues des deux équipements et permet à la personne ainsi qu'à ses proches autorisés de consulter les données disponibles.

**VITALIS : un suivi qui accompagne la personne, à l'extérieur comme à domicile.**
