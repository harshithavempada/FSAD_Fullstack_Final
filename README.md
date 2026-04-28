# 🎓 ResearchHub — Academic Research Collaboration Platform
## Full Stack: React + Spring Boot + MySQL

---

## 📁 Project Structure

```
ResearchHub/
├── research-frontend/     ← React (Vite + TypeScript + Tailwind)
└── research-backend/      ← Spring Boot (Java 17 + MySQL)
```

---

## 🚀 QUICK START

### Step 1 — MySQL Setup (MySQL Workbench)
```sql
CREATE DATABASE researchhub_db;
```
That's it. Hibernate will auto-create all 6 tables on first run.

### Step 2 — Backend Setup (Eclipse)
1. **File → Import → Maven → Existing Maven Projects** → select `research-backend/`
2. Open `src/main/resources/application.properties`
3. Change:
   ```properties
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```
4. **Run** `BackendApplication.java` as Java Application
5. Backend starts at: `http://localhost:8080`

### Step 3 — Frontend Setup (VS Code)
```bash
cd research-frontend
npm install
npm run dev
```
Frontend starts at: `http://localhost:3000`

---

## 🗄️ DATABASE TABLES (Auto-Created by Hibernate)

| Table             | Description                              |
|-------------------|------------------------------------------|
| `users`           | All user accounts (Admin & Researcher)   |
| `projects`        | Research projects                        |
| `project_members` | Many-to-many: projects ↔ users           |
| `documents`       | Uploaded files linked to projects        |
| `messages`        | Group (project) and direct messages      |
| `milestones`      | Project milestones with status tracking  |

---

## 🔐 API ENDPOINTS

### Auth (Public)
| Method | URL                   | Description        |
|--------|-----------------------|--------------------|
| POST   | /api/auth/register    | Register new user  |
| POST   | /api/auth/login       | Login → get JWT    |
| GET    | /api/auth/me          | Get current user   |

### Projects
| Method | URL                              | Role     |
|--------|----------------------------------|----------|
| GET    | /api/projects                    | All      |
| GET    | /api/projects/{id}               | All      |
| GET    | /api/projects/my                 | All      |
| POST   | /api/projects                    | Admin    |
| PUT    | /api/projects/{id}/status        | Admin    |
| POST   | /api/projects/{id}/members/{uid} | Admin    |
| DELETE | /api/projects/{id}               | Admin    |

### Documents
| Method | URL                              | Role     |
|--------|----------------------------------|----------|
| GET    | /api/documents/project/{id}      | All      |
| POST   | /api/documents/upload            | All      |
| GET    | /api/documents/download/{id}     | All      |
| DELETE | /api/documents/{id}              | Admin    |

### Messages
| Method | URL                              | Role     |
|--------|----------------------------------|----------|
| GET    | /api/messages/project/{id}       | All      |
| GET    | /api/messages/direct/{userId}    | All      |
| POST   | /api/messages                    | All      |

### Milestones
| Method | URL                              | Role     |
|--------|----------------------------------|----------|
| GET    | /api/milestones/project/{id}     | All      |
| POST   | /api/milestones                  | Admin    |
| PUT    | /api/milestones/{id}/status      | All      |
| DELETE | /api/milestones/{id}             | Admin    |

### Users
| Method | URL                | Role     |
|--------|--------------------|----------|
| GET    | /api/users         | Admin    |
| GET    | /api/users/{id}    | All      |
| PUT    | /api/users/profile | All      |
| DELETE | /api/users/{id}    | Admin    |

---

## 🧪 TESTING WITH POSTMAN

### 1. Register
```json
POST http://localhost:8080/api/auth/register
{
  "fullName": "Dr. Jane Smith",
  "email": "jane@uni.edu",
  "password": "password123",
  "institution": "MIT",
  "domain": "Quantum Computing",
  "role": "Researcher"
}
```

### 2. Login
```json
POST http://localhost:8080/api/auth/login
{
  "email": "jane@uni.edu",
  "password": "password123"
}
```
Copy the `token` from the response.

### 3. Use Token
Add header to all subsequent requests:
```
Authorization: Bearer <your_token_here>
```

---

## 🌐 DEPLOYMENT

### Backend → Railway
1. Push `research-backend/` to GitHub
2. [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Add MySQL plugin in Railway
4. Set environment variables in Railway dashboard:
   ```
   SPRING_DATASOURCE_URL=jdbc:mysql://<host>:<port>/railway
   SPRING_DATASOURCE_USERNAME=root
   SPRING_DATASOURCE_PASSWORD=<railway_password>
   APP_JWT_SECRET=YourStrongProductionSecret256BitsLong!
   ```
5. Note your Railway URL: `https://xxx.up.railway.app`

### Frontend → Vercel
1. Push `research-frontend/` to GitHub
2. [vercel.com](https://vercel.com) → Import → select repo
3. Set environment variable:
   ```
   VITE_API_URL=https://xxx.up.railway.app/api
   ```
4. Deploy

### After Deploying Both
Update `research-backend/src/main/java/com/researchhub/backend/config/CorsConfig.java`:
```java
config.setAllowedOrigins(List.of(
    "http://localhost:3000",
    "https://your-actual-app.vercel.app"   // ← your Vercel URL
));
```
Redeploy the backend.

---

## 🔧 KEY FILES TO KNOW

| File | Purpose |
|------|---------|
| `backend/.../config/CorsConfig.java` | CORS — add your Vercel URL here |
| `backend/.../config/SecurityConfig.java` | JWT auth, route permissions |
| `backend/resources/application.properties` | DB credentials, JWT secret |
| `frontend/src/services/api.ts` | All API calls from React |
| `frontend/src/context/AuthContext.tsx` | Global auth state |
| `frontend/.env` | `VITE_API_URL` for local dev |
| `frontend/.env.production` | `VITE_API_URL` for Vercel |

---

## ⚠️ IMPORTANT NOTES

1. **First run**: Use `spring.jpa.hibernate.ddl-auto=create` once to create tables, then switch to `update`
2. **JWT Secret**: Change the secret in `application.properties` before deploying to production
3. **File Uploads**: The `uploads/` folder is created automatically in the backend root
4. **CORS**: Always add your deployed frontend URL to `CorsConfig.java`
5. **Passwords**: Stored as BCrypt hashes — never plain text
