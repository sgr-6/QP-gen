# QP-Gen frontend

Next.js 16 + React 19 + Tailwind CSS 4 client for QP-Gen. See the [root README](../README.md) for the full project, the workflow and backend setup.

## Pages

| Route | Page |
| --- | --- |
| `/login` | Email one-time-code sign-in |
| `/` | Main app: data ingestion (question banks, syllabi, notes), templates, paper generation, review and release, by role |
| `/verify` | Public check of a released paper's SHA-256 hash |

## Development

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # static export to out/ (served by Firebase Hosting)
npm run lint
```

Set `NEXT_PUBLIC_API_URL` to the backend URL. It defaults to `http://localhost:5000`.
