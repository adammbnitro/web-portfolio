# Updating the portfolio

## How to add a portfolio project

1. Add an optimised 16:9 screenshot to `assets/projects/`. WebP works well for screenshots.
2. Open `js/projects.js`.
3. Copy an existing project object inside the list and separate the objects with a comma.
4. Update the name and type, and set `image` to the screenshot path. For a normal project, omit `beforeImage`.
5. Save the file and refresh the website.

To add or change a live link, set `url` to the full website address including `https://`. To turn a demo into a completed project, change `status: "Demo build"` to `status: ""`. Keep `url` empty while the live address is unknown.

### Add a before/after comparison

Set `image` to the AFTER screenshot and `beforeImage` to the BEFORE screenshot. Use the same viewport proportions and export both images at identical 16:9 dimensions. If one capture is taller, resize both proportionally to the same width and crop only the bottom of the taller capture. The AFTER image also appears on the gallery card.

```js
{
  name: "The Judo Factory",
  type: "Client website",
  image: "assets/projects/judo/judo-after-viewport.webp",
  beforeImage: "assets/projects/judo/judo-before-viewport.webp",
  url: "https://www.thejudofactory.com",
  status: ""
}
```

## Other common changes

- **Change your portrait:** replace `assets/images/adam-mohamed-benkada.webp` with a square WebP image using the same filename.
- **Update WhatsApp:** open `js/script.js` and add your international `https://wa.me/` link to `WHATSAPP_URL` near the top.
- **Edit service wording:** open `index.html`, find the Services section, and edit the relevant heading or paragraph.

## Before Going Live

- [ ] Test the enquiry form after deployment.
- [ ] Verify the WhatsApp link.
- [ ] Run Lighthouse or PageSpeed Insights.
- [ ] Test the site on mobile.
