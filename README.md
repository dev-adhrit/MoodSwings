# MoodSwings - Multi-Language Project Structure
Prototype: mood-swings-c0e2nry0g-dev-adhrits-projects.vercel.app

This is a reorganized version of the MoodSwings landing page with a clean, maintainable multi-language structure.

## 📁 Project Structure

```
Moodswings/
├── index-new.html              # Main HTML file (refactored)
├── index.html                  # Original HTML (backup)
│
├── assets/
│   ├── css/
│   │   ├── main.css           # Primary styles (colors, components, animations setup)
│   │   └── animations.css     # Keyframe animations
│   │
│   └── js/
│       ├── app.js             # Application entry point & initialization
│       ├── i18n.js            # Language & translation system
│       ├── ui.js              # UI interactions (modals, menus, billing)
│       ├── demo.js            # Demo functionality (emotion tracking)
│       ├── participants.js    # Participant data generation & rendering
│       └── utils.js           # Utility functions (array shuffle, random, formatting)
│
└── locales/
    ├── en/
    │   └── translations.json   # English translations
    ├── es/
    │   └── translations.json   # Spanish translations
    ├── fr/
    │   └── translations.json   # French translations
    └── de/
        └── translations.json   # German translations
```

## 🚀 Getting Started

1. Replace the old `index.html` with `index-new.html` (or rename it to `index.html`)
2. Ensure all asset files are in the correct directories
3. Open the file in a browser

## 🌐 Language Features

### Language Switching
- Language buttons in the navigation bar (EN, ES, FR, DE)
- Mobile language switcher in mobile menu
- Languages are stored in localStorage for persistence
- Automatic language loading on page refresh

### Adding New Languages
1. Create a new folder in `locales/` with the language code (e.g., `pt` for Portuguese)
2. Copy `locales/en/translations.json` to the new folder
3. Translate all values in the JSON file
4. Add language button to navbar and mobile menu in `index-new.html`:
   ```html
   <button data-language="pt" class="px-2 py-1 text-xs font-semibold text-gray-500 hover:text-orange-500">PT</button>
   ```

## 📝 Modular JavaScript Structure

### app.js
- Entry point for the application
- Initializes language system
- Sets up UI event handlers
- Makes functions globally available for HTML onclick handlers

### i18n.js
- `initializeLanguage()`: Loads translations on page load
- `loadTranslations(lang)`: Loads translation file for specific language
- `getTranslation(key)`: Retrieves translated text using dot notation (e.g., 'nav.brand')
- `applyTranslations()`: Updates all elements with `data-i18n` attributes
- `getCurrentLanguage()`: Returns currently selected language

### ui.js
- `toggleMobileMenu()`: Mobile menu open/close
- `openModal() / closeModal()`: Demo modal management
- `toggleBilling()`: Monthly/yearly pricing toggle
- `selectPlan(plan)`: Plan selection and subscription modal
- `setupSmoothScroll()`: Smooth scroll for anchor links
- `setupKeyboardShortcuts()`: Keyboard event handlers (Escape key)

### demo.js
- `startDemo()`: Initiates camera access and demo experience
- `endDemo()`: Cleans up demo session
- Smooth emotion transitions between 8 emotion states
- Real-time timeline visualization

### participants.js
- `generateParticipants()`: Creates random participant data
- `renderParticipants()`: Renders participants in terminal mockup
- Uses avatar gradients and mood icons

### utils.js
- `shuffleArray(array)`: Fisher-Yates shuffle algorithm
- `getRandomInt(min, max)`: Generate random integer
- `formatTime(seconds)`: Convert seconds to MM:SS format

## 🎨 CSS Organization

### main.css
- Global styles and custom properties
- Component styles (.card-hover, .fun-btn, .terminal, etc.)
- Responsive utilities

### animations.css
- All `@keyframes` definitions
- Animation utility classes (.swing, .float, .bounce-fun, etc.)

## 🔤 Translation System

### How to use translations in HTML:
```html
<!-- Simple text translation -->
<span data-i18n="nav.brand">MoodSwings</span>

<!-- Translate multiple attributes -->
<button data-i18n-attr='{"aria-label":"modal.startDemo", "title":"demo.header"}'>Click</button>
```

### Translation file structure:
```json
{
  "nav": {
    "brand": "MoodSwings",
    "howItWorks": "How It Works"
  },
  "hero": {
    "headline1": "Know If They're",
    "headline2": "Vibing"
  }
}
```

## 🔧 Customization Tips

### Adding new features:
1. Create a new JS file in `assets/js/`
2. Use ES6 modules and export functions
3. Import and use in `app.js`
4. Add global function bindings in `app.js` if needed for HTML onclick

### Styling new components:
1. Add styles to `main.css` or create a new CSS file
2. Link the new CSS in `index-new.html`
3. Use Tailwind classes for utility-first styling

### Adding new translations:
1. Add keys to all translation files in `locales/*/translations.json`
2. Use dot notation for nested keys
3. Add `data-i18n` attributes to HTML elements

## ✨ Benefits of This Structure

- **Maintainability**: Separated concerns (HTML, CSS, JS, Translations)
- **Scalability**: Easy to add new languages without touching code
- **Performance**: Modular JS allows tree-shaking and code splitting
- **Readability**: Clear file organization and naming conventions
- **Reusability**: Modular components can be used in other projects
- **Localization**: Complete multi-language support built-in

## 📱 Browser Support

- Modern browsers with ES6 module support
- Graceful degradation for older browsers (requires polyfills)
- Mobile-responsive design using Tailwind CSS

## 🔐 Privacy & Security

- All processing done locally on the client
- No data sent to servers (except language files)
- Camera access only when demo is explicitly started
- No external API calls for emotion detection (demo only)

---

**Last Updated**: January 2026  
**Developed by**: Adhrit

