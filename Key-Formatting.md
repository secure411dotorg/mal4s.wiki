---

It is now possible to track different fields in the key.  Formatting the key is done the same way as it would be done in [hover lines](Hover-box-text-formatting), but with the keyword `key-format`.  You can adjust the width of the key with `key-width`.  Key width should be an integer representing the desired width in pixels for the left hand legend display.

```
[text]
key-format=${tld}-${n1}
key-width=200
```

With these settings you would see the TLD followed by a dash and the first non-branching field.