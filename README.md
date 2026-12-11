# Lemental models

The model files that the Lemental Android app downloads to remove photo backgrounds on the device. They are published here, as release files, so the app does not rely on another project's download page.

The files are unchanged copies of the ONNX files that [rembg](https://github.com/danielgatis/rembg) publishes in its release v0.0.0. Their MD5 values match the ones in rembg's source. The app checks every download against the SHA-256 below and throws away a file that does not match.

| File | Model | Bytes | SHA-256 | Licence |
|---|---|---|---|---|
| `isnet-general-use.onnx` | IS-Net (DIS), general use | 178,648,008 | `60920e99c45464f2ba57bee2ad08c919a52bbf852739e96947fbb4358c0d964a` | Apache 2.0 |
| `birefnet-general-lite.onnx` | BiRefNet Lite (`BiRefNet-general-bb_swin_v1_tiny-epoch_232` in rembg) | 224,005,088 | `5600024376f572a557870a5eb0afb1e5961636bef4e1e22132025467d0f03333` | MIT |
| `u2net_human_seg.onnx` | U²-Net, human segmentation | 175,997,641 | `01eb6a29a5c4d8edb30b56adad9bb3a2a0535338e480724a213e0acfd2d1c73c` | Apache 2.0 |

Each file is at `https://github.com/UN6107617/lemental-models/releases/download/v1/<file>`.

## Credits

- IS-Net: Xuebin Qin and the DIS authors, <https://github.com/xuebinqin/DIS>
- BiRefNet: Peng Zheng and the BiRefNet authors, <https://github.com/ZhengPeng7/BiRefNet>
- U²-Net: Xuebin Qin and the U²-Net authors, <https://github.com/xuebinqin/U-2-Net>
- ONNX conversions: Daniel Gatis for rembg, <https://github.com/danielgatis/rembg>

The licence texts are in `LICENSES/`.
