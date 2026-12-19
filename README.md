# markdown

CommonMark-inspired Markdown to HTML renderer with tables and code highlighting.

Part of the official [fero-crates](https://github.com/fero-crates) ecosystem for the [Fero](https://github.com/fero-lang/fero) programming language.

## Usage

Add `markdown` to your `fero.toml`:

```toml
[dependencies]
markdown = "0.2"
```

```fero
use markdown::Opts;

let html = Opts::new().to_html("# Hello\n\n```toml\nname = \"demo\"\n```\n");

let custom = Opts::new()
    .heading_shift(1)
    .link(|path| Some(format!("/docs/{}.html", path)))
    .to_html("See [`Widget`].");
```

## Documentation

API documentation is hosted on the [Fero Registry](https://fero-lang.github.io/registry/crates/markdown.html).

## License

MIT
