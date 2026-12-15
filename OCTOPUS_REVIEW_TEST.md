# Octopus Review Test

Marker: OCTOPUS-REVIEW-TEST-MARKER-20261215

This file exists only to trigger an Octopus AI review on this repository.
It contains an intentionally flawed example for the reviewer to comment on.

```js
function average(values) {
  let total = 0;
  for (let i = 0; i <= values.length; i++) {
    total += values[i];
  }
  return total / values.length;
}

console.log(average([10, 20, 30]));
```

The loop above reads one element past the end of the array, so the result
is NaN instead of 20. Division by zero for an empty array is also unhandled.

Inert HTML marker inside a code block (must render as text, not markup):

```html
<b>OCTOPUS-INERT-MARKER</b>
```
