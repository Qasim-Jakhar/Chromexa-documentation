# Formats and application API

## Client-side conversion formats

The converter does not require an HTTP request for normal color conversion. Conversion happens in the browser as the input changes.

| Format | Example | Range |
| --- | --- | --- |
| HEX | `#00FF62` | 3, 4, 6, or 8 hexadecimal digits |
| RGB | `rgb(0, 255, 98)` | Red, green, blue: 0–255 |
| HSL | `hsl(143, 100%, 50%)` | Hue: 0–360; saturation/lightness: 0–100% |
| CMYK | `cmyk(100%, 0%, 62%, 0%)` | Cyan, magenta, yellow, key: 0–100% |
| HSV | `hsv(143, 100%, 100%)` | Hue: 0–360; saturation/value: 0–100% |
| HWB | `hwb(143, 0%, 0%)` | Hue: 0–360; whiteness/blackness: 0–100% |
| OKLCH | `oklch(86.6% 0.200 143)` | Lightness: 0–100%; chroma and hue vary by color |

## Conversion behavior

- Three-digit HEX values expand to six digits. For example, `#F60` becomes `#FF6600`.
- Six-digit HEX values are converted to RGB channels from 0 to 255.
- CMYK conversions are print estimates. Screen and print devices reproduce color differently.
- Values outside their format ranges are rejected.
- Copy actions use the browser Clipboard API.

## Review submission endpoint

### `POST /api/reviews`

Submits a product review and stores it through Mongoose.

Request body:

```json
{
  "rating": 5,
  "author": "Designer",
  "role": "Frontend developer",
  "comment": "Fast and easy to use.",
  "tags": ["converter", "design"]
}
```

Fields:

| Field | Type | Required |
| --- | --- | --- |
| `rating` | number | Yes |
| `author` | string | No |
| `role` | string | No |
| `comment` | string | No |
| `tags` | array | No |

Success response:

```json
{
  "message": "Review submitted successfully.",
  "status": 200
}
```

The endpoint requires `CHROMEXA_DB_MONGODB_URI` and may return an error response if MongoDB connection or request data is invalid.
