# Next.js Setup (Interactive Router Prompt + Tailwind CSS)

## 1. Bootstrap Command
Run without `--yes` so the CLI prompts you to choose **App Router** (default: Yes) or **Pages Router**:
```powershell
pnpm create next-app@latest my-next-app
cd my-next-app
```

**Recommended Prompt Answers:**
- TypeScript: **Yes**
- Linter: **ESLint** (or Biome)
- Tailwind CSS: **Yes** (built-in)
- `src/` directory: **Yes**
- App Router: **Yes** *(Press Enter for default, or choose No for Pages Router)*
- Customize import alias: **No** (`@/*`)

## 2. Run & Lint
```powershell
pnpm dev
pnpm exec eslint .
```
