# Spot detection algorithms

[[_TOC_]]

**Note:** For both algorithm, the spot image is converted into ``double``.

## Local maxima

### Selecting this mode

To select this mode, set the ``SpotSegMode`` property of the CyTracker object to ``'localmax'``:

```matlab
CT.SpotSegMode = 'localmax';
```

### Description

1. If ``SpotBgSubtract`` is true, the backround of the spot image is subtracted using tophat subtraction (image is subtracted by an opened image (disk, 7px).
2. A median filter is applied (2x2 kernel).
3. The local maxima are located:
    a. The median-filtered image is dilated (disk, 2px).
    b. Local maxima are pixels where have the same intensity as the dilated image.
4. The local maxima are refined by SNR:
    a. The mean intensity in each cell is computed.
    b. Spots have to be ``SpotThreshold`` * mean intensity to be considered valid.

## Difference of Gaussians

### Selecting this mode

To select this mode, set the ``SpotSegMode`` property of the CyTracker object to either ``'diffGaussian'`` or ``'DoG'``:

```matlab
CT.SpotSegMode = 'DoG';
```

### Description

1. Two Gaussian-filtered images are generated from the original image. The images have sigma values of [1]:
  a. Image g1: ``sigma1 = (1 / (1 + sqrt(2))) * <particle diameter>``
  b. Image g2: ``sqrt(2) * sigma1``
  Note: The particle diameter is set to 3.
2. The DoG image is calculated as ``imcomplement(g2 - g1)``.
3. A threshold level is then calculated from the DoG image intensity histogram by fitting to a Gaussian. The spot threshold level is then ``B + SpotThreshold * C`` where ``B`` is the offset of the Gaussian, and ``C`` is the FWHM.
4. A distance-transform is computed from the inverted spot mask. 
5. Watershed to separate spots.
  
## References
[1]: https://imagej.net/TrackMate_Algorithms#Spot_features_generated_by_the_spot_detectors




