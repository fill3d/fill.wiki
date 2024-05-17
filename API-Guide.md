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
```
POST https://www.fill3d.ai/api/scenes

{
  "image": "<image URL>"
}
```

## Generate an Image
