# LIDC nodule image extraction

A Google Colab notebook that loads a scan from the LIDC-IDRI lung CT dataset, draws a radiologist's nodule contour on it, and cuts out the nodule slice by slice, with and without the segmentation mask. It uses [pylidc](https://pylidc.github.io/).

**Cropped nodule, 8 consecutive slices** (patient LIDC-IDRI-0154)

![Eight cropped CT slices through one lung nodule](docs/nodule-cropped.png)

**The same slices with the annotation mask applied**

![The same eight slices showing only the segmented nodule](docs/nodule-segmented.png)

## What the notebook does

1. Reads all LIDC-IDRI annotations through pylidc.
2. Plots a CT slice with the nodule boundary in red.
3. Crops a padded box around the nodule.
4. Applies the annotation mask to keep only nodule pixels.
5. Saves each image as a PNG and shows them in a grid.

## Run it

1. Download the scans you need from [LIDC-IDRI on TCIA](https://www.cancerimagingarchive.net/collection/lidc-idri/). The images are not included here.
2. Tell pylidc where the DICOM folder is, using a `.pylidcrc` file ([instructions](https://pylidc.github.io/install.html)).
3. Open the notebook in Colab or Jupyter and run `pip install pylidc`.
4. Change `save_dir` to your own folder, and `s` to pick a different annotation.

## Known limits

- The full-slice cells always read contour 3, so they save the same slice each time. The cropped and segmented cells do step through the slices.
- It handles one annotation at a time and uses one reader's contour, not a consensus of the readers.
- It is a visualisation example, not a training pipeline. For patient-grouped splits and loaders for LUNA16 and LUNA25, see [lungct-kit](https://github.com/reshamrajs/lungct-kit).

## Data credit

Images come from LIDC-IDRI (Armato et al., *Medical Physics*, 2011, [doi:10.1118/1.3528204](https://doi.org/10.1118/1.3528204)), hosted by The Cancer Imaging Archive. Please follow the dataset's own citation and usage terms.
