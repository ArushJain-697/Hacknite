# Sicari.works

A job board with a 1950s Las Vegas crime theme. We built it at Hacknite, IIIT Bangalore.

[Live site](https://sicari.works) · [API](https://api.sicari.works) · [Demo video](https://www.youtube.com/watch?v=u5YXOgA7ayc)

**Fixers** post jobs ("heists") and the crew roles they need. **Sicarios** list their skills and apply. There's also a newspaper feed with voting, wanted posters and connections between users.

## Matching

You pick your skills from 20 roles (Hacker, Driver, Safecracker, Cryptographer…). The server scores every open heist and sends the list best fit first:

$$\text{fit score} = \text{round}\left(100 \cdot \frac{|R \cap S|}{|R|}\right)$$

*R* is the roles the heist needs, *S* is your skills. Case doesn't matter, and a heist with no roles scores 0.

When you apply, we save the score. The fixer sees applicants ranked by it and accepts or rejects. You only see the status, never your score. You can apply to a heist once, even if rejected. The browser never sends a score, so it can't be faked.

```mermaid
flowchart TD
    A[Sicario opens heists wall] --> B[Fetch sicario skills]
    B --> C[Fetch every open heist's crew requirements]
    C --> D[Count required roles the sicario has]
    D --> E[fit_score = matched / required × 100]
    E --> F[Sort heists by fit_score, highest first]
    F --> G[Send to client]
    H[Sicario applies] --> I[Recompute fit_score<br/>store on application]
    I --> J[Fixer sees applicants<br/>ORDER BY fit_score DESC]
```

## Stack

React + Vite on the front, Node.js + Express and MySQL 8 on the back, Cloudinary for images (5 MB limit). We self-host the API on an Azure VM with Nginx and PM2, Cloudflare in front, and GitHub Actions for CI/CD.

```mermaid
flowchart LR
    U[Browser] --> CF[Cloudflare<br/>DDoS · SSL · adds x-edge]
    CF --> FE[React + Vite client<br/>sicari.works]
    CF --> NG[Nginx on Azure VM<br/>reverse proxy]
    NG --> API[Express API under PM2<br/>api.sicari.works]
    API --> EG{x-edge header<br/>matches? timing-safe}
    EG -- no --> D[403]
    EG -- yes --> R[Routes → checkRole → Zod → controller]
    R --> DB[(MySQL 8)]
    R --> CL[Cloudinary<br/>images]
```

## Security

- Login is a JWT in an HttpOnly cookie, so page JavaScript can't read it.
- Passwords use bcrypt (12 rounds). Old unhashed ones get upgraded when the user logs in.
- Every protected route checks the role.
- Zod validates request bodies, `sanitize-html` cleans text, and queries are parameterized.
- helmet and a CORS allowlist.
- In production the API only accepts requests with Cloudflare's secret `x-edge` header, so you can't hit the server directly.

## Run it

```bash
git clone https://github.com/ArushJain-697/Hacknite.git && cd Hacknite
```

Backend:

```bash
cd server
npm install
npm run dev      # or npm start for production
```

Frontend:

```bash
cd client
npm install
npm run dev      # or npm run build
```

Create `server/.env`:

```
MYSQLHOST=
MYSQLPORT=3306
MYSQLUSER=
MYSQLPASSWORD=
MYSQLDATABASE=
JWT_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
EDGE_SECRET=          # production only: must match the header Cloudflare adds
PORT=8080
NODE_ENV=production
FRONTEND_URL=https://sicari.works
```

Tables are created on first run. Unless `NODE_ENV` is `production`, the edge check is off and localhost is allowed.

## API

| Method | Route | What it does |
|---|---|---|
| POST | `/api/auth/register` | role: `sicario` or `fixer` |
| POST | `/api/auth/login` | role must match |
| POST | `/api/auth/logout` | clears the cookie |
| POST | `/api/auth/check-user` | does this username exist |
| GET | `/api/auth/me` | logged-in user |
| GET | `/api/posts` | feed with votes and `my_vote` |
| POST | `/api/posts/add` | content, plus optional title and photo |
| POST | `/api/posts/:id/vote` | toggle `1` or `-1` |
| GET / PUT | `/api/sicario/profile` | your profile |
| GET | `/api/sicario/heists` | open heists by fit score |
| POST | `/api/sicario/apply/:heistId` | apply |
| GET | `/api/sicario/applications` | your applications |
| GET / PUT | `/api/fixer/profile` | your profile |
| POST | `/api/fixer/heist/add` | post a heist, up to 3 photos |
| GET | `/api/fixer/heists` | your heists |
| GET | `/api/fixer/heist/:id/applicants` | ranked applicants |
| PATCH | `/api/fixer/application/:id` | `accepted` or `rejected` |
| POST | `/api/connections/request/:userId` | send a request |
| PATCH | `/api/connections/:id/accept` · `/:id/decline` | receiver only |
| DELETE | `/api/connections/:id` | unfriend or withdraw |
| GET | `/api/connections` · `/pending` · `/sent` | accepted, incoming, outgoing |
| GET | `/api/profile/:username` | public profile with connection status and count |

## Folders

```
client/   React app (pages, components, utils)
server/   Express app (routes, controllers, middleware, db)
```

## Team

Ayaan Sharma, Arush Kumar Jain and Yug Porwal.

*Started as random whiteboard scribbles, turned into long "bhai this won't work" debates and somehow ended up as a system that actually does.*
