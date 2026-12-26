# Portfolio design draft

Open `draft-index.html` in a browser to review the alternative design. The existing `index.html` is not replaced. This draft uses HTML, CSS, and vanilla JavaScript; no dependencies, installation, or build step are needed.

## Preview

Double-click `draft-index.html`. For an HTTP preview, if Node.js is installed, run `npx --yes serve .` from this folder and open the printed address followed by `/draft-index.html`. The copy-email button needs a secure context such as localhost or HTTPS; it provides an explanatory fallback when clipboard access fails.

## Update content

The `portfolio-content` JSON block inside `draft-index.html` contains the introduction, about text, project details, skills, experience, education, credentials, email, and social links. Four real projects and existing local certificate PDFs are configured. Optional project `demo` URLs are rendered only when provided. Do not add a URL unless that demo exists.

The page title, SEO metadata, hero headline, section headings, location, and language text are in the HTML. Styling tokens are at the start of the embedded stylesheet. Fonts use system fallbacks, with no external font requests.

## Assets

The portrait uses `washim-akram.jpg`. CV downloads use `CV.pdf`. Keep those files and the four certificate PDFs beside the HTML. Project previews are explicitly labeled architecture sketches, not product screenshots. To use real screenshots, replace the preview markup in the project renderer with images and meaningful alternative text; preserve the 16:9 preview ratio.

## Deployment and verification

This is a local draft, not a deployment. Static hosting can serve it with its adjacent assets. To adopt it as the homepage, first back up the existing homepage, then rename the reviewed draft to `index.html`. No server-side services are required.

JavaScript execution, structured content rendering, menu state changes, certificate files, and local links were checked programmatically. Browser tooling was unavailable, so rendered layouts at 320, 375, 768, 1024, and 1440 pixels, real keyboard behavior, clipboard permission behavior, visual contrast, and performance audits still need browser verification. No fictional projects or sample personal details are configured.

The refined draft also includes the existing homepage's eleven additional projects in an expandable archive, two co-authored publications, full thesis title, and the existing profile photograph in the hero. All personal content is drawn from the existing portfolio. The primary headline emphasizes Java Backend and Applied AI.

Added HackerRank SQL (Advanced), earned December 23, 2026, from the certificate PDF in the project folder. The draft now has five certificates displayed as responsive credential rows.
