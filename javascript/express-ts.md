# Express + TypeScript Setup (`pnpm`)

## 1. Bootstrap Commands
```powershell
mkdir my-express-api
cd my-express-api
pnpm init
pnpm add express cors dotenv
pnpm add -D typescript tsx @types/node @types/express @types/cors
pnpm exec tsc --init
```

## 2. Minimal `tsconfig.json` & Scripts
Ensure `"rootDir": "./src"` and `"outDir": "./dist"` are uncommented in `tsconfig.json`. Add to `package.json`:
```json
"scripts": {
  "dev": "tsx watch src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js"
}
```

## 3. Run Development Server
```powershell
pnpm dev
```
