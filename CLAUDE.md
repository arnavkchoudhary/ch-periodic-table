# CLAUDE.md

## Project Overview

This project is a website and Android app for Class 9 students to learn chemistry through an interactive periodic table experience.

The first version focuses on:

- A complete periodic table
- Detailed information for every element
- Element categorization
- Animated atom models
- History and discovery information for each element
- Student-friendly explanations suitable for 9th class chemistry

The goal is to make chemistry visual, simple, interactive, and enjoyable for school students.

---

## Product Vision

Build a modern, educational periodic table app that helps students:

1. Understand elements clearly.
2. Explore groups, periods, metals, non-metals, metalloids, noble gases, and other categories.
3. Learn atomic structure through animated Bohr-style atom models.
4. Read short and simple element histories.
5. Prepare for school exams with clear, organized information.
6. Use the app easily on both mobile and desktop screens.

The design should feel clean, colorful, educational, and friendly for young learners.

---

## Target Users

Primary users:

- Class 9 chemistry students
- School learners using Android phones
- Students preparing for exams
- Beginners learning the periodic table for the first time

Secondary users:

- Teachers
- Parents
- Tutors

---

## Core Features for Version 1

### 1. Complete Periodic Table

Create a responsive periodic table containing all 118 elements.

Each element tile should show:

- Atomic number
- Element symbol
- Element name
- Atomic mass
- Category color

The table should support:

- Desktop grid layout
- Mobile-friendly scroll or compact layout
- Click/tap interaction
- Visual category legend

---

### 2. Element Detail Page

Each element should have a detailed page or modal with:

- Element name
- Symbol
- Atomic number
- Atomic mass
- Group
- Period
- Block
- Category
- State at room temperature
- Electron configuration
- Shell distribution
- Discovery year
- Discoverer
- Short history
- Uses
- Interesting facts
- Simple Class 9 explanation

Keep explanations short, simple, and easy to understand.

---

### 3. Element Categories

Elements should be categorized clearly, for example:

- Alkali metals
- Alkaline earth metals
- Transition metals
- Post-transition metals
- Metalloids
- Nonmetals
- Halogens
- Noble gases
- Lanthanides
- Actinides

Use consistent colors for each category.

The UI should include a category filter so students can highlight or view elements by category.

---

### 4. Animated Atom Models

Each element detail view should include an animated atom model.

For Version 1, use a simplified Bohr model:

- Nucleus in the center
- Electron shells around the nucleus
- Electrons orbiting around shells
- Shell count based on the element's electron distribution

The animation should be lightweight and work smoothly on mobile devices.

Do not make the atom model scientifically overcomplicated for Version 1. It should be educational and visually understandable for Class 9 students.

---

### 5. History of Elements

Each element should include a short history section:

- Who discovered it
- When it was discovered
- Where or how it was discovered, if available
- Why the element name was chosen, if relevant

Use simple language. Avoid long academic paragraphs.

---

## Suggested App Structure

Use a structure similar to this:

```text
src/
  components/
    PeriodicTable/
      PeriodicTable.tsx
      ElementTile.tsx
      CategoryLegend.tsx
      CategoryFilter.tsx
    ElementDetails/
      ElementDetails.tsx
      ElementInfoCard.tsx
      AtomModel.tsx
      ElementHistory.tsx
      ElementUses.tsx
    Layout/
      Header.tsx
      Footer.tsx
      AppShell.tsx
  data/
    elements.ts
    categories.ts
  pages/
    Home.tsx
    ElementPage.tsx
    About.tsx
  styles/
    globals.css
  utils/
    elementHelpers.ts
```

For Android, the same design and logic can later be adapted using React Native, Kotlin, Flutter, or a WebView/PWA approach.

---

## Recommended Technology Direction

For the website:

- React
- TypeScript
- Tailwind CSS
- Vite or Next.js
- Framer Motion for animations
- Local JSON/TypeScript data for element information

For Android later:

- Option 1: Convert website into a Progressive Web App
- Option 2: Use React Native
- Option 3: Use Flutter
- Option 4: Use native Kotlin

For Version 1, prioritize the web app first, then adapt for Android.

---

## Design Guidelines

The interface should be:

- Bright and clean
- Student-friendly
- Mobile-first
- Easy to navigate
- Visually colorful but not cluttered
- Suitable for educational use

Use:

- Cards
- Rounded corners
- Smooth animations
- Clear typography
- Category colors
- Icons where helpful
- Simple explanations

Avoid:

- Too much text on one screen
- Dark, confusing layouts
- Overly advanced chemistry explanations
- Heavy 3D graphics in Version 1
- Complex UI patterns that young students may not understand

---

## Suggested Color System

Use a distinct color for each element category.

Example:

```ts
export const categoryColors = {
  alkaliMetal: "#ff6b6b",
  alkalineEarthMetal: "#ffa94d",
  transitionMetal: "#ffd43b",
  postTransitionMetal: "#69db7c",
  metalloid: "#38d9a9",
  nonmetal: "#4dabf7",
  halogen: "#748ffc",
  nobleGas: "#9775fa",
  lanthanide: "#f783ac",
  actinide: "#da77f2",
  unknown: "#adb5bd"
};
```

Colors can be adjusted, but keep category colors consistent across the app.

---

## Data Model

Each element should follow a consistent structure.

Example:

```ts
export interface ElementData {
  atomicNumber: number;
  symbol: string;
  name: string;
  atomicMass: string;
  category: string;
  group: number | null;
  period: number;
  block: "s" | "p" | "d" | "f";
  state: "solid" | "liquid" | "gas" | "unknown";
  electronConfiguration: string;
  shells: number[];
  discoveredBy?: string;
  discoveryYear?: string;
  history: string;
  uses: string[];
  facts: string[];
  classNineSummary: string;
}
```

Example element:

```ts
{
  atomicNumber: 1,
  symbol: "H",
  name: "Hydrogen",
  atomicMass: "1.008",
  category: "nonmetal",
  group: 1,
  period: 1,
  block: "s",
  state: "gas",
  electronConfiguration: "1s1",
  shells: [1],
  discoveredBy: "Henry Cavendish",
  discoveryYear: "1766",
  history: "Hydrogen was identified as a separate gas by Henry Cavendish in 1766. Its name means water-former because it forms water when it burns with oxygen.",
  uses: [
    "Used in making ammonia",
    "Used as rocket fuel",
    "Used in hydrogen fuel cells"
  ],
  facts: [
    "Hydrogen is the lightest element.",
    "It is the most abundant element in the universe."
  ],
  classNineSummary: "Hydrogen is the first and lightest element. It has one proton and one electron."
}
```

---

## Periodic Table Layout Rules

The periodic table should follow the standard layout.

Important layout requirements:

- Hydrogen appears in Group 1, Period 1
- Helium appears in Group 18, Period 1
- Lanthanides and actinides should be shown as separate rows below the main table
- Empty spaces should be preserved in desktop layout
- Mobile layout can use horizontal scrolling or a simplified card grid

Use CSS Grid for the web periodic table.

---

## Atom Model Rules

The atom model should:

- Use the `shells` array from each element
- Render one ring per shell
- Render electrons according to shell count
- Animate electrons orbiting around the nucleus
- Keep animation smooth and lightweight

Example:

```ts
shells: [2, 8, 1]
```

This means:

- First shell has 2 electrons
- Second shell has 8 electrons
- Third shell has 1 electron

The visual model does not need to represent quantum orbitals in Version 1.

---

## Content Writing Rules

All chemistry content should be written for Class 9 students.

Use:

- Simple sentences
- Short paragraphs
- Clear examples
- Exam-friendly wording
- Beginner-friendly definitions

Avoid:

- University-level chemistry
- Long textbook-style descriptions
- Unexplained scientific jargon
- Overly technical quantum chemistry

When a difficult term is necessary, explain it simply.

Example:

```text
An electron configuration tells us how electrons are arranged around the atom.
```

---

## Accessibility Requirements

The app should be accessible and easy to use.

Requirements:

- Use readable font sizes
- Provide high color contrast
- Do not rely only on color to explain categories
- Add text labels to category legends
- Support keyboard navigation on the website
- Add ARIA labels where needed
- Make touch targets large enough for mobile users

---

## Performance Requirements

The app should be fast on student devices.

Requirements:

- Keep animations lightweight
- Avoid unnecessary large libraries
- Load element data locally
- Use lazy loading for heavy components if needed
- Avoid large image files in Version 1
- Optimize for Android phones with limited memory

---

## Development Priorities

Build the app in this order:

1. Create basic layout and navigation.
2. Add complete element data structure.
3. Build responsive periodic table.
4. Add element detail modal/page.
5. Add category legend and filters.
6. Add animated atom model.
7. Add history, uses, and facts sections.
8. Improve mobile UI.
9. Add polish, animations, and accessibility.
10. Prepare Android/PWA version.

---

## UI Pages

### Home Page

The home page should include:

- App title
- Short introduction
- Search bar
- Category filters
- Complete periodic table
- Legend explaining category colors

### Element Detail Page or Modal

The element detail screen should include:

- Element symbol card
- Basic properties
- Atom animation
- Class 9 explanation
- History
- Uses
- Facts

### About Page

The about page should explain:

- Purpose of the app
- Who it is for
- How students can use it
- Basic disclaimer that content is educational

---

## Search and Filter

The app should support searching by:

- Element name
- Symbol
- Atomic number

The app should support filtering by:

- Category
- State
- Period
- Group

For Version 1, category filtering is the most important.

---

## Coding Style

Use:

- TypeScript where possible
- Clear component names
- Small reusable components
- Clean folder structure
- Simple state management
- Descriptive variable names

Avoid:

- Very large components
- Hardcoded repeated UI
- Unclear abbreviations
- Over-engineered architecture
- Unnecessary dependencies

---

## Component Naming

Recommended component names:

- `PeriodicTable`
- `ElementTile`
- `ElementDetails`
- `AtomModel`
- `CategoryLegend`
- `CategoryFilter`
- `SearchBar`
- `ElementPropertyCard`
- `ElementHistory`
- `ElementFacts`

---

## Testing Checklist

Before considering Version 1 complete, check:

- All 118 elements are present
- Each element tile opens correct details
- Category colors are correct
- Search works by name, symbol, and atomic number
- Filters work correctly
- Atom animation works on mobile
- Layout works on desktop and mobile
- Text is readable for Class 9 students
- No important content is hidden on small screens
- App loads quickly
- There are no console errors

---

## Educational Accuracy Rules

When adding chemistry information:

- Prefer reliable educational sources
- Keep data consistent
- Double-check atomic numbers and symbols
- Do not invent discovery details
- If uncertain, leave optional fields blank or mark as unknown
- Keep Class 9 content simple but accurate

---

## Future Features After Version 1

Possible later features:

- Quiz mode
- Flashcards
- Periodic table games
- Compare two elements
- Favorite elements
- Notes for students
- Voice explanations
- Hindi/Urdu/local language support
- Teacher dashboard
- Offline Android mode
- Exam practice questions
- 3D atom models
- Chemical bonding basics

Do not add these before the Version 1 core features are stable.

---

## Claude Code Instructions

When working on this project:

1. Prioritize student learning experience.
2. Keep the UI simple, clean, and colorful.
3. Write code that is easy to understand and maintain.
4. Use reusable components.
5. Keep chemistry explanations suitable for Class 9 students.
6. Avoid unnecessary complexity.
7. Preserve mobile responsiveness.
8. Make sure element data remains accurate.
9. Do not remove existing working features without reason.
10. When making changes, explain what changed briefly.

---

## Definition of Done for Version 1

Version 1 is complete when:

- The app shows a full interactive periodic table.
- A student can click any element and see useful details.
- Elements are categorized with colors and labels.
- The atom model animation works for elements.
- Element history is included.
- The design works well on mobile and desktop.
- The language is simple enough for Class 9 students.
- The app feels polished enough for a first public release.

---

## Project Personality

The app should feel like:

- A friendly chemistry teacher
- A colorful science lab
- A simple study companion
- A visual learning tool

The app should not feel like:

- A complex university database
- A boring static textbook
- A cluttered science website
- A confusing technical tool

---

## Main Goal

Help Class 9 students understand the periodic table in a simple, visual, and memorable way.
