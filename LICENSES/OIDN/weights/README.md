# Intel® Open Image Denoise weights

This repository contains trained neural network weights used by filters in Intel
Open Image Denoise (released under the [Apache 2.0
license](http://www.apache.org/licenses/LICENSE-2.0)), stored in a custom binary
format. See the [main source
repository](https://github.com/OpenImageDenoise/oidn) for code that parses and
uses these weights.

## Temporal viewport models

| Model | TZA file | Origin |
|---|---|---|
| Full | `rtvtdu_col_dsalb_nrm_rgh_z_mvzb_i8.tza` | Original default temporal model |
| OIDN3 Pruned | `rtvtdu_col_dsalb_nrm_rgh_z_mvzb_game_i8.tza` | Structured pruning and fine-tuning |
| Lite | `rtvtdu_col_dsalb_nrm_rgh_z_mvzb_lite_i8.tza` | Earlier reduced expansion model |

OIDN3 Pruned and Lite derive from Full. All three models use the same temporal inputs and output dimensions.
OIDN3 Pruned retains all 32 convolutions and uses **70.3% fewer convolution MACs per output pixel**
(35,297.5 vs. 118,829.5 for Full). The count reflects channel widths and active spatial taps at each
resolution. The GPU time saved depends on the device and kernel implementation.

OIDN3 Pruned used recurrent quantization-aware fine-tuning (C5glass, step 2000).
Its training data is separate.

Use `--weights` with the benchmark or bind a file [before filter commit](../doc/vulkan.md#full-resolution-game-models).
The CMake option `OIDN_FILTER_RT_GAME=ON` embeds OIDN3 Pruned. Earlier development builds used the same
game filename for a different checkpoint. Check the SHA-256 digests when updating an existing installation.

```text
24d1eb050a86b5b0c35ccdeb5b7c317297415ff6c1d3cab93650a979c5211b1f  rtvtdu_col_dsalb_nrm_rgh_z_mvzb_i8.tza
8ba517693123a81b0cf33bb5c2c243c557b3bcbbe86a145a22ca83f00764b52e  rtvtdu_col_dsalb_nrm_rgh_z_mvzb_game_i8.tza
```
