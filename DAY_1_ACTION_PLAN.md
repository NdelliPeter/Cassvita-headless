# CASSVITA PHASE 2 IMPLEMENTATION - DAY 1 ACTION PLAN
## Getting Started with Page Building

**Date:** March 5, 2026  
**Phase:** Phase 2 (Page Building & Content Migration)  
**Duration:** Days 1-14  
**Status:** STARTING NOW

---

## 🎯 TODAY'S MISSION (Day 1)

Build the foundation of the Cassvita WordPress website by creating and partially building the Homepage.

**Goal:** Homepage structure created with first 2-3 sections completed  
**Time Required:** 3-4 hours  
**Content Reference:** TEXT_CONTENT_EXTRACTION.md  
**Layout Reference:** PAGE_HIERARCHY_STRUCTURE.md  

---

## ✅ PRE-IMPLEMENTATION CHECKLIST

Before starting, verify everything is in place:

### Infrastructure Check
```
WordPress Running?
☐ Visit http://localhost:8000 in browser
   Expected: Cassvita website loads (with basic header from Phase 1)

WordPress Admin?
☐ Visit http://localhost:8000/wp-admin
   Expected: Login page or admin dashboard

Elementor Active?
☐ In WordPress: Plugins → Check "Elementor Pro" marked as Active
   Expected: Shows "Active" status

Polylang Installed?
☐ In WordPress: Plugins → Check "Polylang" marked as Active
   Expected: Shows "Active" status

WPForms Installed?
☐ In WordPress: Plugins → Check "WPForms Pro" marked as Active
   Expected: Shows "Active" status

Database Connected?
☐ phpMyAdmin: http://localhost:8081
   Expected: Can access database dashboard
```

### Documentation Verification
```
Have These Files Accessible?
☐ IMPLEMENTATION_PLAN_PHASE_2_3.md (current file)
☐ TEXT_CONTENT_EXTRACTION.md (content to copy)
☐ PAGE_HIERARCHY_STRUCTURE.md (layout specifications)
☐ QUICK_START_GUIDE.md (quick reference)
```

### Browser & Development Tools
```
Browser Ready?
☐ Have Chrome/Firefox/Safari open
☐ VS Code or text editor open (optional, for reference)
☐ DevTools ready (F12 to open)
☐ WordPress admin tab and website tab both open

Ready to Build?
☐ Logged into WordPress as admin
☐ Elementor installed and accessible
☐ No console errors (F12 → Console)
```

---

## 🏗️ DAY 1 STEP-BY-STEP PROCEDURES

### STEP 1: Create the Homepage Page (15 minutes)

1. **Log into WordPress Admin**
   - URL: http://localhost:8000/wp-admin
   - Enter your credentials
   - Verify dashboard loads

2. **Navigate to Pages**
   - Click: "Pages" in left sidebar
   - Should show existing pages (if any)

3. **Create New Page**
   - Click: "Add New" button
   - Title: "Home"
   - Leave content area empty (we'll use Elementor)
   - DON'T PUBLISH YET - just save as draft

4. **Set as Homepage**
   - Go to: Settings → Reading
   - Under "Your homepage displays": Select "Static page"
   - Homepage: Select "Home" from dropdown
   - Save changes
   - This sets the Home page as your site's homepage

5. **Note Page ID**
   - Go back to Pages list
   - Find "Home" page
   - Hover over page title to see URL
   - Note the page ID (e.g., ?post=7)
   - Write it down: Homepage ID = ___

---

### STEP 2: Open Page in Elementor Editor (10 minutes)

1. **Access Elementor Editor**
   - Go to Pages → Click "Home"
   - Click blue "Edit with Elementor" button
   - Elementor editor opens in new tab or fullscreen

2. **Understand the Interface**
   ```
   Left Panel: Widgets & Elements
   ├─ Add widgets (heading, image, button, etc.)
   ├─ Sections & containers
   └─ Responsive settings
   
   Center: Canvas (where you build)
   ├─ Drag/drop elements
   ├─ Edit content
   └─ Arrange sections
   
   Right Panel: Element Settings
   ├─ Style options
   ├─ Responsive controls
   └─ Advanced settings
   ```

3. **Set Page to Full Width**
   - Right-click on page
   - Select: "Page Settings"
   - Look for: "Display" or "Layout"
   - Select: "Full Width" or "Elementor Full Width"
   - Save

---

### STEP 3: Build Hero Section (1.5-2 hours)

**Section Purpose:** Dramatic introduction with video background, headline, subheadline, and 2 CTAs

#### Content to Use
```
Source: TEXT_CONTENT_EXTRACTION.md → "HOMEPAGE - Section 1: Hero Banner"

Headline (H1):
EN: "Transforming Cassava into Opportunity"
FR: "Transformer le Manioc en Opportunité"

Subheadline:
EN: "Sustainable agribusiness solutions that empower farmers and communities across Africa"
FR: "Solutions d'agrobusiness durable qui autonomisent les agriculteurs et les communautés en Afrique"

Button 1 Text: "Partner With Us"
Button 1 Link: /contact/

Button 2 Text: "View Products"
Button 2 Link: /products/

Badge Text: "Sustainable Agribusiness"
```

#### Build Steps

**3.1: Add New Section**
- In Elementor, click: "+ Add" button
- Choose: "Section"
- Elementor adds blank section to canvas

**3.2: Configure Section as Hero**
1. Click on section to select
2. Right-click → "Edit Section"
3. Go to "Style" tab
4. Set:
   - Background Type: Video (if available) OR Image
   - For Video: 
     - Source: Upload hero-video.mp4 from /src/assets/
     - Video Options: Autoplay ✓, Loop ✓, Mute ✓
   - Height: Custom → 600px (desktop)
   - Text Color: White (#FFFFFF)
   - Alignment: Center Horizontally + Vertically

5. Add Dark Overlay (for text readability):
   - In same Style tab
   - Find: "Overlay" section
   - Enable Overlay: Yes
   - Overlay Color: Black
   - Opacity: 30% (rgba(0,0,0,0.3))

**3.3: Add Content Elements**
1. Inside the hero section, click to add column
2. Add Text Widget for Badge:
   - Add Widget → Search "Text"
   - Content: "Sustainable Agribusiness"
   - Style:
     - Font: Plus Jakarta Sans
     - Size: 14px
     - Color: #2D5016
     - Background: rgba(45, 80, 22, 0.1) [light green]
     - Padding: 8px 16px
     - Border Radius: 20px
     - Font Weight: 600

3. Add Heading Widget (H1):
   - Add Widget → Search "Heading"
   - Heading Type: H1
   - Content: "Transforming Cassava into Opportunity"
   - Style:
     - Font: Plus Jakarta Sans
     - Size: 48px (desktop) / 32px (mobile)
     - Weight: 700 (Bold)
     - Color: White
     - Align: Center

4. Add Paragraph Widget (Subheading):
   - Add Widget → Search "Text Editor"
   - Content: "Sustainable agribusiness solutions..."
   - Style:
     - Font: Source Sans 3
     - Size: 18px (desktop) / 16px (mobile)
     - Color: #F0F0F0 (light gray)
     - Align: Center

5. Add Button Container (2 buttons):
   - Add Widget → Search "Button"
   - Text: "Partner With Us"
   - Link: /contact/
   - Style:
     - Background: #2D5016 (Primary)
     - Text Color: White
     - Padding: 12px 32px
     - Border Radius: 8px
     - Font Weight: 600
     - Hover Color: #1E4D2B (darker green)

   - Add another button widget:
   - Text: "View Products"
   - Link: /products/
   - Style:
     - Background: #F4A460 (Secondary)
     - Text Color: White
     - Padding: 12px 32px
     - Border Radius: 8px
     - Hover: Darker orange

**3.4: Responsive Mobile Adjustments**
1. Click: Mobile icon (bottom left of Elementor)
2. For each element:
   - Heading size: 32px (mobile)
   - Subheading size: 16px (mobile)
   - Hero height: 400px (mobile)
   - Check text is readable
3. Click: Desktop icon to return

**3.5: Save Section**
- Click: "Save" button in Elementor toolbar
- Verify hero displays correctly on preview

---

### STEP 4: Build Counter Section (45 minutes - 1 hour)

**Section Purpose:** Display 4 animated statistics with icons

#### Content to Use
```
Counter 1: "500+" farmers supported
Counter 2: "15+" communities served
Counter 3: "200+" tonnes produced
Counter 4: "5+" awards received
```

#### Build Steps

**4.1: Add New Section**
- Click: "+ Add" in Elementor
- Choose: "Section"

**4.2: Configure Section**
1. Right-click section → "Edit Section"
2. Style tab:
   - Background: Light gray (#F5F5F5)
   - Padding: 60px top/bottom, 20px left/right
   - Text Color: #2D5016

**4.3: Add 4-Column Grid**
1. Click in section to add column
2. Choose: 4-column layout (1/4 width each)
3. On mobile: 2 columns (1/2 width each)

**4.4: Add Counters**

For each column (4 times):
1. Add Widget → Search "Counter"
   - If no Counter widget, use:
     - Icon widget (icon)
     - Heading widget (number)
     - Text widget (label)

2. Configure Counter:
   - Number: (e.g., "500")
   - Suffix: "+" 
   - Label: "Farmers Supported"
   - Icon: Users icon from Lucide Icons

3. Style:
   - Number:
     - Font: Plus Jakarta Sans
     - Size: 48px
     - Weight: 700
     - Color: #2D5016
   - Label:
     - Font: Source Sans 3
     - Size: 18px
     - Color: #333333
   - Icon:
     - Size: 40px
     - Color: #2D5016

**4.5: Animation (Optional)**
- Select counter element
- Advanced tab → Motion Effects
- Add animation: "Fade In"
- Trigger: On Scroll

**4.6: Save**
- Click: "Save" button

---

### STEP 5: Quick Mobile Test (15 minutes)

1. **Responsive Preview**
   - In Elementor, click: Device icons at bottom
   - Test at: Mobile (375px), Tablet (768px), Desktop (1200px)
   - Verify text is readable at all sizes
   - Check buttons are visible and clickable
   - Verify spacing looks good

2. **Preview Full Page**
   - Click: "Preview" button in Elementor
   - Open in new tab
   - Click on both CTA buttons to verify links work
   - Scroll to see both sections you built

3. **Document Issues**
   - Take screenshots of any issues
   - Note anything that needs adjustment
   - (Don't worry about perfection today - it's draft)

---

## 📋 DAY 1 CHECKLIST

### Morning (Pre-Implementation)
- [ ] Verified WordPress is running
- [ ] Verified WordPress admin access
- [ ] Verified Elementor is installed & active
- [ ] Opened IMPLEMENTATION_PLAN_PHASE_2_3.md
- [ ] Had TEXT_CONTENT_EXTRACTION.md open
- [ ] Had PAGE_HIERARCHY_STRUCTURE.md available

### Building Homepage
- [ ] Created "Home" page in WordPress
- [ ] Set as homepage (Settings → Reading)
- [ ] Noted page ID: ___
- [ ] Opened in Elementor editor
- [ ] Set page to full width

### Hero Section
- [ ] Added new section
- [ ] Set up video/image background
- [ ] Added dark overlay for readability
- [ ] Added badge widget ("Sustainable Agribusiness")
- [ ] Added H1 heading ("Transforming Cassava...")
- [ ] Added subheadline paragraph
- [ ] Added 2 CTA buttons (Partner With Us, View Products)
- [ ] Configured button links
- [ ] Styled to match design system:
   - [ ] Primary color (#2D5016)
   - [ ] Secondary color (#F4A460)
   - [ ] Font: Plus Jakarta Sans (headings)
   - [ ] Font: Source Sans 3 (body)
- [ ] Tested responsive layout (mobile, tablet, desktop)
- [ ] Saved hero section

### Counter Section
- [ ] Added new section (background #F5F5F5)
- [ ] Set to 4-column grid (1/4 width each)
- [ ] Added 4 counters:
   - [ ] 500+ Farmers Supported
   - [ ] 15+ Communities Served
   - [ ] 200+ Tonnes Produced
   - [ ] 5+ Awards Received
- [ ] Added icons to each counter
- [ ] Styled counters (color, font size, spacing)
- [ ] Tested responsive layout
- [ ] Saved counter section

### Final Testing
- [ ] Previewed homepage on desktop
- [ ] Previewed homepage on mobile (375px)
- [ ] Previewed homepage on tablet (768px)
- [ ] Clicked both CTA buttons (checked they link correctly)
- [ ] Verified text is readable at all sizes
- [ ] Verified images/videos load
- [ ] Saved page as draft (NOT published)
- [ ] Took screenshot of completed sections

### Documentation
- [ ] Noted any issues or adjustments needed
- [ ] Recorded page ID: ___________
- [ ] Noted which sections need more work
- [ ] Prepared notes for Day 2

---

## 📸 END OF DAY 1: WHAT SHOULD LOOK LIKE

**Homepage should have:**
1. ✅ Hero section with:
   - Video background (hero-video.mp4)
   - Badge: "Sustainable Agribusiness"
   - Heading: "Transforming Cassava into Opportunity"
   - Subheading: About sustainable agribusiness
   - Button 1: "Partner With Us" → /contact/
   - Button 2: "View Products" → /products/

2. ✅ Counter section with:
   - Light gray background (#F5F5F5)
   - 4 columns on desktop, 2 on tablet, 1 on mobile
   - Counter 1: 500+ Farmers Supported
   - Counter 2: 15+ Communities Served
   - Counter 3: 200+ Tonnes Produced
   - Counter 4: 5+ Awards Received

3. ✅ All text centered and readable
4. ✅ All colors matching brand palette
5. ✅ Mobile responsive

---

## ⏭️ TOMORROW (Day 2)

Tomorrow you'll continue the homepage with:
- Section 3: Featured Products (3-column product cards)
- Start of Section 4: Logo Carousel

Then Days 3-6: Complete homepage and build product pages.

---

## 🆘 TROUBLESHOOTING - IF SOMETHING GOES WRONG

### "Elementor button says 'Edit with Elementor' but doesn't open"
**Solution:**
1. Make sure you're on the page (Pages → Home)
2. Try refreshing the page
3. Click the pencil icon instead of the button text
4. If still stuck: Try opening in incognito/private browser

### "Video background not playing"
**Solution:**
1. Make sure video file exists: /src/assets/hero-video.mp4
2. Try uploading video again to media library
3. Use static image instead for now (product-hero.jpg)
4. Check browser console (F12) for errors

### "Text not centered"
**Solution:**
1. Select text widget
2. Right side panel → Content
3. Look for "Alignment" option
4. Select: Center

### "Colors don't match"
**Solution:**
1. Double-check hex codes:
   - Primary: #2D5016 (not #2d5016 - case doesn't matter but format does)
   - Secondary: #F4A460
   - Text: #333333
2. Click color picker and paste hex code

### "Mobile layout is broken"
**Solution:**
1. Click mobile device icon at bottom of Elementor
2. Adjust element widths individually
3. Reduce font sizes for mobile
4. Make sure buttons are visible (not hidden)

### "Page loads very slowly"
**Solution:**
1. Video might be too large - compress it
2. Images might be unoptimized - use TinyPNG.com
3. Close other browser tabs
4. Clear cache (Ctrl+Shift+Delete)

---

## 📞 QUICK REFERENCE CONTACTS

Need help?
- **Elementor Tutorial:** youtube.com/elementor
- **WordPress Help:** wordpress.org/support
- **CSS Issues:** Check right panel in Elementor

---

## ✅ YOU'RE READY!

You now have everything you need to build Day 1. Follow the steps above and you'll have a professional-looking homepage hero and statistics section completed.

**Next Step:** Go to http://localhost:8000/wp-admin and click Pages → Add New

**Good luck! You've got this! 🚀**

---

**Time to Start:** Right now!  
**Expected Completion:** 3-4 hours  
**Success Criteria:** Homepage with 2 complete sections, mobile responsive, saved as draft

---
