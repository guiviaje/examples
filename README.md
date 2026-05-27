# Anboto Trading API examples

Sample clients for the [Anboto Trading API](https://anbotolabs.github.io/anboto-api-docs/#anboto-trading-api).

## Authentication (HMAC system-generated keys)

1. Create keys in the Anboto UI (Settings → API).
2. Build the string to sign (no separators):  
   `timestamp + apiKey + recvWindow + queryString + jsonBody`
   - `queryString`: sorted query parameters, e.g. `exchange=BINANCE&symbol=BTC/USDT`
   - `jsonBody`: compact JSON for POST bodies (`separators=(',', ':')` in Python)
3. **Decode the secret** before HMAC (do not use the UTF-8 string as the key):
   - Legacy keys (contain `+`, `/`, or end with `=`): standard Base64 decode
   - New keys (URL-safe, no padding): URL-safe Base64 decode
4. `X-SIGN` = standard Base64(`HMAC-SHA256(decoded_secret, string_to_sign)`)

Headers: `X-API-KEY`, `X-TIMESTAMP`, `X-RECV-WINDOW` (default `5000`), `X-SIGN`.

## Base URLs

| Environment | URL |
|-------------|-----|
| Mainnet | `https://api.trade.anboto.xyz` |
| Pro | `https://api.pro.anboto.xyz` |
| Testnet | `https://api.testnet.anboto.xyz` |

## Projects

- `anboto-python-example/client.py` — Python reference client
- `anboto-java-example/` — Java (OkHttp) reference client
