# Deploiement Railway

Architecture cible sur Railway :

- **Postgres** (plugin Railway) — base partagee
- **Service `worker`** — boucle Gmail + analyse Claude (`ROLE=worker`)
- **Service `api`** — API FastAPI qui sert le dashboard (`ROLE=api`)
- **Service `web`** — dashboard Next.js (dossier racine `web/`, `NEXT_PUBLIC_API_URL` = adresse de l'API),
  https://mail-auto-reply.up.railway.app (depuis le 10/12/2026 ; Vercel n'est plus utilise)

Les deux services Python partent du **meme repo / meme Dockerfile**, seule la variable `ROLE` change.

## 1. Base de donnees

Ajoute le plugin **Postgres** dans le projet. Railway expose `DATABASE_URL`. Reference-la dans les deux services Python (variable partagee). Le code convertit automatiquement `postgres://` en `postgresql://`. Les tables sont creees au demarrage.

Un volume monte sur `/app/data` reste utile pour stocker les pieces jointes (entrantes/sortantes) et les secrets materialises.

## 2. Service worker

- Source : ce repo (Dockerfile detecte)
- Volume : `/app/data`
- Variables : voir liste ci-dessous + `ROLE=worker`
- Une seule instance (evite le double traitement Gmail)

## 3. Service api

- Source : ce repo (meme Dockerfile)
- Volume : `/app/data` (meme volume que le worker si possible, pour les pieces jointes)
- Variables : les memes + `ROLE=api`
- Railway fournit `PORT` automatiquement ; l'API ecoute dessus.

## Variables d'environnement

Communes aux deux services Python :

- `ANTHROPIC_API_KEY`
- `ANTHROPIC_MODEL` (par defaut `claude-sonnet-5`)
- `ANTHROPIC_ENABLE_THINKING` (optionnel)
- `DATABASE_URL` (du plugin Postgres)
- `DATA_DIR=/app/data`
- `SECRETS_DIR=/app/data/runtime_secrets`
- `POLL_INTERVAL_SECONDS`
- `DEFAULT_REPLY_LANGUAGE`
- `DEFAULT_SIGNATURE`

Comptes Gmail (mono-compte legacy) :

- `GMAIL_CREDENTIALS_BASE64` (ou `GMAIL_CREDENTIALS_JSON`)
- `GMAIL_TOKEN_BASE64` (ou `GMAIL_TOKEN_JSON`)
- `GMAIL_QUERY`

Comptes Gmail (multi-comptes) :

- `MAIL_ACCOUNTS_JSON` ou `MAIL_ACCOUNTS_BASE64` : liste JSON des comptes (chacun avec son `token_base64` et son `label`). Voir la section « Comptes multiples » du README.

Dashboard / API :

- `DASHBOARD_EMAIL` : identifiant de connexion
- `DASHBOARD_PASSWORD` : mot de passe
- `SESSION_SECRET` : longue chaine aleatoire (signature des sessions)
- `FRONTEND_ORIGIN` : URL exacte du dashboard (pour le CORS), ex. `https://mon-dashboard.vercel.app`
- `ROLE` : `worker` sur le service worker, `api` sur le service api

## OAuth Gmail

Railway ne peut pas ouvrir de navigateur. Le bon flux :

1. faire l'autorisation Gmail localement
2. generer `token.json` (un par adresse)
3. injecter son contenu en base64 dans Railway (`GMAIL_TOKEN_BASE64` ou le `token_base64` du compte)

## Generer les variables base64

```bash
base64 -w 0 credentials.json
base64 -w 0 token.json
```

Si `-w 0` n'est pas supporte :

```bash
base64 credentials.json | tr -d '\n'
```

## Frontend (dashboard)

Le dossier `web/` (Next.js) se deploie separement (Vercel recommande) avec la variable :

- `NEXT_PUBLIC_API_URL` : URL publique du service `api` Railway

## Point d'attention

Ne lance qu'**une seule instance du worker**, sinon double traitement Gmail et doubles envois. L'API peut scaler, mais une instance suffit largement.

## Routines (digest)

`GET /api/digest` sert un resume en lecture seule au hub Routines (contrat de digest v1).
Variables, sur le service **api** seulement (le worker n'en a besoin d'aucune) :

- `ROUTINES_DIGEST_KEY` : cle dediee, 32 caracteres au moins (64 en pratique), differente de
  `SESSION_SECRET`. Generee hors du depot, gardee dans le gestionnaire de mots de passe, posee
  depuis le tableau de bord Railway, jamais ecrite dans un fichier. Absente ou invalide : la route
  repond `503 {"code":"digest_non_configure"}` (c'est aussi le retour arriere : vider la variable).
- `ROUTINES_DIGEST_KEY_SUIVANTE` : facultative, seconde cle acceptee pendant une rotation.

La cle passe uniquement par l'en-tete `Authorization: Bearer`, jamais dans l'URL (les URL
finissent dans les journaux d'acces). La table `worker_heartbeats` (trace du worker lue par le
digest) est creee automatiquement au demarrage (`create_all`), sans migration manuelle.

Avant tout redeploiement : les dependances sont epinglees dans `requirements.txt` (versions
testees en Python 3.11). Tests : `python -m pip install -r requirements.txt -r requirements-dev.txt`
puis `python -m pytest -q`.
