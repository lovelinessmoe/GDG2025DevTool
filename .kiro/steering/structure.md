# Project Structure

## File Organization

```
.
├── README.md           # Project documentation
├── mcp.html           # Chrome DevTools MCP Server demo page
└── gemini.html        # Chrome DevTools + Gemini demo page
```

## Code Conventions

### HTML Structure

- Self-contained single-file pages with embedded CSS and JavaScript
- Semantic HTML5 markup
- Inline styles in `<style>` tags within `<head>`
- Scripts at end of `<body>` for progressive enhancement

### CSS Patterns

- CSS reset with universal selector
- System font stack for native appearance
- Gradient backgrounds for visual appeal
- Flexbox for layout
- Mobile-responsive with `@media` queries at 768px breakpoint
- Hover effects with transforms and shadows

### JavaScript Patterns

- Data-driven rendering with configuration objects
- Separation of data and presentation logic
- `renderPage()` functions for DOM manipulation
- Template literals for HTML generation
- Error handling for image loading (`onerror` attributes)

## Design System

- **Color Schemes**: 
  - MCP page: Purple gradient (#667eea to #764ba2)
  - Gemini page: Google colors (#4285f4, #34a853, #fbbc04)
- **Typography**: System fonts, 36px headings, 20px body text
- **Spacing**: 60px/80px container padding, 40px section gaps
- **Components**: Logo display, link cards with hover states
