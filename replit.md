# আজাদী সমাজ কল্যাণ সংঘ (Azadi Social Welfare Organization) Web Application

## Overview
A comprehensive bilingual (Bangla/English) NGO web application for আজাদী সমাজ কল্যাণ সংঘ (Azadi Social Welfare Organization) with donation management, events, gallery, members directory, member categorization with advanced filtering, and full admin capabilities.

## Current State
**Status**: Production-Ready MVP with Premium Mint Green Theme & Full Admin Capabilities

## Project Architecture

### Frontend Structure
```
client/src/
├── components/          # Reusable UI components
│   ├── Header.tsx       # Navigation with language/theme toggles
│   ├── Footer.tsx       # Organization info and links
│   ├── HeroSection.tsx  # Hero banner for home page
│   ├── StatsSection.tsx # Impact statistics display
│   ├── ImpactSection.tsx # Areas of work
│   ├── LeaderCard.tsx   # Leader profile cards
│   ├── MemberCard.tsx   # Member grid cards
│   ├── EventCard.tsx    # Event display cards
│   ├── GalleryGrid.tsx  # Masonry gallery with lightbox
│   ├── DonationForm.tsx # Donation submission form
│   └── DonationBoard.tsx # Public donation statistics
├── contexts/            # React contexts
│   ├── LanguageContext.tsx # Bilingual (BN/EN) support
│   └── ThemeContext.tsx    # Dark/Light mode
├── pages/               # Page components
│   ├── Home.tsx         # Landing page
│   ├── Members.tsx      # Leaders & members directory
│   ├── Events.tsx       # Events listing
│   ├── Gallery.tsx      # Photo gallery
│   └── Donation.tsx     # Donation form & board
└── App.tsx              # Main application
```

## Key Features Implemented

### Bilingual System (বাংলা/English)
- Instant language switching via toggle button
- All UI text available in both languages
- Session-based language preference persistence

### Dark/Light Mode
- Theme toggle with smooth transitions
- User preference saved to localStorage
- Respects system preference as default

### Navigation
- Icon-based navigation menu
- Mobile-responsive hamburger menu
- Active state indication

### Pages
1. **Home**: Hero section, stats, impact areas, leaders preview, recent events
2. **Members**: Leaders with profiles, members grid, search functionality
3. **Events**: Event cards with image gallery, detailed modal view
4. **Gallery**: Masonry grid with categories, lightbox viewer
5. **Donation**: Form with payment methods, receipt generation, WhatsApp integration

### Design
- Modern, clean UI following NGO premium portal aesthetic
- Responsive design for all screen sizes
- Hover animations and transitions
- Consistent spacing and typography

## Technology Stack
- React with TypeScript
- Tailwind CSS with Shadcn UI components
- Wouter for routing
- React Query for data fetching
- Lucide React for icons

## Recent Changes (Latest Round)
- **Premium Mint Green & Light Gray Theme**: Complete theme replacement with Light Green (#3ddc97) as primary color and Light Gray (#f1f1f1) as background
- **Professional Light Mode**: Clean white cards with soft mint-green borders (2px), rounded corners (16px), and professional shadows
- **Dark Mode Support**: Automatically generated matching dark mode using muted mint (#149 30% 15%) with dark charcoal background
- **Modern Typography**: Updated font stack to Inter/Poppins for crisp, professional appearance with dark gray text (#222) on light backgrounds
- **Improved Shadows**: Refined shadow system with subtle depth (shadow-sm to shadow-2xl) for professional look
- **Developer Credit**: Added "Developed by Ahmed Hossain Pavel" to footer in both Bengali and English
- **Professional Animations**: Smooth transitions and hover effects (fadeInUp, scaleIn, slideInLeft) throughout

## Previous Changes
- Created complete frontend prototype with all major pages
- Implemented bilingual (Bangla/English) language system
- Added dark/light theme toggle
- Created donation form with receipt preview
- Built gallery with lightbox functionality
- Added leader and member card components

## User Preferences
- Primary language: Bengali
- Focus on NGO/charity organization aesthetic
- WhatsApp integration for donation notifications

## Remaining Tasks
1. **Organization Info Tab** (AdminPanel): Add form to edit Facebook URL, YouTube URL, Contact Email, Admin Phone, Year of Establishment
2. **Backend Routes**: Implement endpoints for member bulk update with new categorization fields
3. **Member Bulk Edit**: Allow admins to batch update member categories in the admin panel
4. **Testing**: Verify all filtering and categorization works across mobile/desktop in both light/dark modes

## Completed Features
✅ Member database schema with category, skills, location fields
✅ Admin Panel form fields for member categorization  
✅ Members page advanced filtering UI
✅ Bilingual category labels
✅ Donation receipt system with logo
✅ Authentication & session management
✅ Bilingual (Bangla/English) support throughout
✅ Dark/light mode toggle
✅ Modern background color scheme (warm cream light, warm dark in dark mode)
