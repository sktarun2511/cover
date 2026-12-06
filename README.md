# Ex 03 Book Front Cover Page Design
## Date: 06-12-2026
## Reg No: 26015012

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:

index.html
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta
      name="description"
      content="The Silent Horizon, a novel by Tarun K."
    >
    <title>The Silent Horizon — Tarun K</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <main class="page">
      <article class="book-cover" aria-labelledby="book-title">
        <div class="cover-content">
          <header class="cover-heading">
            <p class="cover-overline">A NOVEL</p>
            <h1 class="cover-title" id="book-title">THE SILENT<br>HORIZON</h1>
            <p class="cover-subtitle">Where Dreams Meet Reality</p>
          </header>

          <figure class="horizon-art">
            <svg
              class="horizon-illustration"
              viewBox="0 0 360 250"
              role="img"
              aria-labelledby="illustration-title illustration-description"
            >
              <title id="illustration-title">Sun over a quiet horizon</title>
              <desc id="illustration-description">
                A muted beige sun rests above a fine, uninterrupted horizon.
              </desc>
              <circle class="sun" cx="180" cy="111" r="63"></circle>
              <path class="horizon-line" d="M22 174.5H338"></path>
              <path class="reflection-line" d="M133 190H227"></path>
              <path class="reflection-line" d="M148 201H212"></path>
              <path class="reflection-line" d="M162 212H198"></path>
            </svg>
          </figure>

          <footer class="cover-footer">
            <p class="author-name">TARUN K</p>
          </footer>
        </div>
      </article>
    </main>
  </body>
</html>
```

style.css
```css
/* Base */
:root {
  color-scheme: light;
  font-family: Arial, Helvetica, sans-serif;
  color: #292929;
  background: #e9e6e0;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  min-width: 280px;
  min-height: 100vh;
  min-height: 100svh;
  margin: 0;
}

/* Page layout */
.page {
  display: grid;
  min-height: 100vh;
  min-height: 100svh;
  place-items: center;
  padding: 5vh 7vw;
}

/* Book cover */
.book-cover {
  position: relative;
  width: min(86vw, 460px, 60vh);
  aspect-ratio: 2 / 3;
  overflow: hidden;
  background:
    radial-gradient(ellipse at 50% 45%, rgb(255 255 255 / 38%), transparent 58%),
    linear-gradient(155deg, #f8f5ee 0%, #f2eee5 52%, #eae3d7 100%);
  box-shadow: 0 18px 48px rgb(51 45 37 / 17%), 0 3px 10px rgb(51 45 37 / 9%);
  animation: cover-appear 900ms ease-out both;
  transition: box-shadow 350ms ease, transform 350ms ease;
}

.book-cover:hover {
  transform: translateY(-4px);
  box-shadow: 0 25px 58px rgb(51 45 37 / 22%), 0 5px 14px rgb(51 45 37 / 10%);
}

.cover-content {
  display: flex;
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  padding: 14.5% 10% 10%;
  text-align: center;
}

/* Cover typography */
.cover-heading {
  z-index: 1;
}

.cover-overline,
.author-name {
  margin: 0;
  font-size: clamp(0.52rem, 1.65vw, 0.68rem);
  font-weight: 400;
  letter-spacing: 0.27em;
}

.cover-overline {
  margin-bottom: 1.55rem;
  color: #797166;
}

.cover-title {
  margin: 0;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(1.8rem, 8.3vw, 3rem);
  font-weight: 400;
  line-height: 1.02;
  letter-spacing: 0.015em;
}

.cover-subtitle {
  margin: 1.15rem 0 0;
  color: #5f5a52;
  font-size: clamp(0.66rem, 2vw, 0.82rem);
  font-weight: 400;
  letter-spacing: 0.075em;
}

/* Sun and horizon illustration */
.horizon-art {
  display: grid;
  width: 100%;
  flex: 1;
  place-items: center;
  margin: 0;
}

.horizon-illustration {
  display: block;
  width: 100%;
  max-width: 310px;
  overflow: visible;
}

.sun {
  fill: #d7c8ad;
  fill-opacity: 0.8;
}

.horizon-line {
  fill: none;
  stroke: #8d8170;
  stroke-width: 1;
}

.reflection-line {
  fill: none;
  stroke: #b6a894;
  stroke-linecap: round;
  stroke-width: 1;
  opacity: 0.72;
}

/* Author */
.cover-footer {
  width: 100%;
  margin-top: auto;
  padding-top: 1rem;
}

.author-name {
  letter-spacing: 0.32em;
}

/* Motion */
@keyframes cover-appear {
  from {
    opacity: 0;
    transform: translateY(10px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
```

## OUTPUT:

<img width="555" height="837" alt="Cover Page" src="https://github.com/user-attachments/assets/872f2a48-70f5-45f0-b59d-b7c5b50ceaf0" />



## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
