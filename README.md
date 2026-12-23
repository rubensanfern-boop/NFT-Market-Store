# Artzie | NFT Marketplace

A modern NFT marketplace landing page built with **HTML5 and Sass (SCSS)**. The styles were authored in Sass and **compiled into standard CSS for website deployment**, so browsers can load the site without a Sass compiler.

This front-end project showcases digital artwork, a featured NFT listing, bidding information, and marketplace statistics through a clean, art-focused interface.

## Features

- **Navigation:** Market, How it works, Gallery, and About links.
- **Account entry points:** Sign up and Sign in buttons.
- **Hero section:** Marketplace introduction with Explore and Learn more calls to action.
- **Featured artworks:** A two-image gallery.
- **NFT showcase:** Artwork image, creator profile, artwork title, current bid in ETH, and Bid now / View Artwork links.
- **Marketplace statistics:** Artwork, artist, and auction counters.
- **Visual styling:** Dark background accents, coral-colored buttons, Google Fonts, CSS Grid, and Flexbox.

> **Demo notice:** The displayed statistics and bid amount are sample interface content. Links currently use `href="#"`. This is a static front-end demonstration, not a functioning NFT trading platform. It does not include authentication, wallet connections, blockchain integration, or real bidding.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Semantic page structure |
| Sass / SCSS | Authoring and organizing styles during development |
| CSS3 | Compiled stylesheet delivered to the browser |
| CSS Grid | Main page layout |
| Flexbox | Navigation, cards, buttons, and statistics alignment |
| Google Fonts | Arimo and Belgrano typography |

## Sass to CSS Workflow

The website was **developed using Sass (SCSS)** for styling. Before publishing the site, the Sass source was **compiled to CSS** so the deployed website could use a regular browser-compatible stylesheet.

The HTML loads the compiled file:

```html
<link rel="stylesheet" href="css/style.css">
```

If you have the original SCSS source in your repository, you can regenerate the CSS with Dart Sass. For example, if the source is `scss/style.scss`:

```bash
sass scss/style.scss css/style.css
```

To recompile automatically while editing:

```bash
sass --watch scss/style.scss:css/style.css
```

> These commands use an **example SCSS source path**. Adjust it to match your actual project structure. The published website only needs the compiled CSS, not the Sass compiler.

## Project Structure

The following structure reflects the paths referenced by the HTML, with an optional SCSS source directory:

```text
artzie-nft-marketplace/
├── index.html
├── css/
│   └── style.css             # Compiled CSS used by the website
├── scss/                     # Optional: Sass source files, if included
│   └── style.scss
├── img/
│   ├── Artzie..svg
│   ├── arrow-right.svg
│   ├── image1.png
│   ├── image2.png
│   ├── hero.png
│   └── owner.png
├── README.md
└── ...                       # Optional icons and web manifest
```

The SCSS filename and folder shown above are illustrative. Update them to match your repository if you publish the source files.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rubensanfern-boop/NFT-Market-Store.git
cd YOUR-REPOSITORY
```

### 2. Run the website locally

Open `index.html` in a browser or use **Live Server** in Visual Studio Code.

No JavaScript dependencies or build step are needed to **view the compiled version** of the website, provided the CSS and image assets are present.

### 3. Edit the styles (optional)

If you want to modify the original Sass styles, install Dart Sass and compile the `.scss` source into `css/style.css` before publishing the changes.

## Deployment

This is a static website and can be hosted on a static hosting service such as GitHub Pages.

For deployment:

1. Ensure the latest Sass changes have been compiled into `css/style.css`.
2. Keep `index.html`, the compiled CSS, and the referenced images in the published files.
3. Configure your static hosting provider to serve the project.
4. Check that the stylesheet and image paths work on the live website.

**Important:** Browsers do not interpret SCSS directly. The deployed HTML references the generated CSS file.

## Future Improvements

- Improve responsive behavior across smaller screens.
- Add functional navigation destinations.
- Improve accessibility, including missing image alternative text.
- Add interactions and live marketplace data if the project is expanded beyond a static demo.

## Credits

Developed by **Ruben Fernandes**.

- Typography: [Google Fonts](https://fonts.google.com/)
- The CSS includes reference comments from [HTML5 Boilerplate](https://html5boilerplate.com/).

## License

No project-specific license has been confirmed. Add a `LICENSE` file if you decide to distribute the project under an open-source license.
