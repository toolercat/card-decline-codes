# Card decline codes (ISO 8583, Visa, Mastercard, Stripe)

A small, open dataset of card payment **decline / response codes** with what each one means,
whether it is a **soft or hard decline**, whether a **retry** makes sense, a short **message for the customer**
and the **action for the merchant**.

It is the data behind the free [decline code lookup](https://toolercat.com/decline-codes/) on ToolerCat.
For background read [Card decline codes explained](https://toolercat.com/guides/card-decline-codes-explained/).

## Files

| File | Format |
|---|---|
| [`decline-codes.json`](decline-codes.json) | JSON array of objects |
| [`decline-codes.csv`](decline-codes.csv) | CSV with a header row (UTF-8) |

48 codes: 28 ISO 8583 response codes, 11 Visa-specific, 1 Mastercard-specific and 8 Stripe `decline_code` values.

## Fields

| Field | Meaning |
|---|---|
| `code` | Code as returned by the issuer / PSP, e.g. `05`, `51`, `1A`, `N7`, `insufficient_funds` |
| `scheme` | `ISO 8583`, `Visa`, `Mastercard` or `Stripe` |
| `title` | Short name, e.g. “Insufficient funds” |
| `type` | `soft` (may succeed later or with 3-D Secure), `hard` (will not succeed on retry) or `ok` |
| `retry` | Plain-language retry advice |
| `customer_message` | A neutral message you can show to the cardholder |
| `merchant_action` | What the merchant or developer should do |

## Example

```json
{
  "code": "51",
  "scheme": "ISO 8583",
  "title": "Insufficient funds",
  "type": "soft",
  "retry": "...",
  "customer_message": "...",
  "merchant_action": "..."
}
```

```js
const codes = require('./decline-codes.json');
const byCode = Object.fromEntries(codes.map(c => [c.code, c]));
console.log(byCode['05'].title); // "Do not honor"
```

```python
import json
codes = {c["code"]: c for c in json.load(open("decline-codes.json"))}
print(codes["51"]["type"])  # soft
```

## Prefer an API?

The same codes are available as a free JSON API — no key, CORS enabled:

```bash
curl https://toolercat.com/api/v1/decline-codes/51             # one code
curl https://toolercat.com/api/v1/decline-codes/do_not_honor   # Stripe names work too
curl "https://toolercat.com/api/v1/decline-codes?type=hard"    # never retry these
```

Docs and live console: [card decline codes API](https://toolercat.com/api/decline-codes-api/?utm_source=github&utm_medium=readme&utm_campaign=card-decline-codes) · all endpoints: [toolercat/toolercat-api](https://github.com/toolercat/toolercat-api)

## Notes

- Issuers do not always use codes consistently. Treat the advice as a sensible default, not a guarantee.
- Card networks limit and may charge for retries of hard declines. Never retry `04`, `07`, `14`, `41`, `43`, `54`, `57`, `R0`, `R1` automatically.
- Do not show fraud-related reasons (for example `43` stolen card) to the customer.

## Contributing

Found a wrong description or a missing code? Open an issue or a pull request with a link to the source
(network or PSP documentation).

## License

MIT — free to use in commercial and open-source projects. A link back to
[toolercat.com](https://toolercat.com/decline-codes/) is appreciated.
