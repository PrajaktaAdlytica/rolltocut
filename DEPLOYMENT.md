# Deploy RollToCut on Vercel

1. Sign into Vercel with the GitHub account that can access `PrajaktaAdlytica/rolltocut`.
2. Choose **Add New → Project**, import **rolltocut** and select the target Vercel account/team.
3. Keep **Root Directory** at repository root (`.`). Use **Vite** as the framework.
4. Confirm **Install Command** `npm ci`, **Build Command** `npm run build`, **Output Directory** `dist/client`. These are already specified in `vercel.json`.
5. No environment variables are required for this frontend concept. Click **Deploy**.
6. Open the generated URL. Test `/products/fabric-use-comparison`, `/demo/cases/rtc-001`, `/pilot`, and `/#role-of-ai`; refresh each directly. The included SPA rewrite supports these paths.
7. Optionally open **Project Settings → Domains**, add your domain, and apply the DNS records Vercel displays at your domain registrar. Wait for verification and HTTPS before sharing the domain.

Subsequent pushes to the production branch (`main`) will deploy through the Git integration once connected.

The site remains a concept frontend: sign-in is unconnected, intake creates a local draft, cases and exports are synthetic, and no production equipment is controlled. Deployment does not activate a backend.

Official references: [Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite), [Build configuration](https://vercel.com/docs/builds/configure-a-build).
