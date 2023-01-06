## Main branches
* `main-x.x`: default branch, which bases on `release/x.x`, generally based on a stable tag, such as `nx.x` or `nx.x.x`, then including all my commits      
  * for example, `main-5.1` is current default branch, which bases on `n5.1.2`(on upstream branch `release/5.1`)

## Sync with upstream
* `master`: branch to sync with upstream `FFmpeg/FFmpeg:master`, all tags will also be synced together
* `release/5.1`: branch to sync with upstream `FFmpeg/FFmpeg:release/5.1`, all tags will also be synced together

## Others 
* `stabe/nv-cuda`: branch for using ffmpeg with Nvidia CUDA NVENC/NVDEC hardware acceleration, based on `n4.3.3`
