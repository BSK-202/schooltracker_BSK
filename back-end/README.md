# SchoolTracker — Backend NestJS

API centralisée de gestion du transport scolaire et de suivi en temps réel, consommée par le dashboard web et l'application mobile.

## Responsabilités

- Authentification et gestion des utilisateurs.
- Administration des bus, écoles, trajets et responsables.
- Suivi géographique, simulation et événements Socket.IO.
- Notifications et accès aux données PostgreSQL/PostGIS.

## Technologies

NestJS 11 · TypeScript · TypeORM · PostgreSQL/PostGIS · Socket.IO · JWT/Passport · Jest

## Démarrage

Prérequis : Node.js, npm, PostgreSQL avec PostGIS.

Depuis la racine du dépôt :

```bash
cd back-end
npm ci
npm run start:dev
```

Avant le lancement, configurer la base, les paramètres d'authentification et les variables d'environnement indiquées dans le [README principal](../README.md). Ne pas publier de secrets ou d'informations de géolocalisation personnelles.

## Vérification

```bash
npm run build
npm test
npm run test:e2e
npm run test:cov
```

## Organisation

| Dossier | Rôle |
| :--- | :--- |
| `src/admin/` | Administration |
| `src/auth/` | Authentification |
| `src/user/` | Gestion des utilisateurs |
| `src/tracking/` | Suivi |
| `src/simulation/` | Simulation |
| `src/notifications/` | Notifications |
| `test/` | Tests d'intégration |

Voir le [README principal](../README.md) pour la configuration des trois composants et l'architecture d'ensemble.
