# Runtime libraries

Download the runtime archive from the Releases page of this repository and extract it so the files sit **directly** in `cpu/`, not in a subfolder.

Expected files (CPU, liveness-only):

- `libLiveEngine.so`
- `libfacerec.so`
- `libonnxruntime.so`, `libonnxruntime_providers_shared.so`
- `livesdk_models.dat`

Then `./run.sh` or `docker compose up --build`.
