## Lazy verse Strict

Whether this languages is lazy or strict is yet to be decided, but at the moment I'm leaning towards lazy that way  function a function without arguments can be passed the same way it's invoked. At a semantic level these should mean the same thing.

```jo
number-expr := 420

number-call := [420]

number-func := |
  .return 420
```

