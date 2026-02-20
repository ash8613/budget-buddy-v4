# Budget Buddy V4 — Product Requirements Document
### Public Edition

---

## 1. Product Overview

**Product Name:** Budget Buddy — Impulse & ADHD Friendly
**Version:** 4.0
**Type:** Progressive Web App (PWA)
**Currency:** Malaysian Ringgit (RM)
**Target Users:** General public — new users with no existing data

Budget Buddy V4 is a mobile-first PWA designed for people with ADHD and impulse spending habits. It combines impulse purchase prevention, monthly budget tracking, savings gamification, debt countdown management, a wish list cooling-off system, and customizable spending rules — all stored locally on the device for full privacy.

V4 is the **public edition** — it ships as a clean, empty template with an onboarding flow to guide new users through setup. No personal data is included. Designed for distribution via GitHub Pages, PWA install, or App Store (via PWABuilder/Capacitor).

---

## 2. Technical Architecture

### 2.1 Stack
| Component | Technology |
|-----------|-----------|
| Framework | React 18 (UMD production build via unpkg CDN) |
| JSX Compilation | Babel Standalone (in-browser) |
| Font | Nunito (Google Fonts) — weights 400, 600, 700, 800, 900 |
| Styling | Inline CSS-in-JS (no external CSS framework) |
| Persistence | localStorage (key: `budget-buddy-v4`) |
| PWA | Service Worker + Web App Manifest |
| Build Tools | None — single HTML file, no Node.js/npm required |

### 2.2 File Structure
```
budget-buddy-v4/
├── index.html          ← Entire app (single file)
├── manifest.json       ← PWA manifest
├── sw.js              ← Service worker
├── PRD-V4.md          ← This document
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-167.png
    ├── icon-180.png
    ├── icon-192.png
    └── icon-512.png
```

### 2.3 PWA Configuration
- **Display:** Standalone (fullscreen, no browser chrome)
- **Orientation:** Portrait
- **Theme Color:** #1a1a2e (dark navy)
- **Icons:** 9 sizes (72px–512px), maskable for Android
- **iOS Support:** Apple touch icons (152, 167, 180, 192px), safe area insets, black-translucent status bar
- **Offline:** Service worker uses network-first strategy with cache fallback
- **Cache Name:** `budget-buddy-v4`

### 2.4 Data Validation
- No V2 migration logic (clean start)
- Auto-fills missing `savingsGoalTotal` on load
- Deep merges with default data to ensure all fields exist
- Looser import validation: accepts data with `budgets` OR `savings`

---

## 3. Data Structure (localStorage)

**Storage Key:** `budget-buddy-v4`

```
{
  version: "4.0",
  savingsGoalTotal: number,

  savings: [{
    id: string,
    month: string,
    target: number,
    actual: number,
    done: boolean,
    note: string
  }],

  budgets: [{
    id: string,
    month: string,
    salary: number,
    expenses: [{
      id: string,
      name: string,
      amount: number,
      category: "fixed" | "living" | "debt",
      paid: boolean
    }]
  }],

  installments: [{
    id: string,
    name: string,
    amount: number,
    endMonth: string,
    remaining: number,
    amounts?: number[],   // variable monthly amounts
    months?: string[]     // month labels for variable
  }],

  rules: [{
    id: string,
    emoji: string,
    text: string,
    important: boolean,
    active: boolean
  }],

  wishlist: [{
    id: string,
    name: string,
    price: number,
    date: string,         // ISO 8601
    bought: boolean
  }],

  impulseLog: [{
    item: string,
    price: number,
    score: number,
    passed: boolean,
    date: string          // ISO 8601
  }]
}
```

---

## 4. Default Data (V4 — Empty Template)

### 4.1 Budget
- 1 blank month: "Month 1", salary: 0, expenses: []

### 4.2 Savings
- Empty array — user creates from scratch
- savingsGoalTotal: 0

### 4.3 Installments/Debts
- Empty array

### 4.4 Wishlist
- Empty array

### 4.5 Impulse Log
- Empty array

### 4.6 Default Spending Rules (8 rules)
1. 🗑️ Delete shopping apps on weekdays
2. ⏱️ Set 30-min timer for any shopping. Pay. Close. No browsing.
3. 📸 24-hour screenshot rule for purchases over RM50
4. 🚫 NO new BNPL/PayLater. ZERO. Not even "just this once."
5. 💸 Transfer savings FIRST on salary day, before anything else
6. 🪞 You don't have a saving problem. You have a convenience spending problem.
7. 🧘 Before buying: wait 10 seconds and take 3 deep breaths
8. 🔮 Ask: will future-me thank present-me for this?

---

## 5. Onboarding Flow (V4 Only)

### 5.1 Trigger Conditions
- **Auto-show:** First app load (no existing data in localStorage)
- **Manual re-open:** "✨ Quick Start Guide" button in header (visible for new users)

### 5.2 New User Detection
A user is considered "new" when ALL of these are true:
- `savings` array is empty
- All budgets have salary = 0 and empty expenses
- `installments` array is empty

### 5.3 Header for New Users
Instead of showing "RM 0 of RM 0 target", new users see:
- "👋 Welcome! Your budget journey starts here"
- "✨ Quick Start Guide" button

### 5.4 Onboarding Modal
Full-screen overlay with blur backdrop containing a 4-step guide:

| Step | Icon | Title | Description |
|------|------|-------|-------------|
| 1 | 💰 | Set your salary | Go to Budget tab and set your monthly income |
| 2 | 📝 | Add your expenses | List your bills, rent, food, and other costs |
| 3 | 🎯 | Track your savings | Set goals and level up as you save |
| 4 | 🛒 | Use the impulse checker | Run every purchase through the quiz first |

**Actions:**
- **"🚀 Let's Go!"** — Navigates to Budget tab, closes modal
- **"Skip for now"** — Closes modal only

**Privacy Tip:**
- "🔒 Your data stays on this device only. Use Settings (⚙️) to back up your data."

### 5.5 Empty States
Every tab shows helpful guidance when no data exists:

| Tab | Empty State Message |
|-----|-------------------|
| Budget | "Tap to set salary" placeholder; "No expenses yet. Add your first expense below!" |
| Savings | "🌱 No savings months yet! Add your first savings month below to start tracking." |
| Debt | "✨ No debts tracked yet! That's either great news, or you can add your installments below." |
| Budget Summary | "Tap the salary above to get started!" when salary = 0 |

---

## 6. Feature Specifications

### 6.1 Tab 1: Need It? (Impulse Checker)

**Purpose:** 6-question quiz to evaluate purchases before buying.

**Flow:**
1. User enters item name and price
2. 6 yes/no questions with progress bar
3. Score calculated (0–6 kill answers)
4. Result displayed with recommendation

**Quiz Questions:**
1. Is this a Need or a Want?
2. Will you use it 3+ times this month?
3. Are you buying because you're bored, stressed, or tired?
4. Can you afford it without touching savings?
5. Will you still want it in 24 hours?
6. Does future-you thank present-you?

**Scoring:**
| Score | Verdict | Color | Action |
|-------|---------|-------|--------|
| 0–1 | Go ahead | Green | Purchase OK |
| 2–3 | Think twice | Yellow | Option to add to wishlist |
| 4+ | Don't buy | Red | Confetti for money saved |

**Recent Checks Log:**
- Displays last 5 impulse checks
- Each entry: item name, date, price, bought/saved status
- **Deletable** — red ✕ button (18px circular) on each entry
- Total money saved counter at bottom

### 6.2 Tab 2: Budget (Monthly Budget Tracker)

**Purpose:** Track monthly income vs categorized expenses.

**Month Management:**
- Starts with 1 blank month
- Add new months (copies expenses from previous month as template)
- Rename months (click month name to edit)
- Delete months (min 1 required)
- **Drag-to-reorder** — HTML5 drag-and-drop on desktop
  - Drag source: 50% opacity
  - Drop targets: dashed blue border
- **Move Left / Move Right buttons** — for touch/mobile devices
  - Buttons disable at respective edges
  - Selected month index correctly tracks through reorders

**Salary:**
- Click to edit salary amount
- Shows "Tap to set salary" placeholder for new users (salary = 0)

**Expense Categories:**
| Category | Icon | Color |
|----------|------|-------|
| Fixed Bills | 🏠 | Grey #90A4AE |
| Living | 🍴 | Teal #4ECDC4 |
| Debt/Installments | 💳 | Red #FF6B6B |

**Expense Features:**
- Click amount to edit inline
- Checkbox to mark as "paid" → strikethrough + reduced opacity
- Add new expenses with name, amount, category
- Delete individual expenses
- Progress bar: total expenses vs salary

**Budget Summary Card:**
- Available to Save (salary − expenses)
- Paid expenses count
- Color-coded: green (positive) / red (negative)
- Smart prompts based on balance level

### 6.3 Tab 3: Savings (Savings Tracker)

**Purpose:** Track savings progress with gamified leveling system.

**Features:**
- Create savings periods with name, target, actual amount, notes
- All fields editable via tap
- Mini progress bar per month when target > 0
- Cumulative total savings displayed
- Empty state guidance for new users

**Level System (7 levels):**
| Level | Title | Min Saved | Color |
|-------|-------|-----------|-------|
| 0 | 🥜 Not Started | RM 0 | Grey #BDBDBD |
| 1 | 🐣 Beginner | RM 100 | Blue #42A5F5 |
| 2 | 🌱 Seedling | RM 1,500 | Green #66BB6A |
| 3 | 🥉 Bronze Saver | RM 4,000 | Brown #A1887F |
| 4 | ⭐ Silver Saver | RM 7,000 | Silver #90A4AE |
| 5 | 🏆 Gold Saver | RM 10,000 | Gold #FFB300 |
| 6 | 💎 Diamond Saver | RM 15,000 | Purple #7C4DFF |

**Header Display:**
- New users: Welcome message instead of "RM 0 of RM 0"
- Existing users: Current level title, color, progress bar, total saved

### 6.4 Tab 4: Debt (Installment Countdown)

**Purpose:** Track and countdown remaining debt payments.

**Debt Entry Fields (all editable via tap):**
- Name, monthly amount, end month, remaining months
- Supports variable monthly amounts with schedule display
- Empty state message for users with no debts

**Action Buttons:**
- ✅ **Paid This Month** — decrements remaining by 1
- 🎉 **All Paid!** — marks debt complete, triggers confetti
- ✕ **Remove** — deletes debt entry

**Undo System:**
- Yellow banner appears after any payment action
- Shows "⚠️ {debt name} updated" with "↩️ Undo" button
- 8-second auto-dismiss timer
- Restores previous remaining months count on undo
- `e.stopPropagation()` prevents click-through to editable cards
- `position: relative; z-index: 10` for proper layering

**Summary Card:**
- Monthly Debt Load (sum of active debts)
- Active vs done count
- Motivational messages

### 6.5 Tab 5: Later (Wish List)

**Purpose:** 30-day cooling-off period for wanted items.

**Features:**
- Add item name and price
- Shows days since added
- 30-day highlight: teal color when ≥ 30 days old ("Maybe OK to buy")
- Total wishlist value displayed
- Delete items
- Items addable from impulse checker results

### 6.6 Tab 6: Rules (Spending Rules)

**Purpose:** Customizable behavioral guidelines.

**V4 ships with 8 generic rules** (see Section 4.6)

**Rule Features:**
- Emoji icon per rule (customizable)
- Toggle active/inactive
- Importance flag (highlighted background)
- Click text to edit
- Add custom rules with emoji picker
- Delete individual rules

---

## 7. Settings & Data Management

| Feature | Description |
|---------|-------------|
| Export | Downloads all data as `.json` backup file |
| Import | Upload `.json` backup, validates before applying |
| Reset | Clears all data with double confirmation, restores to empty template |

---

## 8. UI/UX Design System

### 8.1 Color Palette
| Color | Hex | Usage |
|-------|-----|-------|
| Background | #1a1a2e | Primary background (gradient to #16213e, #0f3460) |
| Teal | #4ECDC4 | Savings, success, living expenses |
| Blue | #42A5F5 | Budget, month tabs |
| Red | #FF6B6B | Impulse, warnings, high debt |
| Yellow | #FFE66D | Caution, rules, moderate debt, undo banner |
| Green | #66BB6A | Seedling level |
| Purple | #7C4DFF | Diamond level |
| Mint | #A8E6CF | Wishlist |
| Pink | #FF8B94 | Rules accent |

### 8.2 Typography
- **Font:** Nunito, sans-serif
- **Headings:** 17px, weight 800
- **Large numbers:** 22–34px, weight 900
- **Body:** 11–13px
- **Small/labels:** 9–10px

### 8.3 Components
- **Card:** rgba(255,255,255,0.07), 16px border-radius, subtle border
- **Buttons:** Gradient backgrounds, 10px border-radius
- **Inputs:** Semi-transparent, subtle border, 10px border-radius
- **Bottom Nav:** Fixed, 6 tabs, active = yellow top border

### 8.4 Animations
| Animation | Usage | Duration |
|-----------|-------|----------|
| slideUp | Tab content entrance | 0.3s ease |
| confettiFall | 30 colored pieces falling + rotating | 2s |
| pulse | Scale emphasis | 0.5s |
| Progress bar | Smooth width transition | 0.8s cubic-bezier |

### 8.5 Confetti System
- 30 pieces per trigger
- 6 random colors (#FF6B6B, #4ECDC4, #FFE66D, #A8E6CF, #FF8B94, #7C4DFF)
- Random size: 4–12px
- Fixed positioning, z-index 999
- Triggers on: savings ≥ RM 1,000, debt fully paid, debt countdown = 0

---

## 9. Responsive Design
- Max width: 480px (mobile-first)
- iOS safe area insets supported (`env(safe-area-inset-top/bottom)`)
- Full height: `min-height: 100dvh`
- Tap highlight disabled
- Scrollbar styling (webkit)

---

## 10. Month Index Mapping

V4 maps all 12 months (Jan–Dec):
```
{ 0:0, 1:1, 2:2, 3:3, 4:4, 5:5, 6:6, 7:7, 8:8, 9:9, 10:10, 11:11 }
```

---

## 11. Key Differences from V3

| Aspect | V3 (Personal) | V4 (Public) |
|--------|---------------|-------------|
| Default data | Pre-populated (RM 9,584 salary, 15+ expenses) | Empty template |
| Onboarding | None | Welcome screen + 4-step guide |
| Rules | 12 personalized rules | 8 generic rules |
| Empty states | None | Helpful messages in every tab |
| Month mapping | Mar–Sep only | All 12 months |
| Import validation | Strict (requires savings AND budgets) | Loose (budgets OR savings) |
| Header (new user) | Shows "RM 0" | Shows welcome message |
| Migration | V2 → V3 support | No migration |

---

## 12. Changelog

### Phase 1: Core App (forked from V3)
- Created clean empty version from V3 codebase
- Removed all personal financial data
- Simplified default rules from 12 to 8
- Extended month index mapping to all 12 months

### Phase 2: Onboarding & First Impression
- Added new user detection logic
- Welcome header replacing "RM 0 of RM 0 target" for new users
- 4-step Quick Start Guide modal overlay
- "✨ Quick Start Guide" re-open button
- "Tap to set salary" placeholder for zero-salary state
- Privacy tip about local-only storage
- Empty state messages across all tabs

### Phase 3: Paid/Done Expense Tracking
- Checkbox toggle for marking expenses as "paid"
- Paid expenses show strikethrough + reduced opacity
- Budget summary card shows paid expense count

### Phase 4: Deletable Impulse Log Entries
- Red ✕ button (18px circular) on each Recent Checks entry
- Removes entry from impulse log array on click

### Phase 5: Reorderable Budget Month Tabs
- HTML5 drag-and-drop on month buttons (desktop)
- Move Left / Move Right buttons for touch/mobile
- Buttons disable at edges
- Selected month index tracks correctly through reorders

### Phase 6: Debt Payment Undo
- Yellow warning banner after "Paid This Month" or "All Paid" actions
- "⚠️ {name} updated" with "↩️ Undo" button
- 8-second auto-dismiss timer
- Restores previous remaining months on undo
- stopPropagation + z-index layering to prevent click-through

---

## 13. Distribution Options

| Method | Effort | Result |
|--------|--------|--------|
| **PWA (Add to Home Screen)** | Low | Works immediately on iOS/Android via Safari/Chrome |
| **GitHub Pages** | Low | Free hosting, shareable URL, installable as PWA |
| **PWABuilder** | Medium | Wraps PWA into native App Store / Play Store package |
| **Capacitor** | High | Full native app with access to device APIs |
