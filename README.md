# Internship Task 2 - Tech Stack Implementation

This repository contains the solution for Internship Task 2, which requires recreating the deliverables from Task 1 (the Internship Task Document) using a strict technology stack.

## Chosen Technology Stack

- **Templating Engine:** Handlebars (`vite-plugin-handlebars`)
- **Bundler / Task Runner:** Vite
- **Styling:** Vanilla CSS

### Why these were chosen:
- **Vite** was chosen as the bundler because of its blazingly fast development server and optimized build process. It integrates seamlessly with templating engines and provides an excellent developer experience compared to older task runners like Gulp.
- **Handlebars** was chosen as the templating engine. It provides a clean, logic-less syntax that makes it very easy to break the document down into reusable components (partials like `header.hbs`, `footer.hbs`, and `document_content.hbs`), keeping the code organized and maintainable.

## Folder Structure

The project follows the mandatory folder structure:
- `src/templates/` → Contains Handlebars template partials (`header.hbs`, `footer.hbs`, `document_content.hbs`).
- `src/assets/` → Contains the CSS file used for styling the document to make it match the original format.
- `dist/` → Will contain the final compiled HTML output after building.
- `index.html` → The main entry point where Vite compiles the Handlebars templates together.

## How to Install and Run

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
   The compiled HTML and CSS files will be outputted to the `dist/` folder, ready for deployment to GitHub Pages or Netlify.
