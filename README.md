# Retreat Slice

A fractional real estate investment platform that democratizes access to premium real estate by allowing retail investors to own shares in high-value properties.

## Overview

Retreat Slice enables investors to participate in real estate ownership with investments starting as low as ₹10,000. The platform provides a complete ecosystem for property discovery, investment, portfolio management, and secondary market trading.

## Features

### For Investors

- **Property Marketplace** - Browse curated properties with smart filters (location, price, ROI, property type)
- **Investment Calculator** - Real-time financial projections and returns analysis
- **Portfolio Dashboard** - Track investments, returns, and performance metrics
- **Share Trading** - Buy and sell shares on the secondary marketplace
- **Watchlist** - Track properties of interest
- **Transaction History** - Detailed records of all activities
- **Passive Income Tracking** - Monitor dividends and rental returns

### For Administrators

- **Property Management** - List and manage properties
- **User Management** - KYC verification and tier management
- **Trading Controls** - Oversee share trading operations
- **Analytics Dashboard** - User engagement and platform metrics
- **Support System** - Ticket management for user inquiries
- **AI Analysis** - Property notes analysis powered by Gemini AI

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React 18, TypeScript 5.8 |
| Build Tool | Vite 5.4 |
| Styling | Tailwind CSS 3.4, shadcn/ui |
| State Management | React Query, React Context |
| Forms | React Hook Form, Zod |
| Backend | Supabase (PostgreSQL + Auth) |
| AI | Google Generative AI (Gemini) |
| Animations | Framer Motion |
| Icons | Lucide React |

## Getting Started

### Prerequisites

- Node.js 18+ (or Bun)
- npm, yarn, or bun package manager

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd equity-leap

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Start the development server
npm run dev
```

The application will be available at `http://localhost:8080`.

### Environment Variables

Create a `.env` file with the following variables:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_GEMINI_API_KEY=your_gemini_api_key
```

#### Feature Flags

```env
VITE_FEATURE_SECONDARY_MARKET=true    # Enable share trading
VITE_FEATURE_TRADING_UI=true          # Show trading buttons
VITE_FEATURE_TRIAL_ENFORCEMENT=true   # Enable 14-day trial gating
VITE_FEATURE_NOTIFICATIONS=true       # Enable notification system
VITE_FEATURE_ANALYTICS=true           # Enable user analytics
```

## Project Structure

```
src/
├── pages/                  # Page components
│   ├── admin/             # Admin panel pages
│   ├── dashboard/         # User dashboard pages
│   └── waitlist/          # Waitlist user pages
├── components/            # Reusable UI components
│   ├── ui/               # shadcn/ui components
│   ├── trading/          # Trading-specific components
│   └── admin/            # Admin-specific components
├── services/              # Business logic services
│   └── infrastructure/   # Resilience patterns (circuit breaker, retry)
├── hooks/                 # Custom React hooks
├── contexts/              # React Context providers
├── lib/                   # Utility libraries
├── utils/                 # Helper functions
├── integrations/          # External service integrations
├── config/                # Configuration files
└── assets/                # Static assets
```

## User Tiers

| Tier | Description | Access Level |
|------|-------------|--------------|
| Waitlist Player | Early access users | Limited dashboard |
| Explorer | Free trial users | Basic features (14 days) |
| Small Investor | Paid tier (₹25L-₹50L) | Full platform access |
| Large Investor | Premium tier (₹50L+) | All features + priority support |

## Key Workflows

### Investment Process

1. User browses property marketplace
2. Selects property and number of shares
3. Funds are locked in escrow
4. Shares are allocated to user portfolio
5. Confirmation and receipt generated

### Share Trading

1. Sellers create sell orders
2. Buyers browse available shares
3. Instant purchase creates hold
4. Seller confirms transaction
5. Atomic settlement completes transfer

## Available Scripts

```bash
# Development
npm run dev           # Start dev server on port 8080

# Build
npm run build         # Build for production
npm run preview       # Preview production build

# Code Quality
npm run lint          # Run ESLint
npm run type-check    # TypeScript type checking
```

## Deployment

### Docker

```bash
# Build and run with Docker Compose
docker-compose up --build

# Or build manually
docker build -t retreat-slice .
docker run -p 80:80 retreat-slice
```

### Production Build

```bash
npm run build
# Output in dist/ directory, serve with any static file server
```

## Routes

### Public

| Route | Description |
|-------|-------------|
| `/` | Landing page |
| `/properties` | Property marketplace |
| `/tira-agreement` | TIRA Agreement |

### Authenticated

| Route | Description |
|-------|-------------|
| `/dashboard` | Main investor dashboard |
| `/dashboard/wallet` | Wallet and balance |
| `/dashboard/transactions` | Transaction history |
| `/dashboard/watchlist` | Tracked properties |
| `/trading` | Share trading platform |
| `/invest/:id` | Property investment flow |
| `/kyc` | KYC verification |

### Admin

| Route | Description |
|-------|-------------|
| `/admin` | Admin dashboard |
| `/admin/users` | User management |
| `/admin/kyc` | KYC review |
| `/admin/properties` | Property management |
| `/admin/share-trading` | Trading controls |
| `/admin/support` | Support tickets |

## Contributing

1. Create a feature branch from `main`
2. Make your changes
3. Run linting and type checks
4. Submit a pull request

## License

Proprietary - All rights reserved.
