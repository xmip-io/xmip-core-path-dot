# xmip-core-path-dot

Dot path technology: the Xmip content selector — names, ordinals, keys and the
streaming wildcard — read and written over a JSON (JavaScript Object Notation)
Stream, for promote, demote, route and process. A technology of
[xmip-core-path](https://github.com/xmip-io/xmip-core-path).

A selector is `order.customer.name`, `orders[0].id`, `orders[n].id` or
`headers['desiredProperty']`: a name, an ordinal `[0]`, a key `['x']` and the
streaming wildcard `[n]`, the first occurrence when reading and every one
when writing. The brackets are Xmip's notation, not JSONPath's; the
language is the Content Selector,
[content-selector.md](../../promote/doc/content-selector.md).

`DotLanguage` is the `PathLanguage` for the language `dot`: a selector
compiles once, and the JSON a Message carries is parsed once for every JSON
path reading it. A selector declares how far it reaches (`Selector::reach`);
this crate reads a document parsed whole.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
