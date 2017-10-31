**Table of contents**

[[_TOC_]]

## Installing the toolbox

Full instructions and download links for installing the toolbox can be found on the [downloads page](downloads.md).

## Using the toolbox

### Glossary

The code is written using object-oriented programming in MATLAB ([here's a quick overview](getting-started/overview-of-object-oriented-programming)).

The following is a glossary of terms that you might find useful.

**Class**: The class refers to the type of the object. A class is defined by the m-file with the same name.

**Object**: Refers to a specific realization of a class. An object is created by assigning a variable to a class (e.g. ``trackObject = TrackData``).

**Property**: An object contains properties, which are variables which hold data specific to that object.

**Method**: An object contains methods, which are functions that operate on it.

### Tracking code

Instructions for using the tracking code will be available at a later date. Currrently, the code is not exactly in a user-friendly format.

### Working with tracked data

#### Loading the MAT-file
Tracked data will be saved as a MAT-file. You can load the file by navigating to the folder where the file is saved, and double-clicking the file in the **Current Folder** panel.

The output of the **Command Window** will look like:
```matlab
>> load('MOVIE_10min_561_series2.mat')
```

In the **Workspace** panel, you should see a variable called ``trackArray`` with a class of ``TrackDataArray``.

#### Getting a track

Currently, the best way to determine which track to look at is to view the corresponding movie. The numbers in the movie should correspond to the track index.

To get the data for track ``I``, enter the following command in the **Command Window**:
```matlab
trackData = trackArray.getTrack(I)
```

**Example:**
```matlab
>> track9 = trackArray.getTrack(9)

track9 =

  TrackData with properties:

              Data: [1×12 struct]
         MotherIdx: NaN
      DaughterIdxs: [12 13]
    TrackDataProps: {35×1 cell}
        FirstFrame: 1
         LastFrame: 12
         NumFrames: 12
```
#### Understanding the track information

The following table explains the properties of the ``TrackData`` object

| Property          |  Description                                                                             |
|-------------------|------------------------------------------------------------------------------------------|
| Data              |  Contains tracked data (see below)                                                       |
| MotherIdx         |  Index of mother cell. Will contain a number if the cell divided, or NaN otherwise       |
| DaughterIdxs      |  Index of daughter cells. Will contain two numbers if the cell divided, or NaN otherwise |
| TrackDataProps    |  List of properties that were tracked in the movie (see below)                           |
| FirstFrame        |  Frame number when this track was started                                                |
| LastFrame         |  Frame number when this track was stopped                                                |
| NumFrames         |  Number of frames                                                                        |

The actual tracked data is in a ``struct`` in the ``Data`` property. To get a list of properties, look at the ``TrackDataProps`` property:

```matlab
>> track9.TrackDataProps

ans =

  35×1 cell array

    {'Area'           }
    {'Centroid'       }
    {'MajorAxisLength'}
    {'MinorAxisLength'}
    {'PixelIdxList'   }
    {'channel1'       }
    {'channel2'       }
    {'channel3'       }
    ... %Truncated
```

Note: For the spectral image, the channels correspond to:
```matlab

  Columns 1 through 7

    {'651'}    {'653'}    {'656'}    {'658'}    {'660'}    {'663'}    {'665'}

  Columns 8 through 14

    {'668'}    {'670'}    {'672'}    {'675'}    {'677'}    {'680'}    {'682'}

  Columns 15 through 21

    {'684'}    {'687'}    {'689'}    {'692'}    {'694'}    {'696'}    {'699'}

  Columns 22 through 28

    {'701'}    {'703'}    {'706'}    {'708'}    {'711'}    {'713'}    {'715'}

  Columns 29 through 30

    {'718'}    {'720'}
```

#### Getting data

To get data apart from intensity values (e.g. ``Area``), use the dot operator (``.``) and concatenate using square brackets(``[`` and ``]``).

**Example: Get area data**
```matlab
>> area = [track9.Data.Area]

area =

   475   503   511   533   545   568   579   613   635   667   704   731
```

To get intensity data, you have to use a ``for`` loop (**Note:** This syntax will be changed in a later version to be more user-friendly):

**Example: Get intensity from channel 15 (684nm)**

```matlab
>> for ii = 1:track9.NumFrames
    channel15(ii) = track9.Data(ii).channel15.TotalIntensity;
end
>> channel15

channel15 =

       44305       47544       47609       48335       48211       49175       47380       49085       49710       51480       53146       54830
```

**Example: Calculating ratios**

To calculate intensity ratios, you can collect multiple channels at once, then use the element-wise division operator (``./``).

```matlab
>> for ii = 1:track9.NumFrames
    channel15(ii) = track9.Data(ii).channel15.TotalIntensity;
    channel1(ii) = track9.Data(ii).channel1.TotalIntensity;
end
>> ratio = channel1 ./ channel15
ratio =

    1.9075    1.8142    1.7509    1.7980    1.8141    1.7538    1.7537    1.7124    1.7148    1.6527    1.6633    1.6269
```

### Plotting data

Use MATLAB's ``plot`` function to plot the data.

**Example:**

```matlab
>> plot(ratio)
>> xlabel('Frames')
>> ylabel('Ratio')
```

![](/img/ratioExample.png)
