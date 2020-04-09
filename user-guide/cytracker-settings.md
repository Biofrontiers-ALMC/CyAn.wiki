# CyTracker Settings

## List of settings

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

## Importing/Exporting settings

The functions ``importOptions`` and ``exportOptions`` can be used to load/save
the tracker options. For example, the load an existing settings file:

```matlab
>> importOptions(CT)
```

will cause a dialog box to pop up, prompting the user to select a file to load.

Similarly, to save the current options (a settings file is saved automatically
after processing):

```matlab
>> exportOptions(CT)
```
will produce a dialog box to select the location to save the file.

[Back to user documentation](contents)