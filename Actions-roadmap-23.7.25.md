# TO DO:

## 1. Documentation & Onboarding
- [ ] **Enhance README**  
  - Add screenshot/GIF of the running app  
  - Detail any environment-vars or API keys  
  - Describe each module’s purpose (Links, Planner, Todos, IdeaBoard)  
- [ ] **Add Licensing & Governance**  
  - Add `LICENSE` (e.g. MIT or Apache-2.0)  
  - Add `CODE_OF_CONDUCT.md`  

## 2. Code Organization
- [ ] **Restructure `src/`**  
  - Create feature folders under `src/components/`  
  - Co-locate JSX, styling, and tests per component  
- [ ] **Static Assets**  
  - Move non-JS assets to `src/assets/`  
  - Keep `public/` minimal  

## 3. Dev Tooling & Quality
- [ ] **Linters & Formatters**  
  - Install & configure ESLint + Prettier  
- [ ] **Type Safety** *(optional)*  
  - Migrate to TypeScript  
- [ ] **Testing**  
  - Set up Jest + React Testing Library  
  - Write smoke tests for core modules  

## 4. CI/CD & Dependency Management
- [ ] **GitHub Actions**  
  - Workflow: `npm ci && npm test && npm run build` on PR → `main`  
- [ ] **Dependabot**  
  - Enable automatic dependency-update PRs  

## 5. Deployment & Monitoring
- [ ] **Choose Deployment**  
  - GitHub Pages (`gh-pages`) **or** Vercel  
- [ ] **Custom Domain**  
  - Point `workspaces.ai` via CNAME  
- [ ] **Performance Monitoring**  

---

