# Known limitations and support

Experimental Research Software / Source Code Distribution. The initial product
is DSBE Splat Editor source, not a finished consumer application.

- AI Object Selection, Multi-View and Volumetric Selection are experimental.
  Scene complexity, geometry, occlusion and Gaussian density affect accuracy;
  manual refinement may be necessary. Selection accuracy, speed and volumetric
  coverage improvements are planned without a committed release date.
- Automatic Surface Repair estimates approximately planar missing surfaces from
  neighboring/manually selected Gaussian data and attributes. Complex geometry,
  structured textures and poor references may need manual editing. It is not
  generative-AI restoration of a complete background or measured ground truth.
- The measured machine is Windows 11, RTX 5080 16GB, RAM 64GB and Chrome, with
  Python 3.12.7/PyTorch 2.7.1+cu128/CUDA runtime 12.8 for the optional AI backend.
  AMD/Intel GPU, macOS/Linux and low-VRAM operation are unverified.
- Ordinary editing uses the frontend; AI selection additionally needs the pinned
  local backend/models. Initial setup needs official network downloads. Model
  readiness alone does not establish successful GPU inference or visual quality.
- Distances depend on scene units. Cleanup can reject excessive work; repair
  can reject mixed planes/unsupported PLY schemas. Back up original files,
  inspect previews, Undo/Redo, and re-import exports.
- Dependencies, GSAF/WebP WASM, upstream images/fonts and models are obtained
  locally under their own terms. Seller non-bundling does not certify all WASM
  internals or authorize redistribution of a combined generated build.
- Individual technical support, all-environment operation, particular-purpose
  fitness and future feature timing are not guaranteed. Access/contract and
  mandatory-rights inquiries remain available at dsbe2023@gmail.com.

Source-file rights and original notices accompany the private product, not this
public information repository. See the full license's upstream-priority clause.
