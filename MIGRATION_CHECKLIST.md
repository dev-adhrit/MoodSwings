# Migration Checklist

Use this checklist to ensure your migration from the monolithic HTML to the modular structure is complete and working properly.

## Pre-Migration

- [ ] Backup original `index.html`
- [ ] Review project structure
- [ ] Read README.md
- [ ] Read SETUP_GUIDE.md

## File Structure Verification

### Assets Directory
- [ ] `assets/css/main.css` exists (180+ lines)
- [ ] `assets/css/animations.css` exists (80+ lines)
- [ ] `assets/js/app.js` exists
- [ ] `assets/js/i18n.js` exists
- [ ] `assets/js/ui.js` exists
- [ ] `assets/js/demo.js` exists
- [ ] `assets/js/participants.js` exists
- [ ] `assets/js/utils.js` exists

### Locales Directory
- [ ] `locales/en/translations.json` exists
- [ ] `locales/es/translations.json` exists
- [ ] `locales/fr/translations.json` exists
- [ ] `locales/de/translations.json` exists

### Root Files
- [ ] `index-new.html` exists (refactored version)
- [ ] `index.html` exists (original backup)
- [ ] `README.md` exists (documentation)
- [ ] `SETUP_GUIDE.md` exists (this guide)

## HTML Validation

- [ ] No embedded `<style>` tags (moved to CSS files)
- [ ] No embedded `<script>` block (moved to modules)
- [ ] All CSS files linked in `<head>`
- [ ] App script is `<script type="module" src="./assets/js/app.js"></script>`
- [ ] Data-i18n attributes on translatable elements

## Functionality Testing

### Navigation
- [ ] Brand logo visible and styled
- [ ] Navigation links work (smooth scroll)
- [ ] Try Demo button opens modal
- [ ] Mobile menu toggle works
- [ ] Mobile menu links work

### Language Switching
- [ ] English button loads English translations
- [ ] Spanish button loads Spanish translations
- [ ] French button loads French translations
- [ ] German button loads German translations
- [ ] Language choice persists on page reload (localStorage)

### Hero Section
- [ ] Hero text displays correctly
- [ ] CTA buttons visible and clickable
- [ ] Terminal mockup renders
- [ ] Participants data loads and displays
- [ ] Animations smooth (swing, float effects)

### Modals & Popups
- [ ] Demo modal opens when "Try Demo" clicked
- [ ] Privacy information displays
- [ ] Checkbox enables "Start Demo" button
- [ ] Demo starts when button clicked
- [ ] Modal closes with X button
- [ ] Modal closes when backdrop clicked
- [ ] Escape key closes modal

### Demo Functionality
- [ ] Camera access requested
- [ ] Demo timer counts down (2:00 to 0:00)
- [ ] Emotion display updates
- [ ] Timeline bars add dynamically
- [ ] Demo ends at 0:00
- [ ] End Demo button works

### Pricing Section
- [ ] Pricing cards display (Curious, Pro, Team)
- [ ] Monthly view shows correct prices ($0, $24, $59)
- [ ] Toggle switch changes to yearly
- [ ] Yearly view shows correct prices ($0, $18, $44)
- [ ] Toggle switch changes back to monthly
- [ ] Plan selection opens subscription modal
- [ ] Subscription modal shows correct plan message

### UI Features
- [ ] Mobile responsive layout
- [ ] Tablet view works correctly
- [ ] Desktop view looks good
- [ ] All buttons have hover effects
- [ ] All links work (no 404 errors)
- [ ] Footer links work

## Console Checks

Open Developer Tools (F12) and check Console tab:

- [ ] No module import errors
- [ ] No 404 errors for CSS/JS files
- [ ] No 404 errors for JSON translation files
- [ ] Success message: "MoodSwings app initialized successfully"
- [ ] No red error messages
- [ ] All warnings are non-critical

## Performance Checks

- [ ] HTML file size reduced (1,971 lines → ~450 lines)
- [ ] Page loads quickly (< 2 seconds)
- [ ] No layout shifts during load
- [ ] Animations are smooth (60 FPS)
- [ ] No console performance warnings

## Responsive Design Testing

### Mobile (< 768px)
- [ ] Navigation menu collapses to hamburger
- [ ] Mobile menu opens/closes correctly
- [ ] Language switcher in mobile menu
- [ ] Text is readable (no overflow)
- [ ] Buttons are tap-friendly (> 44px)
- [ ] Images scale properly

### Tablet (768px - 1024px)
- [ ] Navigation shows desktop menu
- [ ] Grid layouts adapt (2 columns)
- [ ] Spacing looks balanced
- [ ] Modal fits on screen

### Desktop (> 1024px)
- [ ] Full navigation menu visible
- [ ] Grid layouts display fully (3-4 columns)
- [ ] Terminal mockup displays properly
- [ ] Hero section layout optimal

## Cross-Browser Testing

### Chrome/Chromium
- [ ] Page loads
- [ ] All features work
- [ ] No console errors

### Firefox
- [ ] Page loads
- [ ] All features work
- [ ] No console errors

### Safari
- [ ] Page loads
- [ ] All features work
- [ ] No console errors

### Edge
- [ ] Page loads
- [ ] All features work
- [ ] No console errors

## Accessibility Checks

- [ ] All buttons have proper text labels
- [ ] Color contrast adequate (WCAG AA)
- [ ] Keyboard navigation works (Tab key)
- [ ] Links have clear focus states
- [ ] Images have alt text (if any)
- [ ] Modal has proper focus management

## Data & Storage

- [ ] Language selection saves to localStorage
- [ ] localStorage retrieves correct language on reload
- [ ] No sensitive data stored locally
- [ ] Demo data doesn't persist across sessions

## Code Quality

- [ ] No console.error() in app.js
- [ ] All JS files follow modular pattern
- [ ] CSS is organized logically
- [ ] No unused imports
- [ ] No circular dependencies
- [ ] Consistent naming conventions

## Documentation

- [ ] README.md explains project structure
- [ ] SETUP_GUIDE.md has troubleshooting section
- [ ] Translation system is documented
- [ ] Adding new languages is documented
- [ ] Customization instructions provided

## Deployment Checklist

Before deploying to production:

- [ ] All tests pass
- [ ] No console errors in production build
- [ ] Verify all asset paths are correct
- [ ] Test on actual server (not just local)
- [ ] Check MIME types for JSON files
- [ ] Verify CORS is not an issue
- [ ] Test with actual browser (not dev tools simulation)
- [ ] Backup current production version

## Post-Migration

- [ ] Update project documentation if needed
- [ ] Train team on new structure
- [ ] Set up version control (if not already)
- [ ] Create deployment process documentation
- [ ] Schedule regular code reviews

## Optional Optimizations

- [ ] Minify CSS and JS files
- [ ] Add CSS/JS bundler (Webpack, Vite, esbuild)
- [ ] Implement code splitting
- [ ] Add service worker for offline support
- [ ] Set up automated testing
- [ ] Add CI/CD pipeline
- [ ] Implement analytics
- [ ] Add error tracking (Sentry, etc.)

## Success Criteria

Migration is successful when:

✅ All files in correct directories
✅ Page loads without errors
✅ All features work across all languages
✅ Mobile and desktop views responsive
✅ Demo functionality working
✅ Language switching working
✅ No console errors
✅ Documentation complete
✅ Team understands new structure
✅ Ready for production deployment

---

**Migration Status**: [ ] In Progress  [ ] Complete  [ ] Deployed

**Completed Date**: ____________

**Completed By**: ____________

**Notes**: _____________________________________________

