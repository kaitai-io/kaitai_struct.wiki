Some fields (for example, [[repeat-expr|attribute description#repeat-expr]], [[size|attribute description#size]] or [[if|attribute description#if]]) allow to specify either constant values (for example, `123`) or an expression that could reference another attributes or instances.

A very typical example would be:

```
seq:
  - id: filename_len
    type: u4
  - id: filename
    type: str
    size: filename_len
    encoding: UTF-8
```

Here we do two things:

* First, we read 4-byte unsigned integer is read and store it in `filename_len` attribute
* Second, we read an UTF-8 encoded string exactly `filename_len` bytes long, where `filename_len` is a reference the previous attribute

Actually, these expressions form a fairly powerful expression language that would be translated into a relevant expression in target programming language.