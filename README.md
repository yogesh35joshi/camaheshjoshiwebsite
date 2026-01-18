# Professional Services Website

A modern, responsive, SEO-friendly website built with React and TypeScript. This project is **fully config-driven** - all content, branding, and styling can be changed by editing a single configuration file.

## 🎯 Key Features

- **Single Source of Truth**: All data comes from `src/config/site.config.ts`
- **Complete Rebrandability**: Change the entire website by editing one file
- **Theme System**: CSS variables generated from config for consistent styling
- **Mobile-First**: Fully responsive design that works on all devices
- **SEO-Ready**: Semantic HTML and configurable meta tags
- **Type-Safe**: Built with TypeScript for reliability and maintainability

## 📁 Project Structure

```
CAMaheshJoshi/
├── src/
│   ├── config/
│   │   └── site.config.ts          # ⭐ SINGLE SOURCE OF TRUTH
│   ├── components/
│   │   ├── Header/
│   │   ├── Footer/
│   │   ├── Layout/
│   │   ├── ServiceCard/
│   │   ├── TestimonialCard/
│   │   └── FeatureCard/
│   ├── pages/
│   │   ├── Home/
│   │   ├── Services/
│   │   ├── About/
│   │   ├── Reviews/
│   │   ├── Contact/
│   │   └── Privacy/
│   ├── utils/
│   │   └── theme.ts                # Theme variable generator
│   ├── styles/
│   │   └── global.css              # Global styles using CSS variables
│   ├── App.tsx
│   └── main.tsx
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## 🚀 Quick Start

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Install Dependencies**

```bash
npm install
```

2. **Start Development Server**

```bash
npm run dev
```

The website will be available at `http://localhost:5173`

3. **Build for Production**

```bash
npm run build
```

4. **Preview Production Build**

```bash
npm run preview
```

## 🎨 How to Rebrand (Most Important!)

### The entire website can be rebranded by editing ONLY this file:

**`src/config/site.config.ts`**

This file contains everything:

### 1. Branding

```typescript
branding: {
  siteName: "Your Company Name",
  logoText: "YourLogo",
  tagline: "Your Tagline Here",
  faviconPath: "/favicon.svg",
  established: "2024",
}
```

### 2. Theme Colors

```typescript
theme: {
  colors: {
    primary: "#your-color",      // Main brand color
    secondary: "#your-color",    // Secondary color
    accent: "#your-color",       // Accent/highlight color
    // ... all other colors
  }
}
```

**Changing these colors will automatically update:**
- All buttons
- Links
- Headers
- Backgrounds
- Hover states
- Borders

### 3. Business Information

```typescript
business: {
  name: "Your Business Name",
  contact: {
    phone: "+1234567890",
    email: "your@email.com",
    whatsapp: "+1234567890",
    // ...
  },
  address: {
    street: "Your Address",
    city: "Your City",
    // ...
  },
  stats: {
    yearsExperience: "20+",
    clientsServed: "5000+",
    // ...
  }
}
```

### 4. Services

```typescript
services: {
  title: "Our Services",
  categories: [
    {
      id: "category-1",
      title: "Service Category",
      description: "Category description",
      services: [
        {
          id: "service-1",
          title: "Service Name",
          description: "Service description",
          features: ["Feature 1", "Feature 2"]
        }
      ]
    }
  ]
}
```

### 5. Testimonials

```typescript
testimonials: {
  testimonials: [
    {
      name: "Client Name",
      role: "CEO",
      company: "Company Name",
      content: "Review text here...",
      rating: 5,
      source: "Google Reviews"
    }
  ]
}
```

### 6. Navigation & Pages

```typescript
navigation: {
  header: [
    { label: "Home", path: "/" },
    { label: "Services", path: "/services" },
    // Add/remove menu items
  ]
}
```

## 🔧 How It Works

### Theme System

1. **Configuration** → All theme values are in `site.config.ts`
2. **Generation** → `utils/theme.ts` converts config to CSS variables
3. **Application** → CSS variables are applied to the DOM
4. **Usage** → All components use CSS variables (never hardcoded values)

Example:
```css
/* In CSS files */
.button {
  background-color: var(--color-primary);
  color: white;
}

/* The --color-primary variable comes from site.config.ts */
```

### Component Architecture

All components are **pure** and receive data only from config:

```typescript
// ✅ CORRECT - Data from config
import { siteConfig } from '@/config/site.config';

const Header = () => {
  const { branding, navigation } = siteConfig;
  return <header>{branding.logoText}</header>;
};

// ❌ WRONG - Hardcoded data
const Header = () => {
  return <header>Company Name</header>;
};
```

## 📄 Pages

### Available Pages

1. **Home** (`/`) - Hero, stats, about preview, services preview, testimonials
2. **Services** (`/services`) - Complete service catalog organized by categories
3. **About** (`/about`) - Company information, mission, vision, values
4. **Reviews** (`/reviews`) - All client testimonials
5. **Contact** (`/contact`) - Contact form and business information
6. **Privacy** (`/privacy`) - Privacy policy (content from config)

### Adding New Pages

1. Create page component in `src/pages/NewPage/`
2. Import data from `siteConfig`
3. Add route in `src/App.tsx`
4. Add to navigation in `site.config.ts`

## 🎨 Styling Guidelines

### ✅ DO

```css
/* Use CSS variables */
color: var(--color-primary);
font-family: var(--font-body);
border-radius: var(--radius-medium);
```

### ❌ DON'T

```css
/* Never hardcode values */
color: #2563eb;
font-family: 'Inter';
border-radius: 8px;
```

## 📱 Responsive Design

The website is mobile-first and fully responsive:

- **Desktop**: 1200px+ (Full layout)
- **Tablet**: 768px - 1199px (Adapted layout)
- **Mobile**: < 768px (Stacked layout)

All breakpoints use consistent values across the project.

## 🔍 SEO Configuration

Configure SEO metadata in `site.config.ts`:

```typescript
seo: {
  defaultTitle: "Your Site Title",
  titleTemplate: "%s | Your Brand",
  defaultDescription: "Your site description",
  keywords: ["keyword1", "keyword2"],
  openGraph: { ... },
  twitter: { ... }
}
```

## 🚫 Constraints (Important!)

### Never Do These:

1. ❌ Hardcode strings in components
2. ❌ Use inline colors or styles
3. ❌ Duplicate configuration values
4. ❌ Bypass the config file
5. ❌ Add magic numbers or values

### Always Do These:

1. ✅ Import from `siteConfig`
2. ✅ Use CSS variables for styling
3. ✅ Keep components pure and reusable
4. ✅ Update only `site.config.ts` for content changes
5. ✅ Test after config changes

## 🔄 Rebranding Workflow

### Complete Rebranding in 5 Steps:

1. **Open** `src/config/site.config.ts`

2. **Update Branding Section**
   - Company name
   - Logo text
   - Tagline

3. **Change Theme Colors**
   - Primary color
   - Secondary color
   - Accent color

4. **Replace Business Information**
   - Contact details
   - Address
   - Working hours
   - Stats

5. **Update Content**
   - Services
   - About text
   - Testimonials
   - Hero section

**That's it!** The entire website is rebranded.

## 🛠 Development Commands

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## 📦 Tech Stack

- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool
- **React Router** - Routing
- **CSS3** - Styling with CSS variables

## 🤝 Contributing

When adding new features:

1. Keep data in `site.config.ts`
2. Use CSS variables for styling
3. Make components reusable
4. Follow TypeScript best practices
5. Maintain responsiveness

## 📝 Example: Adding a New Service

1. Open `src/config/site.config.ts`
2. Find the `services` section
3. Add your service:

```typescript
services: {
  categories: [
    {
      id: "new-category",
      title: "New Service Category",
      slug: "new-service-category",
      description: "Description here",
      icon: "🎯",
      services: [
        {
          id: "new-service",
          title: "New Service",
          description: "Service description",
          features: ["Feature 1", "Feature 2"]
        }
      ]
    }
  ]
}
```

4. Save the file - The service appears automatically!

## 🎓 Understanding the Architecture

### Why This Approach?

1. **Maintainability**: One file to update = easier maintenance
2. **Consistency**: All data in one place = no inconsistencies
3. **Scalability**: Easy to extend with new sections
4. **Type Safety**: TypeScript catches errors before runtime
5. **Flexibility**: Complete control over content without touching code

### Data Flow

```
site.config.ts → Components → CSS Variables → Rendered UI
     ↓
  TypeScript validates structure
     ↓
  Theme system generates CSS vars
     ↓
  Components consume config data
     ↓
  Beautiful, consistent website
```

## 🆘 Troubleshooting

### Issue: Changes not appearing

**Solution**: Make sure you're editing `src/config/site.config.ts` and the dev server is running.

### Issue: Styling looks wrong

**Solution**: Check that CSS variables are being generated. Restart the dev server.

### Issue: TypeScript errors

**Solution**: Ensure your config matches the interface definitions in `site.config.ts`.

## 📞 Support

For questions or issues with the configuration system:

1. Check this README first
2. Review `site.config.ts` comments
3. Examine component examples
4. Check TypeScript error messages

## 📜 License

This project is a template for professional service websites. Customize freely for your needs.

---

## 🎉 You're Ready!

Start customizing your website by editing `src/config/site.config.ts`. 

Every change you make there will automatically update the entire website. No need to touch any other files!

**Happy customizing! 🚀**
