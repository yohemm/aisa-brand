# Étude de cas N°2 — Audit Flash NIS2 pour PME Industrielle

## Client
**Industrie :** Industrie manufacturière (sous-traitance automobile)
**Taille :** 85 salariés, 1 site principal + 1 entrepôt
**Situation initiale :** Aucune démarche NIS2, infrastructure IT legacy, RSSI absent

### Contexte & Problématique
- Directive NIS2 applicable depuis octobre 2024 : risque d'amende jusqu'à 2% du CA
- Pas de RSSI, le DSI cumule avec la gestion de production
- 40 postes de travail Windows, 5 serveurs physiques, firewall vieillissant
- Aucune politique de mots de passe, pas de chiffrement des données sensibles
- Clients grands comptes qui commencent à exiger des preuves de conformité

**Urgence :** Un client grand compte (constructeur automobile) a demandé une attestation de conformité sous 60 jours sous peine de rompre le contrat (15% du CA = 450 000€).

### Solution AISA — Audit Flash NIS2 + Plan de Remédiation

**Durée :** 5 jours ouvrés sur site + 3 jours de rédaction

#### Jour 1 — Cartographie & Scan
- **Interview parties prenantes :** DSI, direction, responsable production
- **Cartographie réseau :** Inventaire automatisé via Nmap + scanner AISA
- **Scan de vulnérabilités :** Nessus OpenVAS sur l'ensemble du périmètre
- **Revue des logs :** Analyse des événements de sécurité (via Graylog)

**Outils :** Scanner AISA interne (Claude Code + scripts Python), OpenVAS, Nmap
**Livrable partiel :** Cartographie réseau + premiers résultats de scan

#### Jour 2-3 — Analyse & Benchmark NIS2
- **Benchmark conformité NIS2 :** Vérification des 10 domaines clés
- **Identification des écarts :** Cartographie des non-conformités par priorité
- **Analyse des risques :** Scoring automatisé des vulnérabilités critiques

**Outil :** Grille d'audit NIS2 + IA scoring vulnérabilités

#### Jour 4-5 — Rapport & Plan de Remédiation
- **Rapport d'audit détaillé :** 47 pages, incluant pour chaque faille
  - Description, risque chiffré, plan de remédiation priorisé
  - Timeline de mise en conformité
  - Budgets estimatifs
- **Attestation partielle de conformité** : Pour la demande du client constructeur
- **Présentation synthèse à la direction** : 30 min, 5 slides

### Résultats — 12 Failles Critiques Identifiées en 48h

| Faille | Risque | Remédiation | Coût |
|--------|--------|-------------|------|
| Mots de passe faibles sur 38/40 postes | Critique | GPO MFA + formation | 1 500€ |
| Serveur Windows 2012 non patché | Critique | Migration WS 2019 + patching auto | 3 000€ |
| Pas de chiffrement données sensibles | Élevé | BitLocker + politique DLP | 2 000€ |
| Pare-feu non mis à jour (5 ans) | Élevé | Mise à jour firmware + règles | 800€ |
| Absence PRA/PCA | Élevé | Mise en place Veeam + tests | 2 500€ |
| Pas de monitoring de sécurité | Élevé | Déploiement Wazuh (open-source) | 0€ |
| Aucune politique d'accès | Moyen | RBAC + revue des droits | 500€ |
| Logs non centralisés | Moyen | Centralisation Graylog existant | 0€ |
| Pas de sensibilisation employés | Moyen | Formation en ligne + tests phishing | 1 200€ |
| Sauvegardes non testées | Moyen | Automatisation tests restaurations | 500€ |
| Absence registre incidents | Moyen | Mise en place procédure + outil | 300€ |
| Segmentation réseau absente | Faible | VLANs + règles firewall | 1 500€ |

**Total budget remédiation : 13 800€ sur 3 mois**

### Impact Business
- **Contrat sauvegardé :** Attestation de conformité livrée en 5 jours → client constructeur maintenu (450 000€/an préservés)
- **Conformité NIS2 :** Plan de remédiation approuvé par la direction
- **Réduction risque cyber :** 85% des risques critiques couverts en 90 jours

### Témoignage (simulé)
*"On pensait que NIS2 était un truc de grand groupe. En 5 jours, AISA nous a montré qu'on était à la ramasse sur 12 points critiques, et surtout ils nous ont donné un plan clair pour régler ça. Sans eux, on aurait perdu notre plus gros client."*
— **Pierre RSSI (cumul DSI), PME Industrielle**

### Offre commerciale associée
** Audit Flash NIS2 — Diagnostic Conformité Express **
- Scan complet infrastructure (1 jour)
- Analyse conformité NIS2 (1 jour)
- Rapport détaillé + plan de remédiation (2 jours)
- Attestation de conformité (1 jour)
- **Prix forfaitaire : 3 500€** (ou 2 000€ pour PME < 50 salariés)
