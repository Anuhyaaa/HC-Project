### client/index.html — what this file does

Think of this as the HTML “shell” for the whole app. React will draw everything inside the empty `<div id="root"></div>`.

- The `<script type="module" src="/src/main.jsx"></script>` line tells the browser to run `src/main.jsx` (that file starts React and draws into `#root`).
- Google Fonts preconnect + the Inter font are loaded for typography.
- The various `link rel="icon"` tags set the site icon.
- The `<meta name="viewport">` and `<meta name="theme-color">` control mobile scaling and browser UI color.
- The `<body class="font-sans bg-bg-main">` class names come from Tailwind CSS and the custom theme in `client/tailwind.config.js`.

Origin and usage
- `#root` is used by `client/src/main.jsx` to mount the React app.
- Tailwind class names (like `bg-bg-main`) are defined via Tailwind and extended in `client/tailwind.config.js`.

If you only know HTML/CSS
- You can treat this like a normal HTML page with one special empty container (`#root`) where the app appears.

Line-by-line
- Line 1: `<!doctype html>` declares the HTML5 document type.
- Line 2: `<html lang="en">` starts the page and declares English language.
- Line 3: `<head>` begins the metadata section.
- Line 4: `<meta charset="UTF-8" />` sets character encoding to UTF-8.
- Lines 5–9: Multiple favicon links so different devices/browsers pick the right icon. All point to SVG icons.
- Line 10: Viewport meta for proper mobile scaling.
- Line 11: Sets the browser UI theme color (address bar, etc.) to green.
- Line 12: Description meta used by search engines/social previews.
- Lines 13–15: Preconnect and load the Inter font from Google Fonts (faster font loading).
- Line 16: `<title>` sets the browser tab title.
- Line 17: Close `</head>`.
- Line 18: `<body class="font-sans bg-bg-main">` applies Tailwind classes: use the sans font stack and custom background color.
- Line 19: `<div id="root"></div>` empty mount point where React renders the app.
- Line 20: `<script type="module" src="/src/main.jsx"></script>` loads the JavaScript module that starts React.
- Lines 21–22: Close body and html tags.

