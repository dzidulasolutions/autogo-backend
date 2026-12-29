# AuTogo — Backend

API back-end d'une plateforme de microfinance inspirée du fonctionnement des institutions togolaises. AuTogo numérise le carnet papier de la collecte de terrain : épargne, tontines à calendrier et crédits avec échéancier, sur plusieurs agences et plusieurs rôles.

**API en ligne (Swagger)** : https://autogo-79vw.onrender.com/api/docs
**Dépôt** : https://github.com/dzidulasolutions/autogo-backend

> L'API est hébergée sur l'offre gratuite de Render : après une période d'inactivité, la première requête peut prendre 30 à 60 secondes (réveil du service).

---

## Sommaire

1. [Fonctionnalités](#fonctionnalités)
2. [Stack technique](#stack-technique)
3. [Architecture](#architecture)
4. [Intégrité financière](#intégrité-financière)
5. [Sécurité](#sécurité)
6. [Rôles et permissions](#rôles-et-permissions)
7. [Aperçu de l'API](#aperçu-de-lapi)
8. [Installation](#installation)
9. [Variables d'environnement](#variables-denvironnement)
10. [Tests et qualité](#tests-et-qualité)
11. [Déploiement et CI/CD](#déploiement-et-cicd)
12. [Choix assumés et limites](#choix-assumés-et-limites)
13. [Structure du projet](#structure-du-projet)

---

## Fonctionnalités

**Authentification et accès**
- Connexion staff (email) avec JWT, refresh token à rotation et détection de réutilisation
- MFA TOTP (Google Authenticator, Authy), sessions actives consultables et révocables
- Vérification email/téléphone, mot de passe oublié par code OTP
- Portail client en lecture seule (téléphone + mot de passe choisi par le client)

**Organisation**
- Multi-agences avec plafond d'approbation de prêt propre à chaque agence
- RBAC granulaire par permission (`ressource:action`)
- Isolation des données : un agent ne voit que son portefeuille, un manager toute son agence, un admin tout

**Clients**
- Numérotation automatique par agence (`LOM-01-000042`)
- Photo et pièce d'identité (upload Cloudinary), dossier complet ou non
- Recherche floue tolérante aux fautes de frappe (index GIN trigram)

**Produits financiers**
- **Épargne** : dépôt, retrait, intérêt mensuel calculé automatiquement
- **Tontine** : calendrier de collecte généré à l'avance, validation par l'agent, rattrapage des jours manqués sans pénalité, clôture avec restitution (collecté moins commission)
- **Crédit** : demande, approbation (plafond par agence), décaissement, échéancier à montants arrondis, remboursement FIFO, détection des retards, rééchelonnement

**Opérationnel**
- Reçus PDF générés automatiquement après chaque transaction
- Carnets PDF (tontine, échéancier de prêt) téléchargeables
- Notifications email (prêt approuvé, échéance en retard, clôture de tontine)
- Tableaux de bord par rôle avec cache Redis, rapports mensuels générés chaque mois
- Journal d'audit sur les actions sensibles
- Paramètres système (taux, commission) modifiables sans redéploiement

---

## Stack technique

| Domaine | Choix |
|---|---|
| Framework | NestJS, TypeScript |
| Base de données | PostgreSQL (Neon), Prisma 7 (adapter `pg`) |
| Cache et files | Redis (Upstash), BullMQ, `@nestjs/schedule` |
| Authentification | JWT, Passport, Argon2, otplib (TOTP) |
| Fichiers et documents | Cloudinary, pdfkit |
| Emails | Resend |
| Documentation | Swagger (OpenAPI) |
| Observabilité | Pino (logs structurés), Terminus (health), Prometheus (`/metrics`) |
| Sécurité HTTP | Helmet, CORS strict, `@nestjs/throttler` |
| Tests | Jest, Supertest |
| Infra | Docker (multi-stage), GitHub Actions, Render |

---

## Architecture

```
Requête HTTP
   │
   ▼
Helmet / CORS / Throttler
   │
   ▼
JwtAuthGuard ──► PermissionsGuard
   │
   ▼
ValidationPipe (DTO class-validator)
   │
   ▼
Controller ──► Service ──► PrismaService ──► PostgreSQL
   │               │
   │               └──► Files BullMQ (Redis) ──► Workers (PDF, rapports, jobs planifiés)
   ▼
TransformInterceptor  /  AuditInterceptor  /  HttpExceptionFilter
```

**Format de réponse unique** :

```json
{ "success": true, "data": {}, "timestamp": "2026-01-01T10:00:00.000Z" }
{ "success": false, "error": { "statusCode": 404, "message": "...", "path": "/..." }, "timestamp": "..." }
```

**Modules** : `auth`, `users`, `branches`, `clients`, `uploads`, `transactions`, `savings`, `tontines`, `loans`, `notifications`, `dashboard`, `settings`, `client-portal`, `health`.

**Tâches planifiées (BullMQ)**

| Job | Fréquence | Rôle |
|---|---|---|
| Intérêt d'épargne | Mensuel | Crédite chaque compte actif, une seule fois par mois |
| Échéances de tontine manquées | Quotidien | Passe `A_COLLECTER` à `MANQUE` |
| Échéances de prêt en retard | Quotidien | Passe `PENDING` à `OVERDUE`, notifie le client |
| Rapports mensuels | Mensuel | Un rapport PDF par agence |

---

## Intégrité financière

C'est le cœur du projet. Tout mouvement d'argent passe par `TransactionsService.createTransaction()`.

- **Idempotence** : chaque opération porte une `idempotencyKey` fournie par l'appelant. Rejouer la même requête renvoie la transaction existante, sans doublon.
- **Atomicité** : la transaction et ses effets (solde, échéances payées, statut du prêt) sont écrits dans un même bloc transactionnel PostgreSQL.
- **Concurrence** : les retraits d'épargne verrouillent la ligne du compte (`SELECT ... FOR UPDATE`). Deux retraits simultanés ne peuvent pas dépasser le solde, ce qui est vérifié par un test sur la vraie base.
- **Pas de suppression** : une transaction ne se supprime jamais, elle s'annule (statut, auteur, date, motif).
- **Montants** : `Decimal(15,2)`, jamais de flottants.
- **Échéanciers lisibles en espèces** : les échéances de prêt sont arrondies au multiple de 50 FCFA, la dernière absorbe le reste pour que le total soit exact.
- **Remboursement FIFO** : un paiement couvre les échéances les plus anciennes en premier et doit correspondre exactement à un nombre entier d'échéances.

---

## Sécurité

- Routes protégées par défaut, ouvertes uniquement via `@Public()`
- Mots de passe hashés avec Argon2, refresh tokens stockés hashés (SHA-256)
- Rotation des refresh tokens : un token déjà consommé qui revient révoque toute la famille de sessions
- Messages d'erreur génériques au login et au mot de passe oublié (pas d'énumération de comptes)
- Une ressource hors périmètre renvoie `404`, pas `403`
- Vérification de l'utilisateur en base à chaque requête (une suspension est immédiate)
- Rate limiting global et ciblé (login 5/min, mot de passe oublié 3/min, opérations financières 10/min)
- Validation stricte des DTO (`whitelist`, `forbidNonWhitelisted`), variables d'environnement validées au démarrage
- Helmet, CORS configurable via `ALLOWED_ORIGINS`
- Journal d'audit (qui, quoi, quand) sur les créations, modifications et suppressions sensibles

---

## Rôles et permissions

| Rôle | Périmètre |
|---|---|
| SuperAdmin / Admin | Toutes les agences, paramètres système, approbation au-dessus du plafond |
| Manager | Son agence, approbation de prêts sous le plafond, rééchelonnement |
| Agent / Caissier | Son portefeuille de clients, collectes, dépôts, retraits, demandes de prêt |
| Comptable | Annulation de transactions |
| Client (portail) | Lecture seule de ses propres prêts, épargne et tontines |

---

## Aperçu de l'API

Documentation interactive complète : `/api/docs`.

| Module | Endpoints principaux |
|---|---|
| Auth | `POST /auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/mfa/*`, `/auth/forgot-password`, `/auth/reset-password`, `GET /auth/sessions` |
| Users | `POST /users`, `GET /users`, `GET /users/me`, `PATCH /users/me/profile`, `GET /roles` |
| Branches | CRUD sur `/branches` |
| Clients | CRUD sur `/clients`, `GET /clients/search?q=`, `GET /clients/:id/profile-complete` |
| Uploads | `POST /uploads` (multipart) |
| Transactions | `POST /transactions`, `GET /transactions`, `PATCH /transactions/:id/cancel` |
| Savings | `POST /savings/accounts`, `/:id/deposit`, `/:id/withdraw` |
| Tontines | `POST /tontines/cycles`, `GET /tontines/cycles/:id/collections`, `PATCH /tontines/collections/:id/validate`, `PATCH /tontines/cycles/:id/close` |
| Loans | `POST /loans`, `/:id/submit`, `/approve`, `/reject`, `/disburse`, `/repay`, `/reschedule`, `GET /loans/:id/schedule` |
| Dashboard | `GET /dashboard/branch-summary`, `/portfolio-at-risk`, `/my-daily-collections`, `POST /dashboard/reports/monthly` |
| Settings | `GET /settings`, `PATCH /settings/:key` |
| Client portal | `POST /client-portal/auth/activate`, `/login`, `GET /client-portal/me`, `/loans`, `/savings`, `/tontines` |
| Santé | `GET /health`, `GET /metrics` |

---

## Installation

**Prérequis** : Node.js 24, un PostgreSQL et un Redis accessibles (Neon et Upstash conviennent), Docker en option.

```bash
git clone https://github.com/dzidulasolutions/autogo-backend.git
cd autogo-backend
npm ci
cp .env.example .env          # puis renseigner les variables
npx prisma generate
npx prisma migrate deploy
npx prisma db seed            # rôles, permissions, compte SuperAdmin, paramètres
npm run start:dev
```

L'API démarre sur `http://localhost:3000`, la documentation sur `http://localhost:3000/api/docs`.

**Docker**

```bash
docker build -t autogo-backend .
docker run -p 3000:3000 --env-file .env -e NODE_ENV=production autogo-backend
```

---

## Variables d'environnement

| Variable | Rôle | Obligatoire |
|---|---|---|
| `NODE_ENV` | `development`, `test` ou `production` | Non |
| `PORT` | Port d'écoute (3000 par défaut) | Non |
| `DATABASE_URL` | Connexion PostgreSQL | Oui |
| `DIRECT_URL` | Connexion PostgreSQL directe | Oui |
| `REDIS_URL` | Redis (`rediss://` pour Upstash) | Oui |
| `JWT_SECRET` | Secret de signature JWT (32 caractères minimum) | Oui |
| `SUPER_ADMIN_EMAIL` | Email du compte créé par le seed | Oui |
| `SUPER_ADMIN_PASSWORD` | Mot de passe du compte seed (12 caractères minimum) | Oui |
| `CLOUD_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SECRET` | Cloudinary | Oui |
| `RESEND_API_KEY` | Envoi d'emails | Oui |
| `ALLOWED_ORIGINS` | Origines CORS autorisées en production, séparées par des virgules | Non |

Les variables sont validées au démarrage : l'application refuse de démarrer si l'une d'elles manque.

---

## Tests et qualité

```bash
npm run test        # tests unitaires
npm run test:e2e    # tests de bout en bout (base réelle)
npm run lint        # ESLint strict avec règles type-aware
npm run build
```

Les tests couvrent notamment :
- le flux d'authentification complet et la détection de réutilisation de refresh token
- l'isolation des données entre agences (liste, consultation directe, recherche)
- l'idempotence des transactions et le fait qu'aucune écriture n'a lieu sur une clé déjà utilisée
- le refus d'un retrait au solde insuffisant et un test de concurrence réel (deux retraits simultanés, un seul doit passer)
- l'amortissement des prêts, l'imputation FIFO, le calcul de restitution de tontine
- l'idempotence du job d'intérêt mensuel
- le comportement fire-and-forget des notifications (un échec d'envoi ne casse jamais l'action métier)

---

## Déploiement et CI/CD

Pipeline GitHub Actions à chaque push : installation, génération du client Prisma, lint, tests, build, puis déploiement automatique sur Render via un deploy hook (branche `main` uniquement).

Le `Dockerfile` est multi-stage (`node:24-alpine`) : compilation dans une première étape, image finale limitée aux dépendances de production.

---

## Choix assumés et limites

- **SMS** : l'adaptateur SMS est un mock. Aucun service gratuit viable pour le Togo n'a été retenu, l'interface est prête pour brancher un fournisseur réel.
- **Emails** : Resend est utilisé avec son domaine de test, qui n'envoie qu'à l'adresse du compte. Un domaine vérifié est nécessaire en production réelle.
- **`/metrics`** est public pour simplifier la démonstration ; en production réelle, il serait protégé.
- **MFA** : pas de codes de secours en cas de perte de l'appareil.
- **Taux et commissions** : valeurs par défaut du seed, modifiables via `/settings`.
- **Portail client** : lecture seule, activation par numéro de téléphone puis choix du mot de passe, sans code de vérification à l'activation.
- **Non inclus** : paiement Mobile Money, GraphQL, temps réel (WebSocket).
- **Compte de démonstration** : à renseigner ici une fois créé (email et mot de passe d'un compte Agent de test).

---

## Structure du projet

```
src/
├── common/          guards, decorators, interceptors, filters, dto partagés
├── config/          validation des variables d'environnement
├── database/        PrismaService
├── modules/
│   ├── auth/
│   ├── users/
│   ├── branches/
│   ├── clients/
│   ├── uploads/
│   ├── transactions/
│   ├── savings/
│   ├── tontines/
│   ├── loans/
│   ├── notifications/   adaptateurs email/SMS, générateurs PDF, processeurs
│   ├── dashboard/       vues SQL, cache, rapports
│   ├── settings/
│   ├── client-portal/
│   └── health/
├── types/
├── setup-app.ts     configuration globale partagée entre main.ts et les tests
└── main.ts
prisma/              schema, migrations, seed
test/                tests e2e
```

---

## Auteur

Projet personnel réalisé en solo comme backend principal de portfolio.
