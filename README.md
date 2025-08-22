# Grammar Corrector

A web application that corrects grammar, rewrites sentences, and converts text to polite/formal/professional tones using AI.

## Features

- ✅ **Grammar Correction** - Fix grammar, spelling, and punctuation
- ✅ **Sentence Rewriting** - Improve clarity and conciseness
- ✅ **Polite & Formal Conversion** - Convert to professional email tone
- ✅ **Professional Tone** - Rewrite for workplace communication
- ✅ **Fast Caching** - Redis-based caching for repeated requests
- ✅ **Rate Limiting** - Built-in protection against API abuse
- ✅ **Modern UI** - Clean, responsive interface

## Tech Stack

- **Frontend**: Next.js 14 + TypeScript + TailwindCSS
- **Backend**: Next.js API Routes (Node.js runtime)
- **AI Service**: Google Gemini Pro API
- **Cache**: Redis (Docker)
- **Validation**: Zod schemas
- **Deployment**: Vercel (Frontend) + Self-hosted (Backend + Redis)

## Quick Start

### Prerequisites

- Node.js 18+
- Docker (for Redis)
- Google Gemini API key

### 1. Clone and Install

```bash
git clone <your-repo>
cd grammer_corrector
npm install
```

### 2. Environment Setup

Create `.env.local` in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
REDIS_URL=redis://:your_password@localhost:6379
CACHE_TTL_SECONDS=86400
```

### 3. Start Redis

```bash
# From project root
docker compose up -d
```

### 4. Run Development Server

```bash
npm run dev
```

Visit `http://localhost:3000`

## API Endpoints

### Health Check
```bash
GET /api/health
```

### Transform Text
```bash
POST /api/transform
Content-Type: application/json

{
  "mode": "grammar" | "rewrite" | "polite_formal" | "professional",
  "text": "Your text here",
  "locale": "en-US" // optional
}
```

**Response:**
```json
{
  "output": "Corrected text",
  "cached": false,
  "latencyMs": 1234,
  "mode": "grammar"
}
```

## Project Structure

```
grammer_corrector/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── health/
│   │   │   │   └── route.ts
│   │   │   └── transform/
│   │   │       └── route.ts
│   │   ├── layout.tsx
│   │   └── page.tsx
│   └── lib/
│       ├── cache.ts      # Redis caching utilities
│       ├── env.ts        # Environment validation
│       ├── gemini.ts     # AI service integration
│       ├── redis.ts      # Redis client
│       └── types.ts      # API schemas and types
├── docker-compose.yml    # Redis container
└── .env.local           # Environment variables
```

## Features Explained

### Caching Strategy
- **Cache Key**: SHA256 hash of mode + locale + text
- **TTL**: 24 hours (configurable)
- **Benefits**: Instant responses for repeated requests

### Rate Limiting
- **Limit**: 10 requests per minute per IP
- **Protection**: Prevents API abuse and cost overruns
- **Storage**: In-memory (resets on server restart)

### Error Handling
- **429**: Rate limit exceeded (user or AI service)
- **401**: Invalid API key
- **500**: General server errors

## Development

### Adding New Modes

1. Update `Mode` type in `src/lib/gemini.ts`
2. Add prompt logic in `buildPrompt()` function
3. Update validation schema in `src/lib/types.ts`

### Testing

```bash
# Health check
curl http://localhost:3000/api/health

# Transform text
curl -X POST http://localhost:3000/api/transform \
  -H "Content-Type: application/json" \
  -d '{"mode":"grammar","text":"He go to office yesterday."}'
```

## Deployment

### Frontend (Vercel)
```bash
npm run build
# Deploy to Vercel
```

### Backend + Redis
- Self-host on VM with Docker
- Use managed Redis service
- Set production environment variables

## Troubleshooting

### Rate Limit Issues
- Check Google Cloud Console quota limits
- Upgrade to paid Gemini API tier
- Use caching for repeated requests

### Redis Connection
```bash
# Check Redis status
docker compose ps
docker compose logs redis

# Test connection
docker exec -it gc_redis redis-cli -a your_password ping
```

### API Key Issues
- Verify `GEMINI_API_KEY` in `.env.local`
- Check Google AI Studio for valid API key
- Ensure billing is enabled for the project

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License - see LICENSE file for details
