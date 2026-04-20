

**BRAINSTORMING**

────────────────────────────

Plateforme de Gestion Scolaire et Universitaire

**avec Agents IA Ultra-Optimisés par Service**

Niveaux couverts :

**École Primaire  |  École Secondaire  |  Université / Grande École**

**Architecture : Monolith-First, Microservice-Ready**

Flutter (Web/Desktop/Mobile)  |  Rust / Actix Web (Monolithe)  |  FastAPI (Sidecar IA)

*Document de travail — Version 2.0 — Mars 2026*

# **TABLE DES MATIERES**

**PARTIE I — ECOLE PRIMAIRE (12 services \+ agents IA)**

**PARTIE II — ECOLE SECONDAIRE (17 services \+ agents IA)**

**PARTIE III — UNIVERSITE / GRANDE ECOLE (18 services \+ agents IA)**

**PARTIE IV — ARCHITECTURE TECHNIQUE (Monolith-First)**

**PARTIE V — STRATEGIE APPS MOBILES**

**PARTIE VI — RECAPITULATIF DES AGENTS IA**

*Chaque service est détaillé avec : description, fonctionnalités exhaustives, agent IA dédié, et applications mobiles par type d’utilisateur.*

# **PARTIE I — ECOLE PRIMAIRE**

*12 services couvrant l’intégralité de la gestion d’un établissement primaire. Utilisateurs principaux : direction, enseignants, parents.*

| 1\. Direction et Administration |  |
| :---- | :---- |
| **Description** | Pilotage global de l’établissement, coordination des équipes, relations avec les autorités de tutelle et les parents. |
| **Fonctionnalités** | Tableau de bord de pilotage (KPIs : effectifs, taux de réussite, absences) Gestion des inscriptions / réinscriptions avec workflow de validation Génération automatique des documents administratifs (certificats, attestations) Gestion du calendrier scolaire et des événements Annuaire numérique du personnel et des parents Gestion des réunions (convocations, PV, suivi des décisions) Module de communication (annonces, circulaires, notifications push) Gestion des dossiers élèves (CRUD complet avec historique) |
| **Agent IA** | Agent IA « Directeur Virtuel » : génère automatiquement les rapports de pilotage, rédige les courriers administratifs, analyse les tendances (absences, performances), propose des recommandations stratégiques, automatise les inscriptions avec vérification des pièces, et gère le calendrier avec détection des conflits. |
| **Apps Mobile** | **Enseignants :** Consultation du calendrier, notifications, accès aux circulaires **Parents :** Suivi en temps réel des informations de l’école, inscription en ligne, messagerie directe avec la direction |

| 2\. Service Pédagogique |  |
| :---- | :---- |
| **Description** | Gestion des programmes, des méthodes d’enseignement et du suivi des apprentissages. |
| **Fonctionnalités** | Gestion des programmes par niveau/classe/matière Planification des séquences pédagogiques Bibliothèque de ressources pédagogiques partagées Suivi de la progression des élèves par compétence Gestion des emplois du temps (génération automatique anti-conflits) Cahier de textes numérique Gestion des devoirs et évaluations Outils de remédiation et différenciation pédagogique |
| **Agent IA** | Agent IA « Pédagogue » : génère des séquences pédagogiques adaptées au programme officiel, propose des exercices différenciés selon le niveau de chaque élève, analyse les résultats pour détecter les lacunes, génère automatiquement les emplois du temps optimaux, et crée des supports pédagogiques personnalisés. |
| **Apps Mobile** | **Enseignants :** Consultation et saisie du cahier de textes, création d’exercices, suivi de progression en classe **Parents :** Consultation du cahier de textes, des devoirs à faire, de la progression de l’enfant |

| 3\. Service des Évaluations et Notes |  |
| :---- | :---- |
| **Description** | Gestion complète du cycle d’évaluation : création, correction, publication et analyse des résultats. |
| **Fonctionnalités** | Création de barèmes et grilles d’évaluation personnalisés Saisie des notes (par compétence ou par note chiffrée) Génération automatique des bulletins scolaires Calcul automatique des moyennes (pondérées, par matière, générale) Historique complet des évaluations par élève Graphiques et statistiques de performance (classe, individuel) Export PDF des bulletins et relevés de notes Tableaux d’honneur et classements automatiques |
| **Agent IA** | Agent IA « Évaluateur » : analyse les résultats pour identifier les tendances et les élèves en difficulté, génère des appréciations personnalisées sur les bulletins, propose des plans de remédiation ciblés, détecte les anomalies de notation, et prédit les risques d’échec. |
| **Apps Mobile** | **Enseignants :** Saisie des notes sur mobile/tablette en temps réel, scan de copies **Parents :** Réception des bulletins, consultation des notes, graphiques de progression |

| 4\. Vie Scolaire, Présence et Discipline |  |
| :---- | :---- |
| **Description** | Suivi des présences, gestion de la discipline et de la sécurité des élèves. |
| **Fonctionnalités** | Appel numérique (par classe, par séance, avec géolocalisation optionnelle) Suivi des absences, retards, dispenses avec justificatifs Notification automatique aux parents en cas d’absence Gestion des sanctions et mesures disciplinaires Registre des incidents et rapports de comportement Suivi des conseils de discipline Gestion des autorisations de sortie Statistiques d’assiduité par classe/élève/période |
| **Agent IA** | Agent IA « Surveillant Virtuel » : détecte les schémas d’absentéisme récurrent, envoie des alertes prédictives, génère automatiquement les rapports d’assiduité, propose des interventions adaptées pour les élèves à risque, et automatise les notifications aux parents. |
| **Apps Mobile** | **Enseignants :** Appel en un tap, scan QR des élèves, signalement d’incidents rapide **Parents :** Notification en temps réel des absences/retards, justification en ligne, suivi disciplinaire |

| 5\. Service Financier et Comptable |  |
| :---- | :---- |
| **Description** | Gestion budgétaire, facturation et suivi des paiements. |
| **Fonctionnalités** | Gestion des frais de scolarité (facturation, échéanciers, rappels) Suivi des paiements avec multi-canaux (mobile money, carte, espèces, virement) Gestion du budget de l’établissement (recettes/dépenses) Comptabilité générale et analytique Gestion des salaires du personnel Suivi des subventions et dons Génération de reçus et factures automatiques Rapports financiers périodiques et tableaux de bord |
| **Agent IA** | Agent IA « Comptable Virtuel » : automatise la facturation et les relances, prédit les flux de trésorerie, détecte les anomalies comptables, génère les rapports financiers, optimise les budgets prévisionnels, et réconcilie automatiquement les paiements. |
| **Apps Mobile** | **Parents :** Paiement en ligne, consultation des factures, historique des paiements, reçus téléchargeables |

| 6\. Ressources Humaines |  |
| :---- | :---- |
| **Description** | Gestion du personnel enseignant et non-enseignant. |
| **Fonctionnalités** | Dossiers du personnel (profil, contrat, qualifications) Gestion des affectations et emplois du temps du personnel Suivi des congés, absences et remplacements Gestion de la paie et des charges sociales Évaluation des performances du personnel Plan de formation continue Gestion des recrutements Pointage et suivi du temps de travail |
| **Agent IA** | Agent IA « RH Manager » : automatise la planification des remplacements, analyse les performances du personnel, génère les fiches de paie, détecte les risques de burnout, propose des plans de formation personnalisés, et optimise les affectations. |
| **Apps Mobile** | **Enseignants/Personnel :** Pointage mobile, demande de congés, consultation des fiches de paie, planning |

| 7\. Cantine et Restauration |  |
| :---- | :---- |
| **Description** | Organisation des repas et suivi nutritionnel. |
| **Fonctionnalités** | Gestion des menus hebdomadaires Inscription/désinscription à la cantine Suivi des allergies et régimes alimentaires Facturation des repas Gestion des stocks alimentaires Suivi de l’hygiène et conformité HACCP Statistiques de fréquentation Commande automatique des approvisionnements |
| **Agent IA** | Agent IA « Chef Virtuel » : génère des menus équilibrés respectant les allergies, optimise les commandes et réduit le gaspillage, prédit la fréquentation, gère automatiquement les stocks et les alertes de réapprovisionnement. |
| **Apps Mobile** | **Parents :** Consultation des menus, inscription/désinscription, signalement d’allergies, paiement |

| 8\. Santé Scolaire et Infirmerie |  |
| :---- | :---- |
| **Description** | Suivi médical, premiers soins et prévention santé. |
| **Fonctionnalités** | Dossier médical par élève (vaccinations, allergies, traitements) Registre des visites à l’infirmerie Gestion des urgences et protocoles d’intervention Suivi des campagnes de vaccination Gestion des PAI (Projets d’Accueil Individualisés) Alertes médicales pour les enseignants Statistiques de santé (épidémies, tendances) Liaison avec les professionnels de santé externes |
| **Agent IA** | Agent IA « Infirmier Virtuel » : génère des alertes épidémiologiques, rappelle les vaccinations, détecte les patterns de visites fréquentes (indicateurs de maltraitance ou stress), produit les rapports sanitaires, et guide les premiers soins. |
| **Apps Mobile** | **Enseignants :** Consultation des alertes médicales par élève, signalement d’urgence **Parents :** Carnet de santé numérique, rappels de vaccinations, notification d’incidents |

| 9\. Entretien, Maintenance et Sécurité |  |
| :---- | :---- |
| **Description** | Gestion des bâtiments, équipements et sécurité de l’établissement. |
| **Fonctionnalités** | Inventaire des équipements et locaux Gestion des demandes d’intervention (tickets) Planning de maintenance préventive Suivi des consommables et fournitures Gestion des accès et vidéosurveillance Plans d’évacuation et exercices de sécurité Suivi des normes de sécurité et conformité Gestion des espaces verts et propreté |
| **Agent IA** | Agent IA « Facility Manager » : planifie automatiquement les maintenances préventives, priorise les tickets d’intervention, prédit les besoins en fournitures, surveille la conformité réglementaire, et optimise les coûts d’entretien. |
| **Apps Mobile** | **Personnel :** Signalement de problèmes (photo \+ localisation), suivi des tickets d’intervention |

| 10\. Transport Scolaire |  |
| :---- | :---- |
| **Description** | Organisation et suivi du transport des élèves. |
| **Fonctionnalités** | Gestion des itinéraires et arrêts Inscription au transport scolaire Suivi GPS en temps réel des bus Gestion des chauffeurs et véhicules Notifications d’arrivée/départ aux parents Facturation du transport Gestion des retards et incidents Optimisation des trajets |
| **Agent IA** | Agent IA « Logisticien Virtuel » : optimise les itinéraires en temps réel, prédit les retards, gère dynamiquement les arrêts selon les inscriptions, envoie automatiquement les notifications, et planifie la maintenance des véhicules. |
| **Apps Mobile** | **Parents :** Suivi GPS du bus en temps réel, notification d’arrivée, signalement d’absence du bus **Chauffeurs :** Navigation, liste des élèves, confirmation des montées/descentes |

| 11\. Communication et Relations Parents |  |
| :---- | :---- |
| **Description** | Canal de communication centralisé entre l’école et les familles. |
| **Fonctionnalités** | Messagerie interne (direction, parents, enseignants) Notifications push et SMS Gestion des circulaires et annonces Agenda partagé des événements Sondages et enquêtes de satisfaction Portail parent avec accès centralisé Gestion des rendez-vous parent-enseignant Groupes de diffusion par classe/niveau |
| **Agent IA** | Agent IA « Community Manager » : rédige et traduit automatiquement les communications, programme l’envoi aux moments optimaux, analyse le sentiment des retours parents, génère des résumés des échanges, et chatbot d’assistance 24/7 pour les parents. |
| **Apps Mobile** | **Enseignants :** Messagerie, envoi de circulaires, prise de RDV **Parents :** Messagerie, calendrier, notifications, chatbot d’assistance |

| 12\. Service Social et Psychologique |  |
| :---- | :---- |
| **Description** | Accompagnement des élèves en difficulté et bien-être scolaire. |
| **Fonctionnalités** | Dossiers de suivi psychosocial (confidentiel) Signalement et suivi des cas de harcèlement Gestion des rendez-vous avec le psychologue/assistant social Programmes de bien-être et prévention Liaison avec les services sociaux externes Suivi des élèves en situation de handicap Questionnaires de bien-être anonymisés Alertes automatiques sur les profils à risque |
| **Agent IA** | Agent IA « Bien-Être » : détecte les signaux faibles de mal-être via l’analyse croisée (absences \+ notes \+ comportement), génère des alertes précoces, propose des ressources adaptées, produit des rapports anonymisés de climat scolaire, et facilite la coordination avec les partenaires extérieurs. |
| **Apps Mobile** | **Enseignants :** Signalement confidentiel de situations préoccupantes **Parents :** Prise de RDV, accès à des ressources de soutien parental |

# **PARTIE II — ECOLE SECONDAIRE**

*17 services : les 12 du primaire enrichis \+ 5 services spécifiques au secondaire. Nouvel utilisateur : l’élève (app facultative).*

| 1\. Direction et Administration |  |
| :---- | :---- |
| **Description** | Pilotage global de l’établissement, coordination des équipes, relations avec les autorités de tutelle et les parents. |
| **Fonctionnalités** | Tableau de bord de pilotage (KPIs : effectifs, taux de réussite, absences) Gestion des inscriptions / réinscriptions avec workflow de validation Génération automatique des documents administratifs (certificats, attestations) Gestion du calendrier scolaire et des événements Annuaire numérique du personnel et des parents Gestion des réunions (convocations, PV, suivi des décisions) Module de communication (annonces, circulaires, notifications push) Gestion des dossiers élèves (CRUD complet avec historique) |
| **Agent IA** | Agent IA « Directeur Virtuel » : génère automatiquement les rapports de pilotage, rédige les courriers administratifs, analyse les tendances (absences, performances), propose des recommandations stratégiques, automatise les inscriptions avec vérification des pièces, et gère le calendrier avec détection des conflits. |
| **Apps Mobile** | **Enseignants :** Consultation du calendrier, notifications, accès aux circulaires **Parents :** Suivi en temps réel des informations de l’école, inscription en ligne, messagerie directe avec la direction |

| 2\. Service Pédagogique |  |
| :---- | :---- |
| **Description** | Gestion des programmes, des méthodes d’enseignement et du suivi des apprentissages. |
| **Fonctionnalités** | Gestion des programmes par niveau/classe/matière Planification des séquences pédagogiques Bibliothèque de ressources pédagogiques partagées Suivi de la progression des élèves par compétence Gestion des emplois du temps (génération automatique anti-conflits) Cahier de textes numérique Gestion des devoirs et évaluations Outils de remédiation et différenciation pédagogique |
| **Agent IA** | Agent IA « Pédagogue » : génère des séquences pédagogiques adaptées au programme officiel, propose des exercices différenciés selon le niveau de chaque élève, analyse les résultats pour détecter les lacunes, génère automatiquement les emplois du temps optimaux, et crée des supports pédagogiques personnalisés. |
| **Apps Mobile** | **Enseignants :** Consultation et saisie du cahier de textes, création d’exercices, suivi de progression en classe **Parents :** Consultation du cahier de textes, des devoirs à faire, de la progression de l’enfant |

| 3\. Service des Évaluations et Notes |  |
| :---- | :---- |
| **Description** | Gestion complète du cycle d’évaluation : création, correction, publication et analyse des résultats. |
| **Fonctionnalités** | Création de barèmes et grilles d’évaluation personnalisés Saisie des notes (par compétence ou par note chiffrée) Génération automatique des bulletins scolaires Calcul automatique des moyennes (pondérées, par matière, générale) Historique complet des évaluations par élève Graphiques et statistiques de performance (classe, individuel) Export PDF des bulletins et relevés de notes Tableaux d’honneur et classements automatiques |
| **Agent IA** | Agent IA « Évaluateur » : analyse les résultats pour identifier les tendances et les élèves en difficulté, génère des appréciations personnalisées sur les bulletins, propose des plans de remédiation ciblés, détecte les anomalies de notation, et prédit les risques d’échec. |
| **Apps Mobile** | **Enseignants :** Saisie des notes sur mobile/tablette en temps réel, scan de copies **Parents :** Réception des bulletins, consultation des notes, graphiques de progression |

| 4\. Vie Scolaire, Présence et Discipline |  |
| :---- | :---- |
| **Description** | Suivi des présences, gestion de la discipline et de la sécurité des élèves. |
| **Fonctionnalités** | Appel numérique (par classe, par séance, avec géolocalisation optionnelle) Suivi des absences, retards, dispenses avec justificatifs Notification automatique aux parents en cas d’absence Gestion des sanctions et mesures disciplinaires Registre des incidents et rapports de comportement Suivi des conseils de discipline Gestion des autorisations de sortie Statistiques d’assiduité par classe/élève/période |
| **Agent IA** | Agent IA « Surveillant Virtuel » : détecte les schémas d’absentéisme récurrent, envoie des alertes prédictives, génère automatiquement les rapports d’assiduité, propose des interventions adaptées pour les élèves à risque, et automatise les notifications aux parents. |
| **Apps Mobile** | **Enseignants :** Appel en un tap, scan QR des élèves, signalement d’incidents rapide **Parents :** Notification en temps réel des absences/retards, justification en ligne, suivi disciplinaire |

| 5\. Service Financier et Comptable |  |
| :---- | :---- |
| **Description** | Gestion budgétaire, facturation et suivi des paiements. |
| **Fonctionnalités** | Gestion des frais de scolarité (facturation, échéanciers, rappels) Suivi des paiements avec multi-canaux (mobile money, carte, espèces, virement) Gestion du budget de l’établissement (recettes/dépenses) Comptabilité générale et analytique Gestion des salaires du personnel Suivi des subventions et dons Génération de reçus et factures automatiques Rapports financiers périodiques et tableaux de bord |
| **Agent IA** | Agent IA « Comptable Virtuel » : automatise la facturation et les relances, prédit les flux de trésorerie, détecte les anomalies comptables, génère les rapports financiers, optimise les budgets prévisionnels, et réconcilie automatiquement les paiements. |
| **Apps Mobile** | **Parents :** Paiement en ligne, consultation des factures, historique des paiements, reçus téléchargeables |

| 6\. Ressources Humaines |  |
| :---- | :---- |
| **Description** | Gestion du personnel enseignant et non-enseignant. |
| **Fonctionnalités** | Dossiers du personnel (profil, contrat, qualifications) Gestion des affectations et emplois du temps du personnel Suivi des congés, absences et remplacements Gestion de la paie et des charges sociales Évaluation des performances du personnel Plan de formation continue Gestion des recrutements Pointage et suivi du temps de travail |
| **Agent IA** | Agent IA « RH Manager » : automatise la planification des remplacements, analyse les performances du personnel, génère les fiches de paie, détecte les risques de burnout, propose des plans de formation personnalisés, et optimise les affectations. |
| **Apps Mobile** | **Enseignants/Personnel :** Pointage mobile, demande de congés, consultation des fiches de paie, planning |

| 7\. Cantine et Restauration |  |
| :---- | :---- |
| **Description** | Organisation des repas et suivi nutritionnel. |
| **Fonctionnalités** | Gestion des menus hebdomadaires Inscription/désinscription à la cantine Suivi des allergies et régimes alimentaires Facturation des repas Gestion des stocks alimentaires Suivi de l’hygiène et conformité HACCP Statistiques de fréquentation Commande automatique des approvisionnements |
| **Agent IA** | Agent IA « Chef Virtuel » : génère des menus équilibrés respectant les allergies, optimise les commandes et réduit le gaspillage, prédit la fréquentation, gère automatiquement les stocks et les alertes de réapprovisionnement. |
| **Apps Mobile** | **Parents :** Consultation des menus, inscription/désinscription, signalement d’allergies, paiement |

| 8\. Santé Scolaire et Infirmerie |  |
| :---- | :---- |
| **Description** | Suivi médical, premiers soins et prévention santé. |
| **Fonctionnalités** | Dossier médical par élève (vaccinations, allergies, traitements) Registre des visites à l’infirmerie Gestion des urgences et protocoles d’intervention Suivi des campagnes de vaccination Gestion des PAI (Projets d’Accueil Individualisés) Alertes médicales pour les enseignants Statistiques de santé (épidémies, tendances) Liaison avec les professionnels de santé externes |
| **Agent IA** | Agent IA « Infirmier Virtuel » : génère des alertes épidémiologiques, rappelle les vaccinations, détecte les patterns de visites fréquentes (indicateurs de maltraitance ou stress), produit les rapports sanitaires, et guide les premiers soins. |
| **Apps Mobile** | **Enseignants :** Consultation des alertes médicales par élève, signalement d’urgence **Parents :** Carnet de santé numérique, rappels de vaccinations, notification d’incidents |

| 9\. Entretien, Maintenance et Sécurité |  |
| :---- | :---- |
| **Description** | Gestion des bâtiments, équipements et sécurité de l’établissement. |
| **Fonctionnalités** | Inventaire des équipements et locaux Gestion des demandes d’intervention (tickets) Planning de maintenance préventive Suivi des consommables et fournitures Gestion des accès et vidéosurveillance Plans d’évacuation et exercices de sécurité Suivi des normes de sécurité et conformité Gestion des espaces verts et propreté |
| **Agent IA** | Agent IA « Facility Manager » : planifie automatiquement les maintenances préventives, priorise les tickets d’intervention, prédit les besoins en fournitures, surveille la conformité réglementaire, et optimise les coûts d’entretien. |
| **Apps Mobile** | **Personnel :** Signalement de problèmes (photo \+ localisation), suivi des tickets d’intervention |

| 10\. Transport Scolaire |  |
| :---- | :---- |
| **Description** | Organisation et suivi du transport des élèves. |
| **Fonctionnalités** | Gestion des itinéraires et arrêts Inscription au transport scolaire Suivi GPS en temps réel des bus Gestion des chauffeurs et véhicules Notifications d’arrivée/départ aux parents Facturation du transport Gestion des retards et incidents Optimisation des trajets |
| **Agent IA** | Agent IA « Logisticien Virtuel » : optimise les itinéraires en temps réel, prédit les retards, gère dynamiquement les arrêts selon les inscriptions, envoie automatiquement les notifications, et planifie la maintenance des véhicules. |
| **Apps Mobile** | **Parents :** Suivi GPS du bus en temps réel, notification d’arrivée, signalement d’absence du bus **Chauffeurs :** Navigation, liste des élèves, confirmation des montées/descentes |

| 11\. Communication et Relations Parents |  |
| :---- | :---- |
| **Description** | Canal de communication centralisé entre l’école et les familles. |
| **Fonctionnalités** | Messagerie interne (direction, parents, enseignants) Notifications push et SMS Gestion des circulaires et annonces Agenda partagé des événements Sondages et enquêtes de satisfaction Portail parent avec accès centralisé Gestion des rendez-vous parent-enseignant Groupes de diffusion par classe/niveau |
| **Agent IA** | Agent IA « Community Manager » : rédige et traduit automatiquement les communications, programme l’envoi aux moments optimaux, analyse le sentiment des retours parents, génère des résumés des échanges, et chatbot d’assistance 24/7 pour les parents. |
| **Apps Mobile** | **Enseignants :** Messagerie, envoi de circulaires, prise de RDV **Parents :** Messagerie, calendrier, notifications, chatbot d’assistance |

| 12\. Service Social et Psychologique |  |
| :---- | :---- |
| **Description** | Accompagnement des élèves en difficulté et bien-être scolaire. |
| **Fonctionnalités** | Dossiers de suivi psychosocial (confidentiel) Signalement et suivi des cas de harcèlement Gestion des rendez-vous avec le psychologue/assistant social Programmes de bien-être et prévention Liaison avec les services sociaux externes Suivi des élèves en situation de handicap Questionnaires de bien-être anonymisés Alertes automatiques sur les profils à risque |
| **Agent IA** | Agent IA « Bien-Être » : détecte les signaux faibles de mal-être via l’analyse croisée (absences \+ notes \+ comportement), génère des alertes précoces, propose des ressources adaptées, produit des rapports anonymisés de climat scolaire, et facilite la coordination avec les partenaires extérieurs. |
| **Apps Mobile** | **Enseignants :** Signalement confidentiel de situations préoccupantes **Parents :** Prise de RDV, accès à des ressources de soutien parental |

| 13\. Service des Examens Officiels |  |
| :---- | :---- |
| **Description** | Organisation spécifique des examens nationaux (BEPC, Baccalauréat) et examens blancs. |
| **Fonctionnalités** | Gestion des inscriptions aux examens officiels Organisation des examens blancs et sessions de révision Gestion des salles d’examen et des surveillants Création et sécurisation des sujets Gestion des copies et corrections Proclamation des résultats Statistiques de réussite par filière/classe Gestion des réclamations et recours |
| **Agent IA** | Agent IA « Examinateur » : planifie automatiquement les salles et surveillants sans conflits, génère des sujets types par matière, analyse les statistiques d’examens pour orienter la préparation, détecte les anomalies dans les résultats, et automatise la gestion logistique des sessions. |
| **Apps Mobile** | **Enseignants :** Planning de surveillance, accès aux sujets, saisie des corrections **Élèves :** Consultation des résultats, accès aux annales, planning des examens **Parents :** Suivi des résultats, calendrier des examens |

| 14\. Orientation Scolaire et Professionnelle |  |
| :---- | :---- |
| **Description** | Accompagnement dans le choix des filières, séries et orientation post-secondaire. |
| **Fonctionnalités** | Tests d’aptitude et d’intérêt professionnel Gestion des fiches d’orientation Catalogue des filières et débouchés Organisation de forums métiers et portes ouvertes Suivi des voeux d’orientation Entretiens individuels d’orientation Partenariats avec les universités et centres de formation Statistiques d’insertion post-secondaire |
| **Agent IA** | Agent IA « Conseiller d’Orientation » : analyse le profil académique et les intérêts de chaque élève pour recommander des filières, simule des parcours possibles, met en relation avec des anciens élèves, génère des rapports d’orientation personnalisés, et veille sur les opportunités de bourses. |
| **Apps Mobile** | **Élèves :** Tests d’orientation, exploration des métiers, chat avec le conseiller IA **Parents :** Consultation des recommandations, guide des filières |

| 15\. Portail Élève et Vie Associative |  |
| :---- | :---- |
| **Description** | Espace numérique dédié aux élèves pour la gestion de leur vie scolaire et extrascolaire. |
| **Fonctionnalités** | Espace personnel avec emploi du temps, notes, absences Gestion des clubs et activités extrascolaires Forum/espace d’échange entre élèves (modéré) Candidature au conseil des élèves Inscription aux compétitions sportives et culturelles Agenda personnel synchronisé Bibliothèque de ressources en ligne Gestion des projets de groupe |
| **Agent IA** | Agent IA « Assistant Élève » : organise l’agenda en fonction des priorités, rappelle les devoirs et échéances, suggère des clubs selon les centres d’intérêt, aide à la révision avec des quiz générés automatiquement, et répond aux questions scolaires. |
| **Apps Mobile** | **Élèves :** App complète : EDT, notes, devoirs, forums, clubs, assistant IA de révision |

| 16\. Internat et Hébergement |  |
| :---- | :---- |
| **Description** | Gestion de la vie en internat pour les élèves résidants. |
| **Fonctionnalités** | Gestion des chambres et affectations Suivi des présences en internat (appel du soir/matin) Règlement intérieur numérique Gestion des autorisations de sortie week-end Surveillance nocturne et gestion des incidents Facturation de l’hébergement Inventaire du mobilier et équipements Communication avec les parents d’internes |
| **Agent IA** | Agent IA « Gestionnaire d’Internat » : optimise les affectations de chambres, gère automatiquement les autorisations de sortie, détecte les problèmes récurrents, génère les rapports de vie en internat, et facilite la communication avec les familles. |
| **Apps Mobile** | **Élèves :** Demande d’autorisation de sortie, signalement de problèmes **Parents :** Validation des sorties, suivi de la vie en internat |

| 17\. CDI et Bibliothèque Numérique |  |
| :---- | :---- |
| **Description** | Centre de documentation et d’information avec ressources physiques et numériques. |
| **Fonctionnalités** | Catalogue en ligne des ouvrages Système de prêt/retour avec codes-barres/QR Accès aux ressources numériques (e-books, vidéos éducatives) Réservation de créneaux au CDI Suivi des retards de retour avec relances automatiques Suggestions de lecture personnalisées Organisation d’animations culturelles Statistiques d’utilisation et rapports |
| **Agent IA** | Agent IA « Documentaliste » : recommande des lectures en fonction du profil scolaire, gère automatiquement les relances, indexe et classe les nouvelles acquisitions, crée des dossiers thématiques, et analyse les tendances de lecture. |
| **Apps Mobile** | **Élèves :** Recherche documentaire, réservation, liste de lecture, scanner ISBN **Enseignants :** Réservation de séances au CDI, recommandation de ressources |

**Note :** Les 12 premiers services sont identiques au primaire mais avec des fonctionnalités enrichies pour le contexte secondaire (gestion des filières, plus de matières, internat, examens officiels, etc.).

# **PARTIE III — UNIVERSITE / GRANDE ECOLE (Publique et Privée)**

*18 services spécifiques au supérieur. Utilisateurs : direction, enseignants-chercheurs, étudiants, doctorants, alumni, candidats, partenaires.*

| 1\. Gouvernance et Direction Générale |  |
| :---- | :---- |
| **Description** | Pilotage stratégique de l’établissement, gestion des instances et des politiques académiques. |
| **Fonctionnalités** | Tableau de bord stratégique multi-indicateurs (KPI académiques, financiers, recherche) Gestion des instances (CA, conseil académique, conseil scientifique, CEVU) Workflow de délibération et de vote en ligne Gestion des accréditations (HCERES, AACSB, EQUIS, AMBA) Planification stratégique pluriannuelle Reporting automatique aux autorités de tutelle Gestion des conventions et partenariats institutionnels Audit interne et contrôle de gestion |
| **Agent IA** | Agent IA « Stratège » : génère des analyses stratégiques multicritères, prépare automatiquement les dossiers d’accréditation, produit les PV de conseil, simule l’impact des décisions budgétaires, et benchmark avec les établissements concurrents. |
| **Apps Mobile** | **Direction :** Dashboard stratégique mobile, notifications critiques, validation de workflows |

| 2\. Administration et Secrétariat Général |  |
| :---- | :---- |
| **Description** | Coordination administrative centrale, gestion documentaire et conformité réglementaire. |
| **Fonctionnalités** | GED (Gestion Électronique des Documents) centralisée Gestion des courriers entrants/sortants avec workflow Service juridique intégré (contrats, contentieux, propriété intellectuelle) Marchés publics et achats (appels d’offres, suivi des fournisseurs) Gestion du protocole et des événements institutionnels Archives numériques avec OCR et recherche avancée Conformité RGPD et protection des données Gestion des délégations de signature |
| **Agent IA** | Agent IA « Secrétaire Général » : classe et route automatiquement les courriers, rédige les contrats et conventions types, vérifie la conformité légale, gère les délais réglementaires, et produit les rapports d’activité administratifs. |
| **Apps Mobile** | **Personnel administratif :** Gestion documentaire mobile, validation de workflows, suivi des courriers |

| 3\. Scolarité et Admissions |  |
| :---- | :---- |
| **Description** | Gestion complète du parcours étudiant de l’admission à la diplomation. |
| **Fonctionnalités** | Plateforme d’admission en ligne (candidature, pièces, suivi) Gestion des concours d’entrée (grandes écoles) Inscriptions administratives et pédagogiques Gestion des parcours, filières, options et spécialisations Transferts, équivalences et VAE Gestion multi-campus et multi-filière Délivrance des diplômes et suppléments au diplôme Portail étudiant self-service (attestations, certificats, relevés) |
| **Agent IA** | Agent IA « Registraire » : pré-évalue les dossiers de candidature, vérifie automatiquement les pièces, génère les lettres d’admission, calcule les équivalences, chatbot d’admission pour les candidats, et détecte les dossiers incomplets. |
| **Apps Mobile** | **Étudiants :** Candidature en ligne, suivi du dossier, inscription, téléchargement de documents **Candidats :** Suivi de candidature, chatbot d’orientation, upload de pièces |

| 4\. Service Pédagogique et Académique |  |
| :---- | :---- |
| **Description** | Coordination de l’enseignement, des programmes et de l’innovation pédagogique. |
| **Fonctionnalités** | Gestion des maquettes de formation (ECTS/crédits) Emplois du temps avec gestion de contraintes complexes (multi-sites, mutualisations) Plateforme LMS intégrée (cours en ligne, hybrides, MOOC) Gestion des départements et UFR Suivi des heures d’enseignement (services statutaires, heures complémentaires) Innovation pédagogique (classes inversées, serious games, simulations) Gestion des intervenants extérieurs et vacataires Evaluation des enseignements par les étudiants |
| **Agent IA** | Agent IA « Directeur Académique » : génère des emplois du temps optimaux multi-contraintes, recommande des innovations pédagogiques, analyse les évaluations des enseignements, produit les maquettes conformes aux standards, et optimise la répartition des charges d’enseignement. |
| **Apps Mobile** | **Enseignants :** Saisie de cours, dépôt de ressources, suivi des heures, évaluations **Étudiants :** Accès aux cours, emploi du temps, évaluation des enseignements |

| 5\. Examens et Délibérations |  |
| :---- | :---- |
| **Description** | Organisation des sessions d’examens, jurys et diplomation. |
| **Fonctionnalités** | Planification des sessions d’examens (salles, surveillants, copies) Gestion des modalités de contrôle (CC, CT, mixte) Saisie et calcul des notes (ECTS, compensations, capitalisations) Gestion des jurys et procès-verbaux de délibération Gestion des rattrapages et sessions spéciales Aménagements d’examens (handicap, sportifs de haut niveau) Détection de plagiat intégrée Relevés de notes et attestations de réussite automatiques |
| **Agent IA** | Agent IA « Examinateur Universitaire » : planifie les sessions sans conflits (étudiants multi-filières), calcule automatiquement les compensations et capitalisations, prépare les PV de jury, détecte le plagiat avec IA, et gère les recours. |
| **Apps Mobile** | **Enseignants :** Saisie de notes, dépôt de sujets, surveillance d’examens **Étudiants :** Consultation des résultats, planning des examens, inscription aux rattrapages |

| 6\. Recherche et Valorisation |  |
| :---- | :---- |
| **Description** | Pilotage de la recherche, gestion des laboratoires et valorisation de la production scientifique. |
| **Fonctionnalités** | Gestion des laboratoires et équipes de recherche Suivi des projets de recherche (ANR, ERC, H2020, contrats privés) Référentiel HAL des publications Gestion des brevets et licences Suivi budgétaire des projets de recherche Gestion des équipements scientifiques partagés Indicateurs bibliométriques (h-index, citations, facteur d’impact) Transfert technologique et création de spin-offs |
| **Agent IA** | Agent IA « Research Manager » : veille scientifique automatisée, identification d’appels à projets pertinents, aide à la rédaction de propositions, analyse bibliométrique, détection d’opportunités de collaboration, et suivi automatique des publications. |
| **Apps Mobile** | **Chercheurs :** Soumission de projets, suivi des publications, dashboard recherche **Doctorants :** Suivi de thèse, dépôt d’articles, gestion des écoles doctorales |

| 7\. Relations Internationales |  |
| :---- | :---- |
| **Description** | Stratégie d’internationalisation, mobilité et partenariats à l’étranger. |
| **Fonctionnalités** | Gestion des accords de partenariat internationaux Programme de mobilité sortante (Erasmus, conventions bilatérales) Accueil des étudiants internationaux (visa, logement, intégration) Gestion des doubles diplômes et co-diplomations Cours de langues et FLE (Français Langue Étrangère) Suivi des stages internationaux Cartographie mondiale des partenariats Gestion des Summer Schools et programmes courts |
| **Agent IA** | Agent IA « International Advisor » : matche automatiquement les profils étudiants avec les universités partenaires, gère les démarches administratives de mobilité, traduit les documents, chatbot multilingue pour les étudiants internationaux, et analyse les flux de mobilité. |
| **Apps Mobile** | **Étudiants :** Candidature mobilité, guide d’accueil interactif, chat multilingue **Étudiants internationaux :** Onboarding numérique, aide visa/logement, communauté |

| 8\. Insertion Professionnelle et Career Center |  |
| :---- | :---- |
| **Description** | Accompagnement des étudiants vers l’emploi et gestion du réseau alumni. |
| **Fonctionnalités** | Plateforme de stages et emplois (offres, candidatures, conventions) Ateliers CV, lettre de motivation, simulation d’entretien Organisation de forums entreprises et job dating Réseau alumni (annuaire, événements, mentorat) Enquêtes d’insertion professionnelle Partenariats entreprises et taxe d’apprentissage Gestion de l’alternance et de l’apprentissage Statistiques d’emploi et de salaire par filière |
| **Agent IA** | Agent IA « Career Coach » : matche profils étudiants avec offres, optimise les CV avec IA, simule des entretiens d’embauche, analyse le marché de l’emploi par secteur, génère des recommandations de carrière personnalisées, et active le réseau alumni. |
| **Apps Mobile** | **Étudiants :** Recherche de stages/emplois, création de CV assistée, simulation entretien **Alumni :** Annuaire, offres de mentorat, événements, don |

| 9\. Service Financier et Comptable |  |
| :---- | :---- |
| **Description** | Gestion budgétaire et comptable avancée d’un établissement d’enseignement supérieur. |
| **Fonctionnalités** | Budget global et budgets par composante/laboratoire Comptabilité publique (public) ou privée selon le statut Gestion des frais d’inscription différenciés Suivi de la taxe d’apprentissage et du mécénat Contrôle de gestion et comptabilité analytique Facturation des prestations (formation continue, locations) Gestion de la trésorerie et des placements Fundraising et gestion de la fondation (privé) |
| **Agent IA** | Agent IA « CFO Virtuel » : modélisation financière prédictive, optimisation budgétaire multi-composantes, détection d’anomalies, automatisation des clôtures comptables, projection de trésorerie, et génération de rapports pour les instances. |
| **Apps Mobile** | **Étudiants :** Paiement en ligne, échéancier, demande de bourse **Direction :** Dashboard financier temps réel, alertes budgétaires |

| 10\. Ressources Humaines |  |
| :---- | :---- |
| **Description** | Gestion du personnel académique, administratif et technique d’un établissement complexe. |
| **Fonctionnalités** | Recrutement multi-catégories (MCF, PU, BIATSS, vacataires, contractuels) Gestion des carrières et avancements (CNU, commissions) Gestion de la masse salariale et des heures complémentaires Congés pour recherche (CRCT, délégation CNRS) Plan de formation du personnel Dialogue social et CSE Gestion des enseignants-chercheurs (service, décharges, primes) QVT (Qualité de Vie au Travail) et prévention des RPS |
| **Agent IA** | Agent IA « DRH Universitaire » : automatise les campagnes de recrutement, simule l’impact des promotions sur la masse salariale, planifie les remplacements, analyse le climat social, génère les tableaux de bord RH, et propose des plans de formation. |
| **Apps Mobile** | **Personnel :** Congés, fiches de paie, pointage, demandes administratives **Enseignants :** Suivi du service, heures complémentaires, évaluations |

| 11\. Vie Étudiante et Services Sociaux |  |
| :---- | :---- |
| **Description** | Accompagnement global des étudiants dans leur vie quotidienne et associative. |
| **Fonctionnalités** | Gestion des associations étudiantes (création, financement, suivi) Attribution des bourses et aides sociales Service logement (résidences universitaires, annonces) Restauration universitaire (menus, inscriptions, paiement) Service de santé universitaire (SSU) Soutien psychologique et cellule d’écoute Accompagnement handicap et accessibilité Activités sportives (SUAPS) et culturelles Élections étudiantes et représentation |
| **Agent IA** | Agent IA « Campus Life » : recommande des logements, gère les demandes de bourses, détecte les étudiants en difficulté, organise les événements campus, chatbot d’aide au quotidien (administratif, social, médical), et facilite la vie associative. |
| **Apps Mobile** | **Étudiants :** App campus complète : logement, bourses, santé, associations, sport, restaurants, chatbot |

| 12\. Communication, Marketing et Alumni |  |
| :---- | :---- |
| **Description** | Stratégie de communication, recrutement étudiant et animation de la communauté. |
| **Fonctionnalités** | Site web institutionnel et portails thématiques Stratégie réseaux sociaux multiplateforme Campagnes de recrutement étudiant (SEO, SEA, salons) Relations presse et médias Branding et identité visuelle Gestion des événements (portes ouvertes, cérémonies de remise de diplômes) Plateforme alumni complète (annuaire, mentorat, dons, événements) Production de contenus (vidéos, podcasts, articles) |
| **Agent IA** | Agent IA « Brand Manager » : génère du contenu pour les réseaux sociaux, analyse la réputation en ligne, personnalise les campagnes de recrutement, segmente la base alumni, automatise les newsletters, et mesure le ROI des campagnes marketing. |
| **Apps Mobile** | **Alumni :** Réseau social privé, événements, mentorat, don en ligne **Candidats :** Visite virtuelle, chatbot d’admission, contenus immersifs |

| 13\. Systèmes d’Information et Numérique |  |
| :---- | :---- |
| **Description** | Infrastructure IT, cybersécurité et transformation numérique. |
| **Fonctionnalités** | Infrastructure réseau et serveurs (cloud / on-premise) ENT (Environnement Numérique de Travail) Cybersécurité et SOC (Security Operations Center) Gestion des identités et accès (SSO, LDAP) Support technique (helpdesk, ticketing) Intégration des SI (ERP, LMS, CRM, BI) Data warehouse et Business Intelligence Conformité numérique (RGPD, archivage légal) |
| **Agent IA** | Agent IA « DSI » : monitoring prédictif de l’infrastructure, détection de menaces cyber, automatisation du helpdesk (chatbot IT), optimisation des ressources cloud, et génération de dashboards BI automatisés. |
| **Apps Mobile** | **Tous utilisateurs :** Helpdesk mobile, signalement de problèmes, accès VPN, chatbot IT |

| 14\. Patrimoine, Logistique et Sécurité |  |
| :---- | :---- |
| **Description** | Gestion des campus, des bâtiments et de la sécurité des personnes et des biens. |
| **Fonctionnalités** | Gestion du patrimoine immobilier multi-campus Planification des travaux et rénovations Réservation de salles et amphis Gestion énergétique et développement durable (RSE) Sécurité incendie, contrôle d’accès, vidéoprotection Gestion du parc automobile et logistique Entretien et propreté des campus Plan de continuité d’activité (PCA) |
| **Agent IA** | Agent IA « Campus Manager » : optimise la gestion énergétique (smart building), planifie les maintenances prédictives, gère dynamiquement les réservations de salles, surveille la sécurité via l’analyse vidéo, et simule l’impact des travaux. |
| **Apps Mobile** | **Tous utilisateurs :** Réservation de salles, signalement, itinéraire campus, alertes sécurité |

| 15\. Bibliothèque Universitaire |  |
| :---- | :---- |
| **Description** | Système documentaire avancé avec ressources physiques et électroniques. |
| **Fonctionnalités** | SIGB (Système Intégré de Gestion de Bibliothèque) Accès aux bases de données scientifiques (Scopus, Web of Science, JSTOR) Gestion des abonnements numériques Prêt inter-bibliothèques (PIB) Réservation de postes de travail et salles de groupe Dépôt et archivage des thèses Formation à la recherche documentaire Archives ouvertes et Open Access |
| **Agent IA** | Agent IA « Bibliothécaire Virtuel » : recherche documentaire avancée en langage naturel, recommandation de sources pour les mémoires/thèses, veille thématique automatisée, aide à la citation et à la bibliographie, et analyse des usages. |
| **Apps Mobile** | **Étudiants/Chercheurs :** Recherche documentaire, réservation, scanner ISBN, aide bibliographique IA |

| 16\. Qualité, Accréditation et Audit |  |
| :---- | :---- |
| **Description** | Démarche qualité continue et conformité aux standards nationaux et internationaux. |
| **Fonctionnalités** | Pilotage des démarches d’accréditation Cartographie des processus Enquêtes de satisfaction (étudiants, personnel, employeurs) Tableau de bord qualité avec indicateurs ISO Gestion des non-conformités et actions correctives Audit interne et revue de direction Benchmarking et classements internationaux Amélioration continue (PDCA) |
| **Agent IA** | Agent IA « Quality Assurance » : collecte et analyse automatiquement les données qualité, prépare les dossiers d’accréditation, identifie les non-conformités, génère les rapports d’auto-évaluation, et suit les plans d’action correctifs. |
| **Apps Mobile** | **Direction qualité :** Dashboard qualité, suivi des audits, alertes non-conformité |

| 17\. Incubateur, Entrepreneuriat et Innovation |  |
| :---- | :---- |
| **Description** | Accompagnement des projets entrepreneuriaux et de l’innovation. |
| **Fonctionnalités** | Gestion de l’incubateur / accélérateur Programme d’entrepreneuriat étudiant Fab Lab et espaces de coworking Concours et challenges d’innovation Accompagnement des startups (mentorat, financement, juridique) Propriété intellectuelle et brevets Partenariats avec l’écosystème (investisseurs, corporates) Suivi des startups incubées (KPIs, succès) |
| **Agent IA** | Agent IA « Startup Advisor » : évalue les projets entrepreneuriaux, connecte avec des mentors et investisseurs pertinents, génère des business plans, analyse la viabilité des projets, et veille sur les opportunités de financement. |
| **Apps Mobile** | **Étudiants entrepreneurs :** Soumission de projets, booking Fab Lab, suivi d’incubation, réseau |

| 18\. Restauration et Hébergement |  |
| :---- | :---- |
| **Description** | Gestion des restaurants universitaires et des résidences étudiantes. |
| **Fonctionnalités** | Gestion multi-points de restauration Menus adaptés (végétarien, halal, sans gluten, etc.) Paiement sans contact (carte étudiante, mobile) Gestion des résidences étudiantes multi-sites Attribution des logements par algorithme Gestion des contrats de bail et états des lieux Maintenance des résidences Communauté résidente et animations |
| **Agent IA** | Agent IA « Campus Life Services » : prédit la fréquentation des restaurants, optimise les menus et les coûts, attribue les logements avec équité algorithmique, gère les réclamations, et analyse la satisfaction. |
| **Apps Mobile** | **Étudiants :** Menus du jour, paiement mobile, demande de logement, signalement de problèmes |

# **PARTIE IV — ARCHITECTURE TECHNIQUE**

## **Philosophie : Monolith-First, Microservice-Ready**

L’architecture adoptée suit le principe « Monolith-First » : démarrer avec un monolithe modulaire bien structuré, découpable à terme en microservices quand le besoin de scalabilité indépendante se présentera. Cela permet de livrer plus vite, de réduire la complexité opérationnelle initiale, et d’éviter les pièges de l’over-engineering prématuré.

### **Pourquoi ne pas commencer par des microservices**

* Complexité opérationnelle disproportionnée au démarrage (orchestration, monitoring, débogage distribué)

* Overhead réseau inter-services inutile quand tout tient sur un seul serveur

* Difficulté à définir les bons boundaries de services sans retour du terrain

* Coût d’infrastructure multiplié (un conteneur par service vs un seul binaire)

* Les frontières modulaires dans le monolithe sont exactement les futures frontières de microservices

### **Stratégie de séparation future**

* Chaque module métier est un crate Rust indépendant avec une interface (trait) bien définie

* Les modules communiquent via des appels de fonctions internes (pas de couplage direct aux structs)

* La base de données utilise des schémas séparés par domaine (schema-per-module)

* Quand un module atteint ses limites de performance ou de scaling, il suffit de l’extraire en service indépendant avec sa propre base, en remplaçant les appels internes par du gRPC ou NATS

* Aucune réécriture nécessaire : le code métier reste identique

## **Stack Technologique**

| Couche | Technologie | Justification |
| :---- | :---- | :---- |
| Frontend Web \+ Desktop | Flutter (Web \+ Desktop) | Code unique multi-plateforme, performances natives, réduction des coûts de développement |
| Apps Mobile | Flutter (iOS \+ Android) | Codebase unifiée avec le web et le desktop, hot reload, UI riche et fluide |
| Monolithe applicatif | Rust (Actix web) | Performance extrême, faible empreinte mémoire (10x moins que Java/Go), sécurité mémoire, idéal pour contraintes serveur |
| API IA (sidecar) | FastAPI (Python) | Écosystème IA Python (LangChain, LlamaIndex, HuggingFace), uniquement pour les endpoints IA/ML, pas dans le chemin critique |
| Base de données | PostgreSQL 16 \+ Redis | PostgreSQL : robustesse, JSONB, schémas multiples. Redis : cache, sessions, queues légères |
| Message Bus | NATS | Communication événementielle légère, préparation au découplage futur des modules |
| Object Storage | MinIO (S3-compatible) | Stockage fichiers auto-hébergé, économique, compatible S3 |
| CI/CD(plus tard, pas dans le mvp) | GitHub Actions \+ Docker | Déploiement automatisé, un seul conteneur en phase monolithe |
| Monitoring(plus tard, pas dans le mvp) | Grafana \+ Prometheus | Observabilité complète, alertes, préparation au monitoring distribué |

## **Pourquoi Rust en facade et non FastAPI**

FastAPI est un excellent framework Python, mais le placer en façade (API Gateway) devant des microservices Rust créerait un goulot d’étranglement absurde :

* Latence : FastAPI ajoute 5 a 15ms de latence par requête (sérialisation Python, GIL, event loop asyncio) la ou Actix Web repond en dessous de 1ms

* Memoire : un processus FastAPI consomme 50 a 100 Mo de RAM de base, contre 5 a 10 Mo pour Actix Web

* Concurrence : Python est limité par le GIL pour le CPU-bound. Rust gère nativement des milliers de connexions concurrentes avec Tokio

* Contraintes serveur : avec des ressources limitées, chaque Mo de RAM et chaque ms de latence comptent. Rust est l’allié idéal

* Cohérence : un seul langage (Rust) pour toute la logique métier simplifie le développement, le déploiement et le debugging

### **Role de FastAPI : sidecar IA uniquement**

FastAPI reste indispensable, mais cantonné à un service sidecar dédié exclusivement aux endpoints d’intelligence artificielle. Python est inégalable pour l’écosystème IA (LangChain, LlamaIndex, HuggingFace, ONNX Runtime). Le monolithe Rust appelle le sidecar FastAPI uniquement pour les requêtes IA/ML via un appel HTTP interne, ce qui isole la latence Python du chemin critique applicatif.

## **Architecture du Monolithe Modulaire**

* Un seul binaire Rust (Actix Web) servant toutes les routes API REST/GraphQL

* Organisation en modules Cargo (crates internes) : un crate par domaine métier

* Chaque module expose un trait (interface) et une implémentation, aucun couplage direct

* PostgreSQL avec un schéma par domaine (ex: scolarite.\*, finance.\*, rh.\*)

* Redis pour le cache, les sessions JWT et les queues légères

* NATS pour les événements inter-modules (notifications, sync, triggers)

* Sidecar FastAPI pour tous les appels IA/ML (complètement isolé)

* Authentification centralisée JWT \+ RBAC (Role-Based Access Control)

* Multi-tenant natif : une instance, plusieurs établissements, isolation par tenant\_id

* API versionnée (/api/v1/) pour la compatibilité ascendante

## **Stratégie des Agents IA**

* 1 agent IA spécialisé par service métier 

* Agent orchestrateur central capable de déléguer aux agents spécialisés

* RAG (Retrieval-Augmented Generation) sur les données spécifiques de l’établissement

* **Auto-amélioration continue** : chaque agent apprend des interactions et workflows de l’établissement qui l’adopte, et génère automatiquement de nouvelles skills (compétences spécialisées) adaptées au contexte local (voir Partie VI pour le détail du mécanisme)

## **Stratégie Applicative : 1 App Modulaire par Profil, Niveaux Activables**

### **Décision architecturale**

Plutôt que 3 applications distinctes par niveau (Primaire / Secondaire / Université), la plateforme adopte une **application unique par profil utilisateur** avec activation dynamique des modules selon le niveau de l’établissement (tenant).

### **Justification**

* **Chevauchement massif des services** : le primaire et le secondaire partagent 12 services sur 17 (70% de code commun). Trois apps séparées multiplieraient la maintenance par 3 pour un gain minimal.

* **Cohérence avec le multi-tenant** : le backend est déjà conçu pour isoler par `tenant_id` avec des modules activables. Le frontend suit la même logique.

* **Coût de développement** : une seule codebase Flutter à maintenir au lieu de trois. Les économies sont significatives en développement, tests et déploiement.

* **Groupes scolaires multi-niveaux** : un groupe possédant un primaire et un secondaire (cas fréquent en Afrique francophone) bénéficie d’un tableau de bord unifié sans jongler entre plusieurs applications.

* **App stores simplifiés** : un seul listing par profil utilisateur, pas de confusion pour les parents ou enseignants.

### **Mécanisme d’activation par tenant**

Le tenant (établissement) déclare son niveau lors de la configuration initiale. Seuls les modules correspondants sont chargés et affichés côté frontend :

| Niveau | Modules activés |
| :---- | :---- |
| **Primaire** | 12 modules de base |
| **Secondaire** | 12 modules de base enrichis + 5 modules spécifiques (examens officiels, orientation, portail élève, internat, CDI) |
| **Université** | 18 modules spécifiques au supérieur |

Côté backend Rust, la configuration tenant contrôle les modules accessibles :

```rust
struct TenantConfig {
    level: SchoolLevel,           // Primary | Secondary | University
    enabled_modules: Vec<Module>, // Modules activés pour ce tenant
}

enum SchoolLevel {
    Primary,
    Secondary,
    University,
}
```

### **Organisation Flutter (structure des modules)**

```
lib/
├── core/                    # Auth, routing, theme, tenant config, RBAC
├── modules/
│   ├── shared/              # 12 services communs (direction, finance, RH, cantine...)
│   │   ├── administration/
│   │   ├── pedagogie/
│   │   ├── evaluations/
│   │   ├── vie_scolaire/
│   │   ├── finances/
│   │   ├── rh/
│   │   ├── cantine/
│   │   ├── sante/
│   │   ├── maintenance/
│   │   ├── transport/
│   │   ├── communication/
│   │   └── social/
│   ├── secondaire/          # 5 modules spécifiques secondaire
│   │   ├── examens_officiels/
│   │   ├── orientation/
│   │   ├── portail_eleve/
│   │   ├── internat/
│   │   └── cdi_bibliotheque/
│   └── universite/          # 18 modules spécifiques université
│       ├── gouvernance/
│       ├── secretariat_general/
│       ├── scolarite_admissions/
│       ├── academique/
│       ├── examens_deliberations/
│       ├── recherche/
│       ├── relations_internationales/
│       ├── career_center/
│       ├── finances_univ/
│       ├── rh_univ/
│       ├── vie_etudiante/
│       ├── communication_marketing/
│       ├── systemes_information/
│       ├── patrimoine_securite/
│       ├── bibliotheque_univ/
│       ├── qualite_accreditation/
│       ├── incubateur/
│       └── restauration_hebergement/
├── apps/                    # Shell apps par profil utilisateur
│   ├── enseignant/          # Tous niveaux (primaire + secondaire + université)
│   ├── parent/              # Primaire + secondaire
│   ├── eleve/               # Secondaire uniquement
│   └── etudiant/            # Université uniquement
```

Chaque shell app (`apps/`) compose dynamiquement son interface en chargeant les modules activés pour le tenant connecté. Un enseignant dans une école primaire voit les 12 modules de base ; le même profil enseignant dans une université voit les modules universitaires correspondants.

# **PARTIE V — STRATEGIE APPS MOBILES**

*Conformément à la stratégie applicative définie en Partie IV (1 app modulaire par profil, niveaux activables), les applications mobiles sont organisées par profil utilisateur. Chaque app charge dynamiquement les modules correspondant au niveau de l’établissement (tenant) auquel l’utilisateur est rattaché.*

## **Applications par Profil Utilisateur**

### **App Enseignant (Primaire \+ Secondaire \+ Universite)**

* Appel numérique en un tap (scan QR, liste nominative, géolocalisation)

* Saisie des notes en temps réel avec synchronisation offline

* Cahier de textes numérique et dépôt de ressources

* Messagerie sécurisée avec parents et direction

* Consultation de l’emploi du temps et des circulaires

* Signalement d’incidents (comportement, santé, maintenance)

* Assistant IA pour générer des exercices et corrections

* Accès au dossier pédagogique de chaque élève

* Planning de surveillance d’examens

* Demande de congés et consultation de la fiche de paie

### **App Parent (Primaire \+ Secondaire)**

* Suivi en temps réel des absences et retards (notification push instantanée)

* Consultation des notes et bulletins avec graphiques de progression

* Cahier de textes et devoirs à faire

* Messagerie avec les enseignants et la direction

* Paiement en ligne (scolarité, cantine, transport)

* Suivi GPS du bus scolaire

* Carnet de santé numérique et rappels vaccination

* Inscription en ligne (école, cantine, activités extrascolaires)

* Calendrier des événements et réunions

* Chatbot IA d’assistance 24/7

### **App Élève (Secondaire — Facultatif)**

* Emploi du temps interactif avec notifications

* Consultation des notes et moyennes

* Agenda des devoirs avec rappels intelligents

* Accès aux ressources pédagogiques et bibliothèque

* Assistant IA de révision (quiz, flashcards, résumés)

* Orientation : tests d’aptitude et exploration des métiers

* Gestion des clubs et activités extrascolaires

* Forum élèves modéré

* Demande d’autorisation de sortie (internat)

### **App Etudiant (Universite / Grande Ecole)**

* Portail complet : EDT, notes, absences, examens

* Accès LMS et cours en ligne

* Paiement des frais de scolarité et demande de bourses

* Recherche de stages et emplois (Career Center IA)(plus tard)

* Candidature mobilité internationale(plus tard)

* Bibliothèque universitaire : recherche, réservation, aide IA

* Vie associative : inscription clubs, événements campus

* Restauration : menus, paiement mobile, horaires

* Logement : demande, contrat, signalement

* Chat IA campus (administratif, orientation, aide sociale)

* Suivi de thèse / mémoire (doctorants)(plus tard)

* Réseau alumni et mentorat

## **Fonctionnalités Transversales des Apps**

* Mode offline avec synchronisation automatique

* Notifications push intelligentes (filtrables par urgence)

* Multilingue (français, anglais, infrastructure pret pour permettre d’ajouter d’autre plus tard)

* Dark mode et accessibilité (lecteur d’écran, tailles ajustables)

* Chatbot IA intégré dans chaque app

* Deep links vers les sections pertinentes

* Widget d’accueil (résumé du jour)

# **PARTIE VI — RECAPITULATIF DES AGENTS IA**

***Notre plus-value stratégique : un agent IA ultra-optimisé et spécialisé pour chaque service, capable de remplacer le workflow complet du service concerné.***

## **Principes Fondamentaux**

* Un agent par service : chaque agent est fine-tuné sur son domaine métier spécifique

* Remplacement du workflow complet : l’agent peut exécuter 100% des tâches du service de manière autonome

* Human-in-the-loop : validation humaine requise pour les décisions critiques (sanctions, notes finales, budgets)

* **Auto-amélioration continue avec génération automatique de skills** (voir section dédiée ci-dessous)

* Interopérabilité : les agents communiquent entre eux pour des analyses croisées

* Sécurité et confidentialité : cloisonnement des données, RGPD natif, audit trail complet

## **Auto-Amélioration des Agents et Génération Automatique de Skills**

### **Concept central**

Chaque agent IA ne se contente pas d’exécuter des tâches prédéfinies : il **observe, apprend et s’adapte** en permanence aux workflows spécifiques de l’établissement qui l’adopte. Au fil des interactions, chaque agent génère automatiquement de nouvelles **skills** (compétences spécialisées réutilisables) propres au contexte local de l’école.

### **Boucle d’auto-amélioration**

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   1. OBSERVER                                           │
│   L’agent observe les interactions quotidiennes :       │
│   actions des utilisateurs, décisions prises,           │
│   corrections apportées, workflows répétés              │
│                        ↓                                │
│   2. DÉTECTER DES PATTERNS                              │
│   L’agent identifie des schémas récurrents :            │
│   tâches répétitives, séquences d’actions fréquentes,   │
│   décisions qui reviennent, erreurs corrigées           │
│                        ↓                                │
│   3. GÉNÉRER UNE SKILL                                  │
│   L’agent crée automatiquement une nouvelle skill :     │
│   un workflow automatisé, une règle métier locale,      │
│   un template de document, une procédure optimisée      │
│                        ↓                                │
│   4. VALIDER (Human-in-the-loop)                        │
│   L’administrateur valide, ajuste ou rejette            │
│   la skill proposée avant activation                    │
│                        ↓                                │
│   5. DÉPLOYER ET MESURER                                │
│   La skill est activée, son impact est mesuré           │
│   (temps gagné, erreurs évitées, satisfaction)           │
│                        ↓                                │
│   ───────── Retour à l’étape 1 ─────────               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### **Exemples concrets de skills auto-générées**

| Agent | Situation observée | Skill auto-générée |
| :---- | :---- | :---- |
| **Comptable Virtuel** | 80% des parents de l’école X paient par mobile money entre le 1er et le 5 du mois | Skill « Rappel de paiement optimisé » : envoie les rappels le 28 du mois précédent uniquement par canal mobile money |
| **Surveillant Virtuel** | Chaque lundi, le taux d’absence est 3x supérieur au reste de la semaine | Skill « Alerte lundi critique » : déclenche un suivi renforcé le lundi matin avec notification proactive aux parents |
| **Pédagogue** | Les enseignants de maths de l’école Y créent toujours leurs évaluations avec le même barème | Skill « Template évaluation maths École Y » : pré-remplit le barème et la structure des évaluations de maths |
| **Directeur Virtuel** | Le directeur génère le même rapport de réunion chaque vendredi avec les mêmes KPIs | Skill « Rapport hebdo vendredi » : génère automatiquement le rapport chaque vendredi à 16h avec les KPIs habituels |
| **Community Manager** | Les parents de l’école Z posent toujours les mêmes 5 questions à chaque rentrée | Skill « FAQ rentrée École Z » : le chatbot répond automatiquement à ces questions avec les réponses validées |
| **RH Manager** | Chaque fin de mois, les mêmes 3 enseignants demandent une attestation de travail | Skill « Attestation récurrente » : génère et envoie automatiquement l’attestation le dernier jour du mois |
| **Évaluateur** | En école primaire, les appréciations du bulletin suivent un vocabulaire spécifique à l’établissement | Skill « Appréciations locales » : génère les appréciations en utilisant le vocabulaire et le ton validés par la direction |
| **Registraire** (université) | 60% des dossiers incomplets manquent la même pièce (relevé de notes bac) | Skill « Pré-vérification ciblée » : alerte le candidat sur cette pièce spécifique dès le début de la candidature |

### **Types de skills auto-générées**

| Type | Description | Exemple |
| :---- | :---- | :---- |
| **Workflow automatisé** | Séquence d’actions détectée comme récurrente, transformée en processus automatique | Inscription → vérification pièces → affectation classe → notification parent |
| **Règle métier locale** | Règle spécifique à l’établissement, déduite des décisions répétées | « Dans cette école, les élèves avec >3 absences injustifiées sont convoqués avec les parents » |
| **Template intelligent** | Document ou formulaire pré-rempli selon les habitudes locales | Bulletin avec en-tête, barème et appréciations adaptés à l’école |
| **Prédiction contextuelle** | Modèle prédictif entraîné sur les données locales | Prédiction des élèves à risque de décrochage basée sur les patterns de l’établissement |
| **Optimisation de timing** | Identification des meilleurs moments pour les actions | Envoi des notifications aux parents à 18h30 (pic de lecture détecté pour cette école) |
| **Réponse FAQ locale** | Réponses automatiques aux questions fréquentes spécifiques à l’établissement | Réponses sur les horaires, tarifs, procédures propres à l’école |

### **Architecture technique de l’auto-amélioration**

* **Stockage des skills** : chaque skill est sauvegardée dans un registre par tenant (isolation complète entre établissements). Structure : nom, type, déclencheur, action, métriques de performance, statut (brouillon / validé / actif / archivé).

* **Pipeline d’apprentissage** : le sidecar FastAPI (IA) analyse périodiquement les logs d’interactions de chaque agent, détecte les patterns via clustering et analyse de séquences, et propose de nouvelles skills.

* **Validation obligatoire** : aucune skill n’est activée sans validation explicite d’un administrateur de l’établissement. L’agent propose, l’humain dispose.

* **Métriques d’impact** : chaque skill active est mesurée en continu (temps gagné, taux d’utilisation, taux d’erreur, satisfaction utilisateur). Les skills sous-performantes sont automatiquement signalées pour révision.

* **Versioning** : les skills évoluent avec le temps. Chaque modification est versionnée et traçable (audit trail complet).

* **Partage inter-établissements (optionnel)** : un établissement peut choisir de publier une skill performante dans un **catalogue communautaire**. D’autres établissements du même niveau peuvent l’adopter et l’adapter. Ce partage est toujours volontaire et anonymisé (aucune donnée de l’établissement d’origine n’est exposée).

### **Gouvernance des skills**

| Rôle | Droits |
| :---- | :---- |
| **Agent IA** | Propose des skills, mesure leur impact, suggère des améliorations |
| **Administrateur établissement** | Valide, modifie, active, désactive ou supprime les skills |
| **Super-admin plateforme** | Accède au catalogue communautaire, modère les skills partagées |

### **Cycle de maturité d’un agent**

À mesure qu’un agent accumule des skills validées, il devient de plus en plus spécialisé pour son établissement :

* **Mois 1-3 (Découverte)** : l’agent exécute les tâches de base avec les workflows standard. Il observe et accumule des données.

* **Mois 3-6 (Apprentissage)** : premières propositions de skills basées sur les patterns détectés. L’administrateur valide les plus pertinentes.

* **Mois 6-12 (Spécialisation)** : l’agent dispose d’une dizaine de skills actives. Il anticipe les besoins et automatise les tâches répétitives spécifiques à l’école.

* **Mois 12+ (Expertise)** : l’agent est devenu un expert du fonctionnement de cet établissement précis. Il propose des optimisations proactives et détecte les anomalies avant qu’elles ne deviennent des problèmes.

## **Optimisation des Coûts : Chargement Intelligent des Outils et Skills**

### **Le problème**

Chaque appel à un LLM est facturé au nombre de tokens (entrée + sortie). Un agent qui chargerait systématiquement **tous** ses outils et **toutes** ses skills dans le contexte à chaque requête consommerait des milliers de tokens inutiles. Avec 34 agents et des dizaines de skills par établissement, les coûts exploseraient sans stratégie d’optimisation.

**Objectif : charger le minimum de contexte nécessaire pour produire le maximum de résultat.**

### **Stratégie en 3 couches : Classify → Select → Execute**

```
Requête utilisateur
       │
       ▼
┌──────────────────────────────────────────┐
│  COUCHE 1 — CLASSIFICATION (très léger)  │
│                                          │
│  Modèle petit et rapide (Haiku-class)    │
│  Coût : ~50-100 tokens                   │
│  Rôle : identifier l’intention et        │
│  le domaine métier de la requête         │
│                                          │
│  Entrée : requête brute                  │
│  Sortie : { agent, intention, urgence }  │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│  COUCHE 2 — SÉLECTION (léger)            │
│                                          │
│  Logique déterministe (pas de LLM)       │
│  Coût : 0 tokens                         │
│  Rôle : charger uniquement les outils    │
│  et skills pertinents pour l’intention   │
│  détectée                                │
│                                          │
│  Entrée : { agent, intention }           │
│  Sortie : contexte minimal ciblé         │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│  COUCHE 3 — EXÉCUTION (optimisé)         │
│                                          │
│  Modèle principal (Sonnet/Opus-class)    │
│  Coût : maîtrisé car contexte minimal    │
│  Rôle : exécuter la tâche avec le        │
│  contexte ciblé chargé                   │
│                                          │
│  Entrée : requête + contexte minimal     │
│  Sortie : réponse / action               │
└──────────────────────────────────────────┘
```

### **Techniques d’optimisation détaillées**

#### **1. Index léger des skills (métadonnées seules)**

Chaque skill est stockée en deux niveaux :

| Niveau | Contenu | Taille | Quand charger |
| :---- | :---- | :---- | :---- |
| **Fiche** (index) | Nom, type, mots-clés déclencheurs, description 1 ligne | ~30 tokens | Toujours disponible en mémoire |
| **Corps complet** | Instructions détaillées, paramètres, templates, logique | ~200-2000 tokens | Uniquement si la skill est sélectionnée |

L’agent ne charge **jamais** le corps complet de toutes ses skills. Il consulte l’index (léger), sélectionne les 1 à 3 skills pertinentes, puis charge uniquement leur corps.

**Exemple :** L’agent Comptable Virtuel a 15 skills actives. Un parent demande « quand dois-je payer les frais du trimestre ? ». L’index identifie la skill « Échéancier paiements ». Seul le corps de cette skill est chargé. Économie : ~14 skills × ~500 tokens = **~7 000 tokens économisés** par requête.

#### **2. Classification d’intention ultra-légère**

Avant tout appel au LLM principal, un modèle petit et rapide (type Haiku) classifie la requête en ~50 tokens :

```json
{
  "agent": "comptable_virtuel",
  "intent": "consultation_echeancier",
  "skills_needed": ["echeancier_paiements"],
  "tools_needed": ["read_student_fees", "calendar"],
  "complexity": "low"
}
```

Ce pré-routage coûte ~100x moins cher qu’un appel au modèle principal et permet de ne charger que le strict nécessaire.

#### **3. Routage par complexité (choix du modèle)**

Toutes les requêtes ne nécessitent pas le même modèle. Le classifieur détermine aussi la puissance nécessaire :

| Complexité | Modèle | Coût relatif | Exemples |
| :---- | :---- | :---- | :---- |
| **Faible** | Haiku-class | x1 | Consultation d’infos, FAQ, lecture de données |
| **Moyenne** | Sonnet-class | x5 | Génération de documents, analyse simple, planification |
| **Élevée** | Opus-class | x15 | Analyse croisée multi-services, décisions stratégiques, génération de nouvelles skills |

**Résultat** : 70-80% des requêtes quotidiennes (consultations, FAQ, lectures) sont traitées par le modèle le moins cher. Seules les tâches complexes mobilisent les modèles puissants.

#### **4. Cache de contexte par profil d’usage**

Chaque agent mémorise les combinaisons outils+skills les plus fréquentes par tenant et les pré-assemble en **context packs** réutilisables :

```
Context Pack "Saisie notes maths 6ème" (Agent Évaluateur, École X)
├── Tool: write_grades
├── Tool: get_class_roster
├── Skill: "Template évaluation maths École X"
└── Taille totale: ~400 tokens (au lieu de ~3000 si tout chargé)
```

Ces packs sont mis en cache côté serveur (Redis). Si la même combinaison est demandée dans les 5 minutes, le contexte est servi sans reconstruction.

#### **5. Prompt compacté et structuré**

Les instructions système de chaque agent utilisent un format compacté optimisé pour les tokens :

| Approche | Tokens | Efficacité |
| :---- | :---- | :---- |
| Prose complète : « Tu es un agent comptable virtuel qui gère les finances... » | ~500 | Faible |
| Structuré compacté : rôle + règles en YAML/liste | ~150 | Haute |
| Ultra-compacté : shortcodes + références | ~80 | Maximale |

**Exemple de prompt compacté :**

```yaml
role: comptable_virtuel
tenant: ecole_x
level: primary
rules:
  - currency: XOF
  - payment_channels: [mobile_money, cash, bank]
  - fiscal_year: sept-aug
active_skills: [echeancier_paiements, rappel_28]
```

Versus la version prose qui prendrait 5x plus de tokens pour transmettre la même information.

#### **6. Résumé progressif des conversations longues**

Pour les interactions multi-tours (ex: un directeur qui pose plusieurs questions enchaînées), l’historique de conversation est résumé au-delà d’un seuil :

* **Derniers 3 messages** : conservés intégralement (contexte immédiat)
* **Messages 4 à 10** : résumé en ~100 tokens (points clés)
* **Messages 11+** : archivés, accessibles uniquement si l’agent détecte qu’il en a besoin

Cela empêche l’explosion du contexte dans les sessions longues.

### **Impact estimé sur les coûts**

| Stratégie | Réduction estimée des tokens |
| :---- | :---- |
| Index léger (skills non chargées en masse) | -60 à 70% |
| Classification Haiku avant exécution | -20 à 30% (requêtes simples traitées par petit modèle) |
| Routage par complexité | -40 à 50% (80% des requêtes sur modèle léger) |
| Cache de context packs | -15 à 25% (requêtes récurrentes) |
| Prompts compactés | -10 à 15% |
| Résumé progressif | -20 à 30% (sessions longues) |
| **Cumulé** | **-70 à 85% par rapport à un chargement naïf** |

### **Architecture du pipeline de routage**

```
                    ┌─────────────┐
  Requête ────────▶ │  Classifieur │ (Haiku, ~50-100 tokens)
                    │  d’intention  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  Sélecteur   │ (Déterministe, 0 token)
                    │  de contexte │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──┐  ┌──────▼──┐  ┌──────▼──┐
       │  Haiku   │  │ Sonnet  │  │  Opus   │
       │ (simple) │  │ (moyen) │  │(complexe│
       └──────┬───┘  └──────┬──┘  └──────┬──┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────▼──────┐
                    │  Cache Redis │ (context packs, résumés)
                    └─────────────┘
```

### **Métriques de suivi des coûts**

Chaque tenant dispose d’un **dashboard de consommation IA** affichant :

* **Tokens consommés** par agent, par jour/semaine/mois
* **Coût par requête** moyen (avec tendance)
* **Taux de cache hit** (requêtes servies depuis le cache)
* **Répartition par modèle** (% Haiku / Sonnet / Opus)
* **Skills les plus consommatrices** (pour optimisation ciblée)
* **Budget IA restant** (si le tenant a un plafond configuré)

L’administrateur peut fixer un **plafond mensuel de tokens** par agent. Si le plafond est atteint, l’agent bascule en mode dégradé (modèle léger uniquement, skills désactivées, réponses courtes) plutôt que de couper le service.

## **Fiabilité des Agents : Stratégie Anti-Hallucination et Anti-Obsolescence**

### **Le risque**

Un LLM peut produire deux types d’erreurs catastrophiques dans un contexte scolaire :

* **Hallucination** : inventer une information qui n’existe pas (un montant de frais inexact, une date d’examen fictive, une note fausse, un règlement inventé)
* **Obsolescence** : donner une information périmée issue de son entraînement au lieu de consulter les données actuelles (ancien tarif, ancien calendrier, ancien règlement)

Dans une plateforme de gestion scolaire, ces erreurs ont des conséquences directes : un parent paie le mauvais montant, un élève rate un examen, un enseignant applique un barème erroné. **La confiance se perd en une seule erreur.**

### **Principe fondamental : le LLM ne sait rien, la base de données sait tout**

L’agent IA ne doit **jamais** puiser dans ses connaissances d’entraînement pour répondre à une question factuelle sur l’établissement. Son rôle est de **comprendre l’intention**, **interroger les sources fiables** (base de données, documents, API), puis **formuler la réponse** à partir des données récupérées.

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   ❌ INTERDIT : LLM → réponse directe depuis sa mémoire     │
│                                                              │
│   « Les frais de scolarité sont de 150 000 FCFA »           │
│   (inventé ou périmé — aucune source vérifiable)             │
│                                                              │
│   ✅ OBLIGATOIRE : LLM → requête DB → réponse sourcée       │
│                                                              │
│   Requête SQL → tarif_scolarite WHERE tenant=X AND annee=Y  │
│   → « Les frais de scolarité pour 2026-2027 sont de         │
│     175 000 FCFA (source : grille tarifaire mise à jour      │
│     le 15/03/2026) »                                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### **Les 7 garde-fous anti-hallucination**

#### **1. Architecture Retrieval-First (données avant génération)**

Chaque réponse factuelle suit un pipeline strict :

```
Requête utilisateur
       │
       ▼
┌─────────────────┐
│ 1. Comprendre    │  LLM classifie l’intention
│    l’intention   │  (pas de réponse à ce stade)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 2. Récupérer     │  Code déterministe : SQL, API interne,
│    les données   │  lecture de fichiers → données fraîches
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 3. Formuler la   │  LLM formule la réponse UNIQUEMENT
│    réponse       │  à partir des données récupérées
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 4. Valider la    │  Vérification automatique :
│    réponse       │  chaque fait cité = une source traçable
└─────────────────┘
```

Le LLM n’est **jamais** la source d’information. Il est le **traducteur** entre les données brutes et le langage naturel.

#### **2. Grounding obligatoire : chaque fait doit avoir une source**

Toute information factuelle dans une réponse doit être accompagnée d’une **référence traçable** vers la donnée source :

| Type d’info | Source obligatoire | Exemple de traçage |
| :---- | :---- | :---- |
| Montant financier | Table `fees` | `[source: fees.id=1234, updated_at=2026-03-15]` |
| Date d’examen | Table `exams_schedule` | `[source: exams_schedule.id=567]` |
| Note d’un élève | Table `grades` | `[source: grades.id=890]` |
| Règlement intérieur | Document `reglement_v3.pdf` | `[source: doc.id=456, page 12]` |
| Emploi du temps | Table `timetable` | `[source: timetable.week=2026-W15]` |

Si l’agent ne trouve **aucune source** pour répondre, il doit le dire explicitement : *« Je n’ai pas cette information dans la base de données. Veuillez contacter le secrétariat. »* — **jamais** inventer une réponse plausible.

#### **3. Zones interdites au LLM (code déterministe uniquement)**

Certaines opérations sont trop critiques pour être confiées au LLM. Elles sont exécutées par du **code Rust déterministe**, sans passer par le LLM :

| Opération | Pourquoi pas le LLM | Méthode |
| :---- | :---- | :---- |
| **Calcul de moyennes et notes** | Un LLM peut arrondir mal ou inverser des coefficients | Fonction Rust avec tests unitaires |
| **Calcul de frais et factures** | Erreur = litige financier | Logique comptable codée en dur |
| **Génération de relevés de notes officiels** | Document légal, aucune marge d’erreur | Template + données brutes, pas de génération LLM |
| **Comptage d’absences** | Doit être exact au chiffre près | Requête SQL `COUNT(*)` |
| **Échéances réglementaires** | Dates légales non négociables | Calendrier codé en dur |

**Règle : si la réponse est un chiffre, une date, un montant ou un document officiel → code déterministe. Le LLM n’intervient que pour la formulation en langage naturel autour de ces données.**

#### **4. Validation post-génération (fact-checking automatique)**

Avant qu’une réponse soit envoyée à l’utilisateur, un **validateur automatique** vérifie :

```
Réponse générée par le LLM
         │
         ▼
┌─────────────────────────────────────────────────┐
│  VALIDATEUR POST-GÉNÉRATION                     │
│                                                 │
│  ✓ Chaque montant cité = vérifié en DB          │
│  ✓ Chaque date citée = existe dans le calendrier│
│  ✓ Chaque nom d’élève/parent = existe en DB     │
│  ✓ Aucune affirmation sans source identifiée    │
│  ✓ Pas de contradiction avec les données DB     │
│  ✓ Pas d’information hors périmètre du tenant   │
│                                                 │
│  Si échec → réponse bloquée, fallback déclenché │
└─────────────────────────────────────────────────┘
```

Si le validateur détecte une incohérence (ex: le LLM cite un montant de 150 000 FCFA alors que la DB indique 175 000 FCFA), la réponse est **bloquée** et remplacée par une réponse de fallback sûre tirée directement des données brutes.

#### **5. Fraîcheur des données : timestamps et invalidation**

Chaque donnée récupérée porte un **timestamp de dernière mise à jour**. L’agent applique des règles de fraîcheur :

| Type de donnée | Durée de validité | Action si périmé |
| :---- | :---- | :---- |
| Tarifs et frais | Vérifié à chaque requête (toujours frais) | Requête DB systématique |
| Emploi du temps | Valide 24h en cache | Re-fetch si cache > 24h |
| Calendrier scolaire | Valide 7 jours en cache | Re-fetch hebdomadaire |
| Règlement intérieur | Valide 30 jours en cache | Re-fetch mensuel + alerte si modifié |
| Notes et bulletins | Vérifié à chaque requête (toujours frais) | Requête DB systématique |

**Les données financières et académiques ne sont JAMAIS mises en cache** — elles sont toujours lues en temps réel depuis la base de données.

#### **6. Niveau de confiance et transparence**

Chaque réponse de l’agent est accompagnée d’un **indicateur de confiance** visible par l’utilisateur :

| Niveau | Signification | Affichage |
| :---- | :---- | :---- |
| **Vérifié** | Donnée issue directement de la DB, validée automatiquement | Badge vert ✓ |
| **Probable** | Analyse ou recommandation basée sur des données, mais interprétation IA | Badge orange ~ |
| **Incertain** | L’agent n’a pas trouvé de source fiable ou la question sort de son périmètre | Badge rouge — accompagné de « contactez le secrétariat » |

**Exemples :**

* ✓ *« Les frais du trimestre 2 sont de 175 000 FCFA, payables avant le 15 janvier 2027. »* → **Vérifié** (données DB)
* ~ *« D’après les résultats du trimestre 1, votre enfant pourrait bénéficier d’un soutien en mathématiques. »* → **Probable** (analyse IA)
* — *« Je ne dispose pas d’informations sur les tarifs de l’internat pour l’année prochaine. Le secrétariat pourra vous renseigner. »* → **Incertain** (pas de source)

L’utilisateur sait toujours **à quel point il peut se fier** à la réponse.

#### **7. Périmètre strict : l’agent refuse ce qu’il ne sait pas**

Chaque agent a un **périmètre de compétence défini**. Il ne répond qu’aux questions relevant de son domaine et de son tenant :

* L’agent Comptable ne répond pas aux questions pédagogiques
* L’agent Pédagogue ne communique pas de montants financiers
* Aucun agent ne donne de conseil médical, juridique ou psychologique au-delà des informations factuelles de la base
* Aucun agent ne répond sur les données d’un autre établissement (isolation tenant)

**Prompt système de chaque agent (extrait) :**

```yaml
boundaries:
  - NEVER answer from training knowledge for factual questions
  - ALWAYS query the database before stating any fact
  - REFUSE to answer if no verified source is found
  - REFUSE questions outside your service domain
  - NEVER invent dates, amounts, names, or regulations
  - ALWAYS show data source and freshness timestamp
  - DELEGATE to human when confidence < threshold
```

### **Gestion des cas limites**

| Situation | Comportement de l’agent |
| :---- | :---- |
| Donnée introuvable en DB | « Je n’ai pas cette information. Contactez [service concerné]. » |
| Question ambiguë | Demande de clarification avant de répondre |
| Question hors périmètre | « Cette question relève du service [X]. Voulez-vous que je vous redirige ? » |
| Donnée potentiellement obsolète (timestamp > seuil) | « Cette information date du [date]. Elle peut avoir changé. Vérifiez auprès de [service]. » |
| Contradiction entre deux sources | Alerte l’administrateur, ne répond pas à l’utilisateur tant que la contradiction n’est pas résolue |
| L’utilisateur insiste pour une réponse inventée | Refuse poliment : « Je préfère ne pas vous donner une information dont je ne suis pas certain. » |

### **Pipeline complet de fiabilité**

```
  Requête utilisateur
         │
         ▼
  ┌──────────────────┐
  │ Classification    │ intention + périmètre
  │ d’intention       │ (Haiku, ~50 tokens)
  └────────┬─────────┘
           │
     Hors périmètre? ──YES──▶ « Je ne peux pas répondre à cela. »
           │
           NO
           │
           ▼
  ┌──────────────────┐
  │ Récupération      │ SQL / API / Documents
  │ des données       │ (code déterministe)
  └────────┬─────────┘
           │
     Données trouvées? ──NO──▶ « Information non disponible. Contactez... »
           │
          YES
           │
           ▼
  ┌──────────────────┐
  │ Données critiques │ montant / note / date officielle?
  │ (chiffres exacts) │
  └────────┬─────────┘
           │
     Critique? ──YES──▶ Réponse par code déterministe (pas de LLM)
           │                  + formulation minimale autour
           NO
           │
           ▼
  ┌──────────────────┐
  │ Génération LLM    │ formulation en langage naturel
  │ (grounded)        │ à partir des données récupérées
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ Validation post-  │ fact-checking automatique
  │ génération        │ (chaque fait = source DB)
  └────────┬─────────┘
           │
     Validé? ──NO──▶ Fallback : données brutes formatées
           │
          YES
           │
           ▼
  ┌──────────────────┐
  │ Réponse envoyée   │ avec badge de confiance
  │ à l’utilisateur   │ + source + timestamp
  └──────────────────┘
```

### **Métriques de fiabilité**

Le dashboard administrateur inclut un onglet **Fiabilité IA** :

* **Taux de grounding** : % de réponses avec source DB identifiée (cible : >98%)
* **Taux de fallback** : % de réponses bloquées par le validateur (alerte si >5%)
* **Taux de refus** : % de questions où l’agent a refusé de répondre (normal : 5-10%)
* **Taux de contradiction** : % de cas où le validateur a détecté une incohérence
* **Satisfaction utilisateur** : feedback direct sur la pertinence des réponses
* **Incidents d’hallucination** : nombre de cas signalés par les utilisateurs (cible : 0)

Chaque incident signalé déclenche une **analyse post-mortem** : pourquoi l’agent a produit cette réponse, quel garde-fou a échoué, et quelle correction appliquer (nouvelle règle, nouveau test de validation, ajustement du prompt).

## **Catalogue des Agents IA**

| Niveau | Agent IA | Service |
| :---- | :---- | :---- |
| Tous niveaux | **Directeur Virtuel** | Direction et Administration |
| Tous niveaux | **Pedagogue** | Service Pedagogique |
| Tous niveaux | **Evaluateur** | Evaluations et Notes |
| Tous niveaux | **Surveillant Virtuel** | Vie Scolaire et Presence |
| Tous niveaux | **Comptable Virtuel** | Finances et Comptabilite |
| Tous niveaux | **RH Manager** | Ressources Humaines |
| Tous niveaux | **Chef Virtuel** | Cantine et Restauration |
| Tous niveaux | **Infirmier Virtuel** | Sante Scolaire |
| Tous niveaux | **Facility Manager** | Entretien et Maintenance |
| Tous niveaux | **Logisticien Virtuel** | Transport Scolaire |
| Tous niveaux | **Community Manager** | Communication |
| Tous niveaux | **Bien-Etre** | Social et Psychologique |
| Secondaire+ | **Examinateur** | Examens Officiels |
| Secondaire+ | **Conseiller d'Orientation** | Orientation |
| Secondaire+ | **Assistant Eleve** | Portail Eleve |
| Secondaire | **Gestionnaire d'Internat** | Internat |
| Secondaire+ | **Documentaliste** | CDI / Bibliotheque |
| Universite | **Stratege** | Gouvernance |
| Universite | **Secretaire General** | Administration |
| Universite | **Registraire** | Scolarite et Admissions |
| Universite | **Directeur Academique** | Pedagogique Superieur |
| Universite | **Research Manager** | Recherche et Valorisation |
| Universite | **International Advisor** | Relations Internationales |
| Universite | **Career Coach** | Insertion Professionnelle |
| Universite | **CFO Virtuel** | Finances Universitaires |
| Universite | **DRH Universitaire** | RH Universitaire |
| Universite | **Campus Life** | Vie Etudiante |
| Universite | **Brand Manager** | Communication et Marketing |
| Universite | **DSI** | Systemes d'Information |
| Universite | **Campus Manager** | Patrimoine et Securite |
| Universite | **Bibliothecaire Virtuel** | BU |
| Universite | **Quality Assurance** | Qualite et Accreditation |
| Universite | **Startup Advisor** | Incubateur et Innovation |
| Universite | **Campus Life Services** | Restauration et Hebergement |

**Total : 34 agents IA spécialisés couvrant l’intégralité des workflows de gestion scolaire et universitaire.**

