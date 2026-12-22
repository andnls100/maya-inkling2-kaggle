# Maya · Inkling 2 Mini on Kaggle

**Deploy and run Inkling 2 Mini with Maya on Kaggle Notebooks.**

This project provides a ready-to-use Jupyter Notebook for deploying the Inkling 2 Mini model through Maya in a Kaggle environment.

It automates model package download, extraction, inference service startup, public access through Cloudflare Tunnel, and process management.

## Features

- **One-click Setup** — Download and extract the prebuilt Maya package from Hugging Face.
- **Maya Inference** — Launch Inkling 2 Mini using Maya's remote inference script.
- **Background Execution** — Run the inference service in the background on port `8088`.
- **Public Access** — Expose the local inference API through Cloudflare Quick Tunnel.
- **Log Monitoring** — Inspect Maya and Cloudflare Tunnel logs.
- **Process Management** — Stop the inference service and tunnel independently.

## Project Structure

```text
maya-inkling2-kaggle/
├── maya_inkling2_mini_kaggle.ipynb
└── README.md
```

## Requirements

- A Kaggle account with Notebook access
- Internet access enabled in Kaggle
- A Kaggle GPU runtime compatible with the Maya package
- Hugging Face download access
- Cloudflare Tunnel connectivity

## Quick Start

### 1. Open the Notebook

Open `maya_inkling2_mini_kaggle.ipynb` in Kaggle Notebooks.

### 2. Download and Extract Maya

The Notebook downloads the prebuilt package from Hugging Face:

```bash
hf download sfewr/mine \
  maya-inkling2-mini-kaggle.tar.gz \
  --repo-type model \
  --local-dir /kaggle/working
```

Then extracts it into `/kaggle/working`.

### 3. Start Inkling 2 Mini

The inference service is launched with:

```bash
cd /kaggle/working/maya

python3 tools/maya_remote.py \
  inkling-2-mini \
  --port 8088
```

The Notebook runs this process in the background and writes logs to:

```text
/kaggle/working/maya_remote.log
```

### 4. Enable Public Access

The Notebook downloads and starts Cloudflare Tunnel:

```bash
cloudflared tunnel \
  --url http://127.0.0.1:8088 \
  --no-autoupdate
```

A temporary public URL ending in `trycloudflare.com` is extracted from the Tunnel log.

Example:

```text
https://example-name.trycloudflare.com
```

Use the generated URL as the base address for accessing the inference service.

### 5. Monitor Logs

The Notebook provides separate cells for viewing:

- Maya inference logs
- Cloudflare Tunnel logs

### 6. Stop Services

Two independent cells are provided to stop:

1. Cloudflare Tunnel
2. Maya inference service

## Configuration

| Parameter | Default |
|---|---|
| Model profile | `inkling-2-mini` |
| Inference port | `8088` |
| Maya directory | `/kaggle/working/maya` |
| Maya log | `/kaggle/working/maya_remote.log` |
| Tunnel log | `/kaggle/working/cloudflared.log` |
| Tunnel type | Cloudflare Quick Tunnel |

## Notes

- The Maya package is downloaded from the Hugging Face repository `sfewr/mine`.
- This repository provides deployment automation; it does not contain the original Maya source code or model weights.
- Cloudflare Quick Tunnel generates a temporary public URL. The URL may change after restarting the tunnel.
- Kaggle sessions have runtime and resource limitations. Background processes may terminate when the session ends.
- GPU allocation follows the behavior supported by the packaged Maya version. Multi-GPU layer splitting and exact GPU memory ratios are not guaranteed by this Notebook.
- Do not expose an unauthenticated inference endpoint to untrusted users. Anyone with the public URL may be able to access the service, depending on its authentication configuration.

## License

This repository contains deployment scripts and Notebook automation. Refer to the original Maya project and Inkling 2 Mini model repositories for their respective licenses and usage terms.

## Acknowledgements

- [Maya](https://github.com/)
- [Hugging Face](https://huggingface.co/)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

