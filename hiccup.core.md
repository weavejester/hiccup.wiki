### html <small>(macro)</small>

```clojure
(html & contents
(html options & contents)
```

The `hiccup.core/html` macro is a simple DSL for generating strings of HTML from Clojure data structures.

#### Options

An option map can be supplied as the first argument. Currently the only option is `:mode`. The mode defines how the macro renders elements.

#### Syntax

See: [[Syntax]]