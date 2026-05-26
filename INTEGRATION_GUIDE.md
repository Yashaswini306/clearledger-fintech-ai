# 🔌 ClearLedger AI - Database & API Integration Guide

This guide explains how to integrate ClearLedger AI with real databases and API services.

## 📋 Table of Contents
1. [Database Setup](#database-setup)
2. [Backend API Setup](#backend-api-setup)
3. [AI Engine Setup](#ai-engine-setup)
4. [API Keys Configuration](#api-keys-configuration)
5. [Deployment](#deployment)

---

## 🗄️ Database Setup

### Option 1: Supabase (Recommended for Hackathons)

1. **Create Supabase Project**
   - Go to [supabase.com](https://supabase.com)
   - Create new project
   - Note your database URL

2. **Configure Environment**
   ```bash
   DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres"
   ```

3. **Run Migrations**
   ```bash
   cd server
   npx prisma db push
   npx prisma db seed
   ```

### Option 2: Neon (Serverless PostgreSQL)

1. **Create Neon Database**
   - Go to [neon.tech](https://neon.tech)
   - Create project
   - Copy connection string

2. **Configure**
   ```bash
   DATABASE_URL="postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/neondb"
   ```

### Option 3: Local PostgreSQL

```bash
# Install PostgreSQL
docker run --name clearledger-db \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=clearledger \
  -p 5432:5432 \
  -d postgres:15

# Set URL
DATABASE_URL="postgresql://postgres:password@localhost:5432/clearledger"
```

---

## 🚀 Backend API Setup

### 1. Install Dependencies

```bash
cd server
npm install
```

### 2. Environment Configuration

Create `server/.env`:
```env
DATABASE_URL="your-database-url"
JWT_SECRET="generate-strong-secret-here"
REDIS_URL="redis://localhost:6379"
PORT=5000
NODE_ENV=development
```

### 3. Generate Prisma Client

```bash
npx prisma generate
```

### 4. Run Database Migrations

```bash
npx prisma db push
```

### 5. Seed Database (Optional)

```bash
npx prisma db seed
```

### 6. Start Server

```bash
npm run dev
```

API will be available at `http://localhost:5000`

---

## 🤖 AI Engine Setup

### 1. Install Python Dependencies

```bash
cd ai-engine
pip install -r requirements.txt
```

Create `requirements.txt`:
```
fastapi==0.104.1
uvicorn==0.24.0
python-multipart==0.0.6
numpy==1.24.3
scikit-learn==1.3.0
python-dotenv==1.0.0
openai==1.3.0
google-generativeai==0.3.0
```

### 2. Configure API Keys

Create `ai-engine/.env`:
```env
OPENAI_API_KEY=sk-your-key-here
GEMINI_API_KEY=your-gemini-key
```

### 3. Start AI Service

```bash
python main.py
```

AI Engine will run at `http://localhost:8000`

---

## 🔑 API Keys Configuration

### Required API Keys

#### 1. OpenAI API (for AI Assistant)
- Go to [platform.openai.com](https://platform.openai.com)
- Create API key
- Add to `.env`: `OPENAI_API_KEY=sk-...`
- Cost: ~₹0.17 per chat message

#### 2. Google Gemini (Alternative)
- Go to [makersuite.google.com](https://makersuite.google.com)
- Get API key
- Add to `.env`: `GEMINI_API_KEY=...`
- Free tier available

#### 3. Cloudinary (for Receipt Uploads)
- Go to [cloudinary.com](https://cloudinary.com)
- Create account
- Get credentials from dashboard
- Add to `.env`:
  ```
  CLOUDINARY_CLOUD_NAME=xxx
  CLOUDINARY_API_KEY=xxx
  CLOUDINARY_API_SECRET=xxx
  ```

#### 4. Stripe (for Payments)
- Go to [stripe.com](https://stripe.com)
- Get test keys from dashboard
- Add to `.env`:
  ```
  STRIPE_SECRET_KEY=sk_test_...
  STRIPE_PUBLISHABLE_KEY=pk_test_...
  ```

---

## 🔄 Connecting Frontend to Backend

### 1. Update Frontend Environment

Create `.env.local` in root:
```env
VITE_API_URL=http://localhost:5000/api
VITE_AI_API_URL=http://localhost:8000
```

### 2. Update Store to Use Real API

Edit `src/store/useStore.ts`:

```typescript
import { transactionsAPI, authAPI } from '../lib/api';

// Replace mock data with API calls
const useStore = create((set, get) => ({
  // ... existing state
  
  // Fetch transactions from API
  fetchTransactions: async () => {
    try {
      const data = await transactionsAPI.getAll();
      set({ transactions: data.transactions });
    } catch (error) {
      console.error('Failed to fetch transactions:', error);
    }
  },
  
  // Add transaction via API
  addTransaction: async (transaction) => {
    try {
      const newTx = await transactionsAPI.create(transaction);
      set(state => ({
        transactions: [newTx, ...state.transactions]
      }));
    } catch (error) {
      console.error('Failed to add transaction:', error);
    }
  },
}));
```

### 3. Update Components

In your components, call the API:

```typescript
const { fetchTransactions } = useStore();

useEffect(() => {
  fetchTransactions();
}, []);
```

---

## 🐳 Docker Deployment

### Quick Start with Docker Compose

```bash
# 1. Create .env file with your API keys
cp .env.example .env
# Edit .env with your keys

# 2. Start all services
docker-compose up -d

# 3. Run migrations
docker-compose exec api npx prisma db push

# 4. Access application
# Frontend: http://localhost:3000
# API: http://localhost:5000
# AI Engine: http://localhost:8000
```

---

## ☁️ Cloud Deployment

### Vercel (Frontend)

1. Push code to GitHub
2. Import to Vercel
3. Add environment variables:
   - `VITE_API_URL`
   - `VITE_AI_API_URL`
4. Deploy

### Railway (Backend)

1. Create new project
2. Connect GitHub repo
3. Select `server` folder
4. Add environment variables
5. Add PostgreSQL plugin
6. Deploy

### Render (AI Engine)

1. Create Web Service
2. Connect repo
3. Select `ai-engine` folder
4. Build command: `pip install -r requirements.txt`
5. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
6. Add environment variables

---

## 🔐 Security Checklist

- [ ] Change JWT_SECRET to strong random string
- [ ] Use environment variables for all secrets
- [ ] Enable HTTPS in production
- [ ] Set up CORS properly
- [ ] Implement rate limiting
- [ ] Use parameterized queries (Prisma does this)
- [ ] Hash passwords with bcrypt
- [ ] Validate all inputs with Zod
- [ ] Set up Redis for session management
- [ ] Enable 2FA for admin accounts

---

## 📊 Database Schema Overview

### Key Tables:
- **users** - User accounts and profiles
- **transactions** - All financial transactions
- **budgets** - User budget limits
- **fraud_alerts** - Fraud detection results
- **ai_insights** - AI-generated insights
- **receipts** - Uploaded receipt images
- **notifications** - User notifications

View full schema in `prisma/schema.prisma`

---

## 🧪 Testing the Integration

### 1. Test Database Connection
```bash
cd server
npx prisma studio
# Opens GUI at http://localhost:5555
```

### 2. Test API Endpoints
```bash
# Health check
curl http://localhost:5000/health

# Register user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@test.com","password":"password123"}'
```

### 3. Test AI Engine
```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/detect-fraud \
  -H "Content-Type: application/json" \
  -d '{"transaction":{"amount":5000,"type":"expense","category":"shopping","description":"Test"}}'
```

---

## 🚨 Troubleshooting

### Database Connection Issues
- Check DATABASE_URL format
- Ensure PostgreSQL is running
- Verify firewall settings

### API Not Responding
- Check if server is running on correct port
- Verify CORS settings
- Check logs: `docker-compose logs api`

### AI Engine Errors
- Verify API keys are set
- Check Python dependencies installed
- Review logs: `docker-compose logs ai-engine`

---

## 📚 Additional Resources

- [Prisma Documentation](https://prisma.io/docs)
- [FastAPI Documentation](https://fastapi.tiangolo.com)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Supabase Docs](https://supabase.com/docs)

---

## 🎉 You're Ready!

Your ClearLedger AI is now connected to real databases and APIs. The app will:
- ✅ Store data persistently in PostgreSQL
- ✅ Authenticate users with JWT
- ✅ Detect fraud with AI models
- ✅ Generate insights with OpenAI/Gemini
- ✅ Process receipts with OCR
- ✅ Scale with Redis caching

Happy coding! 🚀
