[[Elm optimization techniques]]

```elm
{ data | field = value }
```
is slower than

```elm
{ field = value, otherField = data.otherField }
```

Should the compiler still remember the type for `data`, we could have the compiler automatically transform the former to the latter in the compiler output.

This should lead to a faster runtime, though a bigger bundle size. However, this bundle size increase should be very small after minification and gzipping with gzipping.

This could potentially affect the number of occurrences of a field name, meaning these fields should be counted multiple times in order for them to get shorter names.