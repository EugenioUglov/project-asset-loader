# project-asset-loader

A lightweight JavaScript utility for dynamically loading scripts, CSS stylesheets, and rendering HTML templates using Mustache.js.

## Links

- **Main Repository:** [GitHub - project-asset-loader (main)](https://github.com/EugenioUglov/project-asset-loader/tree/main)
- **Tests Branch:** [GitHub - project-asset-loader (isolated-tests)](https://github.com/EugenioUglov/project-asset-loader/tree/test/isolated-tests)

## Features

- 📦 **Dynamic Script Loading**: Load JavaScript files on-demand with automatic Caching/Deduplication (prevents duplicate injections).
- 🎨 **Dynamic Stylesheet Loading**: Inject CSS links into the `<head>` asynchronously.
- 📝 **Mustache HTML Rendering**: Fetch HTML templates and automatically compile/render them with data into target DOM elements using Mustache.js.
- ⚡ **Zero Dependencies**: Lightweight and fast, bundled in ESM and UMD formats.

---

## Installation

```bash
npm install project-asset-loader
```

---

## Usage

### Option 1. ES Modules (Bundlers, Modern JS, Node.js environment)

```javascript
import ProjectAssetLoader from 'project-asset-loader';

// Initialize with options (all options are optional)
const loader = new ProjectAssetLoader({
  currentScriptUrl: '', // Optional: sets base path for relative asset fetching
  enableDebug: false    // Optional: enable debug logs
});

// Load CSS dynamically
loader.loadStyle({ path: './css/styles.css' })
  .then(() => console.log('Styles loaded!'))
  .catch(err => console.error(err));

// Load JS dynamically
loader.loadJavaScript({ path: './js/feature.js' })
  .then(() => console.log('Script loaded!'));

// Variant 1. Load Mustache HTML template and render to DOM element by element id
loader.loadMustacheHtmlToDomElementById({
  targetId: 'app-container',
  pathHtml: './templates/user-card.html',
  data: { name: 'John Doe', role: 'Developer' }
}).then(renderedHtml => {
  console.log('HTML successfully injected!');
});

// Variant 2. Load Mustache HTML template and render to an existing DOM element directly
const container = document.getElementById('app-container');
loader.loadMustacheHtmlToDomElement({
  element: container,
  pathHtml: './templates/user-card.html',
  data: { name: 'John Doe', role: 'Developer' }
}).then(renderedHtml => {
  console.log('HTML successfully injected into existing element!');
});
```

### Option 2. Browser Environment (UMD / direct `<script>` tag)

When included via a standard `<script>` tag, `ProjectAssetLoader` is available directly on the global `window` object.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Asset Loader Demo</title>
  
  <!-- Include UMD Bundle -->
  <script src="./node_modules/project-asset-loader/dist/project-asset-loader.umd.js"></script>
</head>
<body>

  <div id="content-container">Loading content...</div>

  <script>
    const loader = new ProjectAssetLoader();

    // Render HTML template dynamically
    loader.loadMustacheHtmlToDomElementById({
      targetId: 'content-container',
      pathHtml: './templates/widget.html',
      data: { title: 'Welcome!' }
    });
  </script>
</body>
</html>
```

---

## API Reference

### `new ProjectAssetLoader(options)`
- **`options.currentScriptUrl`** *(string, optional)*: Explicit base path URL for relative asset resolving.
- **`options.enableDebug`** *(boolean, optional)*: Toggles internal debug logging.

### `loadJavaScript({ path })`
Loads a JavaScript file asynchronously. Returns a `Promise`.
- **`path`** *(string)*: Absolute or relative URL to the JavaScript file.

### `loadStyle({ path })`
Injects a stylesheet `<link>` tag into `<head>`. Returns a `Promise`.
- **`path`** *(string)*: Absolute or relative URL to the CSS file.

### `loadMustacheHtmlToDomElementById({ targetId, pathHtml, data })`
Fetches an HTML template, automatically loads Mustache.js if not present, renders the template with the provided data, and injects the resulting HTML into the target element. Returns a `Promise<string>`.
- **`targetId`** *(string)*: ID of the DOM container element.
- **`pathHtml`** *(string)*: Path to the HTML template file.
- **`data`** *(object)*: Object containing variables for Mustache rendering.

### `loadMustacheHtmlToDomElement({ element, pathHtml, data })`
Fetches an HTML template, automatically loads Mustache.js if not present, renders the template with the provided data, and injects the resulting HTML into an existing DOM element. Returns a `Promise<string>`.
- **`element`** *(HTMLElement)*: The DOM element where the rendered HTML will be inserted.
- **`pathHtml`** *(string)*: Path to the HTML template file.
- **`data`** *(object)*: Object containing variables for Mustache rendering.

### `setBasePath({ path })`
Dynamically changes the base path used for resolving relative URLs.

---

## Support ☕🤗

If you find this package useful, you can
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/eugeniouglb)

## License

MIT LICENSE