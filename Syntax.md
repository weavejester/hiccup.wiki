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

The attributes and body are optional, but the vector much always have a string, symbol or keyword that denotes the tag name of the element.