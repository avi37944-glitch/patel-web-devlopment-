# Patel Web Development — Static Website

A multi-page, responsive starter website built with plain HTML, CSS and JavaScript. No package manager, framework, compilation or build step is required.

## Files

- `index.html` — Home
- `about.html` — Overview, mission and values
- `services.html` — Service cards
- `service-detail.html` — Reusable service detail page (reads the `service` query parameter)
- `portfolio.html` — Illustrative sample concepts
- `contact.html` — Contact links and validated demo inquiry form
- `faq.html` — Accessible FAQ accordion
- `css/styles.css` — Shared design system and responsive styles
- `js/main.js` — Navigation, active link, accordion, form validation and copy helper

## Run in VS Code

1. Extract the project folder if you downloaded it as a ZIP.
2. Open the `patel-web-development` folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.
5. Use the shared navigation to open the other pages.

You can also open `index.html` directly in a browser. Live Server is recommended for a consistent local development workflow.

## Before publishing — update contact details

The phone and email supplied in the brief were example placeholders. This starter uses the example values `+91 97148 19110` and `patelavi057@gmail.com` so that the `tel:` and `mailto:` links are demonstrable. Confirm and replace them everywhere if they are not your real contact details:

- Search all HTML files for `+919714819110` and `+91 97148 19110`.
- Search all HTML files for `patelavi057@gmail.com`.
- Update visible text and `tel:` / `mailto:` href values together.

## Make the inquiry form send real messages

The current form intentionally runs in **demo mode**: it validates required fields and email format in the browser, then displays a clear notice. It does not send, store or forward form submissions. A static site cannot securely deliver email on its own.

### Option A — Formspree

1. Create a Formspree form and obtain its endpoint.
2. In `contact.html`, add `action="https://formspree.io/f/YOUR_FORM_ID" method="POST"` to the form.
3. Remove or adapt the demo submit handler in `js/main.js` so a valid form is submitted to that endpoint (do not keep the current `preventDefault()` demo-only success path).
4. Configure the destination email and verify it in Formspree. Test with a real submission.

Example form opening tag (replace the ID):

```html
<form id="inquiry-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option B — EmailJS

1. Create an EmailJS account, email service and template.
2. Add the official EmailJS browser SDK and initialize it using your public key.
3. In the valid-submit branch in `js/main.js`, call `emailjs.sendForm(...)` with your service ID and template ID.
4. Configure the template to deliver to your verified Gmail address. Never put a private email-service secret key in front-end code.

The code deliberately leaves the integration as a setup task rather than pretending that a demo form sends mail.

## Known limitations

- The portfolio tiles are illustrative concept samples, not verified client case studies. Replace them with real work and accurate project descriptions before making client-work claims.
- No backend, CMS, database, analytics, payment flow or authentication is included.
- The inquiry form does not transmit data until you configure Formspree, EmailJS or another trusted form backend.
- Google Fonts are loaded from Google Fonts; system font fallbacks are provided if the network is unavailable.
- The service detail page is a reusable template. Query strings such as `service=frontend` are prepared for navigation, but this static starter keeps a general detail layout unless you add service-specific rendering.
- Replace sample contact details and review all copy, links and legal/privacy requirements before production use.

## Accessibility and responsive behaviour

The pages use semantic landmarks, a skip link, labelled form fields, visible focus styles, accessible mobile navigation, FAQ buttons with `aria-expanded`, descriptive labels and reduced-motion support. CSS breakpoints target narrow phones, tablets and desktop layouts. Always test with your actual content and devices before launch.
