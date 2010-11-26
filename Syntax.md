### Basic Syntax

Hiccup turns Clojure data structures like this:

```clojure
[:a {:href "http://github.com} "GitHub"]
```

Into strings of HTML like this:

```html
<a href="http://github.com">GitHub</div>
```

The Clojure data structure is a vector that takes one of the following forms:

```clojure
[tag & body]
[tag attributes & body]
```

The first item in the vector is the tag name. It is mandatory, and should be a keyword, string or symbol.

The second item may optionally be a map of attributes.

All subsequent items in the vector are treated as the element body. This can include string or more tag vectors.

