# TEDx Ticket Project

This repository contains the codebase for a TEDx event ticketing system, including:

- **Admin Panel** (React, Vite): `tickets-admin-master/tickets-admin-master`
- **Backend API** (Node.js, Express, TypeScript): `tickets-backend-master/tickets-backend-master`
- **User Frontend** (React, Vite): `Tickets-master/Tickets-master`

---

## Project Structure

```
/tedx ticket project
├── tickets-admin-master/
│   └── tickets-admin-master/      # Admin panel (React)
├── tickets-backend-master/
│   └── tickets-backend-master/    # Backend API (Node.js/Express)
├── Tickets-master/
│   └── Tickets-master/            # User-facing frontend (React)
```

---

## Getting Started

### 1. Clone the repository
```sh
git clone https://github.com/jaakshu/Tedx-Tickets-.git
cd "tedx ticket project"
```

### 2. Install dependencies

#### Admin Panel
```sh
cd tickets-admin-master/tickets-admin-master
npm install
```

#### Backend
```sh
cd tickets-backend-master/tickets-backend-master
npm install
```

#### User Frontend
```sh
cd Tickets-master/Tickets-master
npm install
```

### 3. Running the projects

#### Admin Panel
```sh
npm run dev
# Default: http://localhost:3008
```

#### Backend
```sh
npm run dev
# Check backend code for port (commonly 3000 or 5000)
```

#### User Frontend
```sh
npm run dev
# Default: http://localhost:3006
```

---

## Notes
- Make sure to configure environment variables for the backend (see `.env.example`).
- Each project is independent and must be started separately.
- For deployment, refer to each subproject's documentation or scripts.

---

## License
Specify your license here. 