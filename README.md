# one-more

One theme family with light and dark UI and syntax variants.

> [!NOTE]
> This package is in maintenance mode. In [Lumine](https://github.com/lumine-code/lumine), [one-theme](https://github.com/lumine-code/one-theme#theme-pack) is an example of a package with multiple theme variants. See the [theme development guide](https://github.com/lumine-code/lumine/blob/master/docs/developing-a-theme.md).

> This package requires Pulsar support for packages that register multiple selectable themes from one package. It is currently intended for testing and showcasing that Pulsar pull request, not as a regular theme package for stock Pulsar builds.

This package exposes four selectable Pulsar themes:

- `more-light-ui`
- `more-light-syntax`
- `more-dark-ui`
- `more-dark-syntax`

Theme entry files and shared Less files live in `styles/`. Variant folders only
contain the variable wrappers that let Pulsar and community packages resolve
`ui-variables` and `syntax-variables` for the active light or dark variant.

## Installation

To install `one-more` run command `ppm install asiloisad-pulsar/one-more` to install a package directly from the GitHub repository.

## Variants

Use `more-light-ui` with `more-light-syntax` for the light theme.

Use `more-dark-ui` with `more-dark-syntax` for the dark theme.

## Contributing

Got ideas to make this package better, found a bug, or want to help add new features? Just drop your thoughts on GitHub. Any feedback is welcome!
