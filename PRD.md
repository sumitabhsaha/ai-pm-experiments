# Memory Game PRD

## 1. Objective
Build a polished, accessible, and responsive browser-based Memory Game that works without any external libraries, provides replay value through score tracking, and offers an intuitive experience on desktop and mobile.

## 2. Target Users
- Casual players who want a simple browser game
- Students learning front-end web development
- Developers reviewing a small JavaScript project
- Accessibility-focused users who need keyboard navigation

## 3. User Problems to Solve
- Provide a low-friction game experience that launches instantly in any modern browser
- Make the game playable with mouse and keyboard
- Give players clear performance feedback and a reason to replay
- Preserve top scores across sessions without a backend

## 4. Success Metrics
- Game loads and runs in under 1 second on mobile and desktop
- All core interactions work with keyboard and mouse
- 90% of players can complete a game without UI confusion
- Best scores persist correctly across reloads
- No console errors on load or during play

## 5. Functional Requirements

### Game Play
- `R1`: Support `4x4` and `6x6` grid modes
- `R2`: Flip cards by click or keyboard `Enter` / `Space`
- `R3`: Show a 3-star rating that degrades based on moves
- `R4`: Display elapsed time and move count during play
- `R5`: Detect matched pairs and prevent rematching
- `R6`: Show a win modal when all pairs are matched

### Score Persistence
- `R7`: Store top 5 best scores in `localStorage`
- `R8`: Show saved scores in a best-scores panel
- `R9`: Sort stored scores by moves and preserve date/grid size

### UI & UX
- `R10`: Use responsive grid layout for small and large screens
- `R11`: Provide a clear “Play Again” action after winning
- `R12`: Use visible focus states for keyboard users
- `R13`: Ensure game controls are easy to reach on mobile

## 6. Technical Requirements
- `T1`: Single-page implementation using only HTML, CSS, JS
- `T2`: No external frameworks or libraries
- `T3`: Use CSS Grid and flexbox for layout
- `T4`: Use ARIA labels and `role` attributes for accessibility
- `T5`: Use a shuffle algorithm such as Fisher-Yates
- `T6`: Store scores in browser `localStorage`

## 7. Accessibility Requirements
- `A1`: All cards must be focusable using keyboard navigation
- `A2`: Pressing `Enter` or `Space` on a focused card flips it
- `A3`: Game status updates should be available to assistive technologies
- `A4`: Modal dialog must be operable and dismissable
- `A5`: Use readable contrast and text sizing

## 8. Non-functional Requirements
- `N1`: The game must run offline once loaded
- `N2`: Must be mobile-friendly and adapt gracefully to narrow viewports
- `N3`: UI should remain responsive under fast interactions
- `N4`: JavaScript should avoid global namespace collisions
- `N5`: Load performance should be optimized for a single HTML asset

## 9. Out of Scope
- Multiplayer or networked gameplay
- Backend persistence or user authentication
- Complex animations beyond card flip and simple transitions
- Sound effects or music
- Custom themes beyond the existing CSS variables

## 10. Release Checklist
- [ ] `memory-game.html` loads without console errors
- [ ] Both grid modes are playable and reset correctly
- [ ] Keyboard controls work end-to-end
- [ ] Best scores are written to and read from `localStorage`
- [ ] Win modal displays accurate final stats
- [ ] UI is responsive on mobile and desktop
- [ ] README includes usage instructions and local server example

## 11. Recommended Next Improvements
- Add a restart button without waiting for the win modal
- Add a difficulty selector with 3x4 or 5x6 options
- Add sound feedback and animation polish
- Add a “best score by mode” breakdown
- Separate JS/CSS into dedicated files for maintainability
