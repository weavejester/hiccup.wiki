### html macro

```clojure
(html & contents
(html options & contents)
```

The `hiccup.core/html` macro compiles Clojure data structures into a string of HTML.

```clojure
user=> (use 'hiccup.core)
nil
user=> (html [:p "Hello World"])
"<p>Hello World</p>"
```