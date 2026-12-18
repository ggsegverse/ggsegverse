# ggsegverse 0.0.1.9006

* `library(ggsegverse)` attaches the core packages (ggseg.formats, ggseg,
  ggseg3d, ggseg.meshes, ggplot2) at coherent versions, and prints a startup
  banner. Set `options(ggsegverse.quiet = TRUE)` to suppress it.

* `ggseg_atlas_repos()`, `install_ggseg_atlas()`, `install_ggseg_atlas_all()`
  and `installed_ggseg_atlases()` discover and install atlas packages from the
  ggsegverse r-universe.

* `ggsegverse_packages()`, `ggsegverse_deps()`, `ggsegverse_sitrep()` and
  `ggsegverse_update()` report and refresh core package versions.

* `ggsegverse_conflicts()` reports masking between core packages and other
  attached packages, ignoring re-exports of the identical object.

* Requires R >= 4.2, the floor of S7.
