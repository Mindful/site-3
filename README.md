# Personal site

Install [Zola 0.23.6](https://github.com/getzola/zola/releases/tag/v0.23.6), then run `zola serve` and open http://127.0.0.1:1111/. Edit the CSS directly in `static/styles/styles.css`.

Run `zola check --skip-external-links` to check the content and `zola build` to render the site into `public/`. Pushes to `main` build with `env=prod` (enabling analytics) and publish the output to `gh-pages`.

## Math

For simple equations, [this site](https://viereck.ch/latex-to-svg/) does conversions.
