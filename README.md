# Nova Pay – Dispositif LCB-FT et KYC d'une fintech

> **Projet personnel d'introduction · fintech fictive.** NovaPay est un établissement de paiement imaginaire. Les clients et les opérations présentés sont fictifs.

## Pourquoi ce projet

C'est mon premier projet en conformité. Je voulais comprendre comment fonctionne un dispositif de lutte contre le blanchiment de capitaux et le financement du terrorisme (LCB-FT) dans une fintech : de l'entrée en relation avec un client jusqu'à la déclaration de soupçon à TRACFIN.

## Contenu

- **Cadre réglementaire** : Code monétaire et financier, directives européennes, paquet AML de 2024, recommandations du GAFI, rôle de l'ACPR, de l'AMF, de TRACFIN et de la DG Trésor
- **Processus KYC en 5 étapes** : collecte, vérification, scoring, décision, surveillance
- **Grille de scoring** sur 6 critères (0 à 175 points) : pays, profil client, origine des fonds, documents, comportement, cohérence patrimoniale
- **3 cas d'entrée en relation** : risque faible, vigilance renforcée, refus avec déclaration de soupçon
- **Cas de fractionnement (smurfing)** : 4 virements de 9 000 à 9 800 € en 48 heures (38 000 €), traités de l'alerte jusqu'à la déclaration à TRACFIN
- **Procédure d'entrée en relation en 8 étapes**, répartition des rôles et indicateurs de suivi

## La suite : Orvia Pay

Après ce projet, j'ai voulu aller au-delà de la théorie et passer à la pratique sur des données. Dans **[Orvia Pay](https://github.com/babacar-ba/Orvia-Pay-Analyse-LCBFT)**, j'ai analysé un an d'opérations (38 408 transactions) avec **8 scénarios de détection en SQL**, priorisé les alertes par client et restitué les résultats dans un **tableau de bord Power BI**.

| | Nova Pay | Orvia Pay |
|---|---|---|
| Objectif | Comprendre le dispositif | Appliquer la surveillance sur des données |
| Approche | Procédures, scoring, cas pratiques | Requêtes SQL, scoring des alertes, Power BI |
| Résultat | Un dispositif documenté | 142 alertes analysées et priorisées |

## Fichier

| Fichier | Contenu |
|---|---|
| `NovaPay_Dispositif_LCBFT_KYC.pdf` | Le dossier complet (7 pages) |

---

**Babacar Ba** – Étudiant en Master 2 Monnaie, Banque, Finance (Gestion des Risques Financiers), Université de Rouen Normandie · [Site personnel](https://babacar-ba.github.io)
