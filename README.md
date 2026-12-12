# C-PLANT leaf diagnosis API

Deploy this directory as a Python web service. If this is part of a larger repository, set the service root to this directory. Use Python 3.12 on a compatible Linux x86-64 CPU host. Include the trained MobileNetV3-Large best.pt beside leaf_predictor.py or mount it at the file path configured by CPLANT_CHECKPOINT. The service uses the checkpoint's 38 ordered labels and 224 x 224 validation transforms.

Build command for CPU hosting

```sh
python -m pip install --index-url https://download.pytorch.org/whl/cpu torch==2.15.0 torchvision==0.29.2 && python -m pip install -r requirements.txt
```

Start command

```sh
python server.py
```

The process binds to 0.0.0.0 and reads PORT (default 8000). Use GET /health for readiness and /docs for interactive requests. One process loads the checkpoint once. Inference is serialized within that process. Serve through the host's HTTPS endpoint. Set a request size limit at the reverse proxy allowing room for multipart headers.

## Client integration

POST /predict takes one multipart field named file. Accepted images are still JPEG, PNG and WebP up to 10 MiB and 25 megapixels. Missing field returns 422, invalid image 400 and oversized file 413.

```sh
curl -F "file=@sample.jpg" https://YOUR-API-HOST/predict
```

Example response

```json
{"diagnosis":"Early Blight","confidence":97.84}
```

Confidence is the uncalibrated top crop-condition softmax score on a 0–100 scale. Only the condition is displayed. The classifier picks a supported class even for unfamiliar subjects.

Copy predictLeaf.js into the frontend. For direct browser calls set CPLANT_ORIGINS on the server to your actual frontend origin including scheme and port when applicable, without a trailing slash. Separate multiple origins with commas. If the website backend proxies /predict on the same origin, omit the second argument below.

```js
import { predictLeaf } from "./predictLeaf.js";

async function onFileSelected(event) {
  const file = event.target.files[0];
  if (!file) return;
  const { diagnosis, confidence } = await predictLeaf(file, "https://YOUR-API-HOST");
  console.log(diagnosis, confidence);
}
```

For direct integration into an existing Python backend, initialize once at application startup and call with uploaded bytes.

```python
from leaf_predictor import LeafPredictor

predictor = LeafPredictor()
result = predictor.predict(uploaded_bytes)
```
