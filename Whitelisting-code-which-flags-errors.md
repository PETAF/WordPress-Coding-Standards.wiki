Sometimes, a block of code will be flagged by WPCS with an error which you wish to ignore. An example of this could be a variable which is sanitised or escaped elsewhere before being used or output.

WPCS lets you whitelist given errors for a line or block of code.

## Example

The last line in the following block of code is safe, but will normally be flagged by WPCS for not being escaped on output.

```php
function some_html() {
    return '<strong>bar</strong>';
}
echo $foo; // WPCS: XSS ok.
```

A specially formatted inline comment has been appended to the line, stating that the line is "ok" and is not vulnerable to XSS. When this comment is in place, the error to which it refers will be ignored by WPCS.

The inline comment is in the format `// WPCS: {flag} ok.` The available flags are listed below.

Multiple flags can be combined in one comment like this:

```php
function some_html() {
    return '<strong>bar</strong>';
}
echo $foo; // WPCS: XSS ok, sanitization ok.
```

## Available flags for whitelists

### Escaping / XSS

`// WPCS: XSS ok.`

### Sanitization

`// WPCS: sanitization ok.`

### Nonce verification / CSRF

`// WPCS: CSRF ok.`

### Loose comparison

`// WPCS: loose comparison ok.`

### Overriding WordPress globals

`// WPCS: override ok.`

### Use of superglobal

`// WPCS: input var ok.`

### Direct database query

`// WPCS: db call ok.`

### Database query without caching

`// WPCS: cache ok.`
