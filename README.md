# IMAI Website

**IMAI — Institute of Management and Artificial Intelligence**

The IMAI website is a responsive, static, multi-page institutional website introducing the proposed institute, its academic direction, research interests and potential collaboration opportunities.

> **Institutional status:** IMAI is presented on this website as a proposed institutional brand. The website does not claim that programmes are currently accredited, that IMAI has degree-awarding authority, or that partnership agreements have been formally established. Confirm all such matters before making public claims.

## Website pages

| Page | File | Purpose and content |
|---|---|---|
| Home | `index.html` | Main introduction, hero section, academic-area highlights, overview of IMAI, research and partnership sections, news/event cards and contact call-to-action. |
| Study | `pages/study.html` | Proposed academic direction and six areas of focus: Artificial Intelligence, Data Science, Robotics and Autonomous Systems, Software Engineering, Cybersecurity, and Intelligent Systems. Includes the proposed learning approach. |
| About IMAI | `pages/about.html` | Institutional purpose, proposed vision and mission, values, strategic direction and institutional-transparency statement. |
| Research | `pages/research.html` | Potential research themes, research approach, research integrity and responsible-innovation principles, and research enquiries. |
| Partnerships | `pages/partnerships.html` | Potential university, research-organisation and industry engagement; collaboration themes and a proposed discussion process. |
| Contact | `pages/contact.html` | Academic, research, partnership and general enquiry information. Email links currently use a placeholder address (see setup notes). |

## Brand identity and colour palette

The website's shared CSS colour tokens are defined in `assets/css/base/variables.css`.

| Token | Hex code | Intended use |
|---|---|---|
| Primary navy | `#101B3B` | Main brand colour, headings and primary interface elements. |
| Secondary navy | `#192B50` | Supporting dark-blue surfaces and accents. |
| Accent | `#D51E46` | Current CSS accent token. |
| Cyan | `#27C5D8` | Highlight colour, section labels and selected emphasis. |
| White | `#FFFFFF` | Text and clean backgrounds. |
| Light background | `#F4F7FB` | Light section backgrounds. |
| Dark text | `#18213A` | Main dark text colour. |
| Body text | `#66718A` | Paragraph and secondary text. |
| Border | `#E3E8F0` | Dividers, borders and subtle outlines. |

**Brand consistency note:** The supplied IMAI shield logo uses a gold detail, while the current shared website CSS defines the accent as red (`#D51E46`). The README records the current code accurately; it does not silently change the live palette. If gold is to become the official website accent, update the CSS token and review component/page-specific colours as a separate design change.

### Typography

- **Headings:** Manrope (Google Fonts), weights 400–800.
- **Body text:** DM Sans (Google Fonts), weights 400–700.
- Font declarations and shared typography rules are maintained in `assets/css/base/typography.css` and the page stylesheets.

## Technology

- HTML5 for page structure and content.
- CSS3 for layout, responsive behaviour, typography, components and page-specific styling.
- Vanilla JavaScript for the responsive navigation menu and automatic current-year display.
- Google Fonts for Manrope and DM Sans.
- Unsplash-hosted imagery is used on the Study page.
- GitHub Pages can host the static website; no server-side application is required for the current implementation.

## Project structure

```text
IMAI-WEB/
├── index.html
├── README.md
├── .gitignore
├── pages/
│   ├── about.html
│   ├── contact.html
│   ├── partnerships.html
│   ├── research.html
│   └── study.html
└── assets/
    ├── css/
    │   ├── base/
    │   │   ├── reset.css
    │   │   ├── typography.css
    │   │   └── variables.css
    │   ├── components/
    │   │   ├── buttons.css
    │   │   ├── footer.css
    │   │   ├── header.css
    │   │   ├── navigation.css
    │   │   └── topbar.css
    │   └── pages/
    │       ├── about.css
    │       ├── contact.css
    │       ├── home.css
    │       ├── inner-pages.css
    │       ├── partnerships.css
    │       ├── research.css
    │       └── study.css
    └── js/
        └── main.js
```

## Front-end architecture

### Shared styles

Each page imports the shared base and component styles:

1. `base/variables.css` — CSS custom properties, colour tokens, fonts and shared sizing values.
2. `base/reset.css` — baseline/reset rules.
3. `base/typography.css` — shared heading, paragraph and section-label styles.
4. `components/` — reusable top bar, header, navigation, buttons and footer.
5. `pages/` — page-specific layouts and visual treatments.

The homepage uses `assets/css/pages/home.css`. Inner pages use `inner-pages.css` plus their own page stylesheet.

### JavaScript

`assets/js/main.js` currently provides:

- Mobile navigation toggle.
- Updates to the navigation button's `aria-expanded` state.
- Closing the mobile menu after a navigation link is selected.
- Closing the menu when the user clicks outside it.
- Automatic insertion of the current year into elements with the `.current-year` class.

The current website does not include a database, user accounts, a CMS, server-side processing or a working form-submission backend. Contact actions are email links.

## Local development

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code or another editor.
3. Run `index.html` using a local development server (for example, the VS Code Live Server extension).
4. Test the homepage and each page under `pages/`.
5. Check desktop, tablet and mobile layouts after changing shared CSS.

## Deployment with GitHub Pages

1. Open the repository settings on GitHub.
2. Go to **Pages**.
3. Select **Deploy from a branch**.
4. Select the `main` branch and the repository root (`/`) as the publishing folder.
5. Save and wait for the GitHub Pages deployment to complete.
6. Open the published URL and test internal navigation, assets and responsive layouts.

## Before public launch

- Replace every occurrence of `hello@imai.example` with a verified institutional email address.
- Confirm that all programme descriptions, admission information, institutional status and partnership statements are accurate and approved.
- Do not describe proposed programmes as accredited or recognised unless the relevant approval is confirmed and documented.
- Review the logo and website colour palette together. Decide whether the red CSS accent (`#D51E46`) should remain or be replaced by the logo's gold accent.
- Check all navigation links, page titles, metadata, images and mobile layouts.
- Confirm image usage and external asset availability.
- Add a real privacy notice and any required legal information before collecting personal information.
- If a contact form, application portal, CMS or other dynamic service is added later, document its backend, data handling and security separately.

## Repository

GitHub: [MadushanIlangakoon/IMAI-WEB](https://github.com/MadushanIlangakoon/IMAI-WEB)
