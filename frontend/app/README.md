# Serverless Task App: Frontend

React + Vite task board for the [Serverless Task App](../../README.md). It signs users in through the Amazon Cognito Hosted UI (OAuth 2.0 Authorization Code Flow with PKCE) and calls the task API on API Gateway with the user's access token.

## Structure

```text
src/
├── components/   # Kanban board, columns, task cards, modals, toasts, login/logout
├── services/
│   ├── auth.js   # Cognito login/logout URLs and code-for-token exchange
│   └── api.js    # Task API calls with the Authorization header
├── utils/        # PKCE helpers, token storage, user claims
└── data/         # Team member list for the assignee autocomplete
```

## Configuration

The committed [`.env`](.env) holds the production values used by the CI build. None of them are secrets: they end up in the browser bundle anyway, and the PKCE flow needs no client secret.

For local development, override the redirect URIs (and any other value) in `.env.local`, which is git-ignored:

```bash
VITE_COGNITO_REDIRECT_URI=http://localhost:5173
VITE_COGNITO_LOGOUT_URI=http://localhost:5173
```

| Variable | Purpose |
|----------|---------|
| `VITE_API_BASE_URL` | API Gateway invoke URL including the stage |
| `VITE_COGNITO_DOMAIN` | Cognito Hosted UI domain |
| `VITE_COGNITO_CLIENT_ID` | Cognito app client ID (public client) |
| `VITE_COGNITO_REDIRECT_URI` | Where Cognito sends the user after sign-in |
| `VITE_COGNITO_LOGOUT_URI` | Where Cognito sends the user after sign-out |
| `VITE_COGNITO_RESPONSE_TYPE` | `code` (Authorization Code Flow) |
| `VITE_COGNITO_SCOPE` | OAuth scopes, e.g. `openid email profile` |

The redirect and logout URIs must also be listed as allowed callback/sign-out URLs on the Cognito app client.

## Scripts

```bash
npm install
npm run dev       # local dev server at http://localhost:5173
npm run build     # production build into dist/
npm run lint
```

## Deployment

On every push to `main` that touches the frontend, [deploy-frontend.yml](../../.github/workflows/deploy-frontend.yml) builds the app, syncs `dist/` to S3 and invalidates the CloudFront cache. It authenticates to AWS through GitHub OIDC.
