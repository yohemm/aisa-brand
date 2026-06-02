# Étude de cas N°3 — Déploiement Zero-Trust Multi-Sites

## Client
**Industrie :** Services financiers (cabinet de courtage)
**Taille :** 250 salariés, 4 sites (Luxembourg, Nancy, Paris, Bruxelles)
**Situation initiale :** Architecture réseau legacy, VPN site-to-site, aucune segmentation

### Contexte & Problématique
- **Réglementation financière** exigeant un contrôle d'accès strict (AMF, CSSF)
- **Multi-sites** avec des prestataires externes régulièrement sur site
- **Employés mobiles** accédant aux applications depuis l'étranger
- **3 incidents de sécurité** en 18 mois : 1 rançongiciel stoppé de justesse, 2 accès non autorisés
- **Audit réglementaire** dans 6 mois imposant la mise en conformité

**Enjeu :** Éviter une sanction pouvant aller jusqu'à 5M€ et une perte de confiance des investisseurs.

### Solution AISA — Architecture Zero-Trust End-to-End

**Durée :** 6 semaines (3 phases)

#### Phase 1 — Audit & Conception (Semaine 1-2)
- **Cartographie complète des flux** : Qui accède à quoi, depuis où, comment
- **Revue des politiques d'accès** : Analyse des comptes AD, comptes privilégiés, service accounts
- **Benchmark architecture** : Comparaison Zero-Trust (NIST SP 800-207) vs existant
- **Cible d'architecture** : Segmentation micro-réseau, authentification continue, chiffrement end-to-end

**Outils :** Nmap, BloodHound (AD), scripts d'audit Python, scanner AISA
**Livrable :** Schéma d'architecture cible + plan de déploiement

#### Phase 2 — Déploiement (Semaine 3-4)
- **Segmentation réseau** : VLANs + firewall de nouvelle génération (OPNsense/pfSense)
- **Authentification forte** : MFA obligatoire + SSO centralisé (Keycloak open-source)
- **Micro-segmentation** : Politiques d'accès granulaires par utilisateur/appareil/rôle
- **Chiffrement** : WireGuard VPN remplaçant les tunnels IPsec legacy
- **Monitoring** : Déploiement Wazuh SIEM + alertes temps réel

**Outils :** Keycloak, OPNsense, WireGuard, Wazuh, Terraform, Ansible
**Livrable :** Architecture Zero-Trust opérationnelle

#### Phase 3 — Tests & Optimisation (Semaine 5-6)
- **Tests d'intrusion** : Simulation d'attaques (pentest interne)
- **Tests de charge** : Vérification des performances sous charge réelle
- **Optimisation des règles** : Suppression des faux positifs, affinage des alertes
- **Documentation** : Procédures d'exploitation, PRA/PCA mis à jour
- **Formation RSSI + IT** : 3 sessions de 3h

**Livrable :** Infrastructure certifiée Zero-Trust + équipe formée

### Résultats

| Métrique | Avant | Après | Gain |
|----------|-------|-------|------|
| Surface d'attaque | Élevée | Réduite de 85% | **-85%** |
| Temps de détection incident | 72h | 2min | **-99,9%** |
| Accès non autorisés/mois | 3-5 | 0 | **-100%** |
| Conformité réglementaire | 40% | 95% | **+55pts** |
| Temps de réponse aux incidents | 4h | 15min | **-94%** |
| Satisfaction IT (1-10) | 4 | 8 | **+4pts** |

### Architecture Déployée

```
┌─────────────────────────────────────────────────────────┐
│                    ZERO TRUST ARCHITECTURE               │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Utilisateur → MFA/SSO (Keycloak) → Évaluation continue  │
│       ↓                        ↓                         │
│  Appareil vérifié        Score de confiance              │
│       ↓                        ↓                         │
│  WireGuard VPN → Micro-segmentation → Ressource          │
│       ↓                        ↓                         │
│  Monitoring Wazuh → Alerte temps réel → SOC interne      │
│                                                          │
│  Tous les flux chiffrés, toutes les actions journalisées │
│  Aucune confiance implicite, vérification permanente     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Témoignage (simulé)
*"AISA a transformé notre approche sécurité. On est passé d'un modèle 'confiance par défaut' à un vrai Zero-Trust. Nos auditeurs ont été bluffés, et nos clients institutionnels aussi. L'investissement a été rentabilisé en 6 mois grâce à la perte de l'incident de sécurité qui nous a coûté 200 000€ la dernière fois."*
— **Jean-Marc RSSI, Cabinet de Courtage**

### Offre commerciale associée
** Transformation Zero-Trust — Programme Complet **
- Audit architecture & flux (1 semaine)
- Conception Zero-Trust sur mesure (1 semaine)
- Déploiement MFA + micro-segmentation + VPN (2 semaines)
- Pentest & optimisation (1 semaine)
- Documentation + formation (1 semaine)
- **Prix forfaitaire : 45 000€** (ETI 200-500 salariés, multi-sites)
