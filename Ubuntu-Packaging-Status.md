Packaging for Ubuntu uses the `./scripts/create-ubuntu-package.sh` script, which takes the latest [`gtk+3.0`](https://packages.ubuntu.com/search?section=all&arch=any&keywords=gtk%2B3.0&searchon=sourcenames) source package, applies our patches and creates a build on Launchpad for a PPA. 

The original package has limitations for local builds, so Launchpad is used for producing the final packages.

## Versions

| Release   | GTK Version | Branch 
| --------- | ----------- | ------ |
| 20.04 LTS | 3.24.20     | [`backport_ubuntu_focal_3.24.20`](https://github.com/lah7/gtk3-classic/tree/backport_ubuntu_focal_3.24.20)
| 21.10     | 3.24.30     | `master`
| 22.04 LTS | 3.24.30     | `master`


## Notes for 20.04 LTS

Due to differences in GTK versions, a couple of patches needed amending. The branch was created to contain such changes and [fix a build problem](https://github.com/lah7/gtk3-classic/commit/15dc5b2b2c99560fde7046138d91db47d3804fdf).