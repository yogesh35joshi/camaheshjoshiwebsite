# Quick Start Guide

## 🚀 Get Started in 3 Steps

### 1. Install Dependencies

```bash
npm install
```

### 2. Start Development Server

```bash
npm run dev
```

Visit: http://localhost:5173

### 3. Customize Your Website

Open: **`src/config/site.config.ts`**

This ONE file controls EVERYTHING:
- ✅ Company name and branding
- ✅ Colors and theme
- ✅ Contact information
- ✅ Services and offerings
- ✅ Testimonials
- ✅ All content

---

## 🎨 Quick Rebrand Example

### Change Company Name

```typescript
// In src/config/site.config.ts
branding: {
  siteName: "My Company",
  logoText: "MyLogo",
  tagline: "Your Tagline",
}
```

### Change Theme Colors

```typescript
theme: {
  colors: {
    primary: "#FF5733",    // Your brand color
    secondary: "#C70039",  // Secondary color
    accent: "#FFC300",     // Accent color
  }
}
```

### Update Contact Info

```typescript
business: {
  contact: {
    phone: "+1234567890",
    email: "info@mycompany.com",
  }
}
```

**Save the file** → Everything updates automatically! ✨

---

## 📁 Key Files

| File | Purpose |
|------|---------|
| `src/config/site.config.ts` | **⭐ EDIT THIS FILE** - All your data |
| `src/App.tsx` | Main app routing |
| `src/styles/global.css` | Global styles (uses config colors) |

---

## 🛠 Available Commands

```bash
# Development
npm run dev          # Start dev server

# Production
npm run build        # Build for production
npm run preview      # Preview production build

# Code Quality
npm run lint         # Check code quality
```

---

## 📝 Adding Content

### Add a New Service

Open `src/config/site.config.ts` and add:

```typescript
services: {
  categories: [
    {
      id: "my-service",
      title: "My New Service",
      slug: "my-new-service",
      description: "Service description",
      icon: "🎯",
      services: [
        {
          id: "service-1",
          title: "Service Name",
          description: "What we offer",
          features: ["Feature 1", "Feature 2"]
        }
      ]
    }
  ]
}
```

### Add a Testimonial

```typescript
testimonials: {
  testimonials: [
    {
      id: "1",
      name: "John Doe",
      role: "CEO",
      company: "Tech Corp",
      content: "Great service!",
      rating: 5,
      source: "Google Reviews"
    }
  ]
}
```

---

## ✅ Checklist for Your Website

- [ ] Update company name and branding
- [ ] Change theme colors to match your brand
- [ ] Add your contact information
- [ ] Replace services with your offerings
- [ ] Add your client testimonials
- [ ] Update about section
- [ ] Set up your social media links
- [ ] Customize privacy policy

---

## 🎯 Remember

**ONE FILE controls EVERYTHING**: `src/config/site.config.ts`

- ✅ NO hardcoded content anywhere else
- ✅ NO need to touch other files for content changes
- ✅ ALL styling comes from config colors
- ✅ COMPLETE rebrand from one file

---

## 🆘 Need Help?

1. Read the full [README.md](README.md)
2. Check the comments in `site.config.ts`
3. All interfaces are documented with TypeScript types

---

**You're all set! Start customizing! 🎉**
