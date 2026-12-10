# CHEVO Portfolio

A responsive developer portfolio for CHEVO, featuring FiveM resources, Unreal Engine tooling, and web projects.

## Run locally

Use Python 3 to serve the project directory:

```sh
python3 -m http.server 5173
```

Open http://localhost:5173. The site uses plain HTML and CSS, with no build step or external dependencies.

## Customize and deploy

Edit the project cards and GitHub destinations in `index.html`. Edit the palette and responsive layout in `style.css`. Publish both files together to a static host or to GitHub Pages from the root of your chosen branch. Project links point to their intended GitHub locations and require those repositories to be published.

## Verification

Chromium checks passed at 320, 390, 768, and 1440 px for rendering, horizontal overflow, project link markup, and keyboard navigation to the project grid. Live hosting and external link destinations were not verified.

## License

[MIT](LICENSE)
