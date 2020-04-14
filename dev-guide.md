# Developer's Guide

If you are wanting to contribute to the CyAn project, please review this Guide. If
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
 
 To contribute to this project, you should know how to use Git.

### Branch organization

We use a simple branch organization based of [Gitlab
Flow](https://docs.gitlab.com/ee/topics/gitlab_flow.html). The repository only
contains two branches:
* `master` - Stable code that is packaged into a MATLAB toolbox
* `dev` - Latest code but some functionality might be broken

### Workflow

1. Clone the repository to your computer
   ```git
   git clone git@biof-git.colorado.edu:cameron-lab/cyanobacteria-toolbox.git
   cd cyanobacteria-toolbox
   ```
2. Checkout the development branch
   ```git
   git checkout dev
   ```
3. Create a new local feature branch. You should name the branch with a
   title that describes the new changes or fixes you are trying to make

    ```git
    git checkout -b my-new-feature
    ```
4. Write your code
5. Test, test, test.
6. Once everything is working, add the files and commit to your local
   repository.
   ```git
   git add -A
   git commit -m 'Fixed an incorrectly named variable in function()'
   ```
   Please help us understand what you have changed by writing a descriptive
   title. 
   
   If your changes are more extensive, please add a detailed message by
   running a full commit instead.
   ```git
   git add -A
   git commit
   ```
7. Merge your local branch with `dev`
   ```git
   git checkout dev
   git pull
   git merge my-new-feature
   ```
8. Resolve any conflicts
9. If you are not a maintainer of the project, you will need to create a new
    merge request. Please review [this
    page](https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html)
    for more information.

    If you are a maintainer, you should then merge the `dev` branch with
    `master`. Please see the [Maintainer's Guide](maintainers-guide) for details
    including items to check, packaging the toolbox, and creating a release.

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