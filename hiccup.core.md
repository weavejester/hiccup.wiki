### html <small>(macro)</small>

```clojure
(html & contents)
(html options & contents)
```

The `hiccup.core/html` macro is a simple DSL for generating strings of HTML from Clojure data structures.

#### Options

An option map can be supplied as the first argument. Currently the only option is `:mode`. The mode defines how the macro renders elements.

#### Syntax

See: [[Syntax]]

### escape-html <small>(function)</small>

```clojure
(escape-html text)
(h text)
```

Escapes special characters in a string of text so they are rendered correctly in HTML. For example:

```clojure
user=> (escape-html "<foo>")
"&lt;foo&gt;"
```

The var `h` is an alias to the `escape-html` function.

As general practise, all user data should be made safe with `escape-html`, otherwise it is possible XSS attacks could occur.