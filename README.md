# Apogee — Model Rocketry Site

A responsive static website made with HTML, CSS and vanilla JavaScript. It has no build step and can be deployed as-is to GitHub Pages or Cloudflare Pages.

## Make it yours

- Change the name, mission details, flight log entries and project description in `index.html`.
- Replace `hello@example.com` with your email address.
- Add photos under `images/` and replace each `.photo` placeholder with an image, for example:

  ```html
  <div class="photo"><img src="images/launch-01.jpg" alt="Rocket lifting off"></div>
  ```

  Add this CSS so the photo fills its frame:

  ```css
  .photo img { width: 100%; height: 100%; object-fit: cover; }
  ```

- To add another upcoming launch, copy the complete `<article class="launch-card">…</article>` block in `index.html` and edit the details.

## Publish

Upload the folder contents to a GitHub repository and enable Pages, or create a Cloudflare Pages project and deploy this folder. No server-side code is required.
