# Fast-Pixel-Rearrangement

The code in this repository is a rather solid proof of concept for an efficient heuristic for the **pixel rearrangement problem**. Given two pictures, A (a source image) and B (a target image), we want to find a rearrangement of original pixels that resembles the target image the most closely (all pixels must be used, each pixel must be used exactly once). Each pixel must be preserved, i.e. the RGB channels of individual pixels may not be considered independent.

This code is basically a weekend project of mine, that I considered interesting enough to share here. I was inspired to implement it having seen Spu7Nix's video on YouTube. I work with optimization problems professionally, so I immediately wondered whether there's a faster way to get near-optimal results - ideally, one that is feasible even on large images.

Turns out that a simple reformulation of the problem lets us solve multi-megapixel images in a couple of seconds. For example, the intended original picture from Spu7Nix's video - an image of a space-filling curve containing every single 24-bit RGB color, which has a resolution of 4096x4096 (16.7M pixels).

In order to solve it that fast, we have to stop thinking about individual pixels. First, we quantize the color spaces of both images down to a fixed number of color buckets, and count how many pixels fall into each bucket. Next, we pair every source color bucket with every target color bucket, assigning each pair a transition cost based on how different those colors are. As such, figuring out how many pixels should flow from each source bucket to each target bucket to minimize total cost is a textbook example of a **Minimum Cost Flow** problem. That way, the runtime doesn't really depend on image resolution. Even at 500 buckets, the results already look surprisingly crisp, despite taking less than a second to solve. 1,000 to 2,000 buckets seems like the best compromise.

On top of that, a couple of small tricks can push the quality even further: for example matching pixels by brightness within each bucket, or weighting RGB color channels by how sensitive the human eye is to them, etc.


## Links and mentions

**Original Spu7Nix's video**:

* https://www.youtube.com/watch?v=9q1uC5FilOs

**Spu7Nix's repository**:

* https://github.com/Spu7Nix/obamify

This topic benefits a lot from showing the visuals, which is why I prepared an accompanying YouTube video to present its capabilities. Please make sure to watch it at the highest resolution available (the morphs themselves were rendered at 1080p height, while the final video was upscaled and uploaded to YouTube in 4K to preserve bitrate).

**Link to my video**:

* https://www.youtube.com/watch?v=iysgMGR1OBw


## Example infrographic

![alt text](img/test_infographic.png "Lake morphed to a meme")


## Fun technical details

Formulating the problem as a Minimum-Cost Flow problem might have been the biggest algorithmic win, but in terms of engineering there are few other details that may be even more interesting to a technical audience:

* Color space quantization turned out to be the heaviest part of the naive implementation. Median cut algorithm was far too slow for me, so I replaced it with an approximation via PCA (Principal Component Analysis) on a pixel subsample to create an efficient lookup table.

* The code was optimized to minimize the amount of cache misses as much as possible. In some places this made the code as much as 10 times faster.

* Scaling to absurdly large image resolutions wouldn't be possible with regular sorting algorithms. I had to avoid it completely or use radix sort to keep the time complexity roughly linear with the number of pixels on the image.

* It might be hard to believe, but this solver is actually single-threaded.

* To make the reconstructed images look more natural to the human eye, the objective function weights RGB channels using Rec. 601 perceptual luminance scaling.

* To measure reconstruction quality, I report RMSE in RGB space - both unweighted and perceptually weighted. For each solve, I also provide a relaxed lower bound, which relaxes the constraint that R, G, and B values must move together as an indivisible pixel, allowing each color channel to be permuted independently. By the Rearrangement Inequality an RMSE better than this value is simply not possible, although it's hard to tell how tight it is in practice.


## Try it out

If you want to quickly try it without installing anything, you can also run it from Google Colab.

Link: - https://colab.research.google.com/github/marcinz99/Fast-Pixel-Rearrangement/blob/main/fast_pixel_rearrangement.ipynb

Note: you may want to/have to uncomment the first two cells in the notebook. First one fetches sample images (albeit you may upload to Colab session any files you wish); the other installs `ortools` library, which isn't preinstalled on Colab.


## Maintenance status

This repository is shared as a completed weekend proof of concept and most likely will not be actively maintained.
