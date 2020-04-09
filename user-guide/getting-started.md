# User Guide

This document contains instructions for using the CyTo toolbox.

[[_TOC_]]

## Installation

1. Download the latest version from the [Releases page](https://biof-git.colorado.edu/cameron-lab/cyanobacteria-toolbox/-/releases).



All released toolbox versions are available via [Google 
Drive](https://drive.google.com/drive/u/0/folders/1u6vJAxjkEGIhjn-iDMLWqo0iL23ihGDy). 

To install, open the toolbox file (.mltbx) in MATLAB and click 
**Install**. 

To check if the toolbox is installed correctly, open the Add-On Manager: 
In the **Home** tab, select **Add-Ons** > **Manage Add-Ons**. The 
toolbox should be listed. 

### Dependencies 

The following core toolboxes are also required: 

1. Bioformats Image Toolbox 
[[Wiki]](https://biof-git.colorado.edu/core-code/bioformats-image-toolbox/wikis/home) [[Download via Google 
Drive]](https://drive.google.com/drive/u/0/folders/1UBVHdI_D0a51usAEsIbnlYCVCV7KimTX) 
2. Linear Assignment Toolbox 
[[Wiki]](https://biof-git.colorado.edu/core-code/lap-cell-tracker/wikis/home) [[Download via Google 
Drive]](https://drive.google.com/drive/u/0/folders/1rRhFjL__6of-2AQ6GeJMWG25HjyFd3lW) 



## Getting Started

The main CyTracker object is at the main engine of this toolbox. This object contains the code that handles the segmentation, data collection, and interfaces with the tracking code. The following sections will describe the steps to get started using this object.

### Initializing a tracker object

To start tracking cells, create a ``CyTracker`` object by assigning it to a variable:

```matlab
CT = CyTracker;
```

### Tracker settings

You can check the current settings of the object by retrieving the variable:

```matlab
>> CT

CT = 

  CyTracker with properties:

            FrameRange: Inf
           SeriesRange: Inf
           OutputMovie: 1
              UseMasks: 0
              ... %truncated
```



To change the value of a particular setting, simply assign a new value to the object property. For example, to change the ``FrameRange`` to process only frames 1 through 10:

```matlab
>> CT.FrameRange = 1:10;
```

To stop producing output movies:

```matlab
>> CT.OutputMovie = false;
```



#### List of settings

| Property             | Type        | Description                                                  |
| -------------------- | ----------- | ------------------------------------------------------------ |
| ``FrameRange``       | ``numeric`` | List of frames to process. Set to infinity (``Inf``) to process all frames. |
| ``SeriesRange``      | ``numeric`` | List of series to process. Set to infinity (``Inf``) to process all series in the movie. |
| ``OutputMovie``      | ``logical`` | If ``true``, movies showing the segmentation and tracking will be saved. Set to ``false`` otherwise. |
| ``UseMasks``         | ``logical`` | If ``false``, the algorithm will segment the cells. Set to ``true`` if you want to code to use existing masks (must be multi-page TIFF files). The mask files must be named using the following pattern: ``<filename>_<seriesNum>_masks.tif``. |
| ``InputMaskDir``     | ``char``    | If this property is blank (``''``), the program will prompt you to select the folder containing the cell masks. You can also specify the path to the directory. Note: this property is only used if ``UseMasks = true``. |
| ``ChannelToSegment`` | ``char`` or ``numeric`` | Specifies the channel containing cells to segment. The channel can be specified either by position (e.g. ``1``) or by name (e.g. ``BF offset``) |
| ``SegMode``          | ``char``    | Specifies the cell segmentation algorithm to use. Current choices are: ``brightfield``, ``fluorescence``, or ``experimental``. See [Cell Segmentation Algorithms](/user-guide/cell-segmentation-algorithms). |
| ``ThresholdLevel`` | ``numeric`` | Specifies the sensitivity for the cell segmentation algorithm. See [Cell Segmentation Algorithms](/user-guide/cell-segmentation-algorithms). |
| ``MaxCellMinDepth`` |``numeric``|Sets the minimum cell depth for the segmentation modes which use the watershed algorithm to distinguish cell clumps (currently ``brightfield`` and ``fluorescence``). See [Cell Segmentation Algorithms](/user-guide/cell-segmentation-algorithms).|
| ``CellAreaLim`` |``[1x2] numeric``|Specify the ``[min max]`` cell area (in pixels).|
| ``SpotChannel`` |``char`` or ``numeric``|Specifies the channel containing spots to segment (if available). The channel can be specified either by position (e.g. ``2``) or by name (e.g. ``GFP``). If this property is left blank (``''``), then spot detection will not be carried out.|
| ``SpotSegMode`` |``char``|Specifies the spot segmentation algorithm. Current choices are ``localmax``,``diffgaussian`` and``DoG``. ``DoG`` and ``diffgaussian`` are the same. See [Spot Detection Algorithms](/user-guide/spot-detection-algorithms).|
| ``SpotThreshold`` |``numeric``|Specifies the sensitivity for spot detection. See [Spot Detection Algorithms](/user-guide/spot-detection-algorithms).|
| ``SpotBgSubtract`` |``logical``|Specifies whether the spot background should be subtracted (only for ``localmax`` algorithm).|
| ``LinkedBy`` |``char``|Specifies the property used to link cells.|
| ``LinkCalculation`` |``char``|Specifies the calculation algorithm to calculate the linking score.|
| ``LinkingScoreRange`` |``[1x 2] numeric``|Specifies the ``[min max]`` score to link cells.|
| ``MaxTrackAge`` |``numeric``|The number of frames a track can miss before it is stopped.|
| ``TrackMitosis`` |``logical``|If ``true``, the code will look for mitosis events.|
| ``MinAgeSinceMitosis`` |``numeric``|The minimum number of frames after a mitosis event before a new mitosis event can occur.|
| ``MitosisParameter`` |``char``|Specifies the parameter used to determine if mitosis occurred.|
| ``MitosisCalculation`` |``char``|Specifies the calculation algorithm to calculate the mitosis score.|
| ``MitosisScoreRange`` |``[1x2] numeric``|Specifies the ``[min max]`` score to be considered a mitosis event.|
| ``MitosisLinkToFrame`` |``numeric``|Specifies the number of frames to check if a mitosis event occured.|
| ``LAPSolver`` |``char``|Specifies the algorithm used to solve the linear assignment problem. The current available options are ``munkres`` and ``lapjv``.|
| ``EnableParallel`` |``logical``|If ``true``, the processing will be run in parallel. Note: The MATLAB Parallel Processing toolbox must be installed.|
| ``MaxWorkers`` |``numeric``|Specifies the maximum number of workers MATLAB should spawn for the parallel processing. Set to infinite (``Inf``) to use the maximum your computer can handle.|

#### Importing/Exporting settings

The functions ``importOptions`` and ``exportOptions`` can be used to load/save the tracker options. For example, the load an existing settings file:

```matlab
>> importOptions(CT)
```

will cause a dialog box to pop up, prompting the user to select a file to load.

Similarly, to save the current options (a settings file is saved automatically after processing):

```matlab
>> exportOptions(CT)
```

will produce a dialog box to select the location to save the file.

### Processing movies

Once the tracker options have been set, call the function ``process`` on the ``CyTracker`` object.

**Examples:**

Calling the function process without any additional arguments will cause a dialog box to pop up, allowing the user to select the file(s) to process:

```matlab
>> process(CT)
```

Alternatively, supply the filename and output directory path (useful for repeated processing commands):

```matlab
>> process(CT, 'movie.nd2', 'C:\path\to\output')
```



### Using the online help

You can get additional help by using the ``help`` command: ``help CyTracker.<function name>``. For example, to get more information about the ``process`` command:

```matlab
>> help CyTracker.process
 process  Run segmentation and tracking on ND2 files
 
   process(OBJ) will run the segmentation and tracking
   operations using the current settings in CObj. A dialog box
   will appear prompting the user to select ND2 file(s) to
   process, as well as the output directory.
 
   process(OBJ, FILE1, ..., FILEN, OUTPUTDIR) will run the
   processing on the file(s) specified. Note that the files do
   not need to be in the same directory. The output files will
   be written to OUTPUTDIR.
```

