# Contributing

## Setup
```bash
npm install
cp .env.local.example .env.local   # then fill in your Supabase values
npm run dev
```

## Workflow
1. Branch from `main` using `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`, `test/<topic>` or `ci/<topic>`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
3. Run the checks before pushing:
```bash
npm run typecheck
npm run build
npm run check:links
```
4. Open a pull request into `main` using the template. CI must pass and review comments (including CodeRabbit's) should be addressed before merging.

## Tests
- CI runs type-checking, a production build and a link check on every PR.
- Add tests alongside new logic where practical.

## Security
Never commit `.env*` files, credentials or database dumps. Report vulnerabilities privately rather than in a public issue.
