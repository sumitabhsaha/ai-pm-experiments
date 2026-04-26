---
name: prd-skill
description: >-
  Structured PRD (Product Requirements Document) generator for software features and products.
  Provides comprehensive templates, best practices, and validation checklists for creating professional PRDs.
  Use when: writing PRDs, product requirements, feature specifications, or technical documentation.
allowed-tools:
  - Read
  - Write
  - Edit
  - AskUserQuestion
---

# PRD Skill - Structured Product Requirements Document Generator

A comprehensive skill for creating professional, actionable Product Requirements Documents (PRDs) that bridge business needs with technical implementation.

## When to Use

Activate this skill when you need to:
- Write a PRD for a new feature or product
- Document product requirements and specifications
- Create technical requirements for development teams
- Define success metrics and acceptance criteria
- Plan feature implementation with stakeholder alignment

## PRD Template Structure

Use this comprehensive template for all PRDs. Each section includes guidance on what to include and why it's important.

### 1. Executive Summary
**Purpose**: High-level overview for stakeholders who need quick understanding without reading the full document.

**What to include**:
- One-sentence problem statement
- Proposed solution summary
- Key benefits and impact
- Timeline and success metrics overview

**Example**:
```
Add a dark theme toggle to the Memory Game, allowing users to switch between light and dark color schemes with preference persistence, reducing eye strain and improving user experience.
```

### 2. Problem Statement
**Purpose**: Clearly articulate the user pain points and business impact.

**What to include**:
- Current user problems and frustrations
- Business impact (lost users, reduced engagement, etc.)
- Quantitative data if available (user feedback, analytics)
- Why this problem matters now

**Example**:
```
Users experience eye strain during extended play sessions due to bright white backgrounds, particularly at night. This leads to reduced play time and negative user feedback. Without theme customization options, users have limited control over their gaming experience.
```

### 3. Target Users & Use Cases
**Purpose**: Define who will use this feature and how they'll interact with it.

**What to include**:
- Primary user personas and demographics
- Secondary user groups
- Key user journeys and workflows
- Usage frequency and context

**Example**:
```
Primary: Casual gamers who play for 15-30 minutes, especially evening/night users
Secondary: Accessibility-focused users with light sensitivity
Use Cases:
- Evening gaming sessions requiring darker interface
- Users with migraine conditions needing reduced brightness
- Players preferring aesthetic customization
```

### 4. Proposed Solution
**Purpose**: Describe what you're building and how it solves the problem.

**What to include**:
- High-level solution description
- Key user interactions
- Visual or interaction mockups (if applicable)
- Integration points with existing systems

**Example**:
```
Implement a theme toggle button that allows users to switch between light and dark color schemes. The toggle will be located in the game controls area, with sun/moon icons indicating current state. Theme preference will persist across browser sessions using localStorage.
```

### 5. Success Metrics
**Purpose**: Define how you'll measure if the feature is successful.

**What to include**:
- Quantitative metrics (usage rates, engagement metrics)
- Qualitative feedback goals
- Performance benchmarks
- Business impact measurements

**Example**:
```
- 70% of users discover and use the theme toggle within first week
- Theme preference retention rate >90% across sessions
- User satisfaction score improvement of 15% in post-launch survey
- No performance impact on game load times
```

### 6. Functional Requirements
**Purpose**: Detailed specification of what the feature must do.

**What to include**:
- Numbered requirements with clear acceptance criteria
- User-facing functionality
- Edge cases and error handling
- Integration requirements

**Format**: Use `R1`, `R2`, etc. for easy reference.

**Example**:
```
R1: Display theme toggle button in game controls area
R2: Toggle between light/dark themes on button click
R3: Persist theme preference in localStorage
R4: Apply theme on page load from saved preference
```

### 7. Technical Requirements
**Purpose**: Non-functional requirements and technical constraints.

**What to include**:
- Performance requirements
- Browser compatibility
- Security considerations
- Scalability needs
- Technical architecture decisions

**Format**: Use `T1`, `T2`, etc. for easy reference.

**Example**:
```
T1: Theme switching must complete in <100ms
T2: Support Chrome, Firefox, Safari, Edge (latest 2 versions)
T3: No external dependencies or libraries
T4: CSS bundle size increase <2KB
```

### 8. User Experience Requirements
**Purpose**: Define the user experience and interaction design.

**What to include**:
- Information architecture
- Visual design guidelines
- Interaction patterns
- Accessibility requirements
- Mobile responsiveness

**Example**:
```
- Toggle button uses intuitive sun/moon icons
- Smooth 0.3s transitions between themes
- Keyboard accessible (Tab navigation, Enter/Space activation)
- Maintains readability in both themes (WCAG AA contrast)
```

### 9. Business Requirements
**Purpose**: Business context and constraints.

**What to include**:
- Business objectives
- Timeline and milestones
- Budget constraints
- Legal/compliance requirements
- Dependencies on other teams/initiatives

**Example**:
```
- Launch within current sprint cycle (2 weeks)
- No additional third-party costs
- Must comply with accessibility standards
- Coordinate with design team for icon assets
```

### 10. Out of Scope
**Purpose**: Clearly define what won't be included to manage expectations.

**What to include**:
- Features explicitly not included
- Future enhancements
- Related but separate work
- Technical debt or refactoring not addressed

**Example**:
```
- Multiple theme options beyond light/dark
- Custom theme creation by users
- Theme synchronization across devices
- Advanced animations beyond basic transitions
```

### 11. Dependencies & Risks
**Purpose**: Identify dependencies and potential risks.

**What to include**:
- Technical dependencies
- Team/resource dependencies
- External vendor dependencies
- Risk assessment and mitigation plans

**Example**:
```
Dependencies:
- Design team for icon assets (2 days)
- QA team for accessibility testing

Risks:
- CSS custom property browser support (mitigation: fallback to light theme)
- localStorage unavailable (mitigation: graceful degradation)
```

### 12. Implementation Plan
**Purpose**: High-level development approach and timeline.

**What to include**:
- Development phases
- Key milestones
- Testing strategy
- Rollout plan

**Example**:
```
Phase 1 (Days 1-3): CSS variables and theme logic
Phase 2 (Days 4-6): UI implementation and JavaScript integration
Phase 3 (Days 7-8): Testing and accessibility validation
Phase 4 (Days 9-10): Documentation and deployment
```

### 13. Testing Strategy
**Purpose**: Define how the feature will be tested and validated.

**What to include**:
- Unit testing approach
- Integration testing
- User acceptance testing
- Performance testing
- Accessibility testing

**Example**:
```
- Manual testing: Theme switching, persistence, accessibility
- Cross-browser testing: Chrome, Firefox, Safari, Edge
- Performance testing: Load times, memory usage
- Accessibility testing: Screen reader compatibility, keyboard navigation
```

### 14. Success Criteria & Launch Checklist
**Purpose**: Define what "done" looks like and pre-launch validation.

**What to include**:
- Launch readiness checklist
- Success criteria validation
- Rollback plan
- Post-launch monitoring

**Example**:
```
Pre-launch Checklist:
- [ ] Theme toggle works in all browsers
- [ ] Accessibility requirements met
- [ ] Performance benchmarks achieved
- [ ] Documentation updated

Success Criteria:
- [ ] Feature works as specified in requirements
- [ ] No production issues reported
- [ ] User feedback positive
```

## Best Practices for Writing PRDs

### 1. **Be Specific and Measurable**
- Use concrete numbers and metrics
- Define clear acceptance criteria
- Avoid vague terms like "fast" or "user-friendly"

### 2. **Focus on User Value**
- Start with user problems, not technical solutions
- Include user quotes or feedback when possible
- Validate assumptions with real user data

### 3. **Include All Stakeholders**
- Technical requirements for developers
- Business metrics for product managers
- User experience details for designers
- Timeline information for project managers

### 4. **Use Consistent Formatting**
- Number requirements for easy reference
- Use checklists for validation
- Include examples and mockups when helpful

### 5. **Plan for Edge Cases**
- Consider error states and edge cases
- Define fallback behavior
- Include accessibility requirements

### 6. **Keep it Actionable**
- Each requirement should be implementable
- Include acceptance criteria for testing
- Define success metrics upfront

## PRD Validation Checklist

Use this checklist to ensure your PRD is complete and actionable:

### Content Completeness
- [ ] Executive summary provides clear overview
- [ ] Problem statement is specific and data-driven
- [ ] Target users and use cases are well-defined
- [ ] Solution is clearly described
- [ ] Success metrics are measurable

### Technical Specification
- [ ] Functional requirements are numbered and testable
- [ ] Technical requirements include performance criteria
- [ ] User experience requirements are detailed
- [ ] Business requirements are specified
- [ ] Out of scope is clearly defined

### Implementation Planning
- [ ] Dependencies are identified
- [ ] Risks are assessed with mitigation plans
- [ ] Implementation plan includes timeline
- [ ] Testing strategy is comprehensive
- [ ] Launch checklist is complete

### Quality Assurance
- [ ] Requirements are specific and measurable
- [ ] No ambiguous terms or assumptions
- [ ] All stakeholders can understand their sections
- [ ] Document is appropriately detailed (not too long/short)

## Common PRD Mistakes to Avoid

1. **Too Technical**: Don't write implementation details in PRD - focus on what, not how
2. **Missing Context**: Always include why this feature matters to users and business
3. **Vague Requirements**: Use specific, measurable criteria instead of "should be fast"
4. **No Success Metrics**: Define how you'll know if the feature succeeded
5. **Ignoring Edge Cases**: Consider error states, accessibility, and unusual scenarios
6. **No Stakeholder Input**: Get feedback from design, engineering, and product teams

## Template Usage

1. **Copy this template** to a new `.md` file
2. **Fill in each section** with your specific requirements
3. **Customize examples** to match your product/feature
4. **Get stakeholder feedback** before finalizing
5. **Use during development** as reference for implementation decisions

## Example PRD: Dark Theme Toggle

See `Dark-Theme-PRD.md` in the project root for a complete example of this template in action.

---

**Remember**: A good PRD serves as the single source of truth for a feature, guiding development while ensuring all stakeholders are aligned on goals and requirements.