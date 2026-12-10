# CarChain V2

A full-stack, blockchain-integrated vehicle marketplace built on **Hyperledger Fabric**. Immutable ownership records, verified seller identities, and transparent transaction history to combat vehicle fraud.

```
┌─────────────────────────────────────────────────────────────┐
│                      React Frontend                         │
│                     (port 5173)                             │
└────────────────────────┬────────────────────────────────────┘
                         │ REST API
         ┌───────────────▼──────────────────┐
         │   Express.js Backend             │
         │        (port 9000)               │
         │  MongoDB + Blockchain Gateway    │
         └───────────────┬──────────────────┘
                         │
         ┌───────────────┴──────────────────┐
         │                                  │
    ┌────▼──────┐                  ┌────────▼─────┐
    │ MongoDB   │                  │ Hyperledger  │
    │ (Users,  │                  │ Fabric Peer  │
    │ Listings)│                  │ (Vehicles)   │
    └──────────┘                  └──────────────┘
         │                                  │
         └──────────────┬───────────────────┘
                        │
                  Immutable Ledger
              (Vehicle History, Ownership,
               Status Changes, Transfers)
```

---

## 🚀 Quick Links

- **[Network Setup](./carchain-network/README.md)** — Hyperledger Fabric blockchain configuration
- **[Backend API](./carchain-backend/README.md)** — Express.js REST API, database, Fabric integration
- **[Frontend App](./carchain-frontend/README.md)** — React SPA, user marketplace, admin dashboard

---

## 📋 What is CarChain?

CarChain solves vehicle fraud through blockchain immutability:

✅ **Ownership History** — Every ownership transfer is cryptographically signed and permanent  
✅ **Verified Sellers** — Government IDs verified at registration  
✅ **Transparent Records** — Full transaction history queryable, can't be hidden or altered  
✅ **Fraud Prevention** — Odometer rollbacks, stolen vehicles, forged documents become detectable  

**Use Case**: In Pakistan and similar markets where vehicle title fraud is common, buyers can now verify the complete ownership chain before purchase.

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 19 + Vite + Tailwind CSS | User marketplace, seller dashboard, admin panel |
| **Backend** | Node.js + Express.js | REST API, business logic, Fabric integration |
| **Database** | MongoDB | Users, listings, sales records, audit logs |
| **Blockchain** | Hyperledger Fabric 2.5 | Vehicle records, ownership transfers (immutable) |
| **Storage** | Cloudinary | Car photos, image optimization |
| **Auth** | JWT + bcrypt | Secure authentication, token-based access |
| **Infrastructure** | Docker + Docker Compose | Local dev, containerized deployment |

---

## 📁 Project Structure

```
carChainV2/
│
├── carchain-network/               # Hyperledger Fabric blockchain
│   ├── chaincode/                  # Smart contract (vehicle registry logic)
│   ├── config/                     # Channel, org, policy definitions
│   ├── docker/                     # Docker Compose files (CA, orderer, peers)
│   ├── organizations/              # Cryptographic identities (MSP)
│   └── README.md                   # Blockchain architecture & setup guide
│
├── carchain-backend/               # Express.js REST API
│   ├── src/
│   │   ├── api/                    # REST endpoint handlers
│   │   ├── services/               # Blockchain & Fabric integration
│   │   ├── models/                 # MongoDB schemas (User, Listing, Sale, AuditLog)
│   │   ├── middlewares/            # Auth, audit logging, error handling
│   │   ├── routes/                 # API routes (/users, /vehicles, /listings, /sales, /admin)
│   │   └── configs/                # Fabric & Cloudinary config
│   ├── package.json
│   └── README.md                   # API docs, architecture, env vars
│
├── carchain-frontend/              # React SPA
│   ├── src/
│   │   ├── pages/                  # Full-page components (Home, Browse, Listing, Dashboard, etc.)
│   │   ├── components/             # Reusable UI & feature components
│   │   ├── api/                    # REST client modules (auth, vehicle, listing, sale APIs)
│   │   ├── store/                  # Zustand state management (auth)
│   │   ├── utils/                  # Helpers (formatters, token, constants)
│   │   └── App.jsx                 # Routes & providers
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── README.md                   # Frontend architecture, components, development guide
│
└── README.md                       # This file — project overview & navigation
```

---

## 🏃 Getting Started (5 Minutes)

### Prerequisites

- **Node.js** >= 18
- **Docker** & **Docker Compose**
- **MongoDB Atlas** account (or local MongoDB)
- **Cloudinary** account

### 1. Start the Blockchain Network

```bash
cd carchain-network
docker-compose -f docker/docker-compose-ca.yaml up -d
docker-compose -f docker/docker-compose-network.yaml up -d
```

See **[carchain-network/README.md](./carchain-network/README.md)** for detailed setup.

### 2. Start the Backend API

```bash
cd carchain-backend
cp .env.example .env
# Edit .env with your MongoDB, Cloudinary, and Fabric paths
npm install
npm run dev     # Starts on port 9000
```

See **[carchain-backend/README.md](./carchain-backend/README.md)** for environment variables and API reference.

### 3. Start the Frontend

```bash
cd carchain-frontend
npm install
npm run dev     # Starts on port 5173
```

See **[carchain-frontend/README.md](./carchain-frontend/README.md)** for component architecture and development guide.

### 4. Access the App

- **Frontend**: http://localhost:5173
- **API**: http://localhost:9000/api/v1
- **Admin Panel**: http://localhost:5173/admin (register user with admin role first)

---

## 🔑 Key Features

### For Buyers
- 🔍 Browse verified vehicle listings with blockchain-backed history
- 🛡️ View complete ownership chain before purchase
- ✅ Verify vehicle status (active, stolen, scrapped)
- 💬 Contact sellers in-platform

### For Sellers
- 📝 Register vehicles on immutable ledger
- 📸 Upload car photos (auto-stored on Cloudinary)
- 📊 Track sales, view transaction history
- 🔄 Transfer ownership atomically (blockchain + platform in one action)

### For Admins
- ⚙️ Initialize ledger with seed data
- 📋 Audit logs (all user actions, success/failure, timestamps, IPs)
- 👥 User management & verification
- 🔗 Monitor blockchain transactions

---

## 🔐 Architecture Decisions

**Single Organization** — All participants (users, sellers, admins) in one org. Scales to multiple orgs later.

**Dual Ledgers** — Blockchain stores vehicles (immutable), MongoDB stores marketplace metadata (users, listings). Eventual consistency maintained via audit logs.

**JWT + httpOnly Cookies** — Access tokens in memory (short-lived), refresh tokens in secure cookies (long-lived).

**Audit Logging** — Fire-and-forget, never blocks API. Tracks all state-changing actions with outcomes.

See **[carchain-backend/README.md](./carchain-backend/README.md)** (Section 3: Architecture) for detailed rationale.

---

## 📚 Documentation Structure

Each component has detailed documentation:

| Component | Documentation | Focus |
|-----------|---------------|-------|
| **Blockchain** | [carchain-network/README.md](./carchain-network/README.md) | MSP, channels, orderer, peers, chaincode lifecycle |
| **Backend** | [carchain-backend/README.md](./carchain-backend/README.md) | API endpoints, database schemas, Fabric integration, middleware |
| **Frontend** | [carchain-frontend/README.md](./carchain-frontend/README.md) | Components, routing, state management, authentication flow |

**Start here**: Pick a layer that interests you and dive into its README.

---

## 🧪 Testing Locally

### Smoke Test Flow

1. Register a new user
2. Login
3. Register a vehicle on blockchain
4. Create a marketplace listing
5. Upload car photos
6. View listing detail (verify blockchain badge + history)
7. Complete a sale (transfer ownership on blockchain)
8. Check audit logs in admin panel

All flows should complete without errors, with blockchain transactions visible in history.

---

## 🚀 Production Deployment

### Pre-Launch Checklists

- **[Backend Production Checklist](./carchain-backend/README.md#production-readiness-modifications--additions)** — Security, monitoring, database, Fabric HA
- **[Frontend Production Checklist](./carchain-frontend/README.md#-frontend-production-readiness-checklist)** — Performance, accessibility, security, SEO
- **[Network Production Hardening](./carchain-network/README.md)** — Orderer HA (3+ consenters), TLS, monitoring

### Deployment Path

```
Development (Local Docker)
  ↓
Staging (Cloud VMs: EC2, DigitalOcean, Linode)
  ↓
Production (Kubernetes or managed container service)
```

Each layer's README includes deployment guidance.

---

## 🤝 Contributing

### Code Standards

- **ESLint** — All code must pass linting
- **Git Commits** — Descriptive, atomic commits
- **Branch Names** — `feature/`, `bugfix/`, `chore/` prefixes
- **No Secrets** — `.env` files never committed; use `.env.example` templates

### Development Workflow

```bash
git checkout -b feature/new-feature
# Make changes, test locally
git add .
git commit -m "feat: add new feature"
git push origin feature/new-feature
# Create PR, request review
```

---

## 🐛 Troubleshooting

### Backend won't connect to Blockchain
Check **[carchain-backend/README.md](./carchain-backend/README.md#blockchain-integration)** — verify Fabric network is running, peer endpoint correct, certs exist.

### Frontend shows 401 Unauthorized
JWT token expired or invalid. Backend should auto-refresh. Check browser DevTools Network tab for `/users/refresh-token` call.

### MongoDB connection fails
Verify `MONGODB_URI` in `.env` is correct and MongoDB service is running (Atlas or local).

### Docker containers not starting
Run `docker logs <container-name>` for detailed errors. See `carchain-network/README.md` for network troubleshooting.

---

## 📝 License

ISC License — See individual layer directories for full text.

---

## 📞 Support & Contact

- **Issues**: Create GitHub issue with reproduction steps
- **Email**: Project maintainer contact (add if applicable)
- **Docs**: Refer to layer-specific READMEs for deep dives

---

## 🎯 Roadmap (Post-MVP)

- [ ] Multiple organizations (banks, dealers, auction houses)
- [ ] Insurance provider integration
- [ ] Predictive maintenance alerts
- [ ] IoT vehicle telemetry
- [ ] Mobile app (React Native)
- [ ] Advanced search & recommendations
- [ ] Dispute resolution system

---

**Last Updated**: June 2026 | **Status**: MVP-Ready (2-3 Week Launch)
