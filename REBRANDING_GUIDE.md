# Rebranding Guide

## 🎨 Complete Website Rebrand in 10 Minutes

This guide shows you how to completely rebrand the website by editing **only one file**: `src/config/site.config.ts`

---

## Step 1: Company Identity (2 minutes)

### Location: `branding` section

```typescript
branding: {
  siteName: "Your Company Name",        // Full company name
  logoText: "YourLogo",                 // Short logo text
  tagline: "Your Professional Tagline", // Company tagline
  faviconPath: "/favicon.svg",          // Path to favicon
  established: "2024",                  // Year established
}
```

**Example:**
```typescript
branding: {
  siteName: "Elite Consulting Group",
  logoText: "ECG",
  tagline: "Excellence in Business Solutions",
  faviconPath: "/favicon.svg",
  established: "2015",
}
```

---

## Step 2: Brand Colors (2 minutes)

### Location: `theme.colors` section

```typescript
theme: {
  colors: {
    primary: "#2563eb",      // Main brand color (buttons, links, headers)
    secondary: "#1e40af",    // Secondary brand color (hover states)
    accent: "#f59e0b",       // Accent color (highlights, badges)
    // Keep these standard:
    background: "#ffffff",
    surface: "#f8fafc",
    // ...
  }
}
```

**Example for a Green Brand:**
```typescript
theme: {
  colors: {
    primary: "#059669",      // Green
    secondary: "#047857",    // Dark green
    accent: "#fbbf24",       // Gold
    // Keep the rest the same
  }
}
```

**Color changes automatically affect:**
- ✅ All buttons
- ✅ Navigation links
- ✅ Section headers
- ✅ Icons and highlights
- ✅ Hover effects
- ✅ Borders and accents

---

## Step 3: Contact Information (2 minutes)

### Location: `business.contact` section

```typescript
business: {
  contact: {
    phone: "+1234567890",              // Phone number with country code
    phoneDisplay: "+1 (234) 567-890",  // Formatted display
    whatsapp: "+1234567890",           // WhatsApp number
    whatsappDisplay: "+1 (234) 567-890",
    email: "info@yourcompany.com",     // Main email
    alternateEmail: "contact@yourcompany.com",
    officePhone: "+1234567899",        // Office landline
  }
}
```

---

## Step 4: Business Address (1 minute)

### Location: `business.address` section

```typescript
address: {
  street: "123 Your Street, Suite 100",
  city: "Your City",
  state: "Your State",
  postalCode: "12345",
  country: "Your Country",
  fullAddress: "123 Your Street, Suite 100, Your City, State 12345",
}
```

---

## Step 5: Business Stats (1 minute)

### Location: `business.stats` section

```typescript
stats: {
  yearsExperience: "20+",      // Years in business
  clientsServed: "5000+",      // Total clients
  teamSize: "50+",             // Team members
  rating: "4.9",               // Average rating
  reviewCount: "600+",         // Number of reviews
  reviewSource: "Google Reviews",
}
```

---

## Step 6: Hero Section (1 minute)

### Location: `hero` section

```typescript
hero: {
  badge: "Trusted by 5000+ Clients Worldwide",
  headline: "Your Main Headline",
  subheadline: "Your Subheadline",
  description: "Brief description of what you offer...",
  primaryCTA: {
    text: "Get Started",
    link: "/contact",
  },
  secondaryCTA: {
    text: "Learn More",
    link: "/services",
  },
  highlights: [
    "20+ Years Experience",
    "5000+ Clients",
    "Expert Team",
  ],
}
```

---

## Step 7: Services (Varies)

### Location: `services.categories` section

Replace with your actual services:

```typescript
services: {
  title: "Our Services",
  subtitle: "What We Offer",
  categories: [
    {
      id: "service-category-1",
      title: "Service Category Name",
      slug: "service-category-slug",
      description: "Brief description of this service category",
      icon: "📊", // Emoji or icon
      services: [
        {
          id: "service-1",
          title: "Specific Service",
          description: "What this service includes",
          features: [
            "Feature 1",
            "Feature 2",
            "Feature 3",
          ],
        },
        // Add more services...
      ],
    },
    // Add more categories...
  ],
}
```

**Tip:** Keep 3-6 service categories, with 3-5 services each.

---

## Step 8: About Section (2 minutes)

### Location: `about` section

```typescript
about: {
  title: "About Our Company",
  subtitle: "Your Subtitle",
  description: [
    "First paragraph about your company...",
    "Second paragraph with more details...",
    "Third paragraph about your expertise...",
  ],
  mission: "Your company mission statement",
  vision: "Your company vision statement",
  values: [
    {
      title: "Value 1",
      description: "Description of this value",
      icon: "🎯",
    },
    // Add 3-6 values
  ],
}
```

---

## Step 9: Testimonials (Varies)

### Location: `testimonials.testimonials` section

```typescript
testimonials: {
  title: "Client Reviews",
  subtitle: "What our clients say",
  testimonials: [
    {
      id: "1",
      name: "Client Name",
      role: "Job Title",
      company: "Company Name",
      content: "The full testimonial text goes here...",
      rating: 5,
      source: "Google Reviews", // or "LinkedIn", "Internal", etc.
    },
    // Add 6-12 testimonials
  ],
}
```

---

## Step 10: Social Media & Footer (1 minute)

### Location: `social` section

```typescript
social: {
  facebook: "https://facebook.com/yourpage",
  instagram: "https://instagram.com/yourhandle",
  twitter: "https://twitter.com/yourhandle",
  linkedin: "https://linkedin.com/company/yourcompany",
  youtube: "https://youtube.com/@yourchannel",
  whatsapp: "https://wa.me/1234567890",
}
```

### Location: `footer` section

```typescript
footer: {
  copyrightText: "© 2026 Your Company Name. All rights reserved.",
  poweredBy: {
    name: "Your Web Agency",
    url: "https://youragency.com",
  },
}
```

---

## ✅ Final Checklist

After making changes, verify these pages:

- [ ] **Home** - Check hero, stats, services preview
- [ ] **Services** - Verify all service categories display correctly
- [ ] **About** - Check company info, mission, vision, values
- [ ] **Reviews** - Confirm testimonials show properly
- [ ] **Contact** - Test contact form, check contact info
- [ ] **Privacy** - Update privacy policy content if needed

---

## 🎨 Theme Examples

### Professional Blue (Default)
```typescript
primary: "#2563eb"
secondary: "#1e40af"
accent: "#f59e0b"
```

### Corporate Green
```typescript
primary: "#059669"
secondary: "#047857"
accent: "#fbbf24"
```

### Modern Purple
```typescript
primary: "#7c3aed"
secondary: "#6d28d9"
accent: "#f59e0b"
```

### Bold Red
```typescript
primary: "#dc2626"
secondary: "#b91c1c"
accent: "#fbbf24"
```

### Tech Navy
```typescript
primary: "#1e40af"
secondary: "#1e3a8a"
accent: "#06b6d4"
```

---

## 🚀 After Rebranding

1. **Test the website** on different devices
2. **Check all links** work correctly
3. **Verify colors** look good together
4. **Review content** for accuracy
5. **Update favicon** if needed
6. **Deploy** to production

---

## 💡 Pro Tips

1. **Colors**: Use a color picker tool to ensure brand consistency
2. **Services**: Organize services logically by category
3. **Testimonials**: Use real client reviews (with permission)
4. **Images**: Replace placeholder emojis with real icons/images if desired
5. **Content**: Keep descriptions concise and benefit-focused
6. **SEO**: Update `seo` section with relevant keywords

---

## 🎯 Remember

**Everything is in ONE file**: `src/config/site.config.ts`

- No need to touch component files
- No need to edit CSS files
- No need to modify HTML/JSX
- Just edit the config and save!

---

**Your rebranded website is ready! 🎉**
