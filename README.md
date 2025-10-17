# Captcha Solver - Single File Web App

Summary
- A self-contained HTML web application (index.html) that loads and displays a CAPTCHA image from a URL (via the ?url= parameter) or uses a built-in sample image by default.
- Provides manual solving UI and a lightweight Auto-Solve feature (beta) based on a simple OCR approach designed for the included sample CAPTCHA.
- All HTML, CSS, and JavaScript are bundled in a single file with no external dependencies.

Key Features
- URL-driven CAPTCHA loading: Accepts ?url=https://.../image.png to fetch and display a CAPTCHA.
- Built-in sample CAPTCHA: If no URL is provided, the app renders a deterministic sample CAPTCHA and uses it as the default source.
- Manual solve: Users can type the CAPTCHA solution and submit.
- Auto-Solve (Beta): A lightweight OCR that segments the digits and recognizes them against small digit templates. Works robustly for the built-in sample CAPTCHA.
- Clean, responsive UI with a modern look and accessible status updates.

Setup Instructions
- Open index.html in any modern browser.
- Optional: Pass a CAPTCHA image via URL:
  - Example: index.html?url=https://example.com/captcha.png
- If no URL is provided, the app uses an embedded sample CAPTCHA by default.

Usage Instructions
- Load a CAPTCHA: Enter an image URL in the top input and click Load, or rely on the default sample.
- Manual Solve: Type the observed CAPTCHA text into the manual input field and click Submit.
- Auto-Solve (Beta): Click the Auto-Solve button to attempt automatic recognition. If successful, the solved text will populate the manual input and display a result.

Technical Details
- HTML/CSS/JS are encapsulated in a single HTML file (index.html).
- HTML Structure:
  - Header with title and subtitle.
  - Two-column layout:
    - Left: CAPTCHA image display, URL input, and status.
    - Right: Manual solve input and action buttons (Submit, Auto-Solve).
  - Hidden offscreen canvases used for OCR processing.
- JavaScript Functionality:
  - Parses URL parameters to load external CAPTCHA images when provided.
  - Generates a deterministic sample CAPTCHA image as a data URL when no external URL is supplied.
  - Lightweight OCR workflow:
    - Converts image to binary, segments digits using vertical projection.
    - Resizes segments to a fixed template size (DIGIT_W x DIGIT_H).
    - Recognizes digits by template matching against pre-rendered digit templates (0-9) drawn with the same font.
  - Cross-origin handling: Attempts to load external images with CORS enabled (anonymous). If tainted, Auto-Solve gracefully disables.
- Structure:
  - All HTML, CSS, and JS are in one file.
  - Uses modern JS (async/await, modules avoided to keep it single-file).
  - Accessibility-friendly status updates and button labels.

Deployment Info
- GitHub Pages: Drop index.html in a GitHub Pages site (e.g., your-user.github.io/your-repo/) and configure as needed. The app is fully client-side and requires no server-side processing.

License
- MIT License

Generated date
- 2025-10-17

Notes
- The Auto-Solve feature is designed to work best with the included deterministic sample CAPTCHA. External CAPTCHA images might require more advanced OCR for reliable automatic solving.