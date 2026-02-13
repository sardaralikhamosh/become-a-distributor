# ALOESUN Become a Distributor Page - 7 Sections Installation Guide

## 📋 Overview
This is a complete "Become a Distributor" page created as **7 separate Shopify sections** that clone the PDF design exactly, with ALOESUN pink branding (#f181b2) and Poppins font family matching your official website.

## 🎨 What's Included

### **7 Individual Sections:**

1. **Section 1: Distributor Hero** - Video background with CTA
2. **Section 2: How to Become Steps** - 3-step process
3. **Section 3: Benefits Section** - 3 benefit cards
4. **Section 4: Requirements Accordion** - Expandable requirements
5. **Section 5: Documents Accordion** - Documents required
6. **Section 6: CTA Distributor** - Image + content layout
7. **Section 7: Contact Form** - Application form with social links

---

## 📁 Files Provided

```
section-1-distributor-hero.liquid
section-2-how-to-become.liquid
section-3-benefits.liquid
section-4-requirements.liquid
section-5-documents.liquid
section-6-cta-distributor.liquid
section-7-contact-form.liquid
```

---

## 🚀 Installation Steps

### Step 1: Upload All Section Files

1. Go to **Shopify Admin** → **Online Store** → **Themes**
2. Click **Actions** → **Edit code**
3. In the **Sections** folder, click **Add a new section**
4. For each of the 7 files:
   - Create a new section
   - Name it exactly as shown (e.g., `section-1-distributor-hero`)
   - Paste the code from the corresponding `.liquid` file
   - Click **Save**

### Step 2: Create the Distributor Page

1. Go to **Online Store** → **Pages**
2. Click **Add page**
3. **Title**: "Become a Distributor"
4. **Content**: Leave empty (we'll add sections in customizer)
5. Click **Save**

### Step 3: Add Sections to the Page

1. Click **Customize** on the distributor page
2. Click **Add section** at the top
3. Add all 7 sections in this order:
   - Distributor Hero
   - How to Become Steps
   - Benefits Section
   - Requirements Accordion
   - Documents Accordion
   - CTA Distributor
   - Contact Form Distributor

---

## 🎨 Section Details & Configuration

### **Section 1: Distributor Hero**

**What it does:** Full-width hero with auto-playing video background

**Customization options:**
- Hero Title (default: "Become a Distributor")
- Hero Subtitle
- Button Text
- Button Link
- **Background Video URL** (upload MP4 to Files)

**Styling:**
- Pink overlay: 75% opacity
- White text with drop shadow
- White button that turns pink on hover
- Height: 600px (500px mobile)

**Video requirements:**
- Format: MP4 (H.264 codec)
- Resolution: 1920x1080 minimum
- Duration: 10-30 seconds (loops)
- File size: Under 10MB
- Auto-plays muted

---

### **Section 2: How to Become Steps**

**What it does:** Shows 3-step process with Apply Now button

**Customization options:**
- Section Title
- Button Text & Link
- **Blocks** (3 step cards):
  - Step Label (e.g., "Step 1: Apply")
  - Step Title (e.g., "Apply")
  - Step Description

**Styling:**
- 3-column grid (1 column on mobile)
- Clean, minimal design
- Black button → Pink on hover
- 100px top/bottom padding

---

### **Section 3: Benefits Section**

**What it does:** 3 benefit cards with pink highlighted words

**Customization options:**
- Section Title
- **Blocks** (3 benefits):
  - Title Part 1 (black text)
  - Title Highlight (pink text)
  - Benefit Description

**Example:**
- Part 1: "Exclusive"
- Highlight: "Product Access"
- Result: "Exclusive **Product Access**" (pink highlight)

**Styling:**
- Light gray background (#f9f9f9)
- White cards
- Pink highlighted keywords
- 3-column grid (1 column on mobile)

---

### **Section 4: Requirements Accordion**

**What it does:** Expandable/collapsible requirement items

**Customization options:**
- Section Title
- **Blocks** (5 requirements):
  - Requirement Title
  - Requirement Description

**Features:**
- Click header to expand/collapse
- "+" icon rotates to "×" when open
- Only one item open at a time
- Smooth animations

**Styling:**
- Clean accordion design
- Hover effect on titles (turns pink)
- Border separators
- Max-width: 900px

---

### **Section 5: Documents Accordion**

**What it does:** Same accordion style for required documents

**Customization options:**
- Section Title
- **Blocks** (3 documents):
  - Document Title
  - Document Description

**Features:**
- Identical behavior to Section 4
- Separate JavaScript function to avoid conflicts

**Styling:**
- Light gray background
- Same accordion interaction
- Max-width: 900px

---

### **Section 6: CTA Distributor**

**What it does:** 2-column layout with image + content

**Customization options:**
- CTA Image (upload via image picker)
- Heading
- Description Text
- Button Text & Link

**Layout:**
- Image on left, content on right
- Switches to stacked on mobile
- Image recommended size: 600x800px

**Styling:**
- White background
- Black button → Pink on hover
- Max-width: 1200px
- 80px gap between columns

---

### **Section 7: Contact Form**

**What it does:** Full contact form with optional info footer

**Form fields:**
- Name (required)
- Email (required)
- Phone Number (optional)
- Comment/Message (optional)

**Customization options:**
- Section Title
- All placeholder texts
- Submit button text
- Privacy policy links
- **Optional Info Footer:**
  - Information links (2)
  - Customer service links (2)
  - Social media links (Instagram, Facebook, Twitter)

**Features:**
- Submits to Shopify `/contact` endpoint
- Success message on submission
- reCAPTCHA notice
- Optional 3-column footer with links

**Styling:**
- Light gray background
- White form fields
- Black button → Pink on hover
- Max-width: 700px
- Social icons with hover effects

---

## 🎨 Brand Consistency

### **Colors (matching ALOESUN.com):**
```css
Primary Pink: hsl(333.39deg 80.42% 71.96%) / #f181b2
Hover Pink: hsl(333.39deg 80.42% 65%)
Text Primary: #2e2a39
Text Secondary: #666666
Text Light: #999999
Background Gray: #f9f9f9
Border Gray: #e5e5e5
```

### **Typography:**
```css
Font Family: 'Poppins', sans-serif
Weights: 300, 400, 500, 600, 700
Imported from Google Fonts
```

### **Design Elements:**
```css
Button Radius: 10px
Card Radius: 12px (when used)
Input Radius: 0px (sharp corners per PDF)
Transitions: 0.3s ease
Padding: 100px (desktop), 60px (mobile)
```

---

## 📱 Responsive Breakpoints

### Desktop (> 768px):
- Full multi-column layouts
- 100px section padding
- Larger font sizes

### Tablet (≤ 768px):
- Grids switch to single column
- 60px section padding
- Reduced font sizes

### Mobile (≤ 480px):
- Optimized spacing
- Hero height: 450px
- Form padding: 20px

---

## ⚙️ Customization Guide

### Upload Video for Hero Section:

1. Go to **Content** → **Files**
2. Click **Upload files**
3. Select your MP4 video
4. Copy the URL
5. Go to page customizer → **Distributor Hero** section
6. Paste URL in **Background Video URL** field

### Add/Remove Step Cards:

1. In customizer, find **How to Become Steps** section
2. Click **Add block** to add more steps
3. Fill in Step Label, Title, Description
4. Reorder by dragging blocks
5. Delete unwanted blocks

### Add/Remove Benefits:

Same process as steps - click **Add block** in **Benefits Section**

### Add/Remove Requirements:

Same process - click **Add block** in **Requirements Accordion**

### Upload CTA Image:

1. In customizer, find **CTA Distributor** section
2. Click **Select image** under **CTA Image**
3. Upload or choose from library
4. Recommended size: 600x800px minimum

### Configure Contact Info Footer:

1. Find **Contact Form Distributor** section
2. Check **Show Contact Info Section**
3. Fill in link texts and URLs
4. Add social media URLs

---

## 🎯 Content Recommendations

### **Hero Section:**
- **Title**: Short, powerful (3-5 words)
- **Subtitle**: 1-2 sentences explaining benefit
- **Video**: Show products, lifestyle, or manufacturing

### **How to Become:**
- Keep steps simple and actionable
- Use active verbs (Apply, Submit, Start)
- 1-2 sentences per step

### **Benefits:**
- Focus on value proposition
- Use specific numbers when possible
- Keep descriptions concise (2-3 lines)

### **Requirements & Documents:**
- Be clear and specific
- Include all necessary details
- Use professional language

### **CTA Section:**
- Use high-quality professional photo
- Show people or products in use
- Compelling headline

### **Contact Form:**
- Clear call-to-action title
- Keep privacy notice visible
- Add helpful links in footer

---

## 🔧 Advanced Customization

### Change Section Order:

1. In customizer, drag sections up/down
2. Recommended order matches PDF design

### Modify Color Scheme:

Edit the `<style>` section in each file:
```css
/* Change primary pink */
hsl(333.39deg 80.42% 71.96%) → your color

/* Change text colors */
#2e2a39 → your dark color
#666666 → your gray color
```

### Adjust Spacing:

```css
/* Section padding */
padding: 100px 20px; → adjust numbers

/* Grid gaps */
gap: 60px; → adjust spacing
```

### Font Customization:

```css
/* Change font family */
font-family: 'Poppins', sans-serif; → 'Your Font'

/* Adjust sizes */
font-size: 42px; → your size
```

---

## ✅ Testing Checklist

Before going live, test:

- [ ] Video plays automatically (desktop)
- [ ] Video plays on mobile (muted)
- [ ] All buttons link correctly
- [ ] Accordion items expand/collapse properly
- [ ] Form submits successfully
- [ ] Form validation works (required fields)
- [ ] Success message appears after submission
- [ ] Responsive design on all devices
- [ ] Pink branding consistent across sections
- [ ] Poppins font loads properly
- [ ] Hover effects work
- [ ] Social links open in new tabs

---

## 📊 Section Specifications

| Section | Background | Max Width | Padding (Desktop) | Responsive |
|---------|-----------|-----------|------------------|------------|
| 1. Hero | Pink gradient + video | Full width | N/A (600px height) | ✅ |
| 2. Steps | White | 1200px | 100px | ✅ |
| 3. Benefits | Gray | 1200px | 100px | ✅ |
| 4. Requirements | White | 900px | 100px | ✅ |
| 5. Documents | Gray | 900px | 100px | ✅ |
| 6. CTA | White | 1200px | 100px | ✅ |
| 7. Contact | Gray | 700px | 100px | ✅ |

---

## 🎨 Design Matching

Each section **exactly matches** the PDF design:

✅ **Typography** - Poppins font, matching weights
✅ **Colors** - ALOESUN pink (#f181b2)
✅ **Spacing** - Identical padding and gaps
✅ **Layout** - Same grid structure
✅ **Components** - Accordions, cards, forms
✅ **Interactions** - Hover effects, animations
✅ **Responsive** - Mobile-friendly

---

## 🔄 Updates & Maintenance

### To Update Content:
1. Go to the page in admin
2. Click **Customize**
3. Edit section settings or block content
4. Click **Save**

### To Update Styling:
1. Go to **Themes** → **Edit code**
2. Find the section file
3. Edit the `<style>` section
4. Click **Save**

### To Add More Sections:
1. Create new `.liquid` file in **Sections** folder
2. Follow the pattern of existing sections
3. Add to page via customizer

---

## 💡 Pro Tips

1. **Video Optimization**: Compress video to reduce file size while maintaining quality
2. **Image Optimization**: Use WebP format for faster loading
3. **Content Strategy**: Update regularly to keep distributors engaged
4. **Form Follow-up**: Set up email notifications for form submissions
5. **Analytics**: Track form submissions and button clicks
6. **A/B Testing**: Test different CTAs and hero videos

---

## 🆘 Troubleshooting

### Video not playing:
- Check file format (MP4 H.264)
- Verify URL is correct
- Ensure file is publicly accessible
- Try smaller file size

### Accordion not working:
- Check JavaScript is not blocked
- Verify onclick handlers are present
- Clear browser cache

### Form not submitting:
- Verify action="/contact#contact_form"
- Check required fields have `required` attribute
- Ensure form method is POST

### Styling issues:
- Check Poppins font is loading
- Verify CSS is not being overridden
- Clear Shopify cache
- Check browser console for errors

---

## 📞 Support Resources

- **Shopify Sections Documentation**: https://shopify.dev/docs/themes/architecture/sections
- **Liquid Documentation**: https://shopify.dev/docs/api/liquid
- **Poppins Font**: https://fonts.google.com/specimen/Poppins

---

## 🎉 You're All Set!

Your "Become a Distributor" page is now ready with:
- ✅ 7 professional sections
- ✅ ALOESUN pink branding
- ✅ Poppins typography
- ✅ Fully responsive design
- ✅ Interactive elements
- ✅ Working contact form
- ✅ Video background support
- ✅ Customizable via Theme Editor

**Template Version**: 2.0 (7 Separate Sections)
**Last Updated**: February 2026
**Compatible with**: Shopify 2.0 themes
