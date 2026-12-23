# Shop Well - AI-Powered Wellness Shopping Assistant

**Chrome Extension for Chronic Illness & Allergen-Aware Shopping**

Shop Well helps people with chronic conditions and food allergies make safer shopping decisions by analyzing products on Amazon and Walmart using Chrome's on-device AI. All analysis happens locally on your device—no data is sent to external servers.

---

## 🎯 For Competition Judges - Quick Start

### Installation (5 minutes)

#### Step 1: Enable Chrome AI Features

1. **Open Chrome flags**: Type `chrome://flags` in your address bar
2. **Enable these 3 flags** (search for each and set to "Enabled"):
   - `#optimization-guide-on-device-model` → **Enabled**
   - `#prompt-api-for-gemini-nano` → **Enabled**
   - `#summarization-api-for-gemini-nano` → **Enabled**
3. **Restart Chrome completely** (Cmd+Q on Mac, fully quit on Windows)
4. **Wait 2-3 minutes** for AI models to download (~2GB background download)
5. **Verify AI is ready**:
   - Open `chrome://on-device-internals`
   - Check "Model Status" tab
   - Confirm "Foundational model state: **Ready**"

> **⚠️ Important**: Chrome 128+ required. The AI download happens in the background and may take a few minutes on first run.

#### Step 2: Install the Extension

1. **Download or clone this repository**
2. **Build the extension**:
   ```bash
   npm install
   npm run build
   ```
3. **Load in Chrome**:
   - Open `chrome://extensions/`
   - Toggle **"Developer mode"** (top right)
   - Click **"Load unpacked"**
   - Select the `dist` folder from this repository

#### Step 3: Configure Your Health Profile

1. **Click the Shop Well extension icon** in Chrome toolbar
2. **Complete the welcome setup**:
   - Select your health condition (POTS, ME/CFS, Celiac Disease, or General Wellness)
   - Add any food allergies (milk, eggs, peanuts, tree nuts, soy, wheat, fish, shellfish, sesame)
   - Choose whether to auto-show analysis on product pages
3. **Click "Get Started"**

---

## 🧪 How to Test

### Method 1: Direct Product Page Analysis

1. **Visit a product page**:
   - Amazon: any food product page on https://www.amazon.com
   - Walmart: any food product page on https://www.walmart.com

2. **Open the side panel**:
   - Click the **Shop Well extension icon** in the Chrome toolbar
   - OR right-click the page → **Shop Well**

3. **Review the AI analysis**:
   - **Allergen detection**: Red/green badges for your allergies
   - **Key Insights**: Personalized health recommendations
   - **Wellness verdict**: Product suitability for your condition

### Method 2: Search Results Badge Analysis

1. **Search for products**:
   - Amazon: Search "electrolyte drinks" or "ice cream"
   - Walmart: Search "milk" or "gluten free snacks"

2. **Look for green badges**: "🌿 Analyze" buttons appear on search results

3. **Click a badge**: Opens side panel with instant analysis for that product

### Test Cases by Condition

**For POTS (salt-sensitive)**:
- ✅ Good: Gatorade, pickles, salty snacks (high sodium)
- ❌ Bad: Low-sodium products, plain water

**For Celiac Disease (gluten-free)**:
- ✅ Good: Rice, quinoa, gluten-free labeled products
- ❌ Bad: Wheat bread, regular pasta, barley

**For Milk Allergy**:
- ✅ Good: Dairy-free milk alternatives, vegetables
- ❌ Bad: Milk, cheese, ice cream, butter

---

## ✨ Key Features

### 🔍 Intelligent Product Analysis
- **AI-powered fact extraction** using Chrome's Summarizer API
- **Personalized wellness verdicts** using Chrome's Prompt API
- **Multi-language support** (auto-detects browser language)

### 🛡️ Comprehensive Allergen Detection
- **9 major allergens tracked**: Milk, eggs, peanuts, tree nuts, soy, wheat, fish, shellfish, sesame
- **Smart detection**: Checks product titles, ingredients, and descriptions
- **Clear visual feedback**: Red (bad), green (good), yellow (warning) badges

### 🏥 Condition-Specific Guidance
- **POTS**: Sodium tracking, hydration support, energy management
- **ME/CFS**: Energy conservation, symptom management
- **Celiac Disease**: Gluten detection, safe alternatives

### 🔒 Privacy-First Design
- **100% on-device processing** - Zero data sent to external servers
- **No user accounts required** - Settings stored locally
- **No tracking or analytics** - Complete privacy

### ⚡ Performance
- **Fast analysis** (2-5 seconds on repeat visits)
- **Cached results** (instant on revisited products)
- **Background processing** (doesn't slow down browsing)

---

## 🏗️ Technical Architecture

### Chrome Extension MV3 + Built-in AI

```
┌─────────────────────────────────────────────┐
│         Chrome Side Panel (Analysis UI)     │
│  ┌───────────────────────────────────────┐  │
│  │  Chrome AI Summarizer API             │  │
│  │  (Extract product facts)              │  │
│  └───────────────────────────────────────┘  │
│  ┌───────────────────────────────────────┐  │
│  │  Chrome AI Prompt API                 │  │
│  │  (Generate personalized verdicts)     │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
                    ↑
                    │ Product Data
                    │
┌─────────────────────────────────────────────┐
│     Content Script (Product Extraction)     │
│  ┌───────────────────────────────────────┐  │
│  │  Site-Specific Parsers:               │  │
│  │  - Amazon Parser                      │  │
│  │  - Walmart Parser                     │  │
│  │  (Extract: title, ingredients, price) │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Key Components

- **Background Service Worker** (`background.js`): Manages side panel, message routing
- **Content Scripts** (`content/content.js`): Extract product data, inject search badges
- **Side Panel** (`sidepanel/`): AI analysis UI, Chrome AI integration
- **Parsers** (`content/parsers/`): Amazon/Walmart-specific data extraction
- **Options Page** (`options/`): Health profile configuration

---

## 📁 Project Structure

```
shop-well/
├── src/
│   ├── manifest.json              # Extension configuration (MV3)
│   ├── background.js              # Service worker
│   ├── content/
│   │   ├── content.js            # Main content script (product extraction)
│   │   ├── parsers/
│   │   │   ├── amazon.js         # Amazon-specific parser
│   │   │   └── walmart.js        # Walmart-specific parser
│   │   └── utils/
│   │       └── dom.js            # DOM utilities
│   ├── sidepanel/
│   │   ├── sidepanel.js          # AI analysis logic
│   │   ├── sidepanel.css         # Side panel styles
│   │   └── index.html            # Side panel UI
│   ├── options/
│   │   ├── options.js            # Settings page logic
│   │   └── index.html            # Settings UI
│   └── welcome/
│       └── index.html            # Onboarding flow
├── scripts/
│   └── build.mjs                 # Build script
├── dist/                         # Built extension (generated)
└── README.md                     # This file
```

---

## 🚀 Development Status

### ✅ Completed Features

- [x] **Phase 0**: Environment & scaffolding
- [x] **Phase 1**: Product parsers (Amazon + Walmart)
- [x] **Phase 2**: Chrome Built-in AI integration (Summarizer + Prompt APIs)
- [x] **Phase 3**: Side Panel UI with Chrome AI
- [x] **Phase 4**: Multi-condition wellness logic (POTS, ME/CFS, Celiac)
- [x] **Phase 5**: Allergen detection system (9 major allergens)
- [x] **Phase 6**: Search results badges
- [x] **Phase 7**: Onboarding & settings
- [x] **Phase 8**: Multi-language support
- [x] **Phase 9**: Health profile generation

### 🎯 Competition Submission Features

1. **AI-Powered Analysis**: Uses Chrome's on-device AI (no external APIs)
2. **Privacy-First**: All processing happens locally
3. **Accessibility**: Designed for chronic illness community
4. **Real-World Impact**: Helps users make safer food choices
5. **Production-Ready**: Fully functional, tested on Amazon & Walmart

---

## 🌐 Supported Sites

- **Amazon.com** (Product detail pages + search results)
- **Walmart.com** (Product detail pages + search results)

---

## 🔧 Development

### Build Commands

```bash
# Install dependencies
npm install

# Build extension
npm run build

# Development workflow
# 1. Make changes to src/
# 2. Run npm run build
# 3. Reload extension at chrome://extensions/
```

### Testing

```bash
# Manual testing checklist:
# 1. Visit test URLs (see "How to Test" section above)
# 2. Check browser console for errors
# 3. Verify AI analysis appears
# 4. Test allergen detection with different profiles
# 5. Test condition-specific guidance
```

---

## ⚠️ Known Limitations

- **Chrome 128+ Required**: Uses experimental Chrome AI APIs
- **English Language AI**: Chrome AI models optimized for English (multi-language UI supported)
- **Amazon & Walmart Only**: MVP scope limited to these retailers
- **Product Page Only**: Requires product detail pages (not category/search pages for direct analysis)
- **AI Model Dependency**: Requires ~2GB AI model download on first run

---

## 📋 Browser Compatibility

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 128+ | ✅ Supported |
| Chrome | 114-127 | ⚠️ Partial (no AI) |
| Edge | Any | ❌ Not supported |
| Firefox | Any | ❌ Not supported |

> Chrome Built-in AI APIs are Chrome-exclusive experimental features.

---

## 🎓 Educational Context

This project demonstrates:

1. **Chrome Extension MV3** best practices
2. **Chrome Built-in AI** integration (Summarizer + Prompt APIs)
3. **Privacy-first architecture** (on-device processing)
4. **Accessibility design** for chronic illness community
5. **Real-world impact** in health tech

---

## 📝 License

MIT License - See [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

Built for the chronic illness community, especially those managing:
- POTS (Postural Orthostatic Tachycardia Syndrome)
- ME/CFS (Myalgic Encephalomyelitis/Chronic Fatigue Syndrome)
- Celiac Disease
- Food allergies and sensitivities

---

## ⚖️ Disclaimer

**Shop Well provides informational content only and is not medical advice.** Always consult with healthcare professionals for medical decisions, treatment planning, and dietary guidance. This tool is designed to assist with product research but should not replace professional medical consultation.

---

## 📧 Support

For questions about this competition submission, please refer to the documentation in this repository or check the browser console for diagnostic messages.

---

**Made with ❤️ for the chronic illness community**
