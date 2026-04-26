# Memory Game

A responsive and accessible Memory (Concentration) card game built with HTML, CSS, and JavaScript, featuring a dark theme toggle and comprehensive product documentation.

## Features

- **🎮 Game Features**
  - 4x4 and 6x6 grid options
  - Smooth card flip animations
  - Timer and moves counter
  - Star rating system
  - Local storage for persistent best scores
  - Keyboard controls for full accessibility
  - Responsive design for all devices
  - No external dependencies

- **🌙 Dark Theme Toggle**
  - Light and dark color schemes
  - Smooth theme transitions
  - User preference persistence via localStorage
  - Full WCAG AA contrast compliance
  - Circular toggle button with sun/moon icons
  - Keyboard accessible theme switcher

- **📚 Documentation**
  - Comprehensive PRD with feature specifications
  - Dark theme feature PRD
  - Jira ticket breakdown for engineering teams
  - Design variations showcase with 8 different UI approaches
  - PRD skill template for reusable documentation

## How to Play

1. Open `memory-game.html` in a web browser
2. Click or use keyboard (Tab + Enter/Space) to flip cards
3. Find matching pairs to win
4. Try to complete the game with as few moves as possible
5. Switch between 4x4 and 6x6 grids using the grid selector buttons
6. **Toggle dark/light theme** using the sun/moon icon button in the controls area

## Technical Details

- Pure HTML, CSS, and JavaScript implementation
- No external libraries or dependencies
- Fully responsive design using CSS Grid
- Accessible with ARIA attributes and keyboard controls
- Local storage for persistent high scores and theme preferences
- CSS custom properties (variables) for themeable colors
- Dark theme implemented via `[data-theme="dark"]` attribute
- Smooth 0.3s CSS transitions for theme switching
- Card flip animations optimized for performance

## Dark Theme Implementation

The dark theme toggle uses:
- **CSS Variables**: Separate color palettes for light and dark modes
- **localStorage**: Persists user theme preference across sessions
- **Smooth Transitions**: 0.3s CSS transitions for delightful theme switching
- **WCAG AA Compliance**: Both themes maintain proper contrast ratios
- **Accessibility**: Full keyboard navigation and screen reader support

### Theme Colors
- **Light Mode**: Clean white backgrounds with blue accents
- **Dark Mode**: Dark backgrounds (#121212) with light text for reduced eye strain

## Development

1. Clone the repository
2. Open `memory-game/memory-game.html` in a web browser
3. Or serve using a local HTTP server:
   ```bash
   python3 -m http.server 8000
   ```
4. Visit `http://localhost:8000/memory-game/memory-game.html`

## Project Documentation

This project includes comprehensive documentation to support product development and team collaboration:

### PRD & Feature Documentation
- **PRD.md** - Platform Requirements Document template for the main game
- **Dark-Theme-PRD.md** - Detailed feature PRD for the dark theme toggle implementation
- **Dark-Theme-Jira-Tickets.md** - Breakdown of implementation tasks for engineering teams (12 actionable tickets with story points)

### Design & UX
- **theme-toggle-variations.html** - Interactive showcase of 8 different theme toggle design variations
  - Open in browser to explore UI/UX options
  - Includes recommendations and accessibility considerations

### PRD Skill Template
- **.github/skills/prd-skill/SKILL.md** - Reusable PRD template and best practices guide
  - Use as a template for writing structured PRDs
  - Includes validation checklists and common pitfalls to avoid
  - Provides 14-section PRD template with detailed guidance

## Using the PRD Skill

The project includes a PRD skill template that provides:
- Comprehensive 14-section PRD structure
- Best practices for product documentation
- Validation checklist for PRD completeness
- Examples and guidelines for each section

Perfect for teams who need to maintain consistent product documentation standards.