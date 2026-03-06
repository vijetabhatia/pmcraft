# Contributing to PMCraft

Thanks for your interest in improving PMCraft! This guide will help you get started.

## How to Contribute

### Reporting Bugs

Open an issue with the following details:
- Browser and version
- Steps to reproduce
- Expected vs. actual behavior
- Screenshots if applicable

### Suggesting Features

Open an issue with the "enhancement" label. Describe the problem you're solving and your proposed solution.

### Adding Drill Questions

This is the easiest way to contribute. Drill questions live directly in `index.html` inside the JavaScript section.

**Phrase Mastery drills** follow this structure:
```javascript
{
  q: 'Prompt describing the situation:',
  c: '"The correct power phrase."',
  w: ['"Wrong option 1"', '"Wrong option 2"', '"Wrong option 3"']
}
```

**Framework Recall drills** follow this structure:
```javascript
{
  q: 'Question about a framework?',
  c: 'Correct answer',
  w: ['Wrong 1', 'Wrong 2', 'Wrong 3']
}
```

**Word Swap drills** follow this structure:
```javascript
{
  q: '"Weak phrase to replace."',       // not used in display (w is shown instead)
  w: '"The weak phrase displayed."',
  s: '"The strong replacement."',
  x: ['"Wrong option 1"', '"Wrong option 2"', '"Wrong option 3"']
}
```

Add questions to the appropriate tier array:
- `PH_E`, `FW_E`, `SW_E` — Easy (core concepts)
- `PH_M`, `FW_M`, `SW_M` — Medium (nuanced application)
- `PH_H`, `FW_H`, `SW_H` — Hard (expert judgment)

### Adding Company Playbooks

Company playbook sections live in the HTML under `id="pg-companies"`. Follow the existing accordion pattern:
```html
<div class="acc">
  <div class="acc-h" onclick="this.parentElement.classList.toggle('open')">
    Company Name <span class="acc-arr">▼</span>
  </div>
  <div class="acc-b"><div class="acc-c">
    <!-- Content here -->
  </div></div>
</div>
```

### Code Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes to `index.html`
4. Test in Chrome, Firefox, and Safari
5. Open a pull request

## Code Style

Since the entire app is a single HTML file, keep these conventions:

- **CSS**: Use custom properties defined in `:root` for colors and spacing
- **HTML**: Follow the existing section/card/accordion patterns
- **JavaScript**: Minified-style for utility functions, readable for logic-heavy functions
- **Variable naming**: Short names for state (`S`, `dIdx`), descriptive for functions (`startDrill`, `exportStats`)

## Testing Checklist

Before submitting a PR, verify:

- [ ] Landing page displays correctly (new visitors)
- [ ] Auto-skip works for returning users
- [ ] All 3 drill types work at all 3 difficulty levels
- [ ] Deep Practice timer starts, pauses, resumes
- [ ] Self-rating updates skill radar
- [ ] XP, streaks, and level-ups function correctly
- [ ] Streak calendar renders the last 30 days
- [ ] Stats card export downloads a valid PNG
- [ ] Click-to-copy works on phrase banks
- [ ] Navigation between all tabs works
- [ ] Responsive layout works on mobile widths
- [ ] No console errors

## Questions?

Open an issue or start a discussion. We're happy to help you get started.
