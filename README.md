# Toxow Bajaaj
Driver payments and remaining balance tracker (Somali UI).

## Run locally
- Install Node.js 20+ and npm
- `npm install`
- `npm run dev`

## Build
`npm run build`

## Backend
`backend/index.ts` uses AppDeploy SDK and provides REST API routes:
- GET/POST /api/drivers
- PUT/DELETE /api/drivers/:id
- GET/POST /api/payments
- GET/POST /api/balances

This source ZIP is a starter bundle. Backend database endpoints need AppDeploy backend environment to run.
Live app: https://darawal-ledger-rgjut6.v2.appdeploy.ai/
