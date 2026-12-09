Import `FaceLiveness-API.postman_collection.json`.

baseUrl: `http://127.0.0.1:8093`

Flow: Health → Machine code → License status → Activate () → Liveness.

`POST /api/v1/liveness/detect` body: `{ "image": "<base64>" }`

Success `result`: `{ "livenessScore": <float>, "label": "real" | "fake", "pass": <bool> }`

livenessScore ≥ 0.5 is live (`pass: true`). Below 0.5 is spoof (`pass: false`).

Common failures (`result` is `null`):

| `message` | Meaning |
| --------- | ------- |
| `NO_FACE` | No usable face in the image |
| `Image not suitable` | Missing or undecodable image |