# Usage examples

## HEX to RGB

Input:

```text
#1E90FF
```

Output:

```css
rgb(30, 144, 255)
```

Use in CSS:

```css
.overlay {
  background: rgb(30 144 255 / 0.5);
}
```

## RGB to HSL

Input:

```text
rgb(0, 255, 98)
```

Expected HSL output:

```css
hsl(143, 100%, 50%)
```

Use in CSS:

```css
.success-button {
  background: hsl(143 100% 50%);
}
```

## HSL to RGB

Input:

```text
hsl(239, 84%, 67%)
```

Expected RGB output:

```css
rgb(99, 102, 241)
```

## CMYK estimate

Input:

```text
cmyk(100%, 0%, 62%, 0%)
```

The resulting RGB value is approximately:

```css
rgb(0, 255, 97)
```

CMYK values are useful for print preparation, but exact printed color depends on the printer, profile, substrate, and ink system.

## OKLCH

Input:

```text
oklch(86.6% 0.200 143)
```

Use it as a modern CSS color:

```css
.brand-accent {
  color: oklch(86.6% 0.200 143);
}
```

## JavaScript HEX conversion

```javascript
function hexToRgb(hex) {
  let value = hex.replace("#", "");

  if (value.length === 3) {
    value = [...value].map((character) => character + character).join("");
  }

  const number = Number.parseInt(value.slice(0, 6), 16);

  return {
    r: (number >> 16) & 255,
    g: (number >> 8) & 255,
    b: number & 255,
  };
}

hexToRgb("#1E90FF");
// { r: 30, g: 144, b: 255 }
```
