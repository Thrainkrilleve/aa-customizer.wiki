# How to keep the login card hidden until the Login button is clicked

This pattern is useful when you want a branded landing page to load first, while the actual Alliance Auth login form stays hidden until the user explicitly clicks Login.

The important rule is:

- hide the real login card by default
- show it only when a click event triggers it
- do not rely on the URL to control visibility

## Why this works

The login card is a normal element on the page, usually something like:

```html
<div class="card-login">...</div>
```

or:

```html
<div class="card">...</div>
```

If you set those to `display: none` by default, the card will not appear on page load. Then, when a user clicks your custom Login button, you open an overlay or modal and display the card only at that moment.

This is a front-end visibility fix, not a route rewrite.

---

## 1) HTML pattern

Use a landing page with a normal button trigger, then keep the real login card in the page but hidden until the trigger runs.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Brand Landing Page</title>
  <link rel="stylesheet" href="login-hidden.css" />
</head>
<body>
  <div class="landing-page">
    <div class="hero">
      <div class="brand-badge">Your Brand</div>
      <h1>Welcome</h1>
      <p>Your custom landing page text goes here.</p>

      <button class="login-trigger" type="button">
        Login
      </button>
    </div>
  </div>

  <div class="card-login">
    <form method="post" action="/account/login/">
      <h2>Sign In</h2>
      <div class="field">
        <label>Username</label>
        <input type="text" name="username" />
      </div>
      <div class="field">
        <label>Password</label>
        <input type="password" name="password" />
      </div>
      <button type="submit">Submit</button>
    </form>
  </div>

  <script>
    (function () {
      function ensureLoginModal() {
        var existing = document.querySelector('.login-overlay');
        if (existing) return existing;

        var realCard = document.querySelector('.card-login') || document.querySelector('.card');
        if (!realCard) return null;

        var overlay = document.createElement('div');
        overlay.className = 'login-overlay';

        var panelWrap = document.createElement('div');
        panelWrap.className = 'login-panel-wrap';

        var inner = document.createElement('div');
        inner.className = 'login-panel-inner';

        inner.appendChild(realCard);
        panelWrap.appendChild(inner);
        overlay.appendChild(panelWrap);
        document.body.appendChild(overlay);

        overlay.addEventListener('click', function (event) {
          if (event.target === overlay) {
            closeLogin();
          }
        });

        return overlay;
      }

      function openLogin() {
        var overlay = ensureLoginModal();
        if (!overlay) return;

        overlay.classList.add('is-open');
        document.body.style.overflow = 'hidden';
      }

      function closeLogin() {
        var overlay = document.querySelector('.login-overlay');
        if (!overlay) return;

        overlay.classList.remove('is-open');
        document.body.style.overflow = '';
      }

      document.addEventListener('DOMContentLoaded', function () {
        var buttons = document.querySelectorAll('.login-trigger');

        buttons.forEach(function (button) {
          button.addEventListener('click', function (event) {
            event.preventDefault();
            openLogin();
          });
        });

        document.addEventListener('keydown', function (event) {
          if (event.key === 'Escape') {
            closeLogin();
          }
        });
      });

      window.openLogin = openLogin;
      window.closeLogin = closeLogin;
    })();
  </script>
</body>
</html>
```

---

## 2) CSS pattern

Save this as `login-hidden.css`:

```css
:root {
  --bg-dark: #0b1020;
  --bg-panel: rgba(10, 13, 24, 0.97);
  --accent: #f59e0b;
  --text: #ffffff;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: var(--bg-dark);
  color: var(--text);
}

.landing-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(circle at top, #17233b, #090d18 60%);
  padding: 2rem;
}

.hero {
  text-align: center;
  max-width: 700px;
}

.brand-badge {
  display: inline-block;
  margin-bottom: 1rem;
  border: 1px solid rgba(245, 158, 11, 0.4);
  color: var(--accent);
  background: rgba(245, 158, 11, 0.08);
  padding: 0.5rem 1rem;
  border-radius: 999px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.75rem;
  font-weight: 700;
}

h1 {
  font-size: clamp(2.5rem, 6vw, 5rem);
  margin: 0 0 0.75rem;
}

p {
  margin: 0 0 1.5rem;
  color: rgba(255, 255, 255, 0.8);
}

.login-trigger {
  background: var(--accent);
  color: #111827;
  border: none;
  padding: 0.9rem 1.8rem;
  border-radius: 999px;
  font-weight: 700;
  cursor: pointer;
}

/* Hide the native login card until login is clicked */
.card-login,
.card {
  display: none !important;
}

.login-overlay {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(4, 6, 14, 0.82);
  backdrop-filter: blur(12px);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.25s ease;
  z-index: 10000;
}

.login-overlay.is-open {
  opacity: 1;
  pointer-events: auto;
}

.login-panel-wrap {
  width: min(100%, 420px);
  padding: 1.5rem;
}

.login-panel-inner .card-login,
.login-panel-inner .card {
  display: block !important;
  background: var(--bg-panel);
  border: 1px solid rgba(245, 158, 11, 0.2);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 30px 80px rgba(0, 0, 0, 0.72);
}

.field {
  margin-bottom: 1rem;
}

.field label {
  display: block;
  margin-bottom: 0.4rem;
  color: rgba(255, 255, 255, 0.8);
}

.field input {
  width: 100%;
  padding: 0.8rem 0.9rem;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: rgba(255, 255, 255, 0.04);
  color: white;
}

button[type="submit"] {
  width: 100%;
  padding: 0.85rem 1rem;
  border: none;
  border-radius: 10px;
  background: var(--accent);
  color: #111827;
  font-weight: 700;
  cursor: pointer;
}
```

---

## 3) What to change for your own site

Update only these items:

- brand text
- button text
- landing page copy
- colors and border styling
- form styling if you want it to match your design

Keep the key logic unchanged:

```css
.card-login,
.card {
  display: none !important;
}
```

and:

```js
button.addEventListener('click', function () {
  openLogin();
});
```

This is the actual behavior that keeps the login card hidden until the user clicks Login.

---

## 4) Important note about the URL

This method hides the card visually, but it does not change the underlying URL from `/account/login/`.

If your site is built on Alliance Auth, the route can still be `/account/login/` while the custom landing page is displayed in front of it. That is normal for a custom branded login page.

The important thing is this:

- the login card stays hidden by default
- it only appears when the user clicks the Login trigger
- the actual auth route is still the backend login route

---

## 5) Recommended template

If you want the clearest version to reuse, keep this exact structure:

- landing page content
- custom login trigger button
- hidden `.card-login` or `.card`
- modal/overlay open state
- click handler to display it

This is the simplest and most reusable pattern.

---

