# ComfyUI-VideoToken

Zero-VRAM MIT open-source **ComfyUI** custom nodes for the **[VideoToken](https://video-token.cc)** AI Video Generation API:

- **NEW — ByteDance Seedance 2.6 & 2.6 Flash** (`seedance-2-6` & `seedance-2-6-flash` · **50% OFF official BytePlus USD**: `720p/1080p/Native 4K`, 4–30s, up to 50 multimodal refs, Edit & Extend)
- **Alibaba Wan 3.0 / Prime** (`wan3.0-video` · **55% OFF official**: `$0.0225 / $0.045 / $0.09` per sec, 2–30s native audio, reference image/video & anime)
- **Alibaba HappyWan / HappyHorse 1.0 & 1.1** (`happywan` · **50% OFF official**: `$0.025 / $0.05 / $0.10` per sec, 4–45s single-pass video, up to 70 references)
- **ByteDance Seedance 2.5 / Flash** (`seedance-2-5` & `seedance-2-5-flash` · **50% OFF official**: 480p–4K, 480p→1080p/4K Draft Mode, prompt-driven Video Edit & Extend)
- **Zero monthly fee from $1**, **unlimited concurrency**, **Cloudflare R2 CDN** MP4 delivery, and **100% automatic refunds** on failed jobs.

## Included Nodes

| Node Name | Models | Highlights |
| --- | --- | --- |
| **VideoToken: Alibaba Wan 3.0 / HappyWan (55% / 50% OFF)** | `wan3.0-video`, `wan3.0-video-prime`, `happywan` | 480p–1080p, 2–45s native audio, `first_frame_url`, `reference_video_url`, zero VRAM |
| **VideoToken: Seedance 2.6 / 2.5 / Flash (50% OFF)** | `seedance-2-6`, `seedance-2-6-flash`, `seedance-2-5`, `seedance-2-5-flash`, `seedance-2-0` | Seedance 2.6 (720p–4K, 4–30s, 50 refs) & Seedance 2.5 (480p–4K + Draft Mode) |
| **VideoToken: Seedance 2.6 / 2.5 Video Edit / Extend** | `seedance-2-6*`, `seedance-2-5*`, `doubao-seedance-2-5-260628` | `omni_reference_task_type: "edit" \| "extend"`, auto-downloads MP4 |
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

## Real 5-Second 720p Clip Cost (Zero Monthly Fee · $1 Start)

| Model | Model ID | 720p / sec | 5s 720p Clip | Discount vs Official |
| --- | --- | :---: | :---: | --- |
| **NEW · Seedance 2.6 Flash** | `seedance-2-6-flash` | `$0.07992/s` | **`$0.40`** | **50% OFF** BytePlus official (`1080p $0.19926/s`, 4–30s, 20 refs) |
| **NEW · Seedance 2.6 Flagship** | `seedance-2-6` | `$0.12204/s` | **`$0.61`** | **50% OFF** BytePlus official (`1080p $0.30132/s`, `4K $0.486/s`, 50 refs) |
| **Alibaba Wan 3.0** | `wan3.0-video` | `$0.045/s` | **`$0.23`** | **55% OFF** official Alibaba Cloud list |
| **Alibaba HappyWan (Wan 4.0)** | `happywan` | `$0.05/s` | **`$0.25`** | **50% OFF** · 4–45s single-pass, 70 refs |
| **Seedance 2.5 Flash** | `seedance-2-5-flash` | `$0.0756/s` | **`$0.38`** | **50% OFF** BytePlus official USD |
| **Seedance 2.5 Pro** | `seedance-2-5` | `$0.1156/s` | **`$0.58`** | **50% OFF** · 480p–4K + Draft Mode |

> Failed or rejected tasks auto-refund **100%** to your USD wallet. Balances never expire.

## Links & Guides
- **Seedance 2.6 50%-OFF Pricing & Calculator**: https://video-token.cc/compare/seedance-2-6-api-pricing
- **Seedance 2.6 Python / cURL / n8n Guide**: https://video-token.cc/blog/seedance-2-6-api-python-curl-guide
- **Website & Live Pricing**: https://video-token.cc/models
- **Image-to-Video API Solution**: https://video-token.cc/solutions/image-to-video-api
- **Bulk AI Video & B-Roll Generator**: https://video-token.cc/solutions/bulk-video-generator
- **Product Photo to Video (E-Commerce)**: https://video-token.cc/solutions/product-photo-to-video
- **Free AI Video API Cost Calculator**: https://video-token.cc/tools/ai-video-api-cost-calculator
- **ComfyUI Wan 3.0 & Seedance 2.5 Guide**: https://video-token.cc/blog/comfyui-wan-3-seedance-2-5-api-nodes-50-off-guide
- **Full Examples, n8n Templates & MCP Server**: https://github.com/luow-y/videotoken-api-examples
