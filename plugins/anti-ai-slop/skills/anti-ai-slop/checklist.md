# Full checklist: 60 signals

8 categories, 60 signals. Severity: 🔴 critical (fix before shipping) · 🟠 high (fix unless justified) · 🟡 medium (judge by context).

Totals: 🔴 6 · 🟠 29 · 🟡 25.

How to use: go category by category. Mark a signal only when you can point to where it appears. Each row has an ID so the report can cite it.

---

## 1. Color and gradient (8)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| COL-1 | Indigo → violet → blue gradient on hero, buttons or headline | The default output of every model and the default Tailwind palette; the single most recognized tell | 🔴 |
| COL-2 | Purple or indigo as the only accent, chosen with no brand reason | "AI purple": the color is a habit, not a decision tied to the product | 🔴 |
| COL-3 | Gradient-filled text on a key headline word | Cheap emphasis; the gradient does the work the wording should do | 🟠 |
| COL-4 | Blurred glowing blobs, orbs or aurora mesh behind the hero | Fills empty space with atmosphere instead of content | 🟠 |
| COL-5 | Near-black navy background with neon glow accents | The stock "futuristic" look; same on every AI, crypto and SaaS page | 🟠 |
| COL-6 | Untinted default greys (Tailwind gray/slate scale), pure #000 and #fff | Neutrals never chosen; no relation to the accent or brand | 🟡 |
| COL-7 | Five or more colors at equal weight, no dominant color and no accent ratio | Nothing was ranked; color has no hierarchy | 🟡 |
| COL-8 | Semantic colors used as decoration (green "New", amber "Pro" badges) | Success/warning colors spent on labels, so they stop meaning anything | 🟡 |

## 2. Typography (7)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| TYP-1 | One default typeface (Inter or system font) for everything, no pairing | The font was never chosen; no voice | 🟠 |
| TYP-2 | Huge bold headlines with tight tracking, all headings the same heavy weight | Loudness substitutes for hierarchy | 🟠 |
| TYP-3 | A small uppercase tracked eyebrow label above every section ("FEATURES", "HOW IT WORKS") | A template slot filled on every block | 🟠 |
| TYP-4 | Flat type scale: small steps between sizes, nearly all text the same size or grey | Hierarchy exists only in the markup | 🟡 |
| TYP-5 | Light-grey body text and 12-14px captions across the page | Looks refined in a mock, fails in use; also hurts contrast | 🟡 |
| TYP-6 | Title Case on every heading and button, or ALL CAPS used widely | Casing applied by rule, not by tone | 🟡 |
| TYP-7 | Centered multi-line paragraphs, or full-width paragraphs over about 80 characters | Layout never adapted to reading | 🟡 |

## 3. Layout and structure (9)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| LAY-1 | Centered one-column hero: pill badge + headline + subhead + two buttons (filled and ghost) | The template every generator starts with | 🔴 |
| LAY-2 | Three equal cards in a row, each with an icon chip, title and two-line text | The default "features" section | 🔴 |
| LAY-3 | Every section follows the same pattern: centered heading, subhead, grid; equal vertical padding | Repetition with no rhythm or emphasis; sections are interchangeable | 🟠 |
| LAY-4 | Bento grid of unequal rounded tiles with no reason for the sizes | Layout trend copied without a content-driven logic | 🟠 |
| LAY-5 | "Trusted by" logo row under the hero, closing CTA band, four-column footer | Boilerplate page skeleton, present whether or not it is true or needed | 🟠 |
| LAY-6 | Everything centered; no asymmetry, no left-aligned text blocks | Centering is the safe default; nothing leads the eye | 🟡 |
| LAY-7 | Stats row of three or four big numbers ("10k+", "99.9%", "24/7") | Filler proof; numbers are rarely real or relevant | 🟡 |
| LAY-8 | Alternating image/text zig-zag rows | A fixed pattern used to fill length | 🟡 |
| LAY-9 | One uniform gap and container width everywhere; no overlap, no grid break, no scale change | Spacing from one setting, not composed | 🟡 |

## 4. Components (8)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| CMP-1 | Cards with large radius (rounded-2xl), a 1px faint border and a soft wide shadow, used everywhere | One card style standing in for every kind of content | 🟠 |
| CMP-2 | An icon in a tinted rounded-square chip above every card or list item | Decoration added to every item equally | 🟠 |
| CMP-3 | Glassmorphism: translucent blurred panels over a gradient | Trend effect with no information role | 🟠 |
| CMP-4 | Pill badge with a sparkle or pulsing dot ("✨ Now in beta", "● Live") | Announces newness with nothing behind it | 🟠 |
| CMP-5 | Three-tier pricing table with the middle plan highlighted "Most popular" | Pricing structure copied, not designed for the product | 🟡 |
| CMP-6 | Testimonial cards with an avatar, five stars and a generic quote | Social proof pattern filled with placeholder content | 🟡 |
| CMP-7 | FAQ accordion with chevrons near the bottom regardless of need | Section added by habit | 🟡 |
| CMP-8 | Fully rounded pill buttons with an arrow (→) and a lift on hover | The default button treatment | 🟡 |

## 5. Text and copy (7)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| COPY-1 | Superlative filler words: elevate, seamless, unlock, supercharge, empower, streamline, effortless, cutting-edge, revolutionary, next-generation | Claims with no content; the strongest copy tell | 🟠 |
| COPY-2 | Em-dash overuse and "not just X, but Y" / "It's not X, it's Y" constructions | Rhythm models fall into by default | 🟠 |
| COPY-3 | Lists of three in every sentence ("fast, secure, and scalable") | Rule-of-three reflex | 🟠 |
| COPY-4 | Formula headlines: "The all-in-one platform for…", "[Verb] your [noun], [adverb]" | Could describe any product; no concrete claim | 🟠 |
| COPY-5 | Placeholder content left in: "John Doe", "Acme Inc.", round numbers, "Sarah, Head of Growth" | Nobody checked; the content is invented | 🟡 |
| COPY-6 | Emoji as bullets or section markers | Informal decoration standing in for structure | 🟡 |
| COPY-7 | Generic CTA labels ("Get started", "Learn more") on every button | The action is never named | 🟡 |

## 6. Motion and interaction (6)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| MOT-1 | Everything fades or slides up on scroll with a staggered delay | One animation applied to every element, so nothing is emphasized | 🟠 |
| MOT-2 | Cards lift (translateY) and grow a shadow on hover, all of them | Hover effect added to things that are not interactive | 🟠 |
| MOT-3 | Floating, bobbing or pulsing decorations on an infinite loop | Motion with no meaning; distracts and costs performance | 🟠 |
| MOT-4 | Animated gradient borders, shimmer on buttons | Trend effect | 🟡 |
| MOT-5 | The same default easing and 300 ms duration on everything | Timing never tuned | 🟡 |
| MOT-6 | Typewriter or rotating-word headline, count-up numbers on scroll | Attention trick that delays the message | 🟡 |

## 7. Imagery and icons (8)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| IMG-1 | Generated or glossy abstract imagery (3D blobs, floating glass shapes, orbs, artifacts such as garbled text or waxy skin) used instead of real product, people or content | The image says nothing about the product and is recognized instantly | 🔴 |
| IMG-2 | One line-icon set (Lucide, Heroicons, Feather) used as decoration on every heading | Icons that illustrate nothing | 🟠 |
| IMG-3 | Emoji used as icons in the UI or in illustrations | Quick substitute for a real icon or image | 🟠 |
| IMG-4 | A mock dashboard with fake charts, placeholder data and floating UI fragments around it | The product shown is invented; the data is meaningless | 🟠 |
| IMG-5 | Stock or placeholder avatars and faces (pravatar, Unsplash headshots) | People who do not exist or are not customers | 🟠 |
| IMG-6 | Flat colored illustration people (undraw, Humaaans style) | A generic stand-in for imagery | 🟡 |
| IMG-7 | Dot grid, noise or radial spotlight backgrounds as filler | Texture added to cover empty space | 🟡 |
| IMG-8 | Every image has the same radius, shadow and aspect ratio | One treatment for all content; no cropping decisions | 🟡 |

## 8. System and accessibility (7)

| ID | Signal | Why it reads as AI | Severity |
|---|---|---|---|
| SYS-1 | Accessibility failures: text under WCAG AA contrast (4.5:1), no visible focus state, meaning conveyed by color alone, icon-only buttons with no label | Not a style issue; users are blocked | 🔴 |
| SYS-2 | No design tokens: hard-coded hex and pixel values, no spacing or color scale | Values were generated per element, not drawn from a system | 🟠 |
| SYS-3 | Missing states: hover, focus, disabled, loading, empty, error | Only the happy path was designed | 🟠 |
| SYS-4 | Responsive by stacking only: columns collapse, the layout is otherwise the same | Mobile was not designed | 🟠 |
| SYS-5 | A component library left at its defaults (unthemed shadcn/ui, Material, Tailwind defaults) | The look is the library's, not the product's | 🟠 |
| SYS-6 | No point of view: swap the name and logo and the page fits any product | No product-specific decision anywhere | 🟠 |
| SYS-7 | Dark mode made by inverting colors, with surfaces and shadows not retuned | A mode generated rather than designed | 🟡 |

---

## Count check

| Category | Items | 🔴 | 🟠 | 🟡 |
|---|---|---|---|---|
| Color and gradient | 8 | 2 | 3 | 3 |
| Typography | 7 | 0 | 3 | 4 |
| Layout and structure | 9 | 2 | 3 | 4 |
| Components | 8 | 0 | 4 | 4 |
| Text and copy | 7 | 0 | 4 | 3 |
| Motion and interaction | 6 | 0 | 3 | 3 |
| Imagery and icons | 8 | 1 | 4 | 3 |
| System and accessibility | 7 | 1 | 5 | 1 |
| **Total** | **60** | **6** | **29** | **25** |
