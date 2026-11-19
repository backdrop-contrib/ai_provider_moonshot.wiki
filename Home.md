## AI Provider Moonshot

Connect Backdrop’s AI features to Moonshot AI’s Kimi models. Use them for writing, code, and work with long documents. Use it for chat or text generation. Reasoning, image analysis, and tool calling depend on the selected model.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create a Moonshot API key for your account’s region and save it as a Backdrop authentication key. Manage keys at `admin/config/system/keys`. [API credentials](https://platform.kimi.ai/console/api-keys)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Choose **Endpoint Region / Base URL** to match your account. Choose **Custom** and set **Custom Base URL** when using a compatible gateway.

## Try it

Choose a Kimi model returned by your gateway and try a short chat request. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Supported operations

| Operation | Supported | Notes |
|---|---|---|
| Chat | Yes | Streaming supported. JSON mode and JSON schema responses supported. Temperature is not sent: current Kimi models fix it server-side. |
| Completions | Yes | Sent as a single chat message; uses the chat endpoint. |
| Tool calling | Yes | Standard `tools` / `tool_choice` payload. The model's `reasoning_content` is returned so agent tool loops can send it back, as thinking models require. |
| Thinking | Yes | Models that `/models` reports with `supports_reasoning`. |
| Vision | Yes | Models that `/models` reports with `supports_image_in`. |
| Embeddings | No | |
| Image generation | No | |
| Moderation | No | |
| Speech-to-text | No | |

The model list and the vision/thinking flags come from the API's `/models`
endpoint. There is no built-in fallback list: Moonshot retires whole model
series, so a hardcoded list goes stale. Use the Model capabilities page to
adjust what each model is offered for.

## Endpoint region

Moonshot runs separate gateways for accounts registered in China and
internationally, and a key only works on its own region. The provider settings
at `admin/config/ai/settings` add:

- **Endpoint Region** — International (`https://api.moonshot.ai/v1`, the
  default), China (`https://api.moonshot.cn/v1`), or Custom.
- **Custom Base URL** — used when Custom is selected, for proxies or private
  gateways.

## Troubleshooting

- If authentication fails, confirm that the key and endpoint use the same region. China accounts use [platform.kimi.com](https://platform.kimi.com/).
- If a model list is empty, check access to the gateway’s `/models` endpoint. The provider uses the live list.
- If a model is missing from a reasoning or vision selector, check the flags returned by the gateway and review **Model capabilities**.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_moonshot/issues)
