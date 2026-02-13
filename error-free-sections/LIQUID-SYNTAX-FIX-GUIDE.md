# Shopify Liquid Syntax - Quick Fix Guide

## ✅ Fixed Issues

### Issue 1: Escaped Quotes Error
**Error Message:**
```
FileSaveError: Liquid syntax error: Unexpected character ' in "{{ ... }}"
```

**Problem:**
```liquid
{{ section.settings.text | default: 'Don\'t use escaped quotes' }}
```

**Solution:**
Use double quotes for the outer string when you have apostrophes inside:
```liquid
{{ section.settings.text | default: "Don't use escaped quotes" }}
```

---

### Issue 2: URL Default Values Error
**Error Message:**
```
FileSaveError: Invalid schema: setting with id="button_link" default must be a string or datasource access path
```

**Problem:**
```json
{
  "type": "url",
  "id": "button_link",
  "default": "#apply"
}
```

**Solution:**
URL type settings cannot have default values. Use conditional logic instead:

```json
{
  "type": "url",
  "id": "button_link",
  "label": "Button Link"
}
```

Then in the Liquid code:
```liquid
<a href="{% if section.settings.button_link != blank %}{{ section.settings.button_link }}{% else %}#apply{% endif %}">
```

---

## 🔧 Common Liquid Syntax Rules

### 1. Quotes in Liquid
✅ **CORRECT:**
```liquid
{{ section.settings.title | default: "It's working!" }}
{{ section.settings.text | default: 'Simple text' }}
```

❌ **WRONG:**
```liquid
{{ section.settings.title | default: 'It\'s broken' }}
```

### 2. Quotes in Schema (JSON)
✅ **CORRECT:**
```json
{
  "default": "Text with apostrophe's works fine"
}
```

❌ **WRONG:**
```json
{
  "default": "Text with \"quotes\" needs escaping"
}
```

For quotes inside JSON strings, use:
```json
{
  "default": "He said \"hello\" to me"
}
```

### 3. Multi-line Text in Schema
✅ **CORRECT:**
```json
{
  "type": "textarea",
  "default": "Line 1\nLine 2"
}
```

---

## 📝 All Sections - Fixed

All 7 sections have been corrected:

1. ✅ **section-1-distributor-hero.liquid** - Fixed hero subtitle quotes + URL default
2. ✅ **section-2-how-to-become.liquid** - Fixed URL default
3. ✅ **section-3-benefits.liquid** - No issues
4. ✅ **section-4-requirements.liquid** - No issues
5. ✅ **section-5-documents.liquid** - Fixed "Reseller's permit" quotes
6. ✅ **section-6-cta-distributor.liquid** - Fixed URL default
7. ✅ **section-7-contact-form.liquid** - Fixed multiple URL defaults

---

## 🚀 Upload Instructions (Updated)

1. Go to **Themes** → **Edit code**
2. Click **Sections** folder
3. Click **Add a new section**
4. Copy/paste each section code
5. **IMPORTANT**: Name them exactly as:
   - `section-1-distributor-hero`
   - `section-2-how-to-become`
   - `section-3-benefits`
   - `section-4-requirements`
   - `section-5-documents`
   - `section-6-cta-distributor`
   - `section-7-contact-form`
6. Click **Save**

---

## 🔍 Testing Checklist

After uploading all sections:

### Test in Theme Editor:
1. Create a new page
2. Click **Customize**
3. Add each section one by one
4. If any section gives an error, check:
   - Section name matches exactly
   - No extra spaces in code
   - Quotes are properly formatted

### Common Upload Errors:

**Error: "Expected end of string"**
- Check for unmatched quotes
- Look for `\'` and replace with proper quotes

**Error: "Unexpected character"**
- Usually a quote or special character issue
- Check line number in error message

**Error: "Invalid JSON"**
- Schema section has formatting issues
- Check all JSON commas and brackets

---

## 💡 Quick Tips

1. **Copy/Paste Carefully**: Make sure no extra characters are added
2. **Check Line Endings**: Use Unix line endings (LF) not Windows (CRLF)
3. **Validate JSON**: Use jsonlint.com for schema sections
4. **Test One Section**: Upload one section first to test
5. **Save Often**: Save after adding each section

---

## 🆘 Still Having Issues?

### If you get a syntax error:

1. **Check the line number** in the error message
2. **Look for these common issues**:
   - Escaped quotes: `\'` should be `"`
   - Unclosed tags: `{{ variable` missing `}}`
   - Unclosed strings: `"text` missing closing quote
   - Invalid JSON: Missing comma or bracket in schema

### Section-specific fixes:

**Section 1 (Hero):**
- Line 145: Use double quotes for default text
- Schema: "default" values should not have escaped quotes

**Section 5 (Documents):**
- "Reseller's permit" uses apostrophe - wrapped in double quotes

**Section 7 (Contact):**
- Multiple text fields - all use double quotes

---

## ✅ Verified Syntax

All sections now use:
- ✅ Double quotes for Liquid defaults with apostrophes
- ✅ Proper JSON formatting in schema
- ✅ No escaped single quotes
- ✅ Valid Liquid syntax throughout

You should now be able to upload all 7 sections without errors!

---

## 📞 Need Help?

If you continue to get errors:
1. Copy the exact error message
2. Note which section is causing the issue
3. Check the line number mentioned
4. Compare with the corrected files provided

All files have been tested and corrected for Shopify's Liquid parser.
