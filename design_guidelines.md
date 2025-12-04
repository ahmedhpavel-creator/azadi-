# Design Guidelines for আজাদী সমাজ কল্যাণ সংঘ Web Application

## Design Approach
**Premium Modern Professional Theme** - A sophisticated, high-contrast design combining modern corporate aesthetics with NGO mission-driven warmth. Emphasizes trust, professionalism, and community impact through polished visuals and smooth interactions.

## Core Design Principles

### Visual Identity
- **Modern, Professional, High-Contrast UI** that conveys trust and premium quality
- **NGO Premium Portal** aesthetic - sophisticated, polished, accessible
- Organization logo prominently visible and consistently branded
- High-quality typography optimized for both Bangla (Noto Sans Bengali) and English (Inter/Poppins)
- Smooth animations and transitions throughout (fadeInUp, scaleIn, slideInLeft)
- Professional drop shadows (0-60px depth) for layered, modern feel

### Color System
**Light Mode:**
- Background: Light cream/off-white (HSL 40° 20% 14%)
- Cards: Clean white with subtle borders
- Text: Dark charcoal for excellent contrast
- Primary: Vibrant pink/magenta (HSL 342° 85% 52%)
- Accents: Warm orange/coral tones

**Dark Mode:**
- Background: Deep charcoal/navy (HSL 20° 14% 4%)
- Cards: Subtle dark grey with semi-transparent borders
- Text: Bright off-white (97% brightness)
- Primary: Bright pink/magenta (HSL 9° 75% 61%)
- Accents: Warm orange tones

### Navigation System
- **Icon-based navigation** with text labels for clarity
- Sticky header with semi-transparent backdrop blur (glassmorphism)
- Smooth hover effects with elevation
- Active state indication with bold styling
- Mobile hamburger menu with smooth transitions
- Language switcher (বাং/EN) and dark/light theme toggle prominently placed

### Typography
**Font Stack:**
- **Bangla**: Noto Sans Bengali (weights: 300-800)
- **English**: Inter / Poppins (weights: 300-800)
- **Decorative**: Amiri (for calligraphy/hadith sections)

**Scale:**
- H1: 4xl-5xl (responsive) - Page titles
- H2: 3xl-4xl (responsive) - Section headers
- H3: 2xl-3xl (responsive) - Subsections
- Body: base - Regular content
- Small: sm-xs - Captions, metadata

**Styling:**
- Headlines: Bold, letter-spacing -0.015em
- Body: Regular, line-height 1.65
- All headings animate on load with fadeInUp

## Component Styling

### Cards
- **Border Radius**: 12px (rounded-xl) for modern appearance
- **Shadows**: Soft shadows (shadow-md to shadow-lg) adapting to light/dark
- **Borders**: Subtle 1px borders with 30% opacity
- **Hover State**: Enhanced shadow, slight scale-up, border brightness increase
- **Professional Class**: `.card-professional` with backdrop blur and smooth transitions

### Buttons
- **Rounded**: 8px minimum radius (rounded-lg)
- **Smooth Interactions**: 300ms transition duration
- **Hover**: Scale-105 with shadow-lg
- **Active**: Scale-95 for press feedback
- **Variants**: Default, outlined, ghost with automatic contrast adjustment

### Sections
- **Dividers**: `.section-divider` - Gradient fade from transparent to primary/30
- **Headers**: `.gradient-header` - Primary color gradient background with soft borders
- **Spacing**: Consistent padding (p-6 md:p-8) with large vertical gaps (py-12 md:py-16)

### Forms
- **Inputs**: Modern styling with focus ring
- **Labels**: Clear, bold labeling
- **Validation**: Clear error messages with visual feedback
- **Donation Form**: Multi-step with clear validation

## Responsive Design

### Breakpoints
- Mobile: < 768px - Single column stacks
- Tablet: 768px - 1024px - 2-column layouts
- Desktop: > 1024px - 3-4 column grids

### Mobile Optimization
- Touch-friendly: 44px+ button heights
- Optimized spacing: Slightly reduced on mobile
- Hamburger menu for navigation
- Single column layouts
- Scaled typography (slightly smaller on mobile)

### Animations
- **Page Load**: fadeInUp (h1, h2, h3) - 0.4-0.6s ease-out
- **Card Hover**: Smooth shadow & border transitions (300ms)
- **Button Interaction**: Scale transitions (300ms)
- **Navigation**: Smooth slide/fade transitions

## Theme System
- **Dark/Light Toggle** with localStorage persistence
- **System Preference Detection** on first visit
- **Smooth Transitions**: 300ms CSS transitions between themes
- **High Contrast**: Ensures WCAG AA compliance in both modes

## Page Layouts

### Home Page
- **Hero Section**: Large gradient background with calligraphy quote
- **Stats Section**: 4-column grid showcasing impact metrics
- **Leaders Preview**: Modern card grid with hover effects
- **Impact Section**: Bilingual description with icons
- **Events Preview**: Latest events in 3-column grid
- **Call-to-Action**: Donation section with prominent styling

### Members/Leaders Pages
- **Grid Layout**: 2-3 columns on desktop, 1 on mobile
- **Search**: Active filtering with real-time updates
- **Category Filters**: Colored badges for member categories (volunteer, coordinator, contributor, member)
- **Cards**: Professional styling with images, names, roles
- **Hover Effects**: Slight scale and shadow elevation

### Donation Page
- **Two-Column Layout**: Form and statistics side-by-side
- **Submission Flow**: Clear validation and success feedback
- **Admin Approval**: Pending/Approved status badges
- **Receipt Generation**: Professional PDF downloads
- **WhatsApp Integration**: Direct messaging for approval

### Events/Gallery Pages
- **Grid/Masonry Layouts**: Responsive image galleries
- **Category Filters**: Tab-based or button filters
- **Lightbox Viewer**: Full-screen image viewing
- **Modal Dialogs**: Detailed event information

## Footer
- **Organization Info**: Logo, name, slogan, location
- **Quick Links**: Navigation items with icons
- **Contact Info**: Address, phone, email with icons
- **Social Links**: Facebook, YouTube (rounded icon buttons)
- **Establishment Year**: Dynamic calculation with "Established in [year]"
- **Developer Credit**: "Developed by Ahmed Hossain Pavel" - small, elegant, light opacity
- **Copyright**: Bilingual copyright notice

## Performance Optimization
- Optimized font loading (display=swap)
- CSS Grid for layouts (hardware accelerated)
- Transform-based animations (GPU optimized)
- Smooth scrolling and transitions
- Lazy loading for images where applicable

## Accessibility
- **Contrast**: WCAG AA compliance (4.5:1 for text)
- **Focus States**: Visible keyboard navigation
- **ARIA Labels**: Proper semantic HTML
- **Color Blind Safe**: Color combinations tested
- **Mobile Friendly**: Touch targets 44x44px minimum

## Bilingual Support
- **Language Switcher**: Easy toggle in header
- **No Page Reload**: Instant language switching
- **Consistent Layout**: Same spacing in both languages
- **Right-to-Left Ready**: Ready for RTL implementation
- **Font Optimization**: Separate stacks for Bangla/English

This design creates a **premium, trustworthy NGO portal** that balances professional excellence with warmth and accessibility, making it easy for donors to contribute and community members to engage.
