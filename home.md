# CyAn: A MATLAB toolbox for cyanobacteria image analysis

Welcome to **CyAn**, a MATLAB toolbox for segmenting and tracking cyanobacteria
cells!

CyAn is designed to be easy to configure and used for batch processing of
time-lapse images:

```matlab
%Create a new CyTracker object
CT = CyTracker;

%Adjust settings
CT.ChannelToSegment = 'Red';

%Process your files!
process(CT);
```

The CyTo toolbox defines two main classes:
* `CyTracker` - Process, segment, and track cyanobacteria cells in time-laspe
  images
* `DataAnalyzer` - Analyze resulting data

The `DataAnalyzer` class is a subclass of `TrackArray` from the [Linear
Assignment Tracking toolbox](https://biof-git.colorado.edu/biofrontiers-imaging/lap-cell-tracker/wikis/home) and can be used as a
starting template for writing your own data analysis functions.

## Documentation 

+ [Getting started](user-guide/getting-started) - *Installation and basic usage*
+ [Contents](user-guide/contents) - *Complete list of user documentation*
+ [Index](user-guide/index) - *List of all classes, methods, and properties*

## Bug reports and Feature requests

If you encounter any issues or have ideas for new features, please post on the [Issues
Board](https://biof-git.colorado.edu/cameron-lab/cyanobacteria-toolbox/issues)
or send an email to biof-imaging@colorado.edu.

For bug reports, please provide enough details to reproduce the error, including
details of external files used. If possible, please include a minimal example
that produces the error and post that. Please also include the full error message at
the end of the report.

## Contributor Guide

If you are interested in contributing to the toolbox, this section is for you.

* [Developer's Guide](dev-guide)

## License and acknowledging the project

We would appreciate an acknowledgement in your publications or presentations. An
example acknowledgement statement could be:

> This project uses the CyTo toolbox developed by Dr. Jian Wei Tay of the BioFrontiers Advanced Light
> Microscopy Core and the Cameron Lab at the University of Colorado Boulder.

We also ask that you send us an email at biof-imaging@colorado.edu so we can
keep track of usage stats. This helps us in reporting and securing funding for
the facility.