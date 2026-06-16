# GitHub OAuth

A Node.js app demonstrating the full GitHub OAuth authorization code flow with JWT-based session management.

## How It Works

1. User clicks "Login with GitHub" — redirected to GitHub's authorization page
2. GitHub redirects back with a temporary code
3. Server exchanges the code for an access token, then fetches the user's GitHub profile
4. User is found or created in the local database with their GitHub profile data stored
5. Server issues a signed JWT; client stores it in `localStorage` for subsequent authenticated requests

## Features

- Full OAuth 2.0 authorization code flow
- JWT authentication for protected API routes
- UUID primary keys for user records
- GitHub profile data persisted as JSON
- Environment variable pattern for secrets (no credentials in source)

## Tech Stack

**Backend:** Node.js, Express, EJS  
**Database:** PostgreSQL via Sequelize ORM  
**Auth:** GitHub OAuth, JSON Web Tokens (jsonwebtoken), Axios

## Getting Started

```bash
git clone <repo-url>
cd github-oauth
npm install
```

Create a GitHub OAuth App at [github.com/settings/developers](https://github.com/settings/developers) and set:

```
client_id=your_github_client_id
client_secret=your_github_client_secret
JWT=your_jwt_secret
DATABASE_URL=postgres://localhost/acme_db
```

Export these via a `secrets.js` file (excluded from git) or as environment variables, then:

```bash
createdb acme_db
node server.js
```

App runs at `http://localhost:3000`
