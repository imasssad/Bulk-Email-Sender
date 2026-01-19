# Bulk Email Sender

A powerful, self-hosted bulk email sending system with multi-account support, email sequences, tracking, and analytics.

## Features

- **Multi-Account Sending**: Connect multiple email accounts with automatic rate limiting
- **Email Sequences**: Create multi-step campaigns with automated follow-ups
- **Tracking**: Open tracking, click tracking, reply detection
- **Lead Management**: Import leads via CSV, organize into lists
- **Analytics Dashboard**: Real-time campaign performance metrics
- **Warmup System**: Gradual ramp-up for new email accounts
- **Unsubscribe Handling**: Automatic unsubscribe link generation and processing

## Tech Stack

- **Backend**: FastAPI (Python)
- **Frontend**: Next.js 14 (React)
- **Database**: PostgreSQL
- **Queue**: Redis (optional)

## Quick Start

### Option 1: Docker (Recommended)

```bash
# Clone and enter directory
cd bulk-email-sender

# Start all services
docker-compose up -d

# Access the app
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000
# API Docs: http://localhost:8000/docs
```

### Option 2: Manual Setup

#### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL 15+

#### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export DATABASE_URL="postgresql://user:password@localhost:5432/bulk_email_sender"
export BASE_URL="http://localhost:8000"

# Run migrations (tables auto-create on startup)
# Start the server
uvicorn app.main:app --reload --port 8000
```

#### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Set environment variables
export NEXT_PUBLIC_API_URL="http://localhost:8000"

# Start development server
npm run dev
```

## Configuration

### Email Account Setup

1. Go to **Accounts** in the dashboard
2. Click **Add Account**
3. Enter SMTP details:

| Provider | SMTP Host | Port | Notes |
|----------|-----------|------|-------|
| Gmail | smtp.gmail.com | 587 | Use App Password |
| Outlook | smtp.office365.com | 587 | |
| Zoho | smtp.zoho.com | 587 | |
| Amazon SES | email-smtp.{region}.amazonaws.com | 587 | |

#### Gmail App Password Setup
1. Enable 2FA on your Google account
2. Go to Google Account → Security → App Passwords
3. Generate a new app password for "Mail"
4. Use this password (not your regular password)

### Environment Variables

#### Backend (.env)
```
DATABASE_URL=postgresql://user:password@localhost:5432/bulk_email_sender
REDIS_URL=redis://localhost:6379/0
BASE_URL=http://localhost:8000
SECRET_KEY=your-secret-key-here
```

#### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## Usage Guide

### 1. Add Email Accounts

- Add 2-3 email accounts for redundancy
- Each account has daily/hourly limits
- New accounts start in "warmup" mode with lower limits

### 2. Import Leads

Upload a CSV file with columns:
- `email` (required)
- `first_name`
- `last_name`
- `company`
- `position`
- `industry`
- `website`

### 3. Create a Campaign

1. Go to **Campaigns** → **New Campaign**
2. Name your campaign
3. Add email steps (sequence):
   - Step 1: Initial outreach (Day 0)
   - Step 2: Follow-up (Day 3)
   - Step 3: Final follow-up (Day 7)
4. Select lead lists to include
5. Configure settings:
   - Sending hours (9 AM - 5 PM recommended)
   - Stop on reply (recommended)
   - Weekend sending

### 4. Email Template Variables

Use these in your subject/body:

| Variable | Description |
|----------|-------------|
| `{{first_name}}` | Lead's first name |
| `{{last_name}}` | Lead's last name |
| `{{company}}` | Company name |
| `{{position}}` | Job title |
| `{{industry}}` | Industry |
| `{{website}}` | Company website |
| `{{unsubscribe_link}}` | Unsubscribe URL |

### 5. Start Campaign

- Click **Start** to begin sending
- Emails are queued and sent according to rate limits
- Monitor progress in real-time

## API Documentation

Full API docs available at `http://localhost:8000/docs`

### Key Endpoints

```
# Accounts
GET    /api/accounts
POST   /api/accounts
POST   /api/accounts/{id}/test

# Leads
GET    /api/leads
POST   /api/leads/upload-csv
GET    /api/leads/lists

# Campaigns
GET    /api/campaigns
POST   /api/campaigns
POST   /api/campaigns/{id}/start
POST   /api/campaigns/{id}/pause
GET    /api/campaigns/{id}/stats

# Analytics
GET    /api/analytics/overview
GET    /api/analytics/daily-stats
```

## Best Practices

### Avoiding Spam Filters

1. **Warm up new accounts**: Start with 10-20 emails/day, gradually increase
2. **Use secondary domains**: Never send cold emails from your main domain
3. **Personalize content**: Use variables, avoid generic templates
4. **Include unsubscribe**: Always include `{{unsubscribe_link}}`
5. **Clean your list**: Remove bounced emails promptly
6. **Send during business hours**: 9 AM - 5 PM in recipient's timezone
7. **Avoid spam trigger words**: "FREE", "Act now", "Limited time"

### Rate Limiting Recommendations

| Account Age | Daily Limit | Hourly Limit |
|-------------|-------------|--------------|
| Week 1 | 10-20 | 5 |
| Week 2 | 20-30 | 10 |
| Week 3 | 30-50 | 15 |
| Week 4+ | 50-100 | 20 |

## Troubleshooting

### "SMTP Authentication Failed"
- Check username/password
- For Gmail: Use App Password, not regular password
- Ensure "Less secure apps" is enabled (if not using App Password)

### "Emails not sending"
- Check if campaign is in "Running" status
- Verify email accounts haven't hit daily limits
- Check logs for error messages

### "Low open rates"
- Subject line may be triggering spam filters
- Sending domain may have poor reputation
- Try different sending times

## Development

### Running Tests
```bash
cd backend
pytest
```

### Database Migrations
Tables are auto-created on startup. For manual migrations:
```bash
alembic upgrade head
```

## License

MIT License - feel free to use for personal or commercial projects.

## Support

For issues and feature requests, please open a GitHub issue.
