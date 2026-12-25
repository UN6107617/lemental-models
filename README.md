# Lemental models

The model files that the Lemental apps (Android, and the desktop app for Windows and macOS) download to remove photo backgrounds and upscale photos on the device. They are published here, as release files, so the app does not rely on another project's download page.

The files are unchanged copies of the ONNX files that [rembg](https://github.com/danielgatis/rembg) publishes in its release v0.0.0. Their MD5 values match the ones in rembg's source. The app checks every download against the SHA-256 below and throws away a file that does not match.

| File | Model | Bytes | SHA-256 | Licence |
|---|---|---|---|---|
| `isnet-general-use.onnx` | IS-Net (DIS), general use | 178,648,008 | `60920e99c45464f2ba57bee2ad08c919a52bbf852739e96947fbb4358c0d964a` | Apache 2.0 |
| `birefnet-general-lite.onnx` | BiRefNet Lite (`BiRefNet-general-bb_swin_v1_tiny-epoch_232` in rembg) | 224,005,088 | `5600024376f572a557870a5eb0afb1e5961636bef4e1e22132025467d0f03333` | MIT |
| `u2net_human_seg.onnx` | U²-Net, human segmentation | 175,997,641 | `01eb6a29a5c4d8edb30b56adad9bb3a2a0535338e480724a213e0acfd2d1c73c` | Apache 2.0 |

Each file is at `https://github.com/UN6107617/lemental-models/releases/download/v1/<file>`.

## Release v2: optional Premium models

Larger models that Premium subscribers can download in the app. They are ONNX exports made for Lemental from the official weights, with PyTorch's ONNX exporter (opset 17). BiRefNet's deformable convolution is written with standard operators so the files run in ONNX Runtime on Android. Each export was checked against the original PyTorch model. The app checks every download against the SHA-256 below.

| File | Model | Bytes | SHA-256 | Licence |
|---|---|---|---|---|
| `birefnet-lite-2k.onnx` | BiRefNet Lite 2K (`ZhengPeng7/BiRefNet_lite-2K`), input 2560 × 1440 or 1440 × 2560 | 181,747,148 | `c3ce05cb4f91ea8d0b7e33e76911a5529ccf68baccbb909e7e25496a165759f8` | MIT |
| `birefnet-hr-matting-1536.onnx` | BiRefNet HR Matting (`ZhengPeng7/BiRefNet_HR-matting`), input 1536 × 1536 | 930,034,551 | `6d12bebd4414321eb355d05aaabf1c40dbbd0cef82827742535e5c23ecf68243` | MIT |
| `birefnet-hr-matting.onnx` | BiRefNet HR Matting (`ZhengPeng7/BiRefNet_HR-matting`), input 2048 × 2048, used by app build 28 only | 930,127,323 | `183ec28df6ba371d9651523dcc64a14ce9a5e4d79ae3077bcbd401ec55b0f4d9` | MIT |
| `realesrgan-x4plus.onnx` | Real-ESRGAN x4plus (`RealESRGAN_x4plus.pth`, Real-ESRGAN release v0.1.0), 4× upscaling | 67,051,618 | `26ce9e38c9fff083ed6da886c35e8c5d594058c533617876506ac765eb10e5ca` | BSD 3-Clause |

Each file is at `https://github.com/UN6107617/lemental-models/releases/download/v2/<file>`.

HR Matting at 2048 × 2048 needs about 10 GB of memory, more than a 12 GB phone gives one app, so from build 29 the app runs it at 1536 × 1536: about 5 GB, with nearly the same cutout. The 2048 file stays here for build 28.

## Release v3: Smart Select

Segment Anything, used by the desktop app's Smart Select: the user clicks what to keep. The files are unchanged copies of the ONNX files of Meta's Segment Anything ViT-B (`sam_vit_b_01ec64.pth`) that rembg publishes in its release v0.0.0; their MD5 values match the ones in rembg's source. The encoder runs once per photo, the small decoder once per click. The app checks every download against the SHA-256 below.

| File | Model | Bytes | SHA-256 | Licence |
|---|---|---|---|---|
| `sam_vit_b_01ec64.encoder.onnx` | Segment Anything ViT-B, image encoder | 359,217,310 | `62a29c39ebc8ae4dfc3d9ec8eae28c28efc8360233fa8ffba229eb9f6ac0c30a` | Apache 2.0 |
| `sam_vit_b_01ec64.decoder.onnx` | Segment Anything ViT-B, prompt encoder and mask decoder | 16,500,570 | `9820a48a2d002aead7b4dab204d813176a810a5f1dc8f32e32f759cc070ae97e` | Apache 2.0 |

Each file is at `https://github.com/UN6107617/lemental-models/releases/download/v3/<file>`.

## Release v4: lighter Smart Select

MobileSAM, used by Smart Select in the native desktop app: Segment Anything with a much smaller image encoder. The files are unchanged copies of `mobile_sam_image_encoder.onnx` and `sam_mask_decoder_single.onnx` that Acly publishes at <https://huggingface.co/Acly/MobileSAM> (revision `0d3b403`), under the names below. Every weight in them was compared with the makers' own `mobile_sam.pt` and is the same, or is such a layer with its normalisation folded in, as the export does. The encoder runs once per photo, the small decoder once per click. The app checks every download against the SHA-256 below.

| File | Model | Bytes | SHA-256 | Licence |
|---|---|---|---|---|
| `mobile-sam.encoder.onnx` | MobileSAM, image encoder | 28,157,093 | `580f5fb648ea1062c0aabc26217aed56921985f03f0cbbd852bba81d760cc749` | Apache 2.0 |
| `mobile-sam.decoder.onnx` | MobileSAM, prompt encoder and mask decoder (one mask) | 16,501,323 | `93915fc7c993ab9d59ab8c9ccd3bce37f7509c81ab4150a74abd4d2abbd8570d` | Apache 2.0 |

Each file is at `https://github.com/UN6107617/lemental-models/releases/download/v4/<file>`. The files of release v3 stay for the older Python app.

## Credits

- IS-Net: Xuebin Qin and the DIS authors, <https://github.com/xuebinqin/DIS>
- BiRefNet: Peng Zheng and the BiRefNet authors, <https://github.com/ZhengPeng7/BiRefNet>
- Real-ESRGAN: Xintao Wang and the Real-ESRGAN authors, <https://github.com/xinntao/Real-ESRGAN>
- U²-Net: Xuebin Qin and the U²-Net authors, <https://github.com/xuebinqin/U-2-Net>
- Segment Anything: Meta AI Research (FAIR), <https://github.com/facebookresearch/segment-anything>
- MobileSAM: Chaoning Zhang and the MobileSAM authors, <https://github.com/ChaoningZhang/MobileSAM>
- ONNX conversion in v4: Acly, <https://huggingface.co/Acly/MobileSAM> (MIT)
- ONNX conversions in v1 and v3: Daniel Gatis for rembg, <https://github.com/danielgatis/rembg>

The licence texts are in `LICENSES/`.
