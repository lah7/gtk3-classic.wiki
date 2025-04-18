`quilt` is used for managing multiple patches. Here's a rough guide on using it.

## Prerequisites

1. Clone this repository

    ```bash
    git clone https://github.com/lah7/gtk3-classic
    cd gtk3-classic
    ```

1. Download and extract GTK's source code

    ```bash
    source PKGBUILD
    wget "https://gitlab.gnome.org/GNOME/gtk/-/archive/$_gtkver/gtk-$_gtkver.tar.gz"
    tar -xzf gtk-$_gtkver.tar.gz
    ```

1. Tell `quilt` where the patches are stored

    ```bash
    cd gtk-*/
    export QUILT_PATCHES=../
    ```

## New Patch

1. Apply all existing patches first

       quilt push -a

1. Create the patch - see existing patches for suggested naming convention.

       quilt new name_of_new.patch

1. Tell `quilt` which file(s) you wish to change.

       quilt add gtk/gtkentry.c

1. Modify the file(s)

1. Confirm the diff looks good

       quilt diff

1. Save the patch

       quilt refresh

1. If this is to be proposed to our repository: Use `git` to commit, push to your fork and open a pull request.

## Edit Patch

1. Repeat this command until you reach the desired patch to modify.

       quilt push name_of_patch.patch

    To visualise where you are in the series:

       quilt series

1. Modify the source code with the desired changes

1. Save the changes

       quilt refresh

1. If this is to be proposed to our repository: Use `git` to commit, push to your fork and open a pull request.


## Cheatsheet

1. Unpatch everything in source code

       quilt pop -a

1. Patch everything in source code

       quilt push -a

1. List all patches and current patch

       quilt series

1. Refresh current patch. Useful for different GTK versions, but watch out for "fuzzy" changes as they could potentially be lost.

       quilt refresh


## Further Reading

* [Quilt Manual](https://linux.die.net/man/1/quilt)
* [Debian's "Using Quilt"](https://wiki.debian.org/UsingQuilt)