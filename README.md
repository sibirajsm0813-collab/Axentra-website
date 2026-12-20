# AXENTRA TECHNOLOGIES — Interactive IT company frontend

A component-based React + Vite static website for a company offering mobile app development, web app development, AI and automation, and UI/UX design. It retains the warm white, amber and charcoal design from the previous prototype.

## Run locally on Windows

Install a recent Node.js LTS version supported by Vite 7 (Node 22.12+ is suitable).

1. Extract the ZIP archive to a normal folder.
2. Open the extracted `Axentra-Frontend` folder in Visual Studio Code.
3. Open Terminal → New Terminal in VS Code (or PowerShell in the folder that contains package.json).
4. Run:

   ```powershell
   npm ci
   npm run dev
   ```

5. Open the Local URL displayed by Vite (usually http://localhost:5173).

Do not double-click index.html when developing: it loads React modules through Vite. Do not run a separate Node server script, since Vite supplies the development server.

## Project structure

```
Axentra-Frontend/
  public/             Static public assets
  src/
    assets/           Local illustrations and portfolio mockups
    components/       Shared header, footer, hero, service cards, dialog, forms
    pages/            Home, Services, Work, About and Contact pages
    data/             Service information, portfolio concepts
    styles/           Base, section, responsive and component CSS
    utils/            Hash routes and local project brief generation
    App.jsx           Application state and routes
    main.jsx          React entry point
  tests/              Automated logic tests
  index.html          Vite HTML entry point
  package.json        Dependencies and scripts
  vite.config.js      Vite configuration
```

## Features

- Five frontend routes, including a complete home page, implemented with hash navigation suitable for static hosting.
- Persistent light/dark preference, responsive navigation, animated hero illustration, service detail dialog, portfolio category filtering and expandable FAQs.
- A project brief builder that validates fields and downloads a text file locally. **It does not submit enquiries or transmit data.**
- Placeholder company name and demo portfolio items; update the branding and replace these with verified company details before publishing.

## Customize

- Change service content: src/data/services.js.
- Change portfolio entries and illustrations: src/data/projects.js and src/assets/.
- Change colour palette: CSS custom properties in src/styles/base.css.
- Change shared branding: src/components/Header.jsx and Footer.jsx, the page title and public/axentra.png.
- Edit page layouts: src/pages/ and reusable components.
- Connect a real contact service or backend in ContactForm.jsx if you want actual enquiry delivery. Never put secret API keys in browser-side code.

## Production build and testing

```powershell
npm test
npm run build
npm run preview
```

A prebuilt production website is included in `dist/`. The build command regenerates that folder. Deploy the **contents of dist/** to your choice of static web hosting. Hash-based routes avoid server-side route rewrite requirements. The project uses local illustrations and has no external font, image or API dependency at runtime.

This is a frontend only, with no server, database or authentication.

## Validation

The production build succeeded, and nine automated checks passed (five page render checks and four logic tests). A full interactive browser test could not be completed because the browser executable was unavailable in the build environment.
