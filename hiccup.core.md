## html

### Usage

```clojure
(html & contents)
(html options & contents)
```

### Description

A macro for generating strings of HTML from Clojure data structures. See: [[Syntax]]

### Options

An option map can be supplied as the first argument. Currently the only option is `:mode`. The mode defines how the macro renders elements, and three modes supported: :xml, :sgml and :html.

The :xml mode is for the XHTML family, :sgml is used for HTML 4 and older, and :html is for HTML 5. At the moment there's no practical difference between the :sgml and :html modes, but that may change in future.

The mode determines how elements without a closing tag are rendered, and how boolean attributes are displayed.

```clojure
(html {:mode :xml} [:input {:type "check", :checked true}])
=> "<input type='check' checked='checked' />"

(html {:mode :html} [:input {:type "check", :checked :true}])
=> "<input type='check' checked>"
```

## escape-html

### Usage

```clojure
(escape-html text)
(h text)
```

### Description

Escapes special characters in a string of text so they are rendered correctly in HTML. For example:

```clojure
(escape-html "<foo>")
=> "&lt;foo&gt;"
```

The var `h` is an alias to the `escape-html` function.

As general practice, all user data should be made safe with `escape-html`, otherwise it is possible XSS attacks could occur.

## defhtml

### Usage

```clojure
(defhtml name & fdecl)
```

### Description

Defines a function which has its output wrapped in the `html` macro. So this:

```clojure
(defhtml message [text]
  [:div.message text])
```

Is the same as:

```clojure
(defn message [text]
  (html [:div.message text]))
```

## defelem

### Usage

```clojure
(defelem name & fdecl)
```

### Description

Defines a function that accepts an optional attribute map. The function must return an element vector.

### Examples

```clojure
(defelem image [src]
  [:image {:src src}])

(image "foo.png")
=> [:image {:src "foo.png"}]

(image {:class "foo"} "foo.png")
=> [:image {:class "foo", :src "foo.png"}]
```