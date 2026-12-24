# IQ Son API: Postman collection

A ready [Postman](https://www.postman.com/) collection for the [IQ Son API](https://iqson.ai/developer): list models, chat (plain, streaming, JSON output, function calling) and wallet balance.

## Use it

1. Download [`IQ-Son-API.postman_collection.json`](IQ-Son-API.postman_collection.json)
2. In Postman choose **Import** and pick the file
3. Create an API key at <https://iqson.ai/developer>
4. Open the collection's **Variables** tab and paste the key into `api_key`
5. Run **List models** first. It saves the first model id into the `model` variable used by the other requests.

The same file also opens in Bruno, Insomnia and other tools that read Postman collections.

## Variables

| Name | Default | Meaning |
| --- | --- | --- |
| `base_url` | `https://iqson.ai/api/v1` | API address |
| `api_key` | empty | Your IQ Son API key |
| `model` | `iq-son-nova` | Model id used by the chat requests |

## Run from the command line

```sh
npx newman run IQ-Son-API.postman_collection.json --env-var api_key=YOUR_KEY
```

## Notes

- Each request is paid from your IQ Son wallet.
- Errors come back as `{ "error": { "message", "type", "code" } }`: 401 invalid key, 402 not enough balance, 404 unknown model, 429 too many requests.

## Related

- Python: [`pip install iqson`](https://pypi.org/project/iqson/)
- MCP server: [`iqson-mcp`](https://www.npmjs.com/package/iqson-mcp)
- API docs: <https://iqson.ai/developer>

MIT License.
