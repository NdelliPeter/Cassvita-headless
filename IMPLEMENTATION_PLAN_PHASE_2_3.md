# CASSVITA WORDPRESS MIGRATION - IMPLEMENTATION PLAN
## Phase 2: Page Building & Content Migration | Phase 3: Forms & Multilingual Setup

**Document Type:** Implementation Plan & Detailed Procedures  
**Date:** February 2026  
**Version:** 2.0  
**Status:** ACTIVE IMPLEMENTATION

---

## EXECUTIVE SUMMARY

This document outlines the detailed implementation plan for **Phase 2** (Page Building & Content Migration) and **Phase 3** (Forms & Multilingual Setup) of the Cassvita WordPress migration.

### Current Status
✅ **Phase 1 COMPLETE:**
- React codebase analyzed (zcassvita-main/)
- WordPress infrastructure running (wordpress-cassvita/)
- Header component designed & implemented
- 12 plugins installed & active
- Brand colors (#2D5016, #F4A460, etc.) configured
- Typography system established (Plus Jakarta Sans, Source Sans 3)
- Navigation menu created (8 items)
- Header template (Post ID: 7) created

### Implementation Phases
- **Phase 2:** Page Building & Content Migration (This Document)
- **Phase 3:** Forms & Multilingual Setup (This Document)

### Timeline
- **Phase 2:** 14 days (Days 1-14)
- **Phase 3:** 7 days (Days 15-21)
- **Total Duration:** 3 weeks

---

## TABLE OF CONTENTS

1. [Phase 2: Page Building & Content Migration](#phase-2-page-building--content-migration)
   - 2.1: Homepage
   - 2.2: Product Pages (Flour, Fufu, Starch)
   - 2.3: Information Pages (Impact, Factories, Partners, About)
   - 2.4: Support Pages (Contact, Blog, Distributor)

2. [Phase 3: Forms & Multilingual Setup](#phase-3-forms--multilingual-setup)
   - 3.1: WPForms Configuration
   - 3.2: Polylang Multilingual Setup
   - 3.3: Form-Language Integration

3. [Content Sources & Reference](#content-sources--reference)

4. [Daily Checklist](#daily-checklist)

5. [Post-Implementation Verification](#post-implementation-verification)

---

---

# PHASE 2: PAGE BUILDING & CONTENT MIGRATION
## Days 1-14 (2 weeks)

### Overview
Phase 2 focuses on building all WordPress pages using Elementor and migrating content from the extracted documentation files.

**Key Files for Reference:**
- `TEXT_CONTENT_EXTRACTION.md` - All page content (copy/paste ready)
- `PAGE_HIERARCHY_STRUCTURE.md` - Page layout specifications
- `MEDIA_ASSETS_INVENTORY.csv` - Image locations and descriptions

---

## 2.1: HOMEPAGE

### Page Setup
**WordPress Page Title:** Home  
**URL Slug:** / (home page)  
**Template:** Full Width (no sidebar)  
**Post ID:** (Will be assigned by WordPress)

### Homepage Structure (7 Sections)

---

#### **Section 1: Hero Banner with Video**

**Elementor Widgets:** Section Container + Video Background

**Specifications:**
```
Layout:
├─ Type: Full-width section
├─ Height: 600px (desktop) / 400px (mobile)
├─ Background: hero-video.mp4 (located in src/assets/)
├─ Overlay: Semi-transparent dark (rgba(0,0,0,0.3))
└─ Content Alignment: Center + Vertical Center

Content Elements:
├─ Badge Widget
│  ├─ Text: "Sustainable Agribusiness"
│  ├─ Background: Primary color (#2D5016) with 20% opacity
│  ├─ Padding: 8px 16px
│  ├─ Border Radius: 20px
│  └─ Font: Plus Jakarta Sans, 14px, 600 weight

├─ Heading (H1)
│  ├─ Text: "Transforming Cassava into Opportunity"
│  ├─ Font: Plus Jakarta Sans, 48px (desktop) / 32px (mobile)
│  ├─ Weight: 700 (Bold)
│  ├─ Color: White (#FFFFFF)
│  └─ Margin Bottom: 16px

├─ Paragraph (Subheadline)
│  ├─ Text: "Sustainable agribusiness solutions that empower farmers and communities across Africa"
│  ├─ Font: Source Sans 3, 18px (desktop) / 16px (mobile)
│  ├─ Weight: 400
│  ├─ Color: Light Gray (#F0F0F0)
│  └─ Margin Bottom: 32px

└─ Buttons Container (2 buttons)
   ├─ Button 1: "Partner With Us"
   │  ├─ Color: Primary (#2D5016)
   │  ├─ Text Color: White
   │  ├─ Padding: 12px 32px
   │  ├─ Border Radius: 8px
   │  ├─ Link: /contact
   │  └─ Hover: Darker green (#1E4D2B)
   │
   └─ Button 2: "View Products"
      ├─ Color: Secondary (#F4A460)
      ├─ Text Color: White
      ├─ Padding: 12px 32px
      ├─ Border Radius: 8px
      ├─ Link: /products
      └─ Hover: Darker orange
```

**Content Reference:**
```
Source File: TEXT_CONTENT_EXTRACTION.md → "HOMEPAGE - Section 1: Hero Banner"

EN: "Transforming Cassava into Opportunity"
FR: "Transformer le Manioc en Opportunité"

Subheadline EN: "Sustainable agribusiness solutions that empower farmers and communities across Africa"
Subheadline FR: "Solutions d'agrobusiness durable qui autonomisent les agriculteurs et les communautés en Afrique"
```

**Media Files:**
- Video: `/src/assets/hero-video.mp4` (Duration: ~10 seconds, autoplaying looped)
- Size: ~3-5 MB
- Format: MP4, 1920x1080px

**Build Steps:**
1. Create new section with full width
2. Set video background using Elementor Video widget
3. Add dark overlay (div with rgba background)
4. Add badge widget with primary color
5. Add H1 heading with white text, centered
6. Add subheading paragraph
7. Create button container with 2 buttons
8. Set hover effects and transitions
9. Test responsive on mobile (400-900px breakpoints)
10. Save and publish

---

#### **Section 2: Impact Statistics (Counter Animation)**

**Elementor Widgets:** Section + 4-Column Grid + Counter Widgets

**Specifications:**
```
Layout:
├─ Type: Full-width section
├─ Background: Light gray (#F5F5F5)
├─ Padding: 60px top/bottom, 20px left/right
├─ Grid: 4 equal columns (desktop) / 2 columns (tablet) / 1 column (mobile)
└─ Gap: 30px between columns

Counter Items (4 total):
├─ Counter 1: Farmers Supported
│  ├─ Icon: User group icon (Lucide: Users)
│  ├─ Number: 500+ (text: "500+")
│  ├─ Label: "Farmers Supported"
│  ├─ Animation: Count up from 0 to 500 over 2 seconds on scroll
│  └─ Font: Plus Jakarta Sans, 48px number / 18px label

├─ Counter 2: Communities Served
│  ├─ Icon: Map pin icon (Lucide: MapPin)
│  ├─ Number: 15+ (text: "15+")
│  ├─ Label: "Communities Served"
│  ├─ Animation: Count up animation
│  └─ Font: Plus Jakarta Sans, 48px number / 18px label

├─ Counter 3: Tonnes Produced
│  ├─ Icon: Package icon (Lucide: Package)
│  ├─ Number: 200+ (text: "200+")
│  ├─ Label: "Tonnes Produced"
│  ├─ Animation: Count up animation
│  └─ Font: Plus Jakarta Sans, 48px number / 18px label

└─ Counter 4: Awards Received
   ├─ Icon: Award icon (Lucide: Award)
   ├─ Number: 5+ (text: "5+")
   ├─ Label: "Awards Received"
   ├─ Animation: Count up animation
   └─ Font: Plus Jakarta Sans, 48px number / 18px label

Color Scheme:
├─ Icons: Primary (#2D5016) - 40px size
├─ Numbers: Primary (#2D5016) - bold
├─ Labels: Text (#333333)
└─ Spacing: 16px between icon and number, 8px between number and label
```

**Content Reference:**
```
Source File: TEXT_CONTENT_EXTRACTION.md → "HOMEPAGE - Section 2: Impact Statistics"

EN Statistics:
- Farmers Supported: 500+
- Communities Served: 15+
- Tonnes Produced: 200+
- Awards Received: 5+

FR Statistics (same numbers, translated labels):
- Agriculteurs Soutenus: 500+
- Communautés Desservies: 15+
- Tonnes Produites: 200+
- Récompenses Reçues: 5+
```

**Build Steps:**
1. Create full-width section with light gray background
2. Add 4-column grid container
3. For each counter:
   - Add column
   - Add icon widget
   - Add counter widget (Elementor Counter) with number and label
   - Set animation to "count-up" in Elementor settings
   - Set trigger to "on scroll"
4. Configure spacing and alignment
5. Test counter animation on scroll
6. Test responsive layout (4 col → 2 col → 1 col)
7. Save

---

#### **Section 3: Featured Products**

**Elementor Widgets:** Section + 3-Column Grid + Product Cards

**Specifications:**
```
Layout:
├─ Type: Full-width section
├─ Background: White
├─ Padding: 60px top/bottom, 20px left/right
├─ Grid: 3 equal columns (desktop) / 2 columns (tablet) / 1 column (mobile)
└─ Gap: 30px between columns

Product Card 1: Cassava Flour
├─ Image
│  ├─ Source: /src/assets/product-flour.png
│  ├─ Height: 250px
│  ├─ Object-fit: Cover
│  └─ Border Radius: 8px (top)
│
├─ Product Name: "Cassava Flour"
│  ├─ Font: Plus Jakarta Sans, 24px, 700 (bold)
│  ├─ Color: #2D5016
│  └─ Margin Top: 16px
│
├─ Description
│  ├─ Text: "Premium, organic cassava flour. 100% pure, no additives. Perfect for baking, cooking, and traditional dishes."
│  ├─ Font: Source Sans 3, 16px, 400
│  ├─ Color: #666666
│  └─ Height: Auto (2-3 lines max)
│
├─ Features
│  ├─ Badge 1: "100% Organic" (Primary color background)
│  ├─ Badge 2: "Best Seller" (Secondary color background)
│  └─ Styling: 12px font, 6px 12px padding, 20px border radius
│
└─ Button: "Learn More"
   ├─ Text: "Learn More"
   ├─ Link: /products/cassava-flour/
   ├─ Color: Primary (#2D5016)
   ├─ Padding: 10px 20px
   ├─ Border Radius: 6px
   └─ Hover: #1E4D2B darker green

[Repeat for Product 2: Cassava Fufu and Product 3: Cassava Starch with same layout]

Color & Typography:
├─ Product Names: Plus Jakarta Sans, Bold, Primary color
├─ Descriptions: Source Sans 3, Regular, Text gray
├─ Badges: Uppercase, 12px, bold
└─ Buttons: Plus Jakarta Sans, 14px, 600 weight
```

**Content Reference:**
```
Source File: TEXT_CONTENT_EXTRACTION.md → "PRODUCTS PAGE"

Product 1: Cassava Flour
EN Description: "Premium, organic cassava flour. 100% pure, no additives. Perfect for baking, cooking, and traditional dishes."
FR Description: "Farine de manioc premium biologique. 100% pur, sans additifs. Parfait pour la pâtisserie, la cuisine et les plats traditionnels."

Product 2: Cassava Fufu
EN Description: "Traditional cassava fufu. Finely processed, ready to prepare. Authentic taste with modern convenience."
FR Description: "Fufu de manioc traditionnel. Finement traité, prêt à préparer. Goût authentique avec commodité moderne."

Product 3: Cassava Starch
EN Description: "Industrial-grade cassava starch. Pure, white, consistent quality. Perfect for manufacturing and food processing."
FR Description: "Amidon de manioc de qualité industrielle. Pur, blanc, qualité constante. Parfait pour la fabrication et la transformation alimentaire."

Image Files:
- product-flour.png
- product-fufu.png
- product-starch.png
```

**Build Steps:**
1. Create full-width section with white background
2. Add 3-column grid
3. For each product card:
   - Add column
   - Add image widget (250px height, border radius top)
   - Add product name heading
   - Add description paragraph
   - Add 2 badge widgets for features
   - Add "Learn More" button with link
4. Configure hover effects (slight shadow lift on card)
5. Set responsive layout (3 → 2 → 1 column)
6. Test button links to product pages
7. Save

---

#### **Section 4: Social Proof / Brand Logos**

**Elementor Widgets:** Section + Carousel Widget

**Specifications:**
```
Layout:
├─ Type: Full-width section
├─ Background: Subtle gradient (white to light gray)
├─ Padding: 40px top/bottom
└─ Content: Centered carousel of logos

Carousel Settings:
├─ Type: Image carousel
├─ Items to show: 5 (desktop) / 3 (tablet) / 2 (mobile)
├─ Auto-play: Yes (5 second interval)
├─ Loop: Yes
├─ Navigation: Arrows (left/right)
├─ Pagination: Dots at bottom
└─ Height: 100px

Logo Images (5 total):
├─ Logo 1: Harvard Logo (logo-harvard.png)
├─ Logo 2: MIT Logo (logo-mit.png)
├─ Logo 3: Forbes Logo (logo-forbes.png)
├─ Logo 4: New York Times Logo (logo-nytimes.png)
└─ Logo 5: World Food Programme Logo (logo-wfp.png)

Each Logo:
├─ Max Width: 150px
├─ Height: 100px (auto aspect ratio)
├─ Grayscale: 100% (hover: 0% color)
├─ Opacity: 0.7 (hover: 1.0)
└─ Transition: 0.3s ease

Section Title (Optional):
├─ Text: "Trusted By Leading Organizations"
├─ Font: Plus Jakarta Sans, 28px, 700
├─ Color: #2D5016
├─ Margin Bottom: 40px
└─ Text Align: Center
```

**Content Reference:**
```
Logo Descriptions:
- Harvard: Partner in agricultural research
- MIT: Technology partner for sustainability
- Forbes: Featured in Forbes magazine
- New York Times: Featured in New York Times
- World Food Programme: Partner in food security

All logos located in: /src/assets/logo-*.png
```

**Build Steps:**
1. Create full-width section
2. Add title heading
3. Add carousel widget
4. Upload 5 logo images
5. Configure carousel settings (5 items, autoplay 5s, loop)
6. Set grayscale effect and hover color transition
7. Test carousel functionality on different devices
8. Adjust spacing and alignment
9. Save

---

#### **Section 5: Impact Stories / Testimonials**

**Elementor Widgets:** Section + Carousel Widget (Cards)

**Specifications:**
```
Layout:
├─ Type: Full-width section
├─ Background: Light gray (#F5F5F5)
├─ Padding: 60px top/bottom
└─ Content: 3-card carousel

Section Header:
├─ Heading: "Impact Stories"
├─ Subheading: "Real stories from our farming partners"
├─ Text Align: Center
└─ Margin Bottom: 40px

Story Cards (3 carousel items):
├─ Card 1: Farmer Success Story
│  ├─ Image: farmer-woman.jpg (400x300px)
│  ├─ Title: "From Subsistence to Sustainability"
│  ├─ Description: "How partnering with Cassvita transformed farming practices for Maria and her family in Cameroon..."
│  ├─ Author: "Maria Okonkwo, Farmer"
│  ├─ Button: "Read More" → /blog/farmer-story-1/
│  └─ Styling: Card with shadow, border radius 8px
│
├─ Card 2: Community Impact
│  ├─ Image: farmers-harvest.png (400x300px)
│  ├─ Title: "Building Communities Through Agriculture"
│  ├─ Description: "The Cassava Collective has created 200+ jobs and generated $500K in community revenue..."
│  ├─ Author: "Community Leader"
│  ├─ Button: "Read More" → /blog/community-impact/
│  └─ Styling: Same as Card 1
│
└─ Card 3: Factory Impact
   ├─ Image: factory-interior.png (400x300px)
   ├─ Title: "Modern Processing for Traditional Crops"
   ├─ Description: "Our state-of-the-art processing facility maintains traditional values while meeting global quality standards..."
   ├─ Author: "Production Manager"
   ├─ Button: "Read More" → /blog/factory-story/
   └─ Styling: Same as Card 1

Carousel Settings:
├─ Items per view: 1 (desktop) / 1 (tablet) / 1 (mobile)
├─ Auto-play: Yes (6 second interval)
├─ Loop: Yes
├─ Navigation: Arrows and dots
└─ Height: Auto (based on content)
```

**Content Reference:**
```
Source: TEXT_CONTENT_EXTRACTION.md → "IMPACT STORIES"

All story content and images provided in content extraction file.
```

**Build Steps:**
1. Create section with light gray background
2. Add centered section title & subheading
3. Add carousel container
4. Create 3 story cards with:
   - Image widget
   - Title heading
   - Description paragraph
   - Author/source text
   - "Read More" button
5. Configure carousel (1 per view, 6s autoplay, loop)
6. Set arrow and dot navigation
7. Test on all devices
8. Save

---

#### **Section 6: Final Call-to-Action (CTA)**

**Elementor Widgets:** Section + Heading + Paragraph + Buttons

**Specifications:**
```
Layout:
├─ Type: Full-width section
├─ Background: Gradient (Primary color #2D5016 to darker #1E4D2B)
├─ Padding: 80px top/bottom, 40px left/right
├─ Text Align: Center
└─ Max Width: 800px (centered content)

Content:
├─ Main Heading
│  ├─ Text: "Ready to Partner With Cassvita?"
│  ├─ Font: Plus Jakarta Sans, 40px (desktop) / 28px (mobile)
│  ├─ Weight: 700 (Bold)
│  ├─ Color: White (#FFFFFF)
│  └─ Margin Bottom: 16px
│
├─ Description Paragraph
│  ├─ Text: "Join hundreds of distributors and partners transforming cassava farming across Africa. Let's grow together."
│  ├─ Font: Source Sans 3, 18px (desktop) / 16px (mobile)
│  ├─ Color: Light gray (#F0F0F0)
│  └─ Margin Bottom: 32px
│
└─ Button Container (2 buttons)
   ├─ Button 1: "Partner Now"
   │  ├─ Link: /contact/
   │  ├─ Color: Secondary (#F4A460)
   │  ├─ Text Color: White
   │  ├─ Padding: 14px 36px
   │  └─ Hover: Darker orange
   │
   └─ Button 2: "Contact Us"
      ├─ Link: /contact/
      ├─ Style: Outline (border, no fill)
      ├─ Border Color: White
      ├─ Text Color: White
      ├─ Padding: 14px 36px
      └─ Hover: White fill background
```

**Build Steps:**
1. Create full-width section with gradient background
2. Add heading widget (white text, centered)
3. Add description paragraph (light gray, centered)
4. Add 2-button container with:
   - Primary button (secondary color)
   - Outline button (white border)
5. Set button hover effects
6. Test responsive text sizing
7. Save

---

#### **Section 7: Footer Template**

*Note: Footer is typically managed in Footer Template Builder, not on each page. See Phase 3 for footer setup.*

---

### Homepage Summary

**Total Sections:** 6 (7th is footer - handled separately)  
**Estimated Build Time:** 3-4 hours  
**Content Sources:**
- TEXT_CONTENT_EXTRACTION.md
- PAGE_HIERARCHY_STRUCTURE.md
- Media files in src/assets/

**Quality Checklist:**
- [ ] All 6 sections built
- [ ] All content copied from extraction file
- [ ] All images optimized & loaded
- [ ] All buttons linked correctly
- [ ] Counter animations working
- [ ] Carousel auto-plays and loops
- [ ] Mobile responsive (tested at 320px, 768px, 1024px)
- [ ] Typography correct (Plus Jakarta Sans headings, Source Sans 3 body)
- [ ] Colors match brand palette
- [ ] All hover effects working
- [ ] Page loads in < 3 seconds
- [ ] No console errors
- [ ] SEO title & description added
- [ ] Save as draft then review before publishing

---

## 2.2: PRODUCT PAGES (Flour, Fufu, Starch)

### Common Product Page Template

**WordPress Page Titles:**
1. Cassava Flour
2. Cassava Fufu
3. Cassava Starch

**URL Slugs:**
1. /products/cassava-flour/
2. /products/cassava-fufu/
3. /products/cassava-starch/

**Parent Page:** Products

### Product Page Structure (6 Sections)

---

#### **Section 1: Product Hero**

**Similar to Homepage Hero but with:**
- Product hero image (instead of video)
- Product name as main heading
- Category badge
- "100% Organic" badge
- CTA: "Order Now" or "Inquire"

**Product-Specific Images:**
- Cassava Flour: product-flour.jpg
- Cassava Fufu: product-fufu.jpg
- Cassava Starch: product-starch.jpg

**Estimated Time:** 1 hour per page

---

#### **Section 2-6: Standard Sections**

Follow the same structure as described in proposal:
- Section 2: Product Overview (2-column layout)
- Section 3: Features Tabs
- Section 4: Why Choose Our Products
- Section 5: Related Products
- Section 6: CTA for bulk orders

**Estimated Time:** 2 hours per page × 3 = 6 hours total

**Content Sources:** TEXT_CONTENT_EXTRACTION.md → "PRODUCTS PAGE"

---

### Product Pages Summary

**Total Pages:** 3 (Flour, Fufu, Starch)  
**Build Time per Page:** 3 hours  
**Total Time:** 9 hours  
**Content Status:** All content extracted and ready to copy/paste

**Quality Checklist (per product):**
- [ ] Hero section with product image
- [ ] Product name and category
- [ ] Overview section with details
- [ ] Features tabs functional
- [ ] Related products carousel
- [ ] All buttons linked
- [ ] Images optimized
- [ ] Mobile responsive
- [ ] SEO completed
- [ ] Save as draft

---

## 2.3: INFORMATION PAGES (Impact, Factories, Partners, About)

### Overview
Four key information pages following the proposal structure.

---

### Page 1: Impact Page

**Title:** Impact  
**URL Slug:** /impact/

**Sections:**
1. Impact Hero (image + headline)
2. Key Impact Metrics (4 animated counters similar to homepage)
3. Impact Areas (3-column cards: Environmental, Social, Economic)
4. Stories/Case Studies (2-3 featured stories)
5. Our Goals (Timeline visualization)
6. Partners in Impact (Logo grid + CTA)

**Build Time:** 3 hours  
**Content Source:** TEXT_CONTENT_EXTRACTION.md → "IMPACT PAGE"

---

### Page 2: Factories & Farms Page

**Title:** Factories & Farms  
**URL Slug:** /factories/

**Sections:**
1. Facilities Hero
2. Factory Overview (2-3 facility cards)
3. Production Process (5-6 step visual)
4. Virtual Tour (embedded gallery/video)
5. Quality Standards (certifications grid)
6. Request Tour CTA

**Build Time:** 3 hours  
**Content Source:** PAGE_HIERARCHY_STRUCTURE.md → "FACTORIES PAGE"

---

### Page 3: Partners Page

**Title:** Partners  
**URL Slug:** /partners/

**Sections:**
1. Partners Hero
2. Partnership Benefits (3-column grid)
3. Featured Partners (4-6 partner logos + testimonials)
4. Partnership Categories (5 cards for different partnership types)
5. Become a Partner CTA

**Build Time:** 2.5 hours  
**Content Source:** TEXT_CONTENT_EXTRACTION.md → "PARTNERS PAGE"

---

### Page 4: About Page

**Title:** About  
**URL Slug:** /about/

**Sections:**
1. About Hero
2. Company Story (2-column: text + images)
3. Mission, Vision, Values (3-column cards)
4. Leadership Team (optional - only if data available)
5. Timeline (company milestones)
6. Why Choose Us (3-column USPs)
7. Partnership CTA

**Build Time:** 3 hours  
**Content Source:** TEXT_CONTENT_EXTRACTION.md → "ABOUT PAGE"

---

### Information Pages Summary

**Total Pages:** 4  
**Build Time:** 11.5 hours  
**Content Status:** All extracted and ready

**Master Quality Checklist:**
- [ ] All 4 pages built with correct sections
- [ ] All content copied accurately
- [ ] Images optimized and linked
- [ ] All buttons functional
- [ ] Responsive design tested
- [ ] Counter animations working
- [ ] Mobile breakpoints working
- [ ] SEO completed per page
- [ ] Internal linking added
- [ ] Save as drafts

---

## 2.4: SUPPORT PAGES (Contact, Blog, Distributor)

### Page 1: Contact Page

**Title:** Contact  
**URL Slug:** /contact/

**Sections:**
1. Contact Hero
2. Contact Information (3 cards: Address, Phone/Email, Hours)
3. Contact Form (placeholder - will be integrated in Phase 3)
4. Embedded Map
5. Office Locations (if multiple)

**Build Time:** 2 hours

---

### Page 2: Blog Page

**Title:** Blog  
**URL Slug:** /blog/

**Sections:**
1. Blog Hero
2. Featured Post (large card)
3. Blog Post Grid (3-column grid with pagination)
4. Categories Sidebar
5. Pagination controls

**Note:** This uses WordPress Blog functionality - content will be managed as Blog Posts, not Pages.

**Build Time:** 1.5 hours

---

### Page 3: Become a Distributor Page

**Title:** Become a Distributor  
**URL Slug:** /become-a-distributor/

**Sections:**
1. Distributor Hero
2. Benefits Grid (4-column benefits)
3. Requirements & Criteria
4. Application Form (placeholder - will be integrated in Phase 3)
5. Next Steps Timeline

**Build Time:** 2.5 hours

---

### Support Pages Summary

**Total Pages:** 3  
**Build Time:** 6 hours  
**Content Status:** All extracted

---

## 2.5: PHASE 2 SUMMARY

**Total Pages:** 1 + 3 + 4 + 3 = **11 pages**

**Build Timeline:**
```
Week 1:
├─ Days 1-3: Homepage (3 hours)
├─ Days 4-6: Product Pages x3 (9 hours)
└─ Days 7: Buffer/Testing (1 day)

Week 2:
├─ Days 8-10: Information Pages x4 (11.5 hours)
├─ Days 11-12: Support Pages x3 (6 hours)
└─ Days 13-14: QA + Buffer (2 days)

Total Estimated Time: 29.5 hours over 14 days
```

**Deliverables:**
- ✅ All 11 pages built in Elementor
- ✅ All content migrated from extraction files
- ✅ All images optimized and linked
- ✅ All buttons functional
- ✅ Responsive design verified
- ✅ Mobile testing complete
- ✅ Pages saved as drafts (not published yet)

**Master Checklist:**
- [ ] Homepage complete & reviewed
- [ ] 3 Product pages complete & reviewed
- [ ] 4 Information pages complete & reviewed
- [ ] 3 Support pages complete & reviewed
- [ ] All images optimized
- [ ] All content accurate
- [ ] All buttons linked correctly
- [ ] Mobile responsive (tested at 320px, 768px, 1024px)
- [ ] Typography consistent (Plus Jakarta Sans headings, Source Sans 3 body)
- [ ] Colors consistent (#2D5016 primary, #F4A460 secondary)
- [ ] No broken links
- [ ] No missing images
- [ ] SEO titles & descriptions added (basic)
- [ ] All pages saved as drafts

---

---

# PHASE 3: FORMS & MULTILINGUAL SETUP
## Days 15-21 (1 week)

### Overview
Phase 3 focuses on integrating forms and setting up multilingual support using Polylang.

---

## 3.1: WPFORMS CONFIGURATION

### Form 1: Contact Form

**Location:** /contact/ page (Section 3)

**Form Configuration:**

```
Form Name: Contact Form
Form ID: (auto-generated)
Notification Email: info@cassvita.com
Notification Subject: New Contact Form Submission

Fields:
├─ Field 1: Name
│  ├─ Type: Text
│  ├─ Label: "Full Name" (EN) / "Nom Complet" (FR)
│  ├─ Placeholder: "John Doe"
│  ├─ Required: Yes
│  └─ Validation: Text only
│
├─ Field 2: Email
│  ├─ Type: Email
│  ├─ Label: "Email Address" (EN) / "Adresse Email" (FR)
│  ├─ Placeholder: "name@example.com"
│  ├─ Required: Yes
│  └─ Validation: Valid email format
│
├─ Field 3: Phone
│  ├─ Type: Phone
│  ├─ Label: "Phone Number (Optional)" (EN) / "Numéro de Téléphone (Optionnel)" (FR)
│  ├─ Placeholder: "+1 (555) 000-0000"
│  ├─ Required: No
│  └─ Validation: Phone format
│
├─ Field 4: Subject
│  ├─ Type: Dropdown
│  ├─ Label: "Subject" (EN) / "Sujet" (FR)
│  ├─ Options:
│  │  ├─ General Inquiry (EN) / Demande Générale (FR)
│  │  ├─ Product Question (EN) / Question sur le Produit (FR)
│  │  ├─ Partnership Inquiry (EN) / Demande de Partenariat (FR)
│  │  └─ Other (EN) / Autre (FR)
│  ├─ Required: Yes
│  └─ Default: General Inquiry
│
├─ Field 5: Message
│  ├─ Type: Textarea
│  ├─ Label: "Message" (EN) / "Message" (FR)
│  ├─ Placeholder: "Your message here..."
│  ├─ Required: Yes
│  ├─ Min Length: 20 characters
│  └─ Max Length: 5000 characters
│
└─ Field 6: reCAPTCHA v3
   ├─ Type: reCAPTCHA v3
   ├─ Required: Yes
   └─ Score Threshold: 0.5 (default)

Confirmation Settings:
├─ Type: Show message
├─ Message: "Thank you for contacting us! We'll get back to you within 24-48 hours."
├─ Redirect: (optional - leave blank)
└─ Success Page: (leave blank)

Notification Settings:
├─ Send notification: Yes
├─ To Email: info@cassvita.com
├─ From Email: noreply@cassvita.com
├─ From Name: "Cassvita Contact Form"
├─ Subject: "New Contact Form Submission - {Name}"
├─ Reply To: {Email}
├─ Send copy to user: Yes
├─ User email template: Default confirmation

Advanced Settings:
├─ Store entries: Yes (for record keeping)
├─ Entry title: {Name} - {Subject}
├─ Page slug: contact-form-submissions
└─ Honeypot: Enabled (spam prevention)
```

**Email Templates:**

**Admin Notification Email:**
```
Subject: New Contact Form Submission - {Name}

Hello,

You have received a new contact form submission:

Name: {Name}
Email: {Email}
Phone: {Phone}
Subject: {Subject}
Message:
{Message}

View submission: [Link to entry in WordPress dashboard]

Best regards,
Cassvita Website
```

**User Confirmation Email:**
```
Subject: We Received Your Message - Cassvita

Dear {Name},

Thank you for reaching out to Cassvita!

We have received your message regarding: {Subject}

Our team will review your inquiry and get back to you as soon as possible, 
typically within 24-48 business hours.

Your Information:
- Name: {Name}
- Email: {Email}
- Subject: {Subject}

Best regards,
The Cassvita Team
info@cassvita.com
```

**Build Steps:**
1. Install WPForms Pro plugin (if not already done)
2. Go to WPForms → Add New
3. Choose template or start blank
4. Add fields in order listed above
5. Configure field labels & placeholders for EN (phase 3 will add FR translations)
6. Add reCAPTCHA v3
7. Configure notification emails
8. Set confirmation message
9. Enable honeypot
10. Test form submission
11. Save form

**Build Time:** 1.5 hours

---

### Form 2: Distributor Application

**Location:** /become-a-distributor/ page (Section 4)

**Form Configuration:**

```
Form Name: Distributor Application
Form ID: (auto-generated)
Notification Email: distributors@cassvita.com
Notification Subject: New Distributor Application - {Company Name}

Fields (5 Sections):

SECTION 1: Personal Information
├─ Field 1: Full Name
│  ├─ Type: Text
│  ├─ Label: "Full Name" (EN) / "Nom Complet" (FR)
│  ├─ Required: Yes
│  └─ Validation: Text
│
├─ Field 2: Email
│  ├─ Type: Email
│  ├─ Label: "Email Address" (EN) / "Adresse Email" (FR)
│  ├─ Required: Yes
│  └─ Validation: Valid email
│
├─ Field 3: Phone
│  ├─ Type: Phone
│  ├─ Label: "Phone Number" (EN) / "Numéro de Téléphone" (FR)
│  ├─ Required: Yes
│  └─ Validation: Phone format
│
└─ Field 4: Country/Location
   ├─ Type: Dropdown
   ├─ Label: "Country/Location" (EN) / "Pays/Lieu" (FR)
   ├─ Required: Yes
   └─ Options: [List of countries]

SECTION 2: Business Information
├─ Field 5: Company Name
│  ├─ Type: Text
│  ├─ Label: "Company Name" (EN) / "Nom de l'Entreprise" (FR)
│  ├─ Required: Yes
│
├─ Field 6: Business Type
│  ├─ Type: Dropdown
│  ├─ Label: "Business Type" (EN) / "Type d'Entreprise" (FR)
│  ├─ Required: Yes
│  └─ Options:
│     ├─ Retailer (EN) / Détaillant (FR)
│     ├─ Wholesaler (EN) / Grossiste (FR)
│     ├─ Exporter (EN) / Exportateur (FR)
│     └─ Other (EN) / Autre (FR)
│
├─ Field 7: Years in Business
│  ├─ Type: Number
│  ├─ Label: "Years in Business" (EN) / "Années en Affaires" (FR)
│  ├─ Required: Yes
│  └─ Min: 0, Max: 100
│
└─ Field 8: Number of Employees
   ├─ Type: Number
   ├─ Label: "Number of Employees" (EN) / "Nombre d'Employés" (FR)
   ├─ Required: Yes
   └─ Min: 1, Max: 10000

SECTION 3: Product Interest
├─ Field 9: Interested Products
│  ├─ Type: Checkboxes
│  ├─ Label: "Interested Products (Select All That Apply)" (EN) / "Produits Intéressés (Sélectionnez Tous les Produits)" (FR)
│  ├─ Required: Yes
│  └─ Options:
│     ├─ Cassava Flour (EN) / Farine de Manioc (FR)
│     ├─ Cassava Fufu (EN) / Fufu de Manioc (FR)
│     └─ Cassava Starch (EN) / Amidon de Manioc (FR)
│
└─ Field 10: Estimated Monthly Volume
   ├─ Type: Text
   ├─ Label: "Estimated Monthly Volume (in tonnes)" (EN) / "Volume Mensuel Estimé (en tonnes)" (FR)
   ├─ Required: No
   └─ Placeholder: "e.g., 10 tonnes"

SECTION 4: Additional Information
├─ Field 11: Business Description
│  ├─ Type: Textarea
│  ├─ Label: "Brief Business Description" (EN) / "Brève Description de l'Entreprise" (FR)
│  ├─ Required: Yes
│  └─ Max: 1000 characters
│
├─ Field 12: Distribution Area
│  ├─ Type: Text
│  ├─ Label: "Distribution Area/Territory" (EN) / "Zone/Territoire de Distribution" (FR)
│  ├─ Required: Yes
│
├─ Field 13: Sales Strategy
│  ├─ Type: Textarea
│  ├─ Label: "Your Sales Strategy" (EN) / "Votre Stratégie de Vente" (FR)
│  ├─ Required: Yes
│  └─ Max: 1000 characters
│
└─ Field 14: Upload Business Plan
   ├─ Type: File Upload
   ├─ Label: "Upload Business Plan (Optional)" (EN) / "Télécharger le Plan d'Affaires (Optionnel)" (FR)
   ├─ Required: No
   ├─ Allowed Types: PDF, DOC, DOCX
   └─ Max Size: 5 MB

SECTION 5: Agreement
├─ Field 15: Terms Agreement
│  ├─ Type: Checkbox
│  ├─ Label: "I agree to Cassvita terms and conditions" (EN) / "J'accepte les conditions générales de Cassvita" (FR)
│  ├─ Required: Yes
│  └─ Help Text: [Link to terms]
│
└─ Field 16: Newsletter Signup
   ├─ Type: Checkbox
   ├─ Label: "Subscribe to Cassvita newsletter" (EN) / "S'abonner à la newsletter Cassvita" (FR)
   ├─ Required: No
   └─ Default: Checked

Confirmation Settings:
├─ Type: Show message
├─ Message: "Thank you for your application! Our partnership team will review your information and contact you within 5-7 business days."
└─ Success Page: (optional)

Notification Settings:
├─ Send notification: Yes
├─ To Email: distributors@cassvita.com
├─ From Email: noreply@cassvita.com
├─ From Name: "Cassvita Distributor Portal"
├─ Subject: "New Distributor Application - {Company Name}"
├─ Include file uploads: Yes
└─ Send copy to user: Yes (auto-responder)

Advanced Settings:
├─ Store entries: Yes
├─ Entry title: "{Company Name} - {Country}"
└─ Honeypot: Enabled
```

**Email Templates:**

**Admin Notification:**
```
Subject: New Distributor Application - {Company Name}

New distributor application received:

--- APPLICANT INFORMATION ---
Name: {Full Name}
Email: {Email}
Phone: {Phone}
Location: {Country}

--- BUSINESS INFORMATION ---
Company: {Company Name}
Business Type: {Business Type}
Years in Business: {Years in Business}
Employees: {Number of Employees}

--- PRODUCT INTEREST ---
Interested Products: {Interested Products}
Estimated Monthly Volume: {Estimated Monthly Volume}

--- APPLICATION DETAILS ---
Business Description: {Business Description}
Distribution Area: {Distribution Area}
Sales Strategy: {Sales Strategy}
Business Plan Attached: Yes/No

--- PREFERENCES ---
Newsletter Signup: Yes/No

View full application: [Link to entry]
```

**Auto-Responder (to applicant):**
```
Subject: Your Distributor Application Has Been Received - Cassvita

Dear {Full Name},

Thank you for your interest in becoming a Cassvita distributor!

We have received your application for {Country} regarding {Interested Products}.

Your Application Details:
- Company: {Company Name}
- Business Type: {Business Type}
- Estimated Monthly Volume: {Estimated Monthly Volume} tonnes

Our partnership team will review your application and contact you within 5-7 business days to discuss next steps.

In the meantime, if you have any questions, please reach out:
Email: distributors@cassvita.com
WhatsApp: [WhatsApp number]

We're excited about the possibility of partnering with {Company Name}!

Best regards,
Partnership Team
Cassvita
```

**Build Steps:**
1. Go to WPForms → Add New
2. Start with blank form
3. Add 5 sections with page breaks between sections
4. Add all 16 fields in order listed above
5. Configure field labels & help text for EN (FR translations in Phase 3)
6. Set required fields
7. Add file upload settings (5 MB max, PDF/DOC/DOCX)
8. Configure admin notification email
9. Set auto-responder email
10. Configure confirmation message
11. Enable honeypot
12. Test form submission end-to-end
13. Test file upload functionality
14. Save form

**Build Time:** 2.5 hours

---

### Form 3: Newsletter Signup

**Location:** Footer (will be handled in Phase 3 footer template)

**Form Configuration:**

```
Form Name: Newsletter Signup
Form ID: (auto-generated)
Notification Email: marketing@cassvita.com

Fields:
├─ Field 1: Email
│  ├─ Type: Email
│  ├─ Label: "Email Address" (EN) / "Adresse Email" (FR)
│  ├─ Placeholder: "Enter your email..."
│  ├─ Required: Yes
│  └─ Validation: Valid email
│
└─ Field 2: reCAPTCHA v3
   ├─ Type: reCAPTCHA v3
   ├─ Required: Yes
   └─ Score Threshold: 0.5

Confirmation Settings:
├─ Type: Show message
├─ Message: "Thank you for subscribing!"
└─ Success Page: (leave blank)

Notification Settings:
├─ Send notification: Yes (to admin)
├─ To Email: marketing@cassvita.com
├─ From Email: noreply@cassvita.com
├─ Subject: "New Newsletter Signup - {Email}"
└─ Send copy to user: Yes (welcome email)

User Email Template:
```
Subject: Welcome to Cassvita Newsletter!

Hi there!

Thank you for subscribing to Cassvita's newsletter!

You'll now receive updates on:
- New product launches
- Impact stories from our communities
- Sustainability tips
- Partnership opportunities
- Exclusive offers

[Manage your preferences] [Unsubscribe]

Best regards,
The Cassvita Team
```

Advanced Settings:
├─ Store entries: Yes
└─ Honeypot: Enabled
```

**Build Steps:**
1. Go to WPForms → Add New
2. Add email field
3. Add reCAPTCHA
4. Configure confirmation message
5. Set notification emails
6. Enable honeypot
7. Test form
8. Save form

**Build Time:** 0.5 hours

---

## 3.2: POLYLANG MULTILINGUAL SETUP

### Step 1: Polylang Plugin Configuration

**Polylang Installation:** (Should already be done in Phase 1)

**Configuration Steps:**

1. Go to WordPress Admin → Languages

2. **Language Settings:**
   - Primary Language: English (EN)
   - Secondary Language: French (FR)
   - Default Language: English

3. **URL Structure:**
   - Setting: "Languages in subdirectories"
   - URLs will be:
     - English: `/en/page-name/`
     - French: `/fr/page-name/`

4. **Language Switcher Widget:**
   - Create a widget to allow users to toggle between EN/FR
   - Location: Header (to be added in footer template)

---

### Step 2: Page Translation Setup

**For Each Page Created in Phase 2:**

#### Process A: Create English Page
1. Go to WordPress Posts → Add New (or Pages → Add New)
2. Fill in content in English
3. Publish in English
4. Note the Page ID

#### Process B: Create French Translation
1. In the page editor, find "Languages" metabox
2. Click "Add Translation" for French
3. Duplicate English content to French translation draft
4. Translate all content from English to French
5. Publish French version

**Translation Mapping Reference:**

```
NAVIGATION ITEMS:
English → French
Home → Accueil
Products → Produits
Impact → Impact
Factories → Usines et Fermes
Partners → Partenaires
About → À Propos
Blog → Blog
Contact → Contact

PRODUCT NAMES:
Cassava Flour → Farine de Manioc
Cassava Fufu → Fufu de Manioc
Cassava Starch → Amidon de Manioc

PAGE TITLES:
Homepage → Page d'Accueil
Products → Produits
Cassava Flour → Farine de Manioc
Cassava Fufu → Fufu de Manioc
Cassava Starch → Amidon de Manioc
Impact → Impact
Factories & Farms → Usines et Fermes
Partners → Partenaires
About → À Propos
Blog → Blog
Contact → Contact
Become a Distributor → Devenir Distributeur

CTA BUTTONS:
Partner With Us → Partenez Avec Nous
View Products → Voir les Produits
Learn More → En Savoir Plus
Order Now → Commander Maintenant
Inquire → S'informer
Read More → Lire la Suite
Get in Touch → Nous Contacter
Become a Partner → Devenir Partenaire
Apply Now → Postuler Maintenant

COMMON LABELS:
Name → Nom
Email → E-mail
Phone → Téléphone
Message → Message
Submit → Soumettre
Cancel → Annuler
Search → Rechercher
No → Non
Yes → Oui
Loading → Chargement
Error → Erreur
Success → Succès
```

**Page Translation Order:**
```
Week 1 (Days 1-3):
├─ Homepage (EN + FR)
├─ Products Page (EN + FR)
└─ 3 Product Pages (EN + FR)

Week 1 (Days 4-7):
├─ Impact Page (EN + FR)
├─ Factories Page (EN + FR)
├─ Partners Page (EN + FR)
└─ About Page (EN + FR)

Week 2 (Days 8-10):
├─ Contact Page (EN + FR)
├─ Blog Page (EN + FR)
├─ Distributor Page (EN + FR)
└─ Buffer days

Week 2 (Days 11-14):
├─ Form translations (labels)
├─ Error page translations
└─ SEO translations
```

**Content Reference Files:**
- TEXT_CONTENT_EXTRACTION.md contains both EN and FR versions for all content

**Build Time:** 5-6 hours (depending on content volume)

---

### Step 3: Language Switcher Setup

**Location:** Header Template (or any accessible location)

**Polylang Language Switcher Widget:**

1. Go to WordPress Widgets/Appearance → Widgets
2. Add "Polylang - Language Switcher" widget
3. Configure:
   - Display type: "Flags + Names"
   - Flag size: 24x24px
   - Location: Header (right side, after navigation)
   - Hide languages with no posts: No
   - Hide current language: Yes (optional)

**Styling:**
```css
.pll-switcher {
  display: flex;
  gap: 12px;
  align-items: center;
}

.pll-switcher a {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
  color: #2D5016;
  transition: color 0.3s ease;
}

.pll-switcher a:hover {
  color: #F4A460;
}

.pll-switcher .pll-current-lang {
  color: #2D5016;
  border-bottom: 2px solid #2D5016;
}
```

**Build Time:** 0.5 hours

---

### Step 4: Form Translation Integration

**For Each WPForm (Contact, Distributor, Newsletter):**

1. Go to WPForms → Form editor
2. For each field:
   - Keep English label as primary
   - Use WPForms multilingual support OR
   - Create separate forms for each language (simpler approach)

**Recommended Approach for Phase 3:** Create English forms first, then duplicate for French versions.

**Alternative:** Use Polylang's integration with WPForms (if available in Pro version).

**Build Time:** 1.5 hours

---

## 3.3: FOOTER TEMPLATE SETUP

**Location:** Elementor Theme Builder → Footer

**Footer Structure:**

```
Footer Layout: 4-Column Grid

Column 1: Company Information
├─ Logo: Cassvita logo (180x60px)
├─ Description: "Leading sustainable cassava solutions in Africa"
├─ Social Icons:
│  ├─ Facebook
│  ├─ LinkedIn
│  ├─ Twitter
│  └─ Instagram
└─ Copyright: "© 2026 Cassvita. All rights reserved."

Column 2: Quick Links
├─ Heading: "Quick Links"
├─ Links:
│  ├─ Home → /
│  ├─ Products → /products
│  ├─ Impact → /impact
│  └─ About → /about

Column 3: Resources
├─ Heading: "Resources"
├─ Links:
│  ├─ Blog → /blog/
│  ├─ Factories → /factories/
│  ├─ Partners → /partners/
│  └─ Privacy Policy → /privacy/

Column 4: Newsletter
├─ Heading: "Stay Updated"
├─ Subheading: "Get news and updates"
└─ Newsletter Form: [Newsletter Signup Form ID]

Bottom Bar:
├─ Left: Copyright & Legal Links
├─ Center: Social Media Icons
└─ Right: Contact Info
```

**Build Steps:**
1. Go to Elementor → Theme Builder → Footer
2. Create new footer template
3. Add 4-column grid section
4. Build each column as specified
5. Add newsletter form widget to Column 4
6. Add social media icons
7. Configure responsive layout (4 col → 2 col → 1 col)
8. Test footer on all pages
9. Save and activate as site footer

**Build Time:** 2 hours

---

## 3.4: PHASE 3 SUMMARY

**Tasks Breakdown:**

| Task | Subtasks | Time |
|------|----------|------|
| **WPForms Configuration** | Contact, Distributor, Newsletter forms | 4.5 hrs |
| **Form Testing** | Submit, verify notifications, check uploads | 1 hr |
| **Polylang Setup** | Install, configure languages, language switcher | 1 hr |
| **Page Translations** | Translate 11 pages EN → FR | 5-6 hrs |
| **Form Translations** | Translate form labels & emails | 1.5 hrs |
| **Footer Template** | Design & build footer template | 2 hrs |
| **Footer Forms** | Integrate newsletter form in footer | 0.5 hr |
| **QA & Testing** | Test all forms, languages, footer | 2 hrs |
| **Buffer** | Buffer for issues/adjustments | 1 hr |
| | **TOTAL** | **~19 hours** |

---

---

# CONTENT SOURCES & REFERENCE

## Extracted Documentation Files

All content has been extracted from the React codebase into the following reference files in `c:\Users\Bluesky\Desktop\Projects\cassvita\`:

### 1. **TEXT_CONTENT_EXTRACTION.md** (25 KB)
- Complete text content for all pages
- English and French versions
- Form labels and placeholders
- Button text and CTAs
- Blog post content
- All navigation items

**Usage:** Copy/paste content directly into WordPress page editors

### 2. **PAGE_HIERARCHY_STRUCTURE.md** (35 KB)
- Complete site map
- Page structure and layout
- Section-by-section breakdown
- Component specifications
- Responsive design details
- Navigation structure

**Usage:** Reference for building pages in Elementor (section layouts, grid structure)

### 3. **FORMS_DOCUMENTATION.md** (45 KB)
- All form specifications
- Field details and validation rules
- Submission logic
- Email notifications
- Confirmation messages

**Usage:** Reference when configuring WPForms

### 4. **MEDIA_ASSETS_INVENTORY.csv** (8 KB)
- 20 media assets with file names
- File locations in React project
- Image dimensions
- File types and sizes

**Usage:** Know which images to use for each page

### 5. **CONTENT_MIGRATION_SPREADSHEET.csv** (20 KB)
- Page-by-page checklist
- Content status tracking
- Migration checklist
- Dependencies

**Usage:** Track progress through Phase 2 & 3

### 6. **ANALYTICS_SETUP_DOCUMENTATION.md** (40 KB)
- Current analytics setup (none)
- Recommended GA4 setup
- Tracking plan
- Goals and events

**Usage:** Reference for Phase 4 (Analytics Setup)

---

## WordPress Resources

### Local WordPress Instance
- **URL:** http://localhost:8000
- **Admin:** http://localhost:8000/wp-admin
- **Username:** (setup during Phase 1)
- **Database:** WordPress (MySQL)

### Plugins Already Installed
- Elementor Pro ✅
- Polylang ✅
- WPForms Pro ✅
- Yoast SEO ✅
- WP Rocket ✅
- Wordfence ✅
- UpdraftPlus ✅
- And 4 others (12 total)

### Theme
- Hello Elementor (already configured)

---

## Project Structure Reference

```
c:\Users\Bluesky\Desktop\Projects\cassvita\
├─ zcassvita-main/                          (React Source)
│  ├─ src/
│  │  ├─ components/
│  │  │  ├─ layout/Header.tsx
│  │  │  └─ ... other components
│  │  ├─ pages/
│  │  │  ├─ HomePage.tsx
│  │  │  ├─ ProductsPage.tsx
│  │  │  └─ ... other pages
│  │  ├─ assets/                            (Images & Videos)
│  │  │  ├─ hero-video.mp4
│  │  │  ├─ product-flour.png
│  │  │  ├─ product-fufu.png
│  │  │  ├─ product-starch.png
│  │  │  ├─ logo-harvard.png
│  │  │  ├─ logo-mit.png
│  │  │  ├─ logo-forbes.png
│  │  │  ├─ logo-nytimes.png
│  │  │  ├─ logo-wfp.png
│  │  │  ├─ farmer-woman.jpg
│  │  │  ├─ farmers-harvest.png
│  │  │  ├─ factory-interior.png
│  │  │  ├─ factory-processing.jpg
│  │  │  └─ ...more assets
│  │  └─ index.css
│  └─ README.md
│
├─ wordpress-cassvita/                      (WordPress Setup)
│  ├─ docker-compose.yml                    (Docker configuration)
│  ├─ plugins/
│  │  └─ (Custom plugins)
│  ├─ themes/
│  │  └─ (Theme customizations)
│  ├─ uploads/
│  └─ wordpress/                            (WordPress core)
│
├─ CASSVITA_WORDPRESS_MIGRATION_PROPOSAL.md (Project Plan)
├─ TEXT_CONTENT_EXTRACTION.md               (All page content)
├─ PAGE_HIERARCHY_STRUCTURE.md              (Layout reference)
├─ FORMS_DOCUMENTATION.md                   (Form specs)
├─ MEDIA_ASSETS_INVENTORY.csv               (Image list)
├─ CONTENT_MIGRATION_SPREADSHEET.csv        (Migration checklist)
└─ ANALYTICS_SETUP_DOCUMENTATION.md         (Analytics specs)
```

---

---

# DAILY CHECKLIST

## Phase 2: Page Building (Days 1-14)

### Week 1

**Day 1: Homepage - Part 1**
- [ ] Log into WordPress: http://localhost:8000/wp-admin
- [ ] Create new page: "Home"
- [ ] Set as homepage (Settings → Reading → Static Home Page)
- [ ] Open in Elementor editor
- [ ] Build Hero Section (video background + overlay + content)
- [ ] Save section
- [ ] Verify video plays and background displays

**Day 2: Homepage - Part 2**
- [ ] Continue homepage in Elementor
- [ ] Build Counter Section (4 animated counters)
- [ ] Build Featured Products Section (3 product cards)
- [ ] Test animations and responsive layout
- [ ] Save draft

**Day 3: Homepage - Part 3**
- [ ] Build Logo Carousel Section
- [ ] Build Impact Stories Carousel
- [ ] Build Final CTA Section
- [ ] Review entire homepage
- [ ] Test all sections responsive (mobile, tablet, desktop)
- [ ] Save as draft (do NOT publish yet)
- [ ] Screenshot for review

**Day 4: Product Pages - Flour**
- [ ] Create new page: "Cassava Flour"
- [ ] Set parent: Products
- [ ] Set URL: /products/cassava-flour/
- [ ] Build hero section with product image
- [ ] Build product overview section
- [ ] Build features & benefits sections
- [ ] Add "Learn More" buttons with correct links
- [ ] Save draft

**Day 5: Product Pages - Fufu**
- [ ] Create new page: "Cassava Fufu"
- [ ] Duplicate Flour page layout (faster)
- [ ] Update content to Fufu specifications
- [ ] Update images to fufu-specific assets
- [ ] Update product description and features
- [ ] Save draft

**Day 6: Product Pages - Starch**
- [ ] Create new page: "Cassava Starch"
- [ ] Duplicate one of the product page layouts
- [ ] Update all content to Starch specifications
- [ ] Update images and features
- [ ] Save draft

**Day 7: Buffer + Testing**
- [ ] Review all pages created so far
- [ ] Test homepage on mobile devices
- [ ] Test product pages on mobile
- [ ] Check all images load correctly
- [ ] Verify all links work (within WordPress, not external yet)
- [ ] Fix any spacing/alignment issues
- [ ] Save all changes

### Week 2

**Day 8: Information Pages - Impact**
- [ ] Create new page: "Impact"
- [ ] Build hero section
- [ ] Build counters section
- [ ] Build impact areas (3-column cards)
- [ ] Build impact stories/case studies
- [ ] Build goals timeline section
- [ ] Build partners CTA
- [ ] Save draft

**Day 9: Information Pages - Factories**
- [ ] Create new page: "Factories & Farms"
- [ ] Build hero section
- [ ] Build facility showcase cards (2-3 facilities)
- [ ] Build production process (5-6 steps visual)
- [ ] Build quality standards section
- [ ] Add "Request Tour" CTA
- [ ] Save draft

**Day 10: Information Pages - Partners & About**
- [ ] Create new page: "Partners"
- [ ] Build partnership benefits section
- [ ] Build featured partners section
- [ ] Build partnership categories cards
- [ ] Save draft
- [ ] Create new page: "About"
- [ ] Build company story section
- [ ] Build mission/vision/values cards
- [ ] Build timeline section
- [ ] Save draft

**Day 11: Support Pages - Contact, Blog, Distributor**
- [ ] Create new page: "Contact"
- [ ] Build contact info section (3 cards)
- [ ] Add placeholder for contact form (will integrate in Phase 3)
- [ ] Add embedded Google Map
- [ ] Save draft
- [ ] Create new page: "Blog"
- [ ] Set up blog template/layout
- [ ] Add featured post section
- [ ] Add blog grid section
- [ ] Save draft
- [ ] Create new page: "Become a Distributor"
- [ ] Build benefits section
- [ ] Build requirements section
- [ ] Add placeholder for distributor form
- [ ] Save draft

**Day 12: Image Optimization**
- [ ] Go through all pages
- [ ] Optimize all images (compress, resize)
- [ ] Add alt text to all images
- [ ] Test page load times with Google PageSpeed Insights
- [ ] Optimize images further if needed (target: < 3s load time)
- [ ] Verify all images still look good

**Day 13: Content Verification**
- [ ] Review all pages for content accuracy
- [ ] Compare against TEXT_CONTENT_EXTRACTION.md file
- [ ] Verify all text is correct (no typos)
- [ ] Verify all buttons link to correct pages
- [ ] Check all colors match brand palette
- [ ] Verify all fonts are correct (Plus Jakarta Sans headings, Source Sans 3 body)
- [ ] Document any corrections needed

**Day 14: Mobile Testing & Final Review**
- [ ] Test all 11 pages on mobile devices (320px, 375px, 414px widths)
- [ ] Test all pages on tablets (768px, 1024px widths)
- [ ] Test all pages on desktop (1200px+)
- [ ] Verify responsive design is correct
- [ ] Test all buttons and interactions on touch devices
- [ ] Check navigation menu works on mobile
- [ ] Document any responsive design fixes needed
- [ ] Final review with stakeholders
- [ ] Make final adjustments
- [ ] All pages saved as drafts (ready for Phase 3)

---

## Phase 3: Forms & Multilingual (Days 15-21)

### Week 3

**Day 15: WPForms Setup - Contact Form**
- [ ] Go to WPForms → Add New Form
- [ ] Create Contact Form with 6 fields:
  - [ ] Name (Text)
  - [ ] Email (Email)
  - [ ] Phone (Phone)
  - [ ] Subject (Dropdown)
  - [ ] Message (Textarea)
  - [ ] reCAPTCHA v3
- [ ] Configure notification email to info@cassvita.com
- [ ] Set up user confirmation email
- [ ] Create confirmation message
- [ ] Enable honeypot
- [ ] Test form submission
- [ ] Verify admin notification email received
- [ ] Verify user confirmation email sent
- [ ] Save form
- [ ] Note form ID

**Day 16: WPForms Setup - Distributor & Newsletter**
- [ ] Create Distributor Application Form (16 fields, 5 sections)
- [ ] Configure all field labels, validations, types
- [ ] Set up admin notification email to distributors@cassvita.com
- [ ] Set up auto-responder email
- [ ] Configure file upload settings
- [ ] Test form submission with file upload
- [ ] Test email notifications
- [ ] Save form and note ID
- [ ] Create Newsletter Signup Form (2 fields)
- [ ] Configure notification and welcome email
- [ ] Test form submission
- [ ] Save form and note ID

**Day 17: Forms Integration & Testing**
- [ ] Go to Contact page
- [ ] Embed Contact Form in Section 3 placeholder
- [ ] Test form on page (submit, verify emails)
- [ ] Go to Distributor page
- [ ] Embed Distributor Application Form in placeholder
- [ ] Test form on page (submit with file, verify emails)
- [ ] Go to Footer (template builder)
- [ ] Add Newsletter Form to footer column 4
- [ ] Test newsletter signup in footer
- [ ] Verify all forms submit correctly
- [ ] Check form styling matches site design
- [ ] Make CSS adjustments if needed

**Day 18: Polylang Configuration & Homepage Translation**
- [ ] Verify Polylang plugin is active
- [ ] Go to Languages → Settings
- [ ] Configure:
  - [ ] Primary Language: English (EN)
  - [ ] Secondary Language: French (FR)
  - [ ] URL Structure: Subdirectories (/en/, /fr/)
  - [ ] Default Language: English
- [ ] Create language switcher widget
- [ ] Place in header template (right side)
- [ ] Test language switcher functionality
- [ ] Go to Homepage page
- [ ] Click "Languages" metabox
- [ ] Create French translation
- [ ] Translate all homepage content to French
  - [ ] Hero section text
  - [ ] Counter labels
  - [ ] Product names & descriptions
  - [ ] Impact stories
  - [ ] All button text
  - [ ] All headings and body copy
- [ ] Verify French version displays correctly
- [ ] Publish French translation

**Day 19: Product & Information Pages Translation**
- [ ] Translate 3 Product Pages (Flour, Fufu, Starch) to French
  - [ ] Create French translations
  - [ ] Copy English content to FR draft
  - [ ] Translate all product descriptions
  - [ ] Translate all feature labels
  - [ ] Translate buttons and CTAs
  - [ ] Publish French versions
- [ ] Translate 4 Information Pages (Impact, Factories, Partners, About) to French
  - [ ] Create French translations
  - [ ] Translate all content
  - [ ] Translate all section headings
  - [ ] Publish French versions

**Day 20: Support Pages & Form Translation**
- [ ] Translate 3 Support Pages to French:
  - [ ] Contact page (labels, button text)
  - [ ] Blog page (headings, labels)
  - [ ] Distributor page (benefits, requirements)
- [ ] Translate Form labels to French:
  - [ ] Go to WPForms Contact Form
  - [ ] Update field labels for French display (or use separate forms)
  - [ ] Translate placeholder text
  - [ ] Update validation messages
  - [ ] Test form in French
- [ ] Repeat for Distributor & Newsletter forms
- [ ] Verify all forms work in both languages
- [ ] Test language switcher on all pages

**Day 21: QA, Footer, & Final Review**
- [ ] Build Footer Template in Elementor
  - [ ] 4-column layout
  - [ ] Add company info column
  - [ ] Add quick links column
  - [ ] Add resources column
  - [ ] Add newsletter form column
  - [ ] Add social media icons
  - [ ] Set footer to responsive layout
  - [ ] Test on all devices
- [ ] Test entire site end-to-end:
  - [ ] Navigate through all pages (EN & FR)
  - [ ] Test language switcher on each page
  - [ ] Submit all forms (Contact, Distributor, Newsletter)
  - [ ] Verify notifications sent correctly
  - [ ] Test responsive design (mobile, tablet, desktop)
  - [ ] Check all links work
  - [ ] Verify images display
  - [ ] Check load times
- [ ] Final adjustments and fixes
- [ ] Get stakeholder approval
- [ ] Prepare for Phase 4 (SEO, Analytics, Testing)

---

---

# POST-IMPLEMENTATION VERIFICATION

## Verification Checklist

### ✅ Phase 2 Verification (After Day 14)

**Pages Created:**
- [ ] Homepage (/)
- [ ] Products (/products/)
- [ ] Cassava Flour (/products/cassava-flour/)
- [ ] Cassava Fufu (/products/cassava-fufu/)
- [ ] Cassava Starch (/products/cassava-starch/)
- [ ] Impact (/impact/)
- [ ] Factories & Farms (/factories/)
- [ ] Partners (/partners/)
- [ ] About (/about/)
- [ ] Contact (/contact/)
- [ ] Blog (/blog/)
- [ ] Become a Distributor (/become-a-distributor/)

**Page Quality (per page):**
- [ ] All sections built (header, content, footer)
- [ ] All content copied accurately from extraction files
- [ ] All images optimized and displaying
- [ ] All buttons have correct links
- [ ] Mobile responsive (tested at 320px, 768px, 1024px)
- [ ] Typography correct (headings & body fonts)
- [ ] Colors match brand palette (#2D5016, #F4A460, etc.)
- [ ] No broken links or missing images
- [ ] Page load time < 3 seconds
- [ ] No console errors (F12 DevTools)
- [ ] Accessible (can navigate with keyboard)

**Overall Quality:**
- [ ] Consistent design across all pages
- [ ] Consistent navigation experience
- [ ] Professional appearance
- [ ] All CTAs visible and clear
- [ ] No typos or grammar errors
- [ ] All translations ready for Phase 3
- [ ] All pages saved as drafts

---

### ✅ Phase 3 Verification (After Day 21)

**Forms Implemented:**
- [ ] Contact Form created and tested
  - [ ] All 6 fields present and functional
  - [ ] Form submits successfully
  - [ ] Admin notification email received
  - [ ] User confirmation email sent
  - [ ] Confirmation message displays

- [ ] Distributor Application Form created and tested
  - [ ] All 16 fields present
  - [ ] File upload works
  - [ ] Form submits successfully
  - [ ] Admin notification with attachments received
  - [ ] Auto-responder email sent to applicant
  - [ ] Confirmation message displays

- [ ] Newsletter Signup Form created and tested
  - [ ] Email field functional
  - [ ] reCAPTCHA working
  - [ ] Form submits successfully
  - [ ] Welcome email sent
  - [ ] Confirmation message displays

**Multilingual Setup:**
- [ ] Polylang installed and configured
- [ ] Languages set: English (EN) and French (FR)
- [ ] URL structure: /en/ and /fr/ subdirectories
- [ ] Language switcher visible and functional
- [ ] All 11+ pages available in both languages
- [ ] All content translated to French
- [ ] All form labels translated to French
- [ ] Language switcher works on all pages
- [ ] No untranslated content visible

**Footer Implementation:**
- [ ] Footer template created
- [ ] 4-column layout implemented
- [ ] Company info column complete
- [ ] Quick links column complete
- [ ] Resources column complete
- [ ] Newsletter signup form in footer
- [ ] Social media icons present
- [ ] Footer displays on all pages
- [ ] Footer responsive on mobile/tablet/desktop
- [ ] Footer translated to French

**Overall Site Quality:**
- [ ] No broken links (test with link checker)
- [ ] No 404 errors (check WordPress error logs)
- [ ] No console errors (F12 DevTools)
- [ ] All images loading correctly
- [ ] Page load times < 3 seconds
- [ ] Mobile responsive (tested at 320px, 768px, 1024px)
- [ ] Touch-friendly (buttons 48x48px minimum)
- [ ] Accessible (keyboard navigation, ARIA labels)
- [ ] Forms work on mobile
- [ ] All CTAs functional
- [ ] Professional appearance throughout

---

## Known Issues & Troubleshooting

### Common Issues

**Issue 1: Forms not sending emails**
- Solution: Check SMTP settings in WPForms
- Check spam folder for emails
- Verify email addresses are correct

**Issue 2: Language switcher not visible**
- Solution: Widget may not be placed in header template
- Check Widgets page for Polylang switcher
- Ensure header template is being used

**Issue 3: Images not displaying**
- Solution: Verify images uploaded to media library
- Check image URLs in Elementor
- Verify image file names match between sites

**Issue 4: Page load slow**
- Solution: Compress images further
- Disable unused plugins
- Enable WP Rocket caching
- Check Google PageSpeed Insights recommendations

**Issue 5: Form field labels not translated**
- Solution: Either manually translate each form's field labels
- Or create separate forms for each language
- Use Polylang's string translation feature

---

## Performance Targets

### Target Metrics

**Page Speed:**
- Page Load Time: < 3 seconds (target: 2-2.5 seconds)
- First Contentful Paint (FCP): < 1.8 seconds
- Largest Contentful Paint (LCP): < 2.5 seconds
- Cumulative Layout Shift (CLS): < 0.1
- Desktop PageSpeed Score: > 90
- Mobile PageSpeed Score: > 80

**Functionality:**
- Form submission success rate: 99%
- Email delivery rate: 99%
- Uptime: 99.9%
- Error rate: < 0.1%

**User Experience:**
- Responsive design: Works at all breakpoints
- Mobile usability: Touch-friendly, readable text
- Accessibility: WCAG 2.1 AA compliant
- Readability: Flesch Reading Ease > 60

---

## Next Steps (Phase 4)

After completing Phases 2 & 3, the next steps are:

1. **Phase 4: SEO Optimization & Analytics Setup** (Days 22-24)
   - Configure Yoast SEO per page
   - Set up Google Analytics 4
   - Configure search console
   - Generate XML sitemaps

2. **Phase 5: Testing & Quality Assurance** (Days 25-26)
   - Full functional testing
   - Browser compatibility testing
   - Performance testing
   - Security testing

3. **Phase 6: Launch Preparation** (Day 27)
   - Final review & approvals
   - Launch communication plan
   - Training for team
   - Backup & disaster recovery plan

4. **Phase 7: Launch & Post-Launch Support** (Day 28+)
   - Site deployment
   - Launch announcements
   - Monitor performance
   - Provide ongoing support

---

## Document Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 18, 2026 | Proposal Team | Initial proposal |
| 2.0 | Feb 18, 2026 | Implementation Team | Phase 2 & 3 detailed procedures |

---

## Contact & Support

For questions or issues during implementation:

- **Project Manager:** [Contact details]
- **Technical Support:** [Contact details]
- **Content Questions:** [Contact details]

---

**END OF PHASE 2 & 3 IMPLEMENTATION PLAN**

---

**READY FOR IMPLEMENTATION**

This document provides complete step-by-step procedures for:
- ✅ Building 11+ WordPress pages in Elementor
- ✅ Migrating all content from React extraction files
- ✅ Configuring 3 WPForms (Contact, Distributor, Newsletter)
- ✅ Setting up bilingual support (English & French) with Polylang
- ✅ Building footer template with integrated forms

**Estimated Timeline:** 3 weeks (Days 1-21)  
**Total Effort:** ~50 hours of implementation work  
**Resource Required:** 1-2 WordPress/Elementor developers

**Start Date:** [Date to begin]  
**Target Completion:** 3 weeks from start date

---
