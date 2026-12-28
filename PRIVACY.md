# Privacy Policy - Hubris Dify plugin

This plugin is a thin client for the Hubris API (https://api.hubris.pro). It does not collect, store or log any user data itself.

**What is sent to Hubris.** Every model call forwards the prompt messages, tool definitions, attached files/images and model parameters you configured in Dify to `https://api.hubris.pro/v1` (or the API Base URL you set), together with your Hubris API key in the `Authorization` header. Nothing is sent anywhere else.

**What Hubris does with it.** Hubris relays the request to the upstream model provider, bills your balance and keeps request metadata (model, token counts, cost, timestamps) for your usage history. See the Hubris privacy policy at https://hubris.pro/legal/privacy for details on content retention and the optional privacy mode.

**Credentials.** Your API key is stored by Dify's credential storage; the plugin only reads it at request time and never logs it.

**Contact.** support@hubris.pro
