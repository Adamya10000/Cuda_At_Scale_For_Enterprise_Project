# Project title

**GPU-Accelerated Batch Processing of USC-SIPI Aerial Imagery with Custom CUDA Kernels**

# Proof of execution artifacts

* `docs/execution_log.txt`: console output of `bash run.sh --verbose` on an NVIDIA GPU, plus `nvidia-smi`
* `output/processing_log.txt`: per-image GPU timing log
* `output/*_grayscale.png`, `*_blur.png`, `*_edge.png`, `*_enhanced.png`: four outputs for each of the 38 images
* `notebooks/run_in_colab.ipynb`: reproduces the run on a free Colab T4

# Code project description

This CUDA C++ program batch-processes the 38 images of the USC-SIPI Aerials set, which range from 512×512 to
2250×2250 pixels. Each image is copied to the GPU once and goes through four custom kernels, using one thread per
pixel on a 16×16 block grid:

* grayscale conversion
* Gaussian blur with clamped borders
* Sobel edge detection
* a contrast/brightness enhancement

Blur and Sobel run on the grayscale image that is already on the device, so it never makes a round trip back to
the host. A command-line interface selects the mode, the folders and the image count. Each image is timed, and a
summary log is written.

**Approach.** I got one image through the grayscale kernel and back to disk first, to confirm the memory layout.
After that I added one kernel at a time and checked each output visually. Every operation works on each pixel
independently, so a 2D grid with one thread per pixel was the natural mapping.

**Issues.**
* At first I compiled only for my development GPU (sm_86). That binary fails with "no kernel image is available"
  on other GPUs, so I now build for several architectures.
* The grayscale kernel assumed 3 channels. I added a guard so that single-channel input passes through unchanged.

**Results.** The run used a Tesla T4 (compute capability 7.5, CUDA 13.0) on Google Colab. All 38 of 38 images
were processed with no failures, producing 152 output images. The whole batch took 19.2 s.

Average time per image:
* 512×512 images: about 140 ms
* 1024×1024 images: about 540 ms
* the single 2250×2250 image: 2.8 s
* overall: 475 ms

The time grows roughly with pixel count, as expected for per-pixel kernels. The edge maps clearly outline roads, fields and buildings, and the blur and enhancement outputs
look as expected. The per-image timer also covers writing the four PNGs to disk. Writing them on the CPU makes up
most of each image's time, so the kernels themselves account for only a small share.

**Lessons and next steps.** For simple per-pixel filters, data movement and I/O cost more than the computation
itself. Next steps would be:
* overlap copies and compute with CUDA streams and pinned memory
* reuse device buffers instead of allocating new ones for every image
* make the blur separable, using shared memory
* benchmark my kernels against NPP's built-in filters
