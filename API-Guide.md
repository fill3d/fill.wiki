Fill 3D provides a public API for making generations in your own custom application:

## Authenticating Requests
All requests must be authenticated with an active Fill 3D API key. Generate your API key at [fill3d.ai/fill](https://fill3d.ai/fill):

[GIF here]

Provide your API key in the `Authorization` header in all requests:
```
Authorization: Bearer <API KEY>
```

> [!IMPORTANT]
> You must purchase API credits to create generations using our API. Head over to [fill3d.ai/fill](https://www.fill3d.ai/fill) and click on your user button to view your current balance.

## Create a Scene
Before generating images, you must first create a scene which contains relevant metadata about your image:
```json5
// POST https://www.fill3d.ai/api/scenes
{
  "image": "<image URL>"
}
```
Below is the response payload:
```json5
// Response
{
  "id": "scn-xxxxxx",
  "image": "<image URL>",
  "renders": [],
  "created": "2024-05-17T14:13:22+0000"
}
``` 

> [!TIP]
> Creating a scene can usually take about 20-30 seconds. Make sure to set your request timeout configuration appropriately.

## Generate an Image
Next, generate an image