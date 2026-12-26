# tree-sitter-printf

[![CI](https://github.com/grammar-grove/tree-sitter-printf/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-printf/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for printf format strings, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-printf](https://github.com/tree-sitter-grammars/tree-sitter-printf) and detached from its fork network.
Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced
commit.

## Scope

An injectable grammar for `printf` format strings: `%%`, flags, width, precision, the C, Microsoft and Go length
modifiers and a one-letter conversion, including Go's `%v`, `%q` and `%w`.

## Limitations

- POSIX positional arguments (`%1$s`), Go argument indexes (`%[1]d`) and named conversions (`%(name)s`) are errors.
- A lone `%` is an error.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[ISC](LICENSE-ISC) for the upstream grammar, with its authors' copyright retained; [MIT](LICENSE) for Grammar Grove's
changes.
