# Address Book

Application mobile de gestion de contacts avec React Native (Expo) et une API NestJS, organisée en monorepo.

## Structure du projet

```
apps/
  mobile/          # Application mobile Expo (React Native + TypeScript)
  api/             # API REST NestJS
packages/
  shared/          # Types et DTOs partagés entre le front et le back
```

## Prérequis

- [Node.js](https://nodejs.org/) >= 18
- [pnpm](https://pnpm.io/) >= 9
- [Expo Go](https://expo.dev/go) sur votre téléphone (iOS ou Android) pour tester l'app mobile

## Installation

```bash
pnpm install
```

## Lancer les applications

### Tout en parallèle (mobile + API)

```bash
pnpm dev
```

### Mobile uniquement

```bash
pnpm dev:mobile
```

Expo affiche un QR code dans le terminal. Scannez-le avec :
- **iOS** : l'app Appareil photo
- **Android** : l'app Expo Go

Vous pouvez aussi lancer sur un simulateur :

```bash
pnpm --filter mobile ios       # simulateur iOS
pnpm --filter mobile android   # émulateur Android
pnpm --filter mobile web       # navigateur
```

### API uniquement

```bash
pnpm dev:api
```

L'API démarre sur [http://localhost:3000](http://localhost:3000) par défaut.

## Build

```bash
pnpm build
```

## Package partagé

Le package `@address-book/shared` (dans `packages/shared/`) contient les types TypeScript partagés entre le mobile et l'API : `Contact`, `CreateContactDto`, `UpdateContactDto`.

Pour les utiliser :

```typescript
import { Contact, CreateContactDto } from "@address-book/shared";
```

## Scripts utiles

| Commande | Description |
|---|---|
| `pnpm dev` | Lance toutes les apps en mode développement |
| `pnpm dev:mobile` | Lance uniquement l'app Expo |
| `pnpm dev:api` | Lance uniquement l'API NestJS |
| `pnpm build` | Build tous les packages |
| `pnpm lint` | Lint tous les packages |
| `pnpm --filter api test` | Lance les tests de l'API |
