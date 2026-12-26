# CLAUDE.md

Toolkit of SurgSync (ICRA 2026): processing, packing, reading and unpacking of multi-modal da Vinci Research Kit recordings.

## Build and run
- Upstream: `bash env_setup/create_env.sh` (conda, Python 3.9, CUDA, flash-attn), `pip install -e .`, `pytest tests/surgsync/`.
- Here: `Dockerfile` (CPU, no networks), see its header. The default command runs the test suite.
- CLI: `surgsync build | validate | index | unpack | release | selftest` (Hydra configs in `config/surgsync`).

## Architecture (`src/dvrk_data_processing`)
- `surgsync/align`: master clock (left stereo stamp), per-topic deltas, tolerances; `topics.py` is the topic catalogue.
- `surgsync/{ingest,serde,schema}`: raw JSON to typed records; `encode`: parquet, FFV1/H.264; `pipeline`: per-clip and per-release build.
- `surgsync/{load,decompose}`: reader API and unpacker; `validate`, `index`: checks and `meta/`.
- `raw_image_processing`, `kinematic_mapping`: rectification and tool-tip reprojection (CPU); `depth_estimation`, `optical_flow`: networks (GPU).
- The C++ online/offline recorders are not in this repository.

## Docker section
- `docker/fetch_release.py`: public dataset, all small files plus the videos of named episodes.
- `docker/check_sync.py`: counts and latency statistics from all `timestamp.parquet`, without the package.
- `docker/check_roundtrip.py`: unpack, build, unpack of one episode with a pixel and value comparison.
- The dataset on Hugging Face lacks the `.surgsync_complete.json` files, so `surgsync unpack` selects 0 episodes and still reports OK.
- Without preprocessing outputs, `build` needs `include_preprocess=false include_video_processed=false`.
- For offline clips the unpacker writes `image/side`, the packer reads `image/side1`: a rebuild drops the side video without an error (`--side1-link` in `check_roundtrip.py`).
- `docker/suggested_fixes.patch` - two upstream fixes proposed in the pull request (not applied in the image).
