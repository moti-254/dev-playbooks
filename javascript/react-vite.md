# React + Vite + Tailwind CSS v4 Setup

## 1. Bootstrap Commands
```powershell
pnpm create vite@latest my-react-app -- --template react-ts
cd my-react-app
pnpm install
pnpm add -D tailwindcss @tailwindcss/vite
```

## 2. Configure Tailwind CSS v4
1. Update `vite.config.ts`:
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```
2. Replace the contents of `src/index.css` with:
```css
@import "tailwindcss";
```

## 3. Run Development Server
```powershell
pnpm dev
```
