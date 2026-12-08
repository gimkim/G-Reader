# Fix corrupted colors in progressive JPEG previews

- The thumbnail grid showed strong color bands on a group of JPEGs. The original
  files could be decoded correctly by an independent decoder. The first affected
  source reproduced the error with nvJPEG even at its original dimensions,
  before NPP resizing or Direct2D. The old path reported success despite visibly
  incorrect pixels.
- Tested the installed CUDA 12.1 runtime directly. The legacy nvJPEG call and the
  decoupled HYBRID backend reproduced the error, while the decoupled GPU_HYBRID
  backend produced correct pixels. NVIDIA also documents a progressive decode
  corruption fix in its [CUDA 12.9 release notes](https://docs.nvidia.com/cuda/archive/12.9.0/cuda-toolkit-release-notes/index.html).
  That entry does not establish that this example has the same internal cause.
- `NvJpegNativeDecoder.cs` routes progressive JPEGs through the explicit GPU
  hybrid backend for normal, thumbnail and viewport decoding. Each worker lazily
  creates its own decoder state and scratch resources. Baseline JPEGs keep the
  existing path. If the required API or codec support is unavailable, the
  existing codec fallback handles the file.
- `PersistentPreviewCache.cs` changes JPEG preview keys and non-PDF browse cover
  keys so images already cached with incorrect pixels are regenerated. Other
  individual image preview keys and direct-PDF keys are preserved.
- Compared eight progressive JPEGs from the affected grid and one baseline JPEG
  with independent reference pixels. Passed 108 checks across direct decode,
  staged thumbnail decode and D3D texture readback, with fast/final filters and
  thumbnail/original output sizes. For the first reported file, mean absolute
  channel error at native size dropped from about 67.37 to 0.46 on a 0–255 scale.
- Release build, local publish, Store package build, and `git diff --check`
  passed. Test fixtures and tools stayed outside the repository. The visible
  thumbnail grid in the running reader was not exercised.
