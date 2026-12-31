# Stone

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Stone template for DevDojo.

A calm, confident studio site on warm paper: serif display headlines, a numbered fullscreen menu, an ink-dark pricing tier, and a remembered light/dark mode.

Four pages: Home, About, Pricing and Contact.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: images, js, favicon.png, favicon.svg, robots.txt
src/
  pages/             one file for each page
  components/
    layouts/main.html              the page frame: head, nav, footer
    layouts/post.html              another page frame
    sections/                      the sections pages are made of
    footer.html, nav.html          parts every page shares
  data/
    site.json                      the site's name, navigation and settings
    collections/*.json             faq, features, pricing, services, stats, team and the rest
  css/site.css       the theme: colours, type and motion
  css/theme.css      the colours and fonts the theme sets
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
