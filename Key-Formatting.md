---

It is now possible to track different fields in the key.  Formatting the key is done the same way as it would be done in [hover lines](Hover-box-text-formatting), but with the keyword `key-format`.  You can adjust the width of the key with `key-width`.  Key width accepts a floating point number.

```
[gource]
key-format=${tld}-${n1}
key-width=200
```

With these settings you would see the TLD followed by the first non-branching field.