# Event Conference & Meetup Template

A professional and modern Next.js template designed for event management, conferences, and meetups. This template provides a comprehensive solution for organizing and promoting various types of events.

## Project Type

**Landing Page / Event Management Website**

## Key Features

- Multiple home page variations (5 different layouts)
- Event scheduling and agenda management
- Speaker profiles and presentations
- Pricing tables and ticket purchasing
- Blog functionality
- Contact forms and information pages
- Responsive design for all devices
- SEO-optimized structure
- Authentication pages (login, signup, forgot password)
- Coming soon page with countdown timer

## Technology Stack

- **Frontend Framework**: Next.js 14.1.3
- **Language**: TypeScript
- **Styling**: CSS/SCSS, Bootstrap 5
- **UI Components**: Custom React components
- **Icons**: Icofont
- **Animations**: CSS animations
- **Image Gallery**: FSLightbox React
- **Interactive Elements**: React Tabs, React Accordion
- **Slider/Carousel**: Swiper.js
- **Database Integration**: Supabase (configured but optional)
- **Development**: ESLint, TypeScript

## Project Structure

```
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── about-us/          # About pages (multiple variations)
│   │   ├── auth/              # Authentication pages
│   │   ├── blog/              # Blog pages and layouts
│   │   ├── contact-us/        # Contact page
│   │   ├── faq/               # FAQ page
│   │   ├── home-2 to home-5/  # Alternative home layouts
│   │   ├── pricing/           # Pricing pages
│   │   ├── schedule/          # Event schedules
│   │   ├── speakers/          # Speaker pages
│   │   └── sponsors/          # Sponsors page
│   ├── components/            # Reusable React components
│   │   ├── HomeDefault/       # Main home page components
│   │   ├── Common/            # Shared components
│   │   ├── Layouts/           # Header, Footer, Navigation
│   │   └── [Feature]/         # Feature-specific components
│   ├── integrations/          # Third-party integrations
│   │   └── supabase/         # Database integration
│   └── styles/               # Global stylesheets
├── public/                   # Static assets
│   ├── images/              # Image assets
│   ├── fonts/               # Font files
│   └── video/               # Video assets
└── configuration files
```

## Page Functions

- **Home Pages (5 variations)**: Main landing pages with different layouts and designs
- **About Pages**: Company/organization introduction and team information
- **Event Schedule**: Comprehensive event timeline and agenda
- **Speakers**: Speaker profiles, bios, and presentation information
- **Pricing**: Ticket pricing and package options
- **Blog**: News, updates, and articles related to events
- **Contact**: Contact forms and venue information
- **FAQ**: Frequently asked questions
- **Authentication**: User registration and login (ready for backend integration)
- **Coming Soon**: Pre-launch page with countdown timer
- **Sponsors**: Partner and sponsor showcase

## Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Configuration

### Environment Variables

Create a `.env.local` file in the root directory for Supabase integration:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Customization

- **Branding**: Update logo in `/public/images/logo.png`
- **Colors**: Modify CSS variables in `/src/styles/style.css`
- **Content**: Edit component files to customize text and messaging
- **Images**: Replace images in `/public/images/` directory
- **Event Data**: Update event information in component files

## Usage Notes

- This template is designed for static content presentation with optional database integration
- No complex backend requirements - perfect for marketing and promotional websites
- Responsive design works on all device sizes
- SEO-friendly structure with proper meta tags and semantic HTML
- Clean, professional design suitable for corporate events

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This template is ready for commercial use and customization for event management websites.
