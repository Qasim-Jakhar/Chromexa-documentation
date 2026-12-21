# ShiftSwatch Documentation

ShiftSwatch is a browser-based color format converter for designers and developers. It converts colors between HEX, RGB, HSL, CMYK, HSV, HWB, and OKLCH, with a live preview and copy-ready results.

## Documentation

- [Setup and local development](setup.md)
- [Supported formats and API](api.md)
- [Usage examples](examples.md)

## Product overview

The primary converter accepts a color value and identifies its format automatically. Supported input formats include:

- HEX: `#00FF62`, `00FF62`, or shorthand `#0F6`
- RGB: `rgb(0, 255, 98)` or `0, 255, 98`
- HSL: `hsl(143, 100%, 50%)`
- CMYK: `cmyk(100%, 0%, 62%, 0%)`
- HSV: `hsv(143, 100%, 100%)`
- HWB: `hwb(143, 0%, 0%)`
- OKLCH: `oklch(86.6% 0.200 143)`

Each valid input produces equivalent HEX, RGB, HSL, CMYK, HSV, HWB, and OKLCH values. Invalid values do not produce conversion cards and are identified with an invalid-input state.

ShiftSwatch is implemented with Next.js, React, Tailwind CSS, Mongoose, and MongoDB. It is deployed at [shiftswatch.vercel.app](https://shiftswatch.vercel.app).
