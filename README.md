# dwg2geo <img src="man/figures/logo.svg" align="right" height="139" alt="dwg2geo hex logo" />

<!-- badges: start -->
[![CRAN status](https://www.r-pkg.org/badges/version/dwg2geo)](https://CRAN.R-project.org/package=dwg2geo)
[![R-CMD-check](https://github.com/milkway/dwg2geo-r/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/milkway/dwg2geo-r/actions/workflows/R-CMD-check.yaml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://milkway.github.io/dwg2geo-r/LICENSE.html)
[![Website](https://img.shields.io/badge/pkgdown-milkway.github.io%2Fdwg2geo--r-8A2BE2.svg)](https://milkway.github.io/dwg2geo-r/)
<!-- badges: end -->

Convert engineering **DWG drawings to auditable GeoJSON** from R, with no CAD
software, LibreDWG, or GDAL required. dwg2geo wraps the pure-Rust
[dwg2geo](https://github.com/milkway/dwg2geo) conversion core as a native
extension. The DWG file format itself is read by
[acadrust](https://github.com/hakanaktt/acadrust), a third-party Rust library
by Hakan AK (MPL-2.0) that dwg2geo builds on; see
[License and credits](#license-and-credits).

What dwg2geo adds on top:

- every feature carries resolved CAD style metadata (`layer`, `color_rgb`,
  `color_index`, `linetype`, `lineweight_mm`, text properties);
- skipped and failed entities are **reported with reasons**; nothing is
  silently dropped;
- the output is **deterministic**: the same bytes always produce
  byte-identical GeoJSON on a given platform;
- coordinates stay in the drawing's local system, and the package **never
  guesses a CRS**. Georeferencing is explicit and in your hands.

## Installation

``` r
# released version, from CRAN (binaries for macOS and Windows; installing
# from source, as on Linux, needs Rust >= 1.85: https://rustup.rs)
install.packages("dwg2geo")

# development version (always built from source, so it needs Rust too)
pak::pak("milkway/dwg2geo-r")
```

## Usage

``` r
library(dwg2geo)

result <- dwg_convert("drawing.dwg")
#> ℹ Converting 'drawing.dwg' (9.0 MB)...
#> ✔ Converted 11781 features from 2793 model-space entities.
#> ! Skipped 145 entities; see `$skipped` for reasons.

result
#> ── dwg2geo conversion ──────────────────────────────
#> • 11781 features from 2793 model-space entities
#> • source SHA-256: "1b8555f87365"…
#> • bbox (local units): [247024.4, 7398959] – [248911, 7400880]
#> ── Converted ──
#> # A tibble: 11 × 3
#>    entity_type count reason
#>    <chr>       <int> <chr>
#>  1 ARC          1839 <NA>
#>  2 CIRCLE        937 <NA>
#> # …

result$skipped
#> # A tibble: 4 × 4
#>   entity_type reason                              count sample_handles
#>   <chr>       <chr>                               <int> <list>
#> 1 ATTDEF      attribute definition template; …       46 <chr [10]>
#> # …
```

### Georeference with sf

The GeoJSON keeps the drawing's local coordinates. Read it as an
[sf](https://r-spatial.github.io/sf/) object, set the CRS you *know* the
drawing uses, and reproject:

``` r
library(sf)

shapes <- dwg_convert("drawing.dwg") |>
  dwg_as_sf() |>
  st_set_crs(31983) |>       # SIRGAS 2000 / UTM 23S: you must know this
  st_transform(4326)

plot(shapes["layer"])
```

## Why fail closed on CRS?

A DWG can be drawn in SIRGAS 2000 / UTM, a local engineering grid,
millimetres, or arbitrary coordinates. GeoJSON that merely copies CAD
coordinates can be syntactically valid while geographically wrong, so
dwg2geo always returns local coordinates and leaves the CRS decision to
you, explicitly.

## The dwg2geo family

The same audited core is available everywhere:
[CLI + Rust crate](https://github.com/milkway/dwg2geo) ·
[npm (WebAssembly)](https://www.npmjs.com/package/dwg2geo) ·
[PyPI](https://pypi.org/project/dwg2geo/) ·
[browser app](https://milkway.github.io/dwg2geo-app/) (upload a DWG and see
it on a map, entirely client-side).

## License and credits

MIT © André Leite (see `LICENSE`). The bundled dwg2geo conversion core is
MIT, by the same authors.

The package bundles and statically links third-party code, which remains the
copyright of its authors:

- [acadrust](https://github.com/hakanaktt/acadrust) by Hakan AK reads the DWG
  format. It is distributed under the
  [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/) and used
  unmodified; its source is included in the source package
  (`vendor/acadrust` inside `src/rust/vendor.tar.xz`) and available from
  [crates.io](https://crates.io/crates/acadrust) and its repository.
- The other Rust crates the core depends on are vendored in the same archive.
  Most are used under the MIT license; a few are available only under
  Apache-2.0, BSD-3-Clause or Unicode-3.0.

[`inst/AUTHORS`](https://github.com/milkway/dwg2geo-r/blob/main/inst/AUTHORS)
lists every bundled crate with its version, license and copyright holders, and
[`inst/COPYRIGHTS`](https://github.com/milkway/dwg2geo-r/blob/main/inst/COPYRIGHTS)
reproduces the MPL-2.0 text and the notices of the crates that are not under
MIT.

dwg2geo is not affiliated with, sponsored by or endorsed by Autodesk, Inc. or
by the acadrust project. DWG and AutoCAD are trademarks of Autodesk, Inc.
