# GeoGebra for Quarto

Embed an interactive [GeoGebra](https://www.geogebra.org/) material in a Quarto Reveal.js slide using its material ID.

## Install

Run this in your presentation folder.

```sh
quarto add hayribakici/quarto-geogebra
```

## Use

Save the following as `example.qmd` and run `quarto preview example.qmd`.

```markdown
---
format: revealjs
filters:
  - geogebra
---

## Explore the curve

::: {.geogebra id=rtr26rrs width=960 height=480}
:::
```

Use the last part of the [material URL](https://www.geogebra.org/m/rtr26rrs) as the ID. The presentation loads the material from GeoGebra, so you need internet access while presenting.

| Attribute | Value | Default |
| --- | --- | --- |
| `id` | GeoGebra material ID | Required |
| `width` | Positive integer in pixels | 1200 |
| `height` | Positive integer in pixels | 400 |

This filter targets Reveal.js. For a printable version, provide a separate static image.

## License

[GNU GPL v3](LICENSE). The filter originated in [pandoc-teaching](https://github.com/hayribakici/pandoc-teaching/tree/main/slides/geogebra).
