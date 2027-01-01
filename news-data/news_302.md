The D2 project published version 0.12.2 on December 31. The GitHub release notes say the formatter now accepts a directory and walks its subdirectories for .d2 files, skipping hidden entries and symbolic links. Inside a diagrams directory, d2 fmt --check --diff . previews formatting differences without rewriting the files.

This changes how a documentation repository can check formatting in CI. A single directory check can cover newly added diagram files without maintaining a list of paths. If a pipeline also relies on diagrams reached through symlinks or kept in a hidden folder, check that those files are still covered before replacing the old script.

The release also adds migration warnings to d2 validate for cases such as older grid keys and layout settings embedded in diagram sources. Dagre remains the default in 0.12.2, and ELK and TALA are still available. Teams preparing for 1.0 can run validation while keeping the current renderer pinned. Save a rendering of a representative diagram with grids or filters so the eventual upgrade can be reviewed as a visual change as well as a source diff.

https://github.com/d2lang/d2/releases/tag/v0.12.2
