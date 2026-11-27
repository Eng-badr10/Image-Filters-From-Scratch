# Image Filters From Scratch

Blur, Sharpen and Sobel edge detection implemented by hand with NumPy. No OpenCV, no `scipy`, no built-in filter functions. Just loops and 3x3 kernels.

## What this project does

The notebook loads a photo, converts it to grayscale, then slides a 3x3 kernel over every pixel (a convolution). For each pixel it multiplies the kernel with the 3x3 neighborhood around it and sums the result. Different kernels give different effects.

## Filters

| Filter | Kernel | Effect |
|---|---|---|
| Blur (box blur) | `np.ones((3,3)) / 9` | Replaces each pixel with the average of its neighborhood |
| Sharpen | `[[0,-1,0],[-1,5,-1],[0,-1,0]]` | Boosts the center pixel against its neighbors. Kernel sums to 1, so overall brightness stays the same. Output is clipped to 0-255 |
| Sobel (edges) | `Kx = [[-1,0,1],[-2,0,2],[-1,0,1]]`, `Ky = [[-1,-2,-1],[0,0,0],[1,2,1]]` | Gradient in x and y. Edge strength is `sqrt(Gx² + Gy²)`, normalized to 0-1. Kernels sum to 0, so flat areas turn black |

The notebook shows each result next to the grayscale original.

## Notes

- The border pixels are skipped (the loops run from 1 to `h-1` / `w-1`), so a 1 pixel black frame stays around Blur and Sharpen results.
- Grayscale is the simple mean of the three color channels.

## How to run

1. Install the dependencies:
   ```
   pip install numpy pillow matplotlib
   ```
2. Put a photo named `Photo.jpg` in the same folder as the notebook (the notebook opens it from the current working directory).
3. Open `Image_Filters.ipynb` in Jupyter or VS Code and run the cells in order.

## What I learned

- How convolution works: a kernel slides over the image and each output pixel is a weighted sum of its neighbors.
- Why the kernel values matter: sum 1 keeps brightness, sum 0 removes flat areas and keeps edges.
- Why clipping or normalizing is needed to keep pixel values in a valid range.
- This is the same operation a CNN layer uses, which is the next step in the computer vision track.
