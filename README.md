# Retinal OCT Denoising

A small image-processing study comparing Gaussian, median, and bilateral filtering on retinal optical coherence tomography (OCT) images.

The goal is to explore the trade-off between reducing local brightness variation, preserving retinal boundaries, and processing time.

## Dataset

Images were selected from the public dataset provided by Daniel Kermany and colleagues:

[Dataset on Mendeley Data](https://data.mendeley.com/datasets/rscbjbr9sj/1)

One scan is used for the main image-quality comparison. Four additional scans are included in the five-image timing batch.

## Methods

Images are converted to grayscale and normalized to a brightness range of 0–1.

The study compares three aspects of filtering:

- **Local brightness variation:** Filter settings are manually adjusted to approximately match a target standard deviation of 0.015 in a relatively uniform tissue patch.
- **Boundary preservation:** Average brightness across a narrow strip crossing a selected retinal boundary is plotted for the original and filtered images. The brightness rise and peak are compared visually.
- **Processing time:** Each filter processes the same five images using the selected settings. Elapsed time is measured with Python’s `perf_counter()`.

Each filter is applied to the full image before the evaluation regions are extracted.

## Results

The original tissue patch had a standard deviation of **0.0298**.

## Summary Figure

![Retinal OCT denoising comparison: scan images, boundary brightness profiles, and processing times](OCT_Denoising_Summary_Figure.png)

*Image-quality comparisons use one scan. Processing times are totals for one batch of five retinal OCT images per filter.*

| Filter | Selected settings | Patch standard deviation | Total time for five images |
|---|---|---:|---:|
| Gaussian | sigma = 2.8 | 0.0150 | 0.0584 s |
| Median | 9 × 9 neighborhood | 0.0155 | 2.6060 s |
| Bilateral | spatial sigma = 3, color sigma = 0.065 | 0.0150 | 5.3825 s |

At the settings tested, bilateral filtering followed the original boundary brightness profile most closely, but took the longest to run. Gaussian filtering was fastest and produced a broader brightness transition. Median filtering retained a steeper rise than Gaussian but reduced the brightness peak.

## Limitations

Matching standard deviation approximately matches local brightness variation, not necessarily the amount of remaining noise throughout the image.

Boundary preservation is assessed using one strip from one scan, without a clean reference image or a separate numerical sharpness score. Timing values represent one batch per method and may vary between runs and computers.

These results describe the selected images and settings rather than establishing a universally best filter.

## Running the Notebook

1. Install the required packages:

   ```bash
   pip install numpy matplotlib pillow scipy scikit-image notebook
   ```

2. Place five retinal OCT images in a `data` folder beside the notebook, named:
   - `sample.jpeg`
   - `sample2.jpeg`
   - `sample3.jpeg`
   - `sample4.jpeg`
   - `sample5.jpeg`

3. Launch Jupyter from the repository folder:

   ```bash
   jupyter notebook
   ```

4. Open the notebook and run the cells from top to bottom.

The evaluation coordinates are specific to the main sample. If different images are used, inspect and update the lines of code specific to the images from the data folder.

## Coding and Learning

I wrote most of the notebook’s code myself. I used AI as a tutor to understand image-processing concepts and Python libraries, drawing inspiration from example snippets while developing my own implementation. I did use AI to help me format this readme.
