# Login-Signup Form

A single-page animated Login / Register UI with a sliding toggle panel —
built using plain HTML, CSS, and vanilla JavaScript.

## What this is

A responsive card that holds two forms (Login and Register) side by side,
with a colored panel that slides across to reveal whichever form is active.

- **Login form** — Username, Password, "Forgot Password?" link, social login icons
- **Register form** — Username, Email, Password, social register icons
- **Toggle panel** — animated blue panel with "Hello, Welcome!" / "Welcome Back!"
  messages and buttons to switch between the two forms

## Tech

- HTML5
- CSS (position + transform based sliding animation, no JS animation library)
- Vanilla JavaScript (`classList.add` / `classList.remove` to toggle state)
- [Boxicons](https://boxicons.com/) for the input and social icons

## How it works

Clicking **Register** adds an `active` class to the container; clicking
**Login** removes it. All the sliding motion — the forms swapping sides and
the blue toggle panel moving across — is handled purely in CSS using the
`.container.active` selector combined with `transition`.

```javascript
registerBtn.addEventListener('click', () => {
    container.classList.add('active');
});

loginBtn.addEventListener('click', () => {
    container.classList.remove('active');
});
```

## Running locally

Open `index.html` directly in a browser, or serve the folder with any
static server, e.g.:

```bash
npx serve .
```

## Files

```
login-signup-form/
  index.html
  style.css
  script.js
  README.md
```
## Live site

<!-- Add your GitHub Pages link here after deploying -->
Live: https://manishbisht24.github.io/login-signup-form/
