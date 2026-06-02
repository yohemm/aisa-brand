# N8N Workflow — Lead Capture AISA (draft)

## Objectif
Capturer les leads depuis la landing page et enregistrer un événement structuré.

## Entrées
- Webhook HTTP POST depuis le formulaire de la landing page.

## Sorties
1. Append ligne dans Google Sheet `CRM AISA`
2. Créer ticket/issue GitHub privé avec récap
3. (Optionnel) Envoyer un email interne via SMTP

## Paramètres attendus (JSON)
- `name`
- `email`
- `message`
- `source = "landing"`
- `created_at`

## Étapes workflow (draft)
1. Webhook (méthode POST, chemin `/webhook/aisa-lead`)
2. Set node : normaliser `email` en lowercase, trim `name`
3. IF :
   - SI email valide => Google Sheets
   - SINON => log erreur
4. Google Sheets : append `CRM AISA` feuille `Leads`
5. HTTP Request : POST vers GitHub Issues (repo privé)
6. (Option) Send Email

## Pseudocode email
```
if not first_name:
  first_name = "Inconnu"
send(
  to="yohem@entreprise.internal",
  subject=f"Nouveau lead AISA — {first_name}",
  body=f"Nom: {name}\nEmail: {email}\nMessage: {message}\nDate: {now}"
)
```

## Authentification
- Google Sheets : service account JSON
- GitHub : token avec repo scope
- SMTP : app password / ou provider dédié
