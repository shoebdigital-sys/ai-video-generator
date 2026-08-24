# 📖 Complete Setup Guide

## Prerequisites Checklist
- [ ] Node.js 16+ installed (`node --version`)
- [ ] Python 3.8+ installed (`python --version`)
- [ ] FFmpeg installed (`ffmpeg --version`)
- [ ] Git installed (`git --version`)
- [ ] 10 GB free disk space
- [ ] Stable internet connection

---

## Installation Steps

### 1. Clone Repository
```bash
git clone https://github.com/shoebdigital-sys/ai-video-generator.git
cd ai-video-generator
```

### 2. Install All Dependencies
```bash
# Install root dependencies
npm install

# Install frontend
cd frontend
npm install
cd ..

# Install backend
cd backend
npm install
cd ..

# Install Python dependencies (optional, for advanced features)
cd backend/python
pip install -r requirements.txt
cd ../..
```

### 3. Get API Keys (Free Tier Available)

#### Option A: Quick Setup (Recommended)
1. Go to each service's website
2. Click "Sign Up" (free)
3. Copy API key
4. Add to `.env` file

#### Option B: Services & Keys Needed

| Service | URL | Free Tier | Getting Key |
|---------|-----|-----------|-------------|
| **ElevenLabs** (Voice) | https://elevenlabs.io | 10,000 chars/mo | Dashboard → API Keys |
| **Runway ML** (Videos) | https://runwayml.com | $5 credits | Account → API |
| **Google Cloud** (TTS) | https://cloud.google.com | $300 credits | Console → API Keys |
| **OpenAI** (GPT) | https://openai.com/api | $5 trial | Platform → API Keys |
| **AWS S3** (Storage) | https://aws.amazon.com | 1 year free | Console → IAM Users |

### 4. Configure Environment

```bash
# Copy template
cp .env.example .env

# Edit with your keys
nano .env
# OR
code .env  # VS Code
```

**Minimum Required (.env):**
```env
ELEVENLABS_API_KEY=your_key_here
RUNWAY_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here
DATABASE_URL=postgresql://localhost:5432/ai_video
NODE_ENV=development
```

### 5. Setup Database

```bash
# Install PostgreSQL (if not installed)
# Mac: brew install postgresql
# Ubuntu: sudo apt install postgresql
# Windows: Download from postgresql.org

# Start PostgreSQL
# Mac/Linux: brew services start postgresql
# Windows: net start PostgreSQL

# Create database
createdb ai_video

# Run migrations
cd backend
npm run migrate
cd ..
```

### 6. Start Development Server

```bash
# Terminal 1: Start everything
npm run dev

# OR separate terminals:
# Terminal 1: Frontend
cd frontend && npm run dev

# Terminal 2: Backend
cd backend && npm run dev

# Terminal 3: Python server (optional)
cd backend/python && python server.py
```

### 7. Verify Installation

Open browser: http://localhost:3000

You should see:
- ✅ Login page
- ✅ Dashboard loads
- ✅ No red errors in console

---

## Post-Installation

### Create Admin Account
```bash
# Backend terminal
npm run create-admin -- --email admin@example.com --password password123
```

### Test API Connection
```bash
# Test if backend is running
curl http://localhost:5000/api/health

# Should return: {"status": "ok"}
```

### Generate Test Video
```bash
# Via CLI
node cli.js generate \
  --type text-to-video \
  --prompt "A beautiful sunset" \
  --quality 480p
```

---

## Troubleshooting Setup

### Issue: "Port 3000 already in use"
```bash
# Kill process using port 3000
lsof -i :3000 | grep LISTEN | awk '{print $2}' | xargs kill -9

# OR use different port
PORT=3001 npm run dev
```

### Issue: "Cannot find module 'express'"
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Issue: "PostgreSQL connection failed"
```bash
# Check if PostgreSQL is running
# Mac/Linux: brew services list | grep postgresql
# Start if stopped: brew services start postgresql

# Check connection string in .env
# Default: postgresql://user:password@localhost:5432/ai_video
```

### Issue: "API Key invalid"
```bash
# Verify key format (no extra spaces)
# Check key hasn't expired
# Regenerate key from service dashboard
# Try using API directly: curl -H "Authorization: Bearer KEY"
```

---

## Project Structure

```
ai-video-generator/
├── frontend/                 # React/Next.js UI
│   ├── src/
│   ├── public/
│   └── package.json
├── backend/                  # Node.js/Express API
│   ├── src/
│   ├── python/              # Python microservices
│   └── package.json
├── docs/                     # Documentation
│   ├── api.md
│   ├── examples.md
│   └── voice-guide.md
├── .env.example             # Configuration template
├── docker-compose.yml       # Docker setup
└── README.md               # Main readme
```

---

## Docker Setup (Alternative)

### Quick Start with Docker

```bash
# Build image
docker build -t ai-video-generator .

# Run container
docker run -p 3000:3000 -p 5000:5000 \
  -e ELEVENLABS_API_KEY=your_key \
  -e RUNWAY_API_KEY=your_key \
  ai-video-generator
```

### Using Docker Compose

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

---

## Environment Variables Reference

### Required
```env
ELEVENLABS_API_KEY=          # Voice synthesis
RUNWAY_API_KEY=              # Text-to-video
```

### Recommended
```env
OPENAI_API_KEY=              # GPT/script generation
GOOGLE_TTS_PROJECT_ID=       # Backup TTS
AWS_ACCESS_KEY_ID=           # Media storage
```

### Server
```env
NODE_ENV=development         # development/production
PORT=3000                    # Frontend port
BACKEND_PORT=5000           # Backend port
DATABASE_URL=               # PostgreSQL connection
REDIS_URL=                  # Redis cache
```

### Security
```env
JWT_SECRET=                 # JWT signing key
STRIPE_SECRET_KEY=          # Payments (if using)
```

---

## Next Steps After Setup

1. ✅ **Create First Account**
   - Go to http://localhost:3000
   - Sign up with email

2. ✅ **Generate Test Video**
   - Create simple text-to-video
   - Test voice quality
   - Check output quality

3. ✅ **Explore API**
   - Read [API Documentation](./docs/api.md)
   - Try API endpoints with curl/Postman

4. ✅ **Customize Settings**
   - Adjust voice preferences
   - Set default quality
   - Configure storage

5. ✅ **Deploy (Optional)**
   - Read [Deployment Guide](./docs/deployment.md)
   - Deploy to Heroku/AWS/GCP

---

## Support

- 📖 [Documentation](./docs/)
- 🐛 [GitHub Issues](https://github.com/shoebdigital-sys/ai-video-generator/issues)
- 💬 [Discord Community](https://discord.gg/your-link)
- 📧 Email: support@ai-video-generator.com

---

**You're all set! Happy video generating! 🚀**
