# Developer's Guide

If you are wanting to contribute to this project, please review this Guide. If
you are wanting to use the toolbox, please consult the [user
guide](user-guide/getting-started.md) instead.

## Source code

> The source code is managed using Git and hosted on biof-git
>
> `git clone git@biof-git.colorado.edu:cameron-lab/cyanobacteria-toolbox.git`

## Bug Reports and Feature Requests

If you have encountered a problem with the toolbox or have an idea for new
features, please submit a ticket to the [Issue
Tracker](https://biof-git.colorado.edu/cameron-lab/cyanobacteria-toolbox/issues)
or send us a ticket at biof-imaging@colorado.edu.

For bug reports, please provide enough details to reproduce the error, including
details of external files used. If possible, please include a minimal example
that produces the error and post that. Please also include the full error message at
the end of the report.

## Contributing to the project

The recommended way to contribute code to the project is by submitting a [merge
request](https://docs.gitlab.com/ee/user/project/merge_requests/getting_started.html).

1. (Optional but recommended) Check for open issues or open a fresh issue for your feature idea or bug.
2. Create a copy of the project by
   [forking](https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html)
   using the Gitlab interface on the project page.
3. Clone the new repository to your local computer
   ```git
   git clone <SSH Key>
   ```
4. Checkout the development branch

   ```git
   git checkout development
   ```
5. Switch to a new working branch. You can name it whatever you like.

    ```git
    git checkout -b my-new-feature
    ```

6. Add your code.
7. Write a test showing that the bug was fixed or that the feature works as
   expected.
8. Once everything is working as expected, add the files and commit to your
   local repository.

   ```git
   git add -A
   git commit -m 'Fixed an incorrectly named variable in function()'
   ```

   Please help us understand what you have changed by writing a descriptive
   title. If your changes are more extensive, please add a detailed message by
   running a full commit instead.

   ```git
   git add -A
   git commit
   ```
9. Push your changes to the forked repository

   ```git
   git push origin my-new-feature
   ```
10. Submit a merge request to the `dev` branch. A maintainer will then review the
   code and merge it with the main code if accepted.

## Documenting new features

If you are adding a new feature (e.g. a new method or function), please add
help documentation using [MATLAB's help
formatting](https://www.mathworks.com/help/matlab/matlab_prog/add-help-for-your-program.html).
This documentation will be used to generate corresponding help documents in the wiki.

### Adding new segmentation code

In general, new segmentation code should only be added to this project if the
code has been tested and found to be of use in multiple projects. Otherwise, the
code likely belongs in its own project repository.

When adding new segmentation code, you must document how the algorithm works on
the [cell segmentation algorithms] page.

## Maintainer's guide

This section is for maintainer's of the project.

### Branch organization

We use the [Gitlab flow](https://docs.gitlab.com/ee/topics/gitlab_flow.html)
model to organize the repository. In short, all development occurs on the main
`dev` branch and new feature branches are merged by maintainters into `dev`.
Once enough changes have accumulated, we will create a new release that merges
`dev` into the `master` branch.

### Semantic versioning

Version numbers are created using the [semantic versioning](https://semver.org/)
specification. Version numbers are `MAJOR.MINOR.PATCH`. 

* `MAJOR` versions are incompatible with previous major versions.
* `MINOR` versions are backwards compatible with previous versions.
* `PATCH` versions are for backwards compatible bug fixes.

### Deprecation policy

As the code grows, functions and properties will become deprecated to keep the
codebase tidy. When deprecating functions and properties, we will keep
compatibility for a major version.

Example workflow for deprecating a function/property:

* Function is deprecated in version 1.5.0 but is made backwards compatible
* Warnings are issued in all following versions 1.x.x
* Functionality and warnings are removed in the next major version release 2.0.0

### Toolbox directory structure

The toolbox is structured following the Best Practices outlined in this [Mathworks Blogs post](http://blogs.mathworks.com/developer/2017/01/13/matlab-toolbox-best-practices/).

The main toolbox files are in `/tbx/bfimage`. Any supporting documentation (including MATLAB examples) are in `/tbx/docs/`.

The `/local` folder is used to hold data that will not be synced to the repository (i.e. ND2 files for testing).

### Building the toolbox

1. Load `build/CyTrack.prj` in MATLAB's Toolbox Packager tool.
2. Check that the toolbox folder is set to `tbx/`. Check that the folder icon
   appears next to the selected directory name. If not, remove the directory
   (`-` icon), then re-add.
3. Check that the **`tbx/` directory and all subfolders** are on the MATLAB path
4. Under Requirements, make sure all external files are **unchecked**.
5. Under 'Install Actions', make sure that the following folders are present in the 'MATLAB Path' frame:

        <Toolbox Folder>
        <Toolbox Folder>/cybox

    If these folders are missing, check that the `/tbx` folder and its subfolders are added to the path, then click on 'Reset to the current MATLAB path'.

6. Click on the 'Package' button on the toolbar.

7. To test the package, remove the `/tbx` folder and all its subfolders from the
   MATLAB path. Then re-run the tests as described below.

### Tests

To ensure compatibility, there are a number of tests that are included in the folder.

To run these tests, use

    runtests('testing')
  
This project also uses [tags](https://www.mathworks.com/help/matlab/matlab_prog/tag-unit-tests.html) to group tests into different categories. For more details, consult the Developer's Guide of the Wiki.

> Please note: If you are intending to contribute code to the project, all tests have to be passed before the merge request can be approved.


### Creating a release

Release procedures:

1. Check that all tests are running
2. Check that all new methods and properties are properly documented
3. Check that the wiki is up to date
4. Merge the `dev` branch with `master`

  ```git
  git checkout master
  git merge dev
  ```
5. Resolve any conflicts
6. Update the Toolbox Project file (*.prj) in the `build` folder:
   1. The toolbox folder should be set to `tbx/`.
   2. Increment the version number.
   3. Check that MATLAB path only contains entries starting with `<Toolbox
      Folder>`. This avoids unexpected external files to be included.
   4. Check that there are no external files or Java JAR files included.
   5. Update the Platform and Release Compatibility fields as necessary.
   6. Package the toolbox and check that the code runs as expected.
7. Add all files and commit to master

   ```git
   git add -A
   git commit -m "Updated build to v1.x.x"
   ```

8. Create a new tag

   ```git
   git tag -a "v1.x.x" -m "Date of release"
   ```
  
9. Push both the repository and the tag

   ```git
   git push origin master
   git push --tags
   ```
10. Create a [Release](https://docs.gitlab.com/ee/user/project/releases/) on
    Gitlab:
    1. Go to **Repository** > **Tags** and select **Edit Release Notes** (pencil
       This is not optional, it is how Gitlab creates releases.
    2. Write the release notes. This should be bulleted list with short tags,
       e.g.
       ```markdown
       * **New:** New features
       * **Fixed:** Fixed bugs
       * **Improvement:** Making something user friendly/more accurate
       ```
    3. Upload the packaged toolbox (*.mltbx).
    4. Save changes. The new release should now appear under **Project
       Overview** > **Releases**.