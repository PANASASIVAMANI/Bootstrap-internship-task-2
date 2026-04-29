# Internship Task 2 - KeshavSoft Jamstack Port

This repository contains the solution for Internship Task 2. The objective was to recreate the deliverables from Task 1 (the KeshavSoft portfolio website) using a strict technology stack, focusing on modern web architecture (Jamstack) principles.

## Chosen Technology Stack

- **Templating Engine:** Handlebars (`vite-plugin-handlebars`)
- **Bundler / Task Runner:** Vite
- **Styling:** Vanilla CSS (Ported from Task 1)
- **Layout:** Bootstrap 5 (Using `container-fluid` for a modern, responsive, full-width design)

### Why these were chosen:
- **Vite** was chosen as the bundler because of its blazingly fast development server and optimized build process. It integrates seamlessly with templating engines and provides an excellent developer experience compared to older task runners like Gulp.
- **Handlebars** was chosen as the templating engine. It provides a clean, logic-less syntax that makes it very easy to break the website down into reusable components (partials like `header.hbs` and `footer.hbs`), keeping the code organized, maintaining the DRY (Don't Repeat Yourself) principle, and allowing updates to the navbar or footer to automatically reflect across all pages.

## Folder Structure

The project strictly follows the mandatory folder structure:
- `src/templates/` → Contains Handlebars template partials (`header.hbs`, `footer.hbs`).
- `src/assets/` → Contains the CSS file (`style.css`) used for styling the gradients, animations, and custom components.
- `dist/` → Contains the final compiled HTML output after building.
- `index.html`, `about.html`, `contact.html` → The main entry points where Vite compiles the Handlebars templates together.
- `netlify.toml` → Configuration file to ensure seamless, zero-config deployment to Netlify.

## How to Install and Run Locally

1. **Install Dependencies:**
   Open your terminal in the project directory and run:
   ```bash
   npm install
   ```

2. **Run the Development Server:**
   To view the project locally with hot-reloading:
   ```bash
   npm run dev
   ```
   This will start a local server (usually at `http://localhost:5173`).

3. **Build the Project:**
   To generate the final compiled static output:
   ```bash
   npm run build
   ```
   The compiled HTML and CSS files will be outputted to the `dist/` folder.

## Deployment Strategy
This repository contains a `netlify.toml` file configured for instant deployment. By connecting this repository to Netlify, it automatically runs the `npm run build` command and serves the `dist/` folder, ensuring the compiled Handlebars templates are published correctly.
