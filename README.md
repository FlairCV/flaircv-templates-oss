<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FlairCV/flaircv/main/brand/flaircv-logo-white-text.svg">
  <img src="https://raw.githubusercontent.com/FlairCV/flaircv/main/brand/flaircv-logo.svg" alt="FlairCV" width="300">
</picture>

# FlairCV templates

CV templates and AI prompts for the self-hosted
[FlairCV](https://github.com/FlairCV/flaircv) application. The app clones this
repository at startup and loads its contents, so there is nothing to install
here.

## Layout

```
templates/
  cv/<name>/        template.html (Go html/template with CSS) and meta.json
  prompts/<step>/   prompt.txt and meta.json, one directory per pipeline step
  banned_words.txt  words the prompts tell the AI to avoid
```

`meta.json` holds the display name, a description and whether the entry is
active. The CV templates are `clean`, `modern` and `executive`.

## Using your own templates

Fork this repository and point the app at your fork with
`FLAIRCV_TEMPLATES_REPO_URL` and `FLAIRCV_TEMPLATES_REPO_BRANCH` (see
[DEPLOYMENT.md](https://github.com/FlairCV/flaircv/blob/main/DEPLOYMENT.md)).
The application must be able to clone it.

## Contributing

Report problems and suggest changes in the
[FlairCV issue tracker](https://github.com/FlairCV/flaircv/issues).

## Use of AI in development

Parts of this repository were created using AI.

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).
