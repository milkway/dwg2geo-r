## Update

This release upgrades the embedded (vendored) Rust conversion core from
dwg2geo 0.2.3 to 0.2.7 (bug fixes in curve sampling and degenerate
geometries, and a bound on block-reference expansion for malformed
drawings), and credits the bundled third-party 'acadrust' crate and the
authors of all vendored crates (`Authors@R`, `Copyright`, `inst/AUTHORS`,
`inst/COPYRIGHTS`). No R-facing API changes.

## R CMD check results

0 errors | 0 warnings | 0 notes (R CMD check --as-cran on the built tarball,
R 4.6.0, macOS aarch64), apart from a local-only NOTE that the installed
HTML Tidy is too old to validate the HTML manual.

The "possibly misspelled" word in the DESCRIPTION, "Auditable", is a
correctly spelled English word (the package's key feature is an audit
report of every converted, skipped, and failed entity).

## Tarball size

The source tarball is ~9.4 MB because all Rust crate dependencies are
vendored (src/rust/vendor.tar.xz), as the CRAN policy for offline Rust
builds requires; most of that is the platform API binding crates
(windows-sys, linux-raw-sys, libc) needed to compile on CRAN's own
builders.

## Rust

The package compiles a Rust static library (SystemRequirements: Cargo,
rustc >= 1.85), following the CRAN "Using Rust" policy: all crate
dependencies are vendored in src/rust/vendor.tar.xz, the build runs
offline with at most 2 jobs, and cargo/rustc versions are reported at
build time.
