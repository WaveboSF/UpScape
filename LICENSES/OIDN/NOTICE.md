# Origin and license

Everything in this repository is under the Apache License 2.0 ([LICENSE.txt](LICENSE.txt)), except for the showcase
scenes credited below and third-party code under the licenses named in its files and in `third-party-programs*.txt`.

- **Intel Open Image Denoise**, Copyright Intel Corporation, is most of the repository, including the network weights in `weights/`. It was
  imported from https://github.com/RenderKit/oidn, branch `oidn3`, commit `b5a6e46`, in the first commit.
- **The Vulkan additions**, Copyright 2026 ZDisket: `devices/vulkan/`, `include/OpenImageDenoise/oidn_vulkan.h`, `README.md`,
  `doc/vulkan.md` and `doc/vulkan-performance.md`. The backend and its shaders implement the same operations as Intel's SYCL backend and
  use its interfaces, so parts of them derive from Intel's code.
- `external/vulkan/` contains the Vulkan headers of the Khronos Group.

## Showcase scenes

The images and videos in [doc/showcase](doc/showcase) use scenes from the
[Blender demo files](https://www.blender.org/download/demo-files/).

- **Classroom** by Christophe Seux ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)).
- **Italian Flat** (Flat Archiviz) by Flavio Della Tommasa, [malapixel.com](https://malapixel.com/)
  ([CC BY](https://creativecommons.org/licenses/by/)).

The comparisons use camera moves rendered with Tambora in Blender. The renders were cropped,
combined into labeled comparisons and encoded for the web. The original scene files are separate.

## Changes to Intel's files

- `CMakeLists.txt`, `apps/CMakeLists.txt`, `cmake/oidn_platform.cmake`: the Vulkan device, MinGW; Vulkan is on and SYCL off by default
- `common/platform.h`, `core/module.cpp`: MinGW, and loading beside an OIDN 2 in the same process
- `core/kpunet_filter.cpp`, `core/input_embed.h`: the inputs are set before the operations are finalized, so that the kernels can be
  compiled at the commit
- `CHANGELOG.md`, `doc/api.md`, `doc/api_draft.md`, `doc/compilation.md`, `doc/overview.md`: documentation of the Vulkan device
- `README.md` was renamed to `README-oidn.md`
- added `weights/rtvtdu_col_dsalb_nrm_rgh_z_mvzb_lite_i8.tza`, which is derived from Intel's weights (Apache 2.0)
- left out: `.github`; the submodule `weights` was replaced by its files

The second commit shows the initial port.

## Later changes

- The Vulkan backend adds fast arithmetic, temporal scaling and specialized kernels for smaller models.
- The core graph, memory planner and viewport filters support these execution paths and game builds.
- The applications support loading weights and reporting per-frame timings. The exposure test uses a
  known luminance when checking the transition from manual to automatic exposure.
- The OIDN3 Pruned temporal model derives from the original Intel weights. See the
  [weight descriptions](weights/README.md) for identifiers and provenance.
