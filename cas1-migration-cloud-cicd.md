# Étude de cas N°1 — Migration Cloud + CI/CD Automatisé

## Client
**Industrie :** Logistique & Transport
**Taille :** 120 salariés, 3 sites (Nancy, Metz, Luxembourg)
**Situation initiale :** Infrastructure on-premise vieillissante, déploiements manuels, aucune pipeline CI/CD

### Contexte & Problématique
- Serveurs physiques en fin de vie, coûts de maintenance en hausse (+40% en 2 ans)
- Déploiements de code en production sans aucun processus : 2-3 hacks/mois pour corriger des bugs en urgence
- Aucune visibilité sur les coûts d'infrastructure
- Équipe IT de 2 personnes, surchargée, aucune capacité d'innovation

### Solution AISA — Migration Cloud + CI/CD Automatisé

**Durée :** 3 semaines

#### Semaine 1 — Audit & Planification
- **Audit infrastructure :** Inventaire complet via scanner automatisé (Trivy + Steampipe)
- **Analyse coûts :** Comparaison on-premise vs cloud (AWS/GCP/Azure), modèle TCO sur 3 ans
- **Plan de migration :** Priorisation des workloads, stratégie lift-and-shift vs re-architecture

**Outils :** Scanner IA interne, Steampipe, scripts Bash/Python
**Livrable :** Rapport d'audit + plan de migration chiffré

#### Semaine 2 — Migration & Automatisation
- Migration des workloads critiques vers AWS (EC2 + RDS + S3)
- Mise en place d'une architecture IaC complète via Terraform
- Création des pipelines CI/CD (GitHub Actions) pour l'application principale
- Mise en place monitoring basique (CloudWatch + alertes Slack)

**Outils :** Terraform via Claude Code, GitHub Actions, scripts Bash IA-assistés
**Livrable :** Infrastructure cloud opérationnelle + pipelines CI/CD

#### Semaine 3 — Tests & Onboarding
- Tests de charge automatisés, vérification des sauvegardes, procédures de rollback
- Documentation technique complète (générée puis revue)
- Formation équipe IT (2 sessions de 2h)

**Livrable :** Runbook complet + équipe IT autonome

### Résultats

| Métrique | Avant | Après | Gain |
|----------|-------|-------|------|
| Coût infrastructure annuel | 48 000€ | 28 000€ | **-42%** |
| Temps de déploiement | 2-3 jours | 15 minutes | **-99%** |
| Incidents production/mois | 8-10 | 1-2 | **-85%** |
| Disponibilité | 97% | 99,9% | **+2,9pts** |
| Temps IT consacré à l'infra | 70% | 20% | **-50pts** |

### Témoignage (simulé)
*"On passait notre temps à éteindre des feux. AISA nous a donné une vraie infrastructure, et nos développeurs peuvent enfin livrer de la valeur. La migration a été fluide, et en 3 semaines on avait un système plus fiable qu'en 5 ans d'on-premise."*
— **Marc D., DSI adjoint**

### Offre commerciale associée
** DevOps Jumpstart — Pack Migration Cloud + CI/CD **
- Audit infrastructure (1 jour)
- Migration workloads critiques (1 semaine)
- Pipelines CI/CD complets (3 jours)
- Monitoring & alerting (2 jours)
- Documentation & formation (2 jours)
- **Prix forfaitaire : 15 000€**
