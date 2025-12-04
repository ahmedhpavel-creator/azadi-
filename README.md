# আজাদী সমাজ কল্যাণ সংঘ (Azadi Social Welfare Organization) - NGO Web Application

A comprehensive bilingual (Bengali/English) web application for managing an NGO with donations, events, gallery, members directory, and full admin capabilities.

## Quick Start

### Prerequisites
- Node.js 18+ (download from [nodejs.org](https://nodejs.org))
- npm or yarn package manager
- PostgreSQL database (local or hosted)

### Installation & Development

```bash
# 1. Clone or extract the project
cd azadi-ngo

# 2. Install dependencies
npm install

# 3. Create environment file
cp .env.example .env

# 4. Update .env with your database and configuration
# Edit .env and add:
# - DATABASE_URL: your PostgreSQL connection string
# - SESSION_SECRET: a random secret key
# - NODE_ENV: set to "development" or "production"

# 5. Start development server
npm run dev
```

The application will be available at `http://localhost:5000`

### Production Build

```bash
# Build for production
npm run build

# Start production server
npm start
```

## Environment Variables

Create a `.env` file in the project root with the following variables:

```env
# PostgreSQL Database Connection
DATABASE_URL=postgresql://username:password@localhost:5432/azadi_ngo

# Session Secret (generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
SESSION_SECRET=your-random-secret-key

# Frontend API URL
VITE_API_URL=https://yourdomain.com

# Node Environment
NODE_ENV=production
```

## Database Setup

### First Time Setup

```bash
# Push schema to database
npm run db:push
```

### Database Credentials

Default admin credentials for initial login:
- **Username**: admin
- **Password**: (set in .env file)

Change these immediately after first login.

## Project Structure

```
azadi-ngo/
├── client/                 # React frontend application
│   └── src/
│       ├── pages/         # Page components (Home, Members, Gallery, etc.)
│       ├── components/    # Reusable UI components
│       ├── contexts/      # React contexts (Language, Theme)
│       └── App.tsx        # Main application component
├── server/                 # Express backend server
│   ├── index.ts           # Server entry point
│   ├── routes.ts          # API endpoints
│   ├── storage.ts         # Database operations
│   └── db.ts              # Database connection
├── shared/                 # Shared code
│   └── schema.ts          # Drizzle ORM schema
├── dist/                  # Production build output
├── package.json           # Dependencies and scripts
└── README.md             # This file
```

## Features

### Public Features
- **Home Page**: Hero banner, organization stats, impact areas, leader preview
- **Members Directory**: Browse leaders and members with filtering
- **Events**: View organization events with images and details
- **Gallery**: Masonry photo gallery with categories and lightbox
- **Donations**: Submit donations with payment method options, view donation statistics

### Admin Features
- **Admin Panel**: Full CRUD operations for all content
- **Session Persistence**: Keep-alive mechanism for long operations
- **Photo Management**: Upload photos or convert from Google Drive URLs
- **Receipt Generation**: Automatic receipt generation for donations
- **Bulk Operations**: Batch update members with categorization
- **Member Categorization**: Filter members by category, skills, and location
- **Donation Management**: Approve/reject pending donations, view analytics

### Technical Features
- **Bilingual**: Full support for Bengali and English
- **Dark/Light Mode**: Theme toggle with system preference support
- **Responsive Design**: Works on mobile, tablet, and desktop
- **TypeScript**: Fully typed codebase for type safety
- **React Query**: Efficient data fetching and caching

## API Endpoints

### Public Endpoints
- `GET /api/leaders` - Get all leaders
- `GET /api/members` - Get all members
- `GET /api/events` - Get all events
- `GET /api/gallery` - Get gallery images
- `GET /api/donations` (approved only) - Get approved donations
- `POST /api/login` - Admin login
- `GET /api/footer-settings` - Organization info

### Admin Endpoints (Requires Authentication)
- `POST /api/leaders` - Create leader
- `PUT /api/leaders/:id` - Update leader
- `DELETE /api/leaders/:id` - Delete leader
- `POST /api/members` - Create member
- `PUT /api/members/bulk` - Bulk update members
- `POST /api/donations` - Submit donation (public)
- `PATCH /api/donations/:id/status` - Update donation status (admin)
- `POST /api/events` - Create event
- `POST /api/gallery` - Upload gallery image

## Deployment

### Option 1: InfinityFree (Free Hosting)

1. **Create Account**: Register at [infinityfree.net](https://infinityfree.net)
2. **Build Locally**:
   ```bash
   npm run build
   ```
3. **Upload via FTP**:
   - Download FTP credentials from InfinityFree dashboard
   - Upload `dist/` folder contents to `public_html/`
   - Upload `.env` with configuration to root

4. **Database Setup**:
   - Create MySQL/PostgreSQL database in InfinityFree panel
   - Update DATABASE_URL in .env
   - Run migrations if first deployment

### Option 2: Railway / Render / Fly.io (Recommended)

1. **Railway.app (Easiest)**:
   ```bash
   # Install Railway CLI
   npm install -g @railway/cli
   
   # Login
   railway login
   
   # Deploy
   railway up
   ```

2. **Render.com**:
   - Connect GitHub repository
   - Add environment variables in dashboard
   - Deploy automatically on push

3. **Fly.io**:
   ```bash
   # Install Fly CLI
   curl https://fly.io/install.sh | sh
   
   # Deploy
   fly launch
   fly deploy
   ```

### Environment Variables for Production

Set these in your hosting provider:
- `DATABASE_URL`: Production PostgreSQL URL
- `SESSION_SECRET`: Random 32-character secret
- `NODE_ENV`: `production`
- `VITE_API_URL`: Your domain URL

## Troubleshooting

### Port Already in Use
```bash
# Change port in .env or kill process on port 5000
lsof -ti:5000 | xargs kill -9
```

### Database Connection Error
```bash
# Verify DATABASE_URL format:
# postgresql://user:password@hostname:port/database
# Check PostgreSQL is running
# Ensure credentials are correct
```

### Build Fails
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Session Expires During Operations
- Increase SESSION_TIMEOUT in environment
- Ensure SESSION_SECRET is configured
- Check database session table (connect_session) exists

## Security Notes

⚠️ **Important**:
1. Always use HTTPS in production
2. Change default admin password immediately
3. Use strong DATABASE_URL with secure password
4. Enable CSRF protection (built-in)
5. Keep dependencies updated: `npm audit` and `npm update`
6. Never commit `.env` file with secrets

## Development

### Available Scripts

```bash
npm run dev          # Start development server with hot reload
npm run build        # Build for production
npm start            # Start production server
npm run check        # TypeScript type checking
npm run db:push      # Push schema changes to database
```

### Code Style

- TypeScript for type safety
- React hooks for component logic
- Tailwind CSS for styling
- Shadcn UI components for consistency

## Support & Issues

For issues or feature requests:
1. Check existing GitHub issues
2. Create detailed bug report with steps to reproduce
3. Include environment info (OS, Node version, etc.)

## License

MIT License - See LICENSE file for details

## Credits

Developed by **Ahmed Hossain Pavel**

আজাদী সমাজ কল্যাণ সংঘ (Azadi Social Welfare Organization)
Mirboxtulla, Sylhet, Bangladesh
