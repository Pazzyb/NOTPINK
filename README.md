# !NOTPINK
### *We don't do ordinary.*

![!NOTPINK official band website homepage](assets/readme/01-homepage.jpeg)

---

# Project Overview

**!NOTPINK** is a promotional website for a fictional independent rock band. It provides visitors with a central place to discover the band, explore its latest album *Echoes in the Static*, browse photography, view merchandise and register their interest in future updates.

The website is a static front-end project developed using HTML5, CSS3 and Bootstrap 5. It consists of three pages: a homepage, a photo gallery and a merchandise page.

The intended audience is rock-music fans and visitors interested in discovering independent music, exploring the band's visual identity and viewing its merchandise.

The project focuses on creating a visually distinctive, accessible and responsive user experience while demonstrating front-end development skills, user-centred design and effective testing practices.

---

# Table of Contents

1. [UX and Project Goals](#1-ux-and-project-goals)
   - [Project Purpose](#11-project-purpose)
   - [Project Goals](#12-project-goals)
   - [Target Audience](#13-target-audience)
   - [User Goals](#14-user-goals)
   - [Developer Goals](#15-developer-goals)
2. [User Stories](#2-user-stories)
   - [External User Stories – Band Visitors](#21-external-user-stories--band-visitors)
   - [Developer and Site Owner Stories](#22-developer-and-site-owner-stories)
   - [User Story Summary](#23-user-story-summary)
3. [User Story Implementation and Design Decisions](#3-user-story-implementation-and-design-decisions)
   - [Design Rationale](#31-design-rationale)
4. [Screenshots – User Story Alignment](#4-screenshots--user-story-alignment)
5. [Design and Visual Style](#5-design-and-visual-style)
   - [Colour System](#51-colour-system)
   - [Typography](#52-typography)
   - [Layout and Interactive Elements](#53-layout-and-interactive-elements)
   - [Responsive Styling](#54-responsive-styling)
6. [Wireframes and Planning](#6-wireframes-and-planning)
   - [Wireframing Tool](#61-wireframing-tool)
   - [Homepage Wireframes](#62-homepage-wireframes)
   - [Wireframe Evaluation](#63-wireframe-evaluation)
7. [Features](#7-features)
   - [Existing Features](#71-existing-features)
   - [Known Limitations](#72-known-limitations)
   - [Features for Future Development](#73-features-for-future-development)
8. [Technologies Used](#8-technologies-used)
   - [Technology Selection](#81-technology-selection)
9. [Testing and Quality Assurance](#9-testing-and-quality-assurance)
   - [HTML Validation](#91-html-validation)
   - [CSS Validation](#92-css-validation)
   - [Lighthouse Testing](#93-lighthouse-testing)
   - [Functional Testing](#94-functional-testing)
   - [Usability and Accessibility Testing](#95-usability-and-accessibility-testing)
   - [Responsiveness Testing](#96-responsiveness-testing)
   - [Browser Compatibility](#97-browser-compatibility)
   - [Issues Identified and Resolved](#98-issues-identified-and-resolved)
10. [Accessibility](#10-accessibility)
    - [Accessibility Evaluation](#101-accessibility-evaluation)
11. [Deployment](#11-deployment)
    - [GitHub Repository](#111-github-repository)
    - [Live Website](#112-live-website)
    - [GitHub Pages Deployment](#113-github-pages-deployment)
    - [Running the Project Locally](#114-running-the-project-locally)
    - [Updating the Website](#115-updating-the-website)
12. [Evaluation and Future Development](#12-evaluation-and-future-development)
    - [Project Evaluation](#121-project-evaluation)
    - [Future Development Priorities](#122-future-development-priorities)
    - [Overall Reflection](#123-overall-reflection)
13. [Credits and Attribution](#13-credits-and-attribution)
    - [Frameworks and Libraries](#131-frameworks-and-libraries)
    - [Images and Media](#132-images-and-media)
    - [Code Attribution](#133-code-attribution)
14. [License](#14-license)

---

# 1. UX and Project Goals

## 1.1 Project Purpose

The purpose of !NOTPINK is to create an engaging promotional website that introduces a fictional independent rock band and encourages visitors to explore its music, photography and merchandise.

The website aims to establish a recognisable identity while providing straightforward navigation and a consistent experience across desktop, tablet and mobile devices.

## 1.2 Project Goals

The main project goals are:

- Establish a distinctive and recognisable rock-band identity.
- Introduce the band's musical style and personality.
- Promote the album *Echoes in the Static*.
- Provide a dedicated gallery for band photography and promotional artwork.
- Showcase merchandise in an organised and visually appealing format.
- Encourage visitors to register their interest in band updates.
- Provide access to the band's social media channels.
- Deliver a responsive and accessible website.
- Demonstrate effective application of HTML, CSS, Bootstrap and JavaScript.

## 1.3 Target Audience

The intended audience includes:

- Fans of independent rock music.
- Visitors discovering new and fictional music artists.
- People interested in band photography and promotional artwork.
- Potential merchandise customers.
- Visitors accessing the website through desktop, tablet or mobile devices.

The design considers visitors who may have different levels of technical experience and aims to make the content easy to understand and navigate.

## 1.4 User Goals

As a visitor, I want to:

- Understand who !NOTPINK are and what kind of music they make.
- Discover the band's latest album.
- Find a link to listen to the band's music.
- Browse photographs and promotional artwork.
- View merchandise and understand the displayed prices.
- Register my interest in future band updates.
- Find the band's social media channels.
- Navigate the website easily across different devices.

## 1.5 Developer Goals

The project aims to demonstrate:

- Semantic HTML5 and maintainable CSS3.
- Effective use of Bootstrap 5 responsive components.
- Custom styling and consistent branding.
- Accessible navigation, forms and images.
- Appropriate use of multimedia.
- Responsive web design.
- Version control using Git and GitHub.
- HTML and CSS validation.
- Cross-device and browser testing.
- Deployment through GitHub Pages.

---

# 2. User Stories

The following user stories establish the requirements for the website and provide a framework for evaluating its functionality.

## 2.1 External User Stories – Band Visitors

### User Story 1: Discover the Band

**As a visitor, I want to understand who !NOTPINK are and what their music is like, so I can decide whether I want to explore the band further.**

**Acceptance Criteria:**

- The homepage introduces the band clearly.
- The main heading communicates the band's identity.
- Supporting text introduces its musical style and personality.
- Navigation links are clearly identifiable.
- The design establishes a consistent visual identity.

**Priority:** High

### User Story 2: Discover the Latest Album

**As a music fan, I want to find information about the band's latest album, so I can explore its music.**

**Acceptance Criteria:**

- The album title is clearly displayed.
- Supporting content promotes the album.
- A recognisable listening link is available.
- Visitors can navigate to the merchandise page.

**Priority:** High

### User Story 3: Browse Band Photography

**As a visitor, I want to view photographs of the band, so I can understand its members, performances and visual identity.**

**Acceptance Criteria:**

- The gallery is accessible through the main navigation.
- Images have meaningful alternative text.
- Visitors can move between gallery images.
- Captions describe the displayed images.
- Gallery controls are keyboard accessible.

**Priority:** High

### User Story 4: Browse Merchandise

**As a fan, I want to view the band's merchandise and prices, so I can identify items that interest me.**

**Acceptance Criteria:**

- Merchandise is presented in clearly separated product cards.
- Each product has an image, name and price.
- Purchase links are clearly labelled.
- The layout adapts to different screen sizes.

**Priority:** High

### User Story 5: Register Interest in Band Updates

**As a fan, I want to provide my details, so I can express interest in receiving news about the band.**

**Acceptance Criteria:**

- The form is easy to locate.
- Name and email fields are clearly labelled.
- Required fields are validated.
- Invalid email formats are rejected.
- The actual submission behaviour is communicated accurately.

**Priority:** High

### User Story 6: Find Social Media Channels

**As a visitor, I want to find the band's social media links, so I can explore its online presence.**

**Acceptance Criteria:**

- Social links are visible in the footer.
- Each icon has an accessible label.
- Links open their intended destinations.

**Priority:** Medium

## 2.2 Developer and Site Owner Stories

### User Story 7: Maintain Consistent Branding

**As the site owner, I want consistent branding across all pages, so visitors experience a coherent visual identity.**

**Acceptance Criteria:**

- The same colour palette is used throughout.
- Typography remains consistent.
- Navigation and footer styling are shared.
- Common layout patterns are reused.

**Priority:** High

### User Story 8: Provide a Responsive Website

**As the site owner, I want the website to work across desktop, tablet and mobile devices, so visitors can access it using their preferred device.**

**Acceptance Criteria:**

- Navigation adapts to smaller screens.
- Images scale appropriately.
- Product cards adjust to available screen space.
- Forms remain usable on mobile.
- No unintended horizontal scrolling occurs.

**Priority:** High

### User Story 9: Demonstrate Front-End Development Skills

**As a student developer, I want the project to demonstrate my understanding of front-end development, UX and testing, so the website can be assessed and included in my portfolio.**

**Acceptance Criteria:**

- Semantic HTML and organised CSS are used.
- Bootstrap is implemented appropriately.
- Third-party resources are attributed.
- HTML and CSS are validated.
- Testing evidence is documented.
- The website is deployed successfully.

**Priority:** High

## 2.3 User Story Summary

| # | User Story | Priority |
|---|---|---|
| 1 | Discover the band | High |
| 2 | Discover the latest album | High |
| 3 | Browse photography | High |
| 4 | Browse merchandise | High |
| 5 | Register interest in updates | High |
| 6 | Find social channels | Medium |
| 7 | Maintain consistent branding | High |
| 8 | Provide a responsive website | High |
| 9 | Demonstrate development skills | High |

---

# 3. User Story Implementation and Design Decisions

The user stories influenced the structure, appearance and functionality of the website.

| User Story | Design / Implementation Decision | User Benefit |
|---|---|---|
| Discover the band | Prominent homepage hero and introductory content | Establishes the band's identity immediately |
| Discover the album | Dedicated album promotion section | Makes the latest album easy to discover |
| Browse photography | Dedicated gallery with Bootstrap carousel | Provides an engaging visual experience |
| Browse merchandise | Four product cards with prices | Makes products easy to compare |
| Register interest | Newsletter form with labelled inputs | Provides a clear way to express interest |
| Find social channels | Social icons in the footer | Makes external channels easy to locate |
| Consistent branding | Shared navigation, footer and colour palette | Creates a coherent experience |
| Responsive experience | Bootstrap grid and custom media queries | Supports different screen sizes |
| Development skills | Semantic HTML, CSS and testing | Demonstrates technical understanding |

## 3.1 Design Rationale

The design decisions were made to support the intended audience and establish a recognisable identity.

**Dark colour scheme**

A dark background was selected to complement the band's rock identity and create contrast with the photography, typography and promotional content.

**Purple accent colour**

Purple provides a contrasting accent against the dark background and helps draw attention to selected headings and interactive elements.

**Typography**

BBH Bogle was selected for the brand identity and navigation to create a distinctive visual style. The system font stack is used for general body text to maintain readability.

**Homepage structure**

The homepage prioritises the band's identity and album promotion. This helps visitors understand the purpose of the website without needing to navigate through several pages.

**Gallery carousel**

A Bootstrap carousel provides an interactive way to browse multiple photographs within a dedicated page.

**Merchandise cards**

A card-based layout separates individual products and makes their names, images and prices easy to identify.

**Responsive layout**

Bootstrap's grid system and custom media queries allow the layout to adapt to different screen sizes, helping visitors access the content across devices.

---

# 4. Screenshots – User Story Alignment

The following screenshots demonstrate how the implemented website addresses the user stories.

## User Story 1 – Discover the Band

The homepage introduces !NOTPINK through its main heading, supporting content and visual identity.

![Homepage hero section](assets/readme/homepage-hero.png)

## User Story 2 – Discover the Latest Album

The album promotion highlights *Echoes in the Static* and provides a link to explore the music.

![Homepage album promotion](assets/readme/homepage-album.png)

## User Story 3 – Browse Band Photography

The gallery presents band photographs and promotional artwork through an interactive carousel.

![Gallery page](assets/readme/gallery.png)

## User Story 4 – Browse Merchandise

The merchandise page displays the available products and their prices.

![Merchandise page](assets/readme/merch.png)

## User Story 5 – Register Interest in Updates

The homepage includes a form with name and email fields.

![Newsletter form](assets/readme/signup.png)

## User Story 6 – Find Social Media Channels

The footer provides access to the band's social media channels.

![Website footer](assets/readme/footer.png)

---

# 5. Design and Visual Style

!NOTPINK uses a dark visual theme with light text and purple accents to create a consistent rock-band identity. The design keeps the band's photography, album promotion and merchandise visually prominent while maintaining readability across desktop, tablet and mobile devices.

## 5.1 Colour System

| Role | Colour / Value | Usage |
|---|---|---|
| Main background | `#212529` | Dark page backgrounds |
| Main text | `#f8f9fa` | Primary text |
| Purple accent | `rgba(192, 132, 252, 0.85)` | Heading emphasis and interactive states |
| Signup panel | `rgba(24, 24, 24, 0.78)` | Newsletter section |
| Signup inputs | `rgba(0, 0, 0, 0.35)` | Input backgrounds |
| White text | `#ffffff` / `#fffdfd` | Form text and input borders |
| Gallery intro text | `#d1d5db` | Secondary introductory copy |
| Gallery caption text | `#f3f4f6` | Carousel captions |
| Footer social icons | `#111111` | Default icon colour; changes to the purple accent on hover/focus |

## 5.2 Typography

The project uses BBH Bogle from Google Fonts to establish its visual identity.

| Element | Typography |
|---|---|
| Brand and navigation | BBH Bogle |
| Body text | Bootstrap system font stack |
| Main and section headings | Custom CSS heading styles |

## 5.3 Layout and Interactive Elements

- Shared fixed-top navigation across all three pages.
- Homepage hero and album promotional sections.
- Photography gallery with Bootstrap carousel controls.
- Merchandise product cards with hover effects.
- Newsletter signup panel with contrasting text and input styling.
- Consistent footer and social media links.
- Visible hover and focus styling for interactive elements.

Bootstrap provides the responsive grid, layout utilities and interactive components. Custom styling is maintained in `assets/css/styles.css` and extends the framework to achieve the project's visual identity.

## 5.4 Responsive Styling

Bootstrap's responsive grid and custom CSS media queries adapt the layout to smaller screens. Adjustments include hero image spacing, newsletter section padding, navigation behaviour, responsive image sizing and merchandise card layouts.

---

# 6. Wireframes and Planning

Wireframes were used to plan the structure and content of the website before implementation.

They helped establish the relationship between navigation, page sections, imagery and interactive elements.

## 6.1 Wireframing Tool

**Tool used:** Balsamiq

## 6.2 Homepage Wireframes

**Desktop layout**
![Desktop](assets/wireframes/desktop.png)

**Mobile layout**
![!Mobile](assets/wireframes/mobile.png)

## 6.3 Wireframe Evaluation

The Balsamiq wireframes informed the final three-page layout (Homepage, Gallery, and Merch Store) across both desktop and mobile viewports, establishing the navigation hierarchy, full-width homepage sections, centred gallery showcase, and responsive product grid (three-over-one on desktop, single-column stack on mobile).

During development, several practical adjustments were made to accommodate the final content, media, and responsive behaviour:

**Changes made during implementation:**

- **Embedded music video and dedicated album CTA section:** On the homepage, the second full-width media block from the wireframe was developed into an embedded band music video (`notpink-video.mp4`) with playback controls and a poster image (`notpink-19.webp`), followed by a contrasting light album promotion section featuring the *Echoes in the Static* cover artwork and dual call-to-action buttons (*Listen on Spotify* and *Merch Store*). This gave the album release stronger visual prominence than a plain text block.
- **Newsletter overlay styling and mobile spacing:** The wireframe placed the signup panel over a full-width background image. During implementation, a semi-transparent dark card (`rgba(24, 24, 24, 0.78)`) with crisp white borders and responsive padding (`@media (max-width: 576px)`) was added so the form labels and inputs remained legible and unclipped on smaller screens.
- **Gallery captions and transparent controls:** Beyond the basic image frame shown in the gallery wireframe, semantic `<figure>` and `<figcaption>` slide captions (`1 / 20` – `20 / 20`) and transparent circular Previous/Next controls with purple hover/focus states were added so visitors can navigate all 20 photographs with clear context and without obscuring the imagery.
- **Fixed-top mobile navigation refinements:** Responsive top padding (`padding-top: 80px` below `576px`) was added to the hero image so the fixed-top navbar does not overlap the photograph, and a lightweight JavaScript click listener was added on `index.html` to close the collapsed mobile menu automatically when a link is selected.

---

# 7. Features

## 7.1 Existing Features

### Shared Navigation

- Brand name links to the homepage.
- Navigation provides access to Home, Music, Gallery, Merch and Contact.
- Music and Contact link to relevant homepage sections.
- Bootstrap supports the responsive navigation layout.
- A custom JavaScript click listener on `index.html` automatically collapses the mobile navigation menu when a link is selected.

### Homepage

- Hero section introducing !NOTPINK.
- Band description and promotional messaging.
- Embedded band music video (`assets/video/notpink-video.mp4`) with playback controls and a poster image (`assets/images/notpink-19.webp`).
- Album promotion for *Echoes in the Static*.
- Spotify album search link.
- Link to the merchandise page.
- Newsletter form with name and email fields.

### Gallery Page

- Dedicated photo gallery.
- Bootstrap carousel containing 20 slides.
- Previous and next controls.
- Captions describing the images.
- Alternative text for gallery images.
- Lazy loading where implemented.

### Merchandise Page

Four merchandise products are displayed:

| Product | Price |
|---|---:|
| Hoodie Sweater | £35.00 |
| Tee | £15.00 |
| Tote Bag | £10.00 |
| Vinyl Record | £65.00 |

- Product images and descriptions.
- Clearly displayed prices.
- Purchase links.
- Responsive Bootstrap card layout.

**Purchase link limitation:** The current purchase links direct visitors to Shopify's general UK website. They are demonstration links and do not represent individual product checkout pages.

### Footer

- Facebook link.
- Instagram link.
- WhatsApp channel link.
- X link.
- Copyright and educational-project notice.

### Accessibility and Supporting Features

- Semantic page structure.
- Skip-to-main-content link implemented on `gallery.html` and `merch.html`.
- Accessible labels for social links.
- Alternative text for images.
- Responsive layout.
- Visible focus states where implemented.

## 7.2 Known Limitations

The website is a static front-end educational project.

The following limitations should be considered when evaluating its functionality:

**Newsletter form**

The form provides native HTML5 client-side input validation and submits via `POST` to the Code Institute test endpoint (`https://formdump.codeinstitute.net`). It is not connected to a live mailing-list service, so visitor details are not stored for actual email subscriptions. For demonstration only.

**Merchandise**

Purchase links are demonstration links rather than individual product checkout pages.

**Music**

The album promotion uses a Spotify search link rather than a confirmed direct album playback integration.

These limitations are acknowledged to distinguish implemented functionality from potential future development.

## 7.3 Features for Future Development

Potential improvements include:

- Connect the newsletter form to a mailing-list service.
- Add a clear submission confirmation.
- Replace demonstration merchandise links with individual product pages.
- Introduce product sizes and colour options.
- Add a dedicated band biography and member profiles.
- Include tour dates and live-event information.
- Introduce gallery categories and filtering.
- Improve social media preview metadata.
- Add a privacy notice explaining how visitor information is handled.

---

# 8. Technologies Used

The following technologies and tools were selected to develop, test and deploy the !NOTPINK website.

| Technology / Tool | Purpose |
|---|---|
| HTML5 | Semantic website structure and content |
| CSS3 | Custom styling and responsive adjustments |
| Bootstrap 5.3.9 | Responsive grid, navigation, layout and carousel components |
| Bootstrap Icons 1.11.3 | Social media and interface icons |
| Google Fonts | BBH Bogle typography |
| JavaScript | Interactive functionality and Bootstrap components |
| Git | Version control and tracking development changes |
| GitHub | Source-code repository |
| GitHub Pages | Static website hosting |
| Visual Studio Code | Development environment |

## 8.1 Technology Selection

**HTML5:** Provides semantic structure and accessible page content.

**CSS3:** Supports the website's visual identity and custom responsive styling.

**Bootstrap:** Provides reusable layout and interactive components, allowing development time to focus on custom styling and user experience.

**JavaScript:** Supports interactive Bootstrap components, including the navigation and gallery carousel.

**Git and GitHub:** Support version control, source-code management and collaboration with the project repository.

**GitHub Pages:** Provides static website hosting for the completed project.

---

# 9. Testing and Quality Assurance

Testing was carried out to evaluate the website's functionality, responsiveness, accessibility and technical quality.

The purpose of testing was to identify issues and confirm that the implemented features behaved as expected.

**Testing environment:**

- Website version: Live deployed version (`https://pazzyb.github.io/NOTPINK/`) and local development version via VS Code Live Server
- Browser(s): Google Chrome, Mozilla Firefox, Microsoft Edge, Safari
- Devices: macOS desktop/laptop and emulated mobile/tablet viewports in Chrome DevTools (`360px`–`1920px`)
- Testing dates: 29 November 2026 – 5 December 2026

## 9.1 HTML Validation

**Tool:** W3C Nu HTML Checker

**Result:** **Pass — 0 errors, 0 warnings** (verified on `https://pazzyb.github.io/NOTPINK/index.html`, `gallery.html`, and `merch.html` using `vnu 26.11.28`).

![HTML validation result](assets/testing/validator-html.png)

The HTML validation process was used to identify structural and markup errors.

**Issues identified:** An initial validation check flagged `aria-label` on the gallery carousel `<div>` without an explicit ARIA role.

**Actions taken:** Added `role="region"` and `aria-roledescription="carousel"` to `#galleryCarousel`, re-validated all three pages, and confirmed zero errors and zero warnings.

## 9.2 CSS Validation

**Tool:** W3C CSS Validator

**Result:** **Pass — 0 errors** (validates as CSS level 3 + SVG).

![CSS validation result](assets/testing/validator-css.png)

The CSS validation process was used to identify stylesheet errors and potential compatibility issues.

**Issues identified:** Zero errors were found in `assets/css/styles.css`. Running the validator against the live URL reported 263 informational warnings, all originating from the external Bootstrap 5.3.9 CDN stylesheet (`--bs-*` CSS custom properties and vendor-prefixed rules) rather than custom CSS.

**Actions taken:** Confirmed `assets/css/styles.css` validates cleanly with zero errors and moved earlier inline styles into semantic CSS classes.

## 9.3 Lighthouse Testing

Lighthouse was used to assess the website across the following categories:

- Performance.
- Accessibility.
- Best Practices.
- SEO.

### Desktop Results

| Page | Performance | Accessibility | Best Practices | SEO |
|---|---:|---:|---:|---:|
| Home | 98 | 100 | 100 | 100 |
| Gallery | 98 | 100 | 100 | 92 |
| Merch | 90 | 100 | 100 | 100 |

![Homepage desktop Lighthouse report](assets/testing/homepage-test-desktop.png)

![Gallery desktop Lighthouse report](assets/testing/gallery-test-desktop.png)

![Merchandise desktop Lighthouse report](assets/testing/merch-test-desktop.png)

### Mobile Results

| Page | Performance | Accessibility | Best Practices | SEO |
|---|---:|---:|---:|---:|
| Home | 84 | 100 | 100 | 100 |
| Gallery | 81 | 100 | 100 | 100 |
| Merch | 80 | 100 | 100 | 100 |

![Homepage mobile Lighthouse report](assets/testing/homepage-test-mobile.png)

![Gallery mobile Lighthouse report](assets/testing/gallery-test-mobile.png)

![Merchandise mobile Lighthouse report](assets/testing/merch-test-mobile.png)

### Lighthouse Evaluation

The Lighthouse results were reviewed to identify potential improvements.

Performance produced the lowest scores on mobile (`80–84`) compared to desktop (`90–98`). This was primarily due to large high-resolution media payloads over throttled mobile network connections, external CDN stylesheets and fonts (Bootstrap 5.3.9, Bootstrap Icons, and Google Fonts), and GitHub Pages' default short cache headers. Accessibility, Best Practices, and SEO scored `100` across almost all audits (with Gallery desktop SEO at `92`).

Following Lighthouse feedback, all site images were converted to WebP format, `fetchpriority="high"` was added to the homepage hero image, `loading="lazy"` was applied to gallery slides 2–20, Google Fonts was loaded via `<link rel="preconnect">`, heading hierarchy was corrected, and unique meta descriptions and multi-device favicons were added across all pages.

Where performance was affected by image sizes or external resources, these findings were considered when evaluating future improvements.

## 9.4 Functional Testing

The following test matrix documents the expected and actual behaviour of the main website features.

| Feature | Test | Expected Result | Actual Result |
|---|---|---|---|
| Navigation | Click all navigation links | Correct page or section opens | **Pass** |
| Brand logo | Click brand name | Homepage opens | **Pass**  |
| Album CTA | Click Spotify link | Correct Spotify search opens | **Pass**  |
| Merchandise CTA | Click merchandise link | Merchandise page opens | **Pass** |
| Gallery | Click Previous and Next | Carousel changes slides | **Pass** |
| Gallery | Use keyboard controls | Carousel responds appropriately | **Pass** |
| Product cards | Inspect all four products | Correct images, names and prices appear | **Pass** |
| Purchase links | Click product links | Intended demonstration destination opens | **Pass** |
| Newsletter | Submit empty fields | Required-field validation appears | **Pass** |
| Newsletter | Enter malformed email | Email validation rejects input | **Pass** |
| Social links | Click social icons | Intended destination opens | **Pass** |
| Images | Load each page | No broken images | **Pass** |

## 9.5 Usability and Accessibility Testing

| Area | Test | Expected Result | Actual Result |
|---|---|---|---|
| Readability | Check text size and spacing | Content remains readable | **Pass**  |
| Colour contrast | Check text against backgrounds | Sufficient contrast | **Pass** |
| Alternative text | Inspect image descriptions | Meaningful alternatives provided | **Pass** |
| Form labels | Inspect form inputs | Labels are correctly associated | **Pass** |
| Focus states | Navigate interactive elements | Visible focus indicators | **Pass** |
| Navigation | Inspect page navigation | Links are clear and consistent | **Pass** |

## 9.6 Responsiveness Testing

The website was evaluated at different viewport widths.

| Viewport | Pages Tested | Expected Result | Actual Result |
|---|---|---|---|
| 360px | All pages | No horizontal scrolling | **Pass** |
| 375px | All pages | Buttons and text remain readable | **Pass** |
| 414px | Homepage and form | No clipping | **Pass** |
| 600px | Gallery | Images scale correctly | **Pass** |
| 768px | All pages | Balanced layout | **Pass** |
| 1024px | All pages | Consistent spacing | **Pass** |
| 1366px | All pages | Stable desktop layout | **Pass** |
| 1920px | All pages | No excessive whitespace | **Pass** |

## 9.7 Browser Compatibility

The website was checked using the following browsers:

| Browser | Expected Result | Actual Result |
|---|---|---|
| Google Chrome | Website renders correctly | **Pass** |
| Mozilla Firefox | Website renders correctly | **Pass** |
| Microsoft Edge | Website renders correctly | **Pass** |
| Safari | Website renders correctly | **Pass** |

## 9.8 Issues Identified and Resolved

An important part of testing was identifying problems and making improvements.

| Issue Identified | Action Taken | Final Outcome |
|---|---|---|
| Fixed-top navbar overlapped the top of the hero image on small mobile screens | Added responsive top padding (`padding-top: 80px` at `max-width: 576px`) to `.hero-img` in `assets/css/styles.css` | Hero image displays cleanly below the navbar across mobile viewports |
| Collapsed mobile navbar stayed open after selecting an in-page link on `index.html` | Added a lightweight JavaScript click listener using `bootstrap.Collapse.getOrCreateInstance(navbar).hide()` | Mobile navigation collapses automatically after selecting a link |
| Signup form contrast and spacing needed improvement over the background image on mobile | Styled `#signup-form` with a semi-transparent dark panel (`rgba(24, 24, 24, 0.78)`), white text/borders, and `@media (max-width: 576px)` padding adjustments | Form remains legible and properly proportioned on small screens without clipping |
| Large image file sizes slowed initial page load | Converted all site imagery to `.webp` format and added `loading="lazy"` to gallery slides 2–20 | Improved load performance, achieving 90–98 Desktop and 80–84 Mobile Lighthouse Performance scores |
| Opaque gallery carousel arrows partially obscured band photography | Made `.carousel-control-prev` and `.carousel-control-next` backgrounds transparent with subtle white borders and purple hover/focus fill | Controls stay clearly visible while keeping photographs unobstructed |

This demonstrates how testing informed the development process rather than simply confirming that the website loaded.

---

# 10. Accessibility

Accessibility was considered throughout the design and development process to help make the website usable across different devices and browsing preferences.

| Area | Implementation |
|---|---|
| Semantic HTML | Structural elements and a logical heading hierarchy |
| Alternative text | Descriptive `alt` attributes for informative images |
| Form accessibility | Descriptive labels for form inputs |
| Keyboard navigation | Interactive navigation and gallery controls; keyboard test status is recorded in Section 9.5 |
| Focus indicators | Visible focus states for interactive elements |
| Colour contrast | Contrasting text and backgrounds to support readability |
| Responsive presentation | Layout adjustments for different screen sizes |
| Screen readers | Accessible labels and ARIA attributes for relevant controls |

## 10.1 Accessibility Evaluation

All three pages (`index.html`, `gallery.html` and `merch.html`) achieved **100/100 in Lighthouse Accessibility** on both desktop and mobile audits (see Section 9.3).

Improvements made during development included:

- Maintaining a visible main heading and logical heading hierarchy on each page.
- Adding descriptive alternative text to band and merchandise images.
- Providing `aria-label` attributes for icon-only footer social links.
- Adding `role="region"` and `aria-roledescription="carousel"` to the gallery carousel.
- Adding product-specific visually hidden text to merchandise buttons.
- Providing skip-to-main-content links on `gallery.html` and `merch.html`.

---

# 11. Deployment

## 11.1 GitHub Repository

**Repository:** https://github.com/Pazzyb/NOTPINK

## 11.2 Live Website

**Live website:** https://pazzyb.github.io/NOTPINK

## 11.3 GitHub Pages Deployment

The website is deployed using GitHub Pages.

Deployment steps:

1. Sign in to GitHub.
2. Open the project repository.
3. Select Settings.
4. Open Pages.
5. Under Build and deployment, select Deploy from a branch.
6. Select the `main` branch.
7. Select the root folder (`/`) if the HTML files are stored in the repository root.
8. Select Save.
9. Wait for GitHub Pages to publish the website.
10. Open the published URL and check all three pages.

## 11.4 Running the Project Locally

The project is a static front-end website.

Clone the repository:

```bash
git clone https://github.com/Pazzyb/NOTPINK.git
```

Open the downloaded project folder.

Open `index.html` in a browser.

Alternatively, use Visual Studio Code and the Live Server extension:

1. Open the project folder in Visual Studio Code.
2. Install Live Server if necessary.
3. Right-click `index.html`.
4. Select Open with Live Server.
5. Test the homepage, gallery and merchandise pages.

## 11.5 Updating the Website

After making changes, use Git to commit and push updates:

```bash
git add .
git commit -m "Update website"
git push origin main
```

GitHub Pages will publish the updated website according to the repository's deployment configuration.

---

# 12. Evaluation and Future Development

## 12.1 Project Evaluation

The !NOTPINK project was developed to provide a visually distinctive promotional website for a fictional independent rock band.

The completed website includes three main pages, consistent branding, an interactive photo gallery, merchandise product cards and a newsletter form.

The project demonstrates the use of HTML5, CSS3 and Bootstrap to create a responsive front-end experience.

### What Went Well

- Building a cohesive dark-and-white rock brand identity accented with stage-lighting purple (`rgba(192, 132, 252, 0.85)`) and custom `BBH Bogle` typography across all three pages.
- Combining Bootstrap 5.3.9 components (fixed-top navbar, responsive merchandise grid, and 20-slide carousel) with custom CSS in `assets/css/styles.css` rather than relying solely on defaults.
- Achieving **0 HTML errors**, **0 CSS errors**, and **100/100 Lighthouse Accessibility** across every page on both desktop and mobile.
- Adding engaging multimedia, including the embedded band music video with playback controls and 20 captioned gallery photographs.

### Challenges Encountered

- **Mobile spacing under the fixed-top navbar:** On smaller viewports (`<= 576px`), the fixed navbar initially overlapped the top of the hero image, and the collapsed mobile menu remained open after selecting in-page section links.
- **Signup form layout and contrast:** Positioning `#signup-form` over the black-and-white background image while keeping inputs and labels legible on narrow mobile screens.
- **Media weight and mobile Lighthouse performance:** Serving 25 high-resolution images and an embedded video without slowing down mobile load times.
- **Gallery carousel controls:** Ensuring Previous/Next controls remained visible without obstructing band photography, and passing W3C ARIA validation on the carousel container.

### How Challenges Were Addressed

- Added targeted `@media (max-width: 576px)` rules for `.hero-img` (`padding-top: 80px`) and `#signup` padding, plus a lightweight JavaScript click listener on `index.html` to auto-collapse `#navbarNav` when a link is selected.
- Styled `#signup-form` with a semi-transparent dark panel (`rgba(24, 24, 24, 0.78)`), crisp white text and borders, and responsive `clamp()` padding so it stays readable at all screen widths.
- Converted all site images to `.webp`, added `fetchpriority="high"` to the hero image, and added `loading="lazy"` to gallery slides 2–20.
- Made the carousel buttons transparent with subtle white borders and a purple hover/focus fill, and added `role="region"` and `aria-roledescription="carousel"` to resolve the W3C Nu HTML validation flag.

### What I Learned

- How to structure semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`) and logical heading hierarchies to achieve 100/100 Lighthouse Accessibility.
- How to layer custom CSS and responsive breakpoints over Bootstrap 5 without causing layout conflicts or horizontal overflow.
- The impact of image optimisation (WebP), lazy loading, and font preconnect hints on real-world Lighthouse Performance scores.
- How iterative testing (W3C validators, Lighthouse, DevTools responsive views) and regular Git commits help identify and resolve usability issues early.

## 12.2 Future Development Priorities

| Improvement | Priority | Expected Benefit |
|---|---|---|
| Connect newsletter to mailing-list service | High | Enables genuine subscriptions |
| Add individual merchandise checkout links | High | Improves purchasing experience |
| Optimise images | High | Potentially improves loading performance |
| Add band biography and member profiles | Medium | Provides more information about the band |
| Add tour dates | Medium | Keeps visitors informed about events |
| Introduce gallery filtering | Medium | Makes large galleries easier to explore |
| Add product variations | Medium | Provides more detailed merchandise information |
| Improve social sharing metadata | Low | Improves external link presentation |

## 12.3 Overall Reflection

Overall, !NOTPINK meets its original project goals and user stories: visitors can immediately recognise the band's identity, watch the promotional video, discover *Echoes in the Static*, browse 20 captioned photographs, view merchandise pricing, and test the newsletter signup across desktop, tablet, and mobile devices.

The most valuable lesson from this project was treating testing and accessibility as an iterative part of development rather than a final checklist. If developed further beyond the educational brief, the top priorities would be connecting the newsletter form to a live mailing-list service, replacing demonstration merchandise links with individual product checkout pages, and adding responsive `srcset` image variants to raise mobile Lighthouse Performance above 90.

---

# 13. Credits and Attribution

This project uses third-party frameworks, libraries, fonts and visual assets.

All external resources should be acknowledged appropriately, including their original sources and relevant licences or permissions.

## 13.1 Frameworks and Libraries

- [Bootstrap 5.3.9](https://getbootstrap.com/) – responsive layout, navigation, cards and carousel components.
- [Bootstrap Icons](https://icons.getbootstrap.com/) – interface and social media icons.
- [Google Fonts](https://fonts.google.com/) – BBH Bogle typeface.
- [W3schools](https://w3schools.com) - Reference.

## 13.2 Images and Media

The website contains band photographs, promotional artwork, merchandise images and video media.

The following table documents their original sources.

| Asset / File | Original Source | Author / Licence |
|---|---|---|
| `notpink-01.webp` to `notpink-23.webp` | AI-generated using Gemini Image | Created by the project author using Gemini Image (educational use) |
| `notpink-photo.webp` | AI-generated using Gemini Image | Created by the project author using Gemini Image (educational use) |
| `notpink-rooftop.webp` | AI-generated using Gemini Image | Created by the project author using Gemini Image (educational use) |
| `notpink-bw-photo.webp` | AI-generated using Gemini Image | Created by the project author using Gemini Image (educational use) |
| `notpink-video.mp4` | AI-generated using Google Gemini | Created by the project author using Google Gemini (educational use) |
| Merchandise images (`notpink-01.webp`, `notpink-03.webp`, `notpink-10.webp`, `notpink-22.webp`) | AI-generated using Gemini Image | Created by the project author using Gemini Image (educational use) |

All band photographs, album artwork, merchandise visuals, and promotional video assets are AI-generated specifically for the fictional !NOTPINK student project and do not depict real individuals or stock-photo agency content.

## 13.3 Code Attribution

External code, examples and documentation used during development are acknowledged below.

### Navigation

Source: [Bootstrap Navigation Documentation](https://getbootstrap.com/docs/5.3/components/navs-tabs/)

Usage: Bootstrap's responsive `navbar`, `navbar-expand-lg`, `collapse`, and `nav-underline` classes were adapted to build the shared fixed-top navigation bar across all three pages, paired with a small custom JavaScript click listener on `index.html` to collapse the mobile menu when a link is selected.

### Open Graph Metadata

Source: [The Open Graph Protocol](https://ogp.me/) / [DreamPages](https://github.com/Kanareknie/DreamPages)
      

Usage: Open Graph metadata was added to the homepage to improve social media link previews.

### Carousel

Source: [Bootstrap Carousel Documentation](https://getbootstrap.com/docs/5.3/components/carousel/)

Usage: Bootstrap carousel functionality was used to implement the gallery's previous and next controls.

### Cards

Source: [Bootstrap Cards Documentation](https://getbootstrap.com/docs/5.3/components/card/)

Usage: Bootstrap card layouts were used to display merchandise products.

### Signup form

Source: [Code institute - Love Running project](https://github.com/Code-Institute-Solutions/love-running-v3/blob/main/8.1-testing-and-validation/signup.html)

Usage: For adding background image overlayed with signup form.

### Footer

Source: [Bootstrap Documentation](https://getbootstrap.com/)

Usage: Bootstrap flexbox and spacing utilities (`d-flex`, `justify-content-center`, `gap-5`, `py-4`) were combined with Bootstrap Icons to lay out the centred social-media icon row and copyright notice inside the semantic `<footer>` element.

All external code and resources have been acknowledged where applicable.

### Readme 
Source [DreamPages](https://github.com/Kanareknie/DreamPages)

Usage: Use as a source of how to structure a comprehensive readme.

# 14. License

© 2026 !NOTPINK. All rights reserved.

This website is a student project created for educational purposes only.

---
