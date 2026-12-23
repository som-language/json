# json

JSON, as RFC 8259 has it: read into a `Value`, looked into without failing, and written out again.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/json", "main")] }
```

Then `use json`. The doc at the top of `json.som` has an example.
