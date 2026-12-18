Al-Mourafiq — Plateforme Pédagogique & Suivi Scolaire (Tunisie)

Statut : Application déployée et opérationnelle en production · Accès privé sur abonnement
Plateforme commerciale conçue et développée par Sarra Ounissi. L’URL de production est réservée exclusivement aux enseignants abonnés et à leurs familles (démonstration privée sur demande).

Présentation du projet

Al-Mourafiq est une plateforme web SaaS bilingue (Français / Arabe RTL) dédiée au soutien scolaire en Tunisie. Elle accompagne les enseignants, les parents et les élèves sur l’ensemble des 13 niveaux officiels du programme tunisien :

Primaire : 1ère à 6ème année primaire
Collège : 7ème à 9ème année de base
Secondaire : 1ère, 2ème, 3ème année secondaire et 4ème année (Baccalauréat)

La plateforme combine gestion quotidienne des cours particuliers, communication directe avec les familles sur WhatsApp (+216) et assistants IA pédagogiques ancrés dans le référentiel tunisien et la base documentaire propre à chaque enseignant (RAG avec pgvector).

Fonctionnalités principales
1. Espace Enseignant
Suivi pédagogique & Référentiel Tunisien modifiable : gestion des matières, modules, notions et lacunes récurrentes par élève, avec génération de résumés de cours et de devoirs corrigés.
Assistant IA Tunisien (RAG pgvector) : assistant conversationnel relié à la banque d’examens et aux cours importés par l’enseignant (PDF, Word .docx, photos) avec citation des sources.
Banque d’Examens & Générateur Contrôle / Synthèse : archivage multi-fichiers, recherche rapide, sources officielles tunisiennes et génération de sujets conformes au programme (énoncé A4 élève + corrigé enseignant).
Préparation & Échange de devoirs : envoi de fiches à l’élève, réception des travaux réalisés avec badges de notification et correction IA en 1 clic (note estimée /20, points forts, erreurs expliquées et partage WhatsApp).
Emploi du temps de la semaine (Lundi → Dimanche) avec validation de présence en 1 clic et rappel de séance sur WhatsApp.
Présences & Paiements en Dinars Tunisiens (DT) : suivi des forfaits de séances, solde lisible (à régler / À jour / d’avance), alertes automatiques de renouvellement et relance WhatsApp.
2. Espace Parent (Isolé & Multi-Enfants)
Connexion dédiée permettant de suivre un ou plusieurs enfants depuis le même compte parent.
Consultation en toute confidentialité des bilans validés par l’enseignant, des présences, du forfait restant et de l’historique des paiements en DT.
3. Espace Élève (Accès simplifié sans e-mail)
Connexion rapide par Code Élève + PIN à 4 chiffres fournis par l’enseignant.
Aide pédagogique guidée (explications pas à pas et schémas visuels sans jamais dévoiler la réponse finale).
Dépôt sécurisé des devoirs et exercices faits pour transmission directe à l’enseignant.
4. Panneau d’Administration privé (Contrôle des abonnements)
Validation manuelle obligatoire de chaque nouvelle demande de compte Enseignant (Approuver / Refuser / Suspendre) avant toute activation d’accès.
Contact WhatsApp intégré pour le suivi des inscriptions et abonnements.
Architecture & Technologies
Couche	Technologies
Frontend	React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide Icons, support bilingue FR / AR (RTL)
Backend	Node.js, Express, Multer (upload sécurisé jusqu’à 20 Mo), architecture API unifiée
Base de données & Auth	Supabase (PostgreSQL, Authentification JWT, Row-Level Security, Storage privé, pgvector)
Intelligence Artificielle	Google Gemini API (génération pédagogique, analyse de copies, embeddings gemini-embedding-001 pour RAG)
Déploiement	Déployée en production en HTTPS (build continu, variables d’environnement isolées)
Sécurité & Confidentialité
Isolation stricte par rôle (Enseignant, Parent, Élève, Administratrice) appliquée à la fois dans les middlewares Express et par Row-Level Security (RLS) dans PostgreSQL.
Contrôle d’accès sur abonnement : blocage complet côté serveur de toutes les routes métier et IA tant qu’un compte enseignant n’est pas approuvé dans app_metadata.
Clés API protégées côté serveur : aucune clé secrète (GEMINI_API_KEY, SUPABASE_SERVICE_ROLE_KEY) n’est exposée au navigateur ni versionnée dans Git.
Stockage privé : documents et copies stockés dans un bucket privé avec filtrage MIME/taille et liens signés temporaires.
Durcissement serveur : protection anti-force brute sur le PIN élève (blocage temporaire après 5 échecs), limitation anti-spam sur les routes IA et inscriptions, et en-têtes HTTP de sécurité (X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy, HSTS).
Mon rôle & réalisations techniques

Projet conçu, développé et mis en production de bout en bout par Sarra Ounissi :

Conception produit & UX bilingue (FR / AR RTL) : analyse des besoins réels des enseignants particuliers et familles en Tunisie, modélisation des 4 parcours utilisateurs (Enseignant, Parent multi-enfants, Élève sans e-mail, Administratrice) et design responsive moderne.
Développement Full-Stack TypeScript : interface modulaire en React 19 + Tailwind CSS v4, API REST sécurisée sous Node.js / Express (gestion des fichiers multipart, génération d’imprimables A4, suivi financier en Dinars Tunisiens et automatisation WhatsApp +216).
Ingénierie IA & Pipeline RAG : intégration de Google Gemini API pour la génération d’examens conformes au référentiel tunisien, la correction automatique de copies élèves, et mise en place d’un moteur RAG complet (extraction de texte PDF/Word/images, découpage en chunks, embeddings gemini-embedding-001 et recherche vectorielle pgvector).
Sécurité & Gouvernance SaaS : conception du schéma PostgreSQL et des politiques RLS, isolation multi-rôles, workflow privé d’approbation manuelle des abonnements enseignants, protection anti-force brute et limitation anti-spam.
Déploiement Cloud & CI/CD : configuration du build de production, gestion isolée des variables secrètes, déploiement continu en HTTPS et surveillance de disponibilité (/api/health).
Propriété intellectuelle & Accès commercial

© 2026 Sarra Ounissi — Tous droits réservés.

Ce projet est un logiciel propriétaire commercialisé par abonnement.
L’application est déjà déployée et active en production ; son lien d’accès reste strictement privé et réservé aux utilisateurs disposant d’un abonnement validé.
Toute reproduction, redistribution, copie ou réutilisation commerciale du code source ou des contenus sans autorisation écrite préalable de l’auteure est interdite.
Pour une démonstration privée ou une demande d’abonnement, veuillez contacter directement l’auteure.
