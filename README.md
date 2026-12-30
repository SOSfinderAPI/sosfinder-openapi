# SOSfinder OpenAPI spec

The [SOSfinder API](https://www.sosfinder.com) described in [openapi.yaml](openapi.yaml) (OpenAPI 3.1): US business registry search in all 50 states and DC, UCC liens, sanctions screening and KYB reports.

```
https://raw.githubusercontent.com/SOSfinderAPI/sosfinder-openapi/main/openapi.yaml
```

## Use it

**Try the API in Postman, Insomnia or Bruno.** Import the address above, then set your key as the `x-api-key` header.

**Generate a client** in Go, Java, C#, PHP, Ruby or another language:

```bash
npx @openapitools/openapi-generator-cli generate \
  -i https://raw.githubusercontent.com/SOSfinderAPI/sosfinder-openapi/main/openapi.yaml \
  -g go -o ./sosfinder-go
```

**Python and JavaScript** already have clients: [sosfinder-python](https://github.com/SOSfinderAPI/sosfinder-python) and [sosfinder-node](https://github.com/SOSfinderAPI/sosfinder-node).

**AI assistants** connect without the spec, through the [MCP server](https://github.com/SOSfinderAPI/sosfinder-mcp).

## Endpoints

| Endpoint | What it does | Credits |
|---|---|---|
| `GET /search` | Company record from a state's business registry | 1 |
| `GET /ucc/search` | UCC liens by debtor, secured party or file number | 1 |
| `POST /sanctions/screen` | Screen a business or person | 1 |
| `POST /kyb/verify` | Registration, liens and sanctions in one report | 5 or 8 |
| `GET /document`, `GET /ucc/document` | Download a filing | 1 |
| `GET /usage` | Your plan and credits left | Free |
| `GET /ucc/states`, `GET /sanctions/lists` | What's covered. No key needed | Free |

[Get an API key](https://www.sosfinder.com/signup) (50 free lookups a month, no card).

Does the spec disagree with the API? [Open an issue](https://github.com/SOSfinderAPI/sosfinder-openapi/issues). The [API docs](https://www.sosfinder.com/docs) have the details.

MIT licensed. SOSfinder is not affiliated with any government agency.
