# EduSpark – Online Learning Platform (Capstone, Web Dev I – Lab 5)

**Theme:** Online Learning Platform  
**Tech:** HTML5 + CSS3 only (Flexbox & Grid) – no JavaScript.

## Sections implemented
- Skip link, sticky header with logo, navigation, CSS-only dropdown and mobile hamburger menu
- Hero banner with title, tagline, CTA buttons, stats
- Features (4-column grid)
- Course cards (CSS Grid) with a visual-only filter sidebar (`<aside>`)
- Testimonials (`<article>`, `<blockquote>`)
- Pricing plans (Free / Pro / Teams)
- FAQ accordion (`<details>`/`<summary>`)
- Contact form (labels, `required`, placeholders)
- Footer with links and SVG social icons

## Layout techniques
- Flexbox: header, nav, hero, footer, cards content
- CSS Grid: feature, course, testimonial, pricing grids; courses sidebar layout; contact layout
- CSS variables in `:root`, relative units (`rem`, `%`, `clamp()`), Google Fonts (Poppins + Inter)
- Hover effects, `transition: all 0.25s ease`, keyframe animations (`slideUp`, `fadeIn`)

## Breakpoints
| Range | Behaviour |
|---|---|
| ≥ 1400px | Larger root font & container |
| ≤ 1024px | 2-column grids |
| ≤ 768px | Single column, stacked hero, hamburger menu |
| ≤ 480px | Smaller root font, full-width buttons |

## Accessibility
Semantic tags, descriptive `alt` text, `aria-label` on nav/toggle/social links, labelled form fields, focus styles, reduced-motion support.

## How to run
Open `index.html` in any browser (keep `style.css` and `images/` beside it).  
GitHub Pages : `https://vivekrawat008-1.github.io/online-learning-platform/`

## Screenshots
`screenshot-desktop.png`, `screenshot-mobile.png`
