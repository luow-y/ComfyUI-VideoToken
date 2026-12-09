# ComfyUI-VideoToken

Zero-VRAM MIT open-source **ComfyUI** custom nodes for the **[VideoToken](https://video-token.cc)** AI Video Generation API:

- **Alibaba Wan 3.0 / Prime** (`wan3.0-video` · **55% OFF official**: `$0.0225 / $0.045 / $0.09` per sec, 2–30s native audio, reference image/video & anime)
- **Alibaba HappyWan / HappyHorse 1.0 & 1.1** (`happywan` · **50% OFF official**: `$0.025 / $0.05 / $0.10` per sec, 4–45s single-pass video, up to 70 references)
- **ByteDance Seedance 2.5 / Flash** (`seedance-2-5` & `seedance-2-5-flash` · **50% OFF official**: 480p–4K, 480p→1080p/4K Draft Mode, prompt-driven Video Edit & Extend)
- **Zero monthly fee from $1**, **unlimited concurrency**, **Cloudflare R2 CDN** MP4 delivery, and **100% automatic refunds** on failed jobs.

## Included Nodes

| Node Name | Models | Highlights |
| --- | --- | --- |
| **VideoToken: Alibaba Wan 3.0 / HappyWan (55% / 50% OFF)** | `wan3.0-video`, `wan3.0-video-prime`, `happywan` | 480p–1080p, 2–45s native audio, `first_frame_url`, `reference_video_url`, zero VRAM |
| **VideoToken: Seedance 2.5 / Flash (50% OFF)** | `seedance-2-5`, `seedance-2-5-flash`, `seedance-2-0` | 480p–4K, first/last frames, 480p Draft Mode → 1080p/4K promotion |
| **VideoToken: Seedance 2.5 Video Edit / Extend** | `seedance-2-5*`, `doubao-seedance-2-5-260628` | `omni_reference_task_type: "edit" \| "extend"`, auto-downloads MP4 |
| **VideoToken: Live USD Pricing (No Auth)** | Live catalog (`GET /api/pricing`) | Check live USD rates right inside ComfyUI without an API key |

## Installation

### Option 1: ComfyUI-Manager (Recommended)
Search for **`ComfyUI-VideoToken`** in ComfyUI-Manager and click **Install**.

### Option 2: Manual `git clone`
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/luow-y/ComfyUI-VideoToken.git
pip install -r ComfyUI-VideoToken/requirements.txt
```

Restart ComfyUI, create a pay-as-you-go API key at **[video-token.cc/keys](https://video-token.cc/keys)**, and set `VIDEOTOKEN_API_KEY` (or paste it into the node's optional `api_key` input).

## Local Test (Zero GPU Required)
```bash
python3 test_nodes.py
```

## Links & Guides
- **Website & Live Pricing**: https://video-token.cc/models
- **Free AI Video API Cost Calculator**: https://video-token.cc/tools/ai-video-api-cost-calculator
- **ComfyUI Wan 3.0 & Seedance 2.5 Guide**: https://video-token.cc/blog/comfyui-wan-3-seedance-2-5-api-nodes-50-off-guide
- **Full Examples, n8n Templates & MCP Server**: https://github.com/luow-y/videotoken-api-examples
