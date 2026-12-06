# Changelog

## artesianwells 0.1.1

- Data protection: names of private persons in `abs1_name` are replaced
  by neutral labels (4 rows).
- Data protection: all coordinates are rounded to two decimal places
  (about 1 km).
- The raw file in `data-raw/` is the reduced file. Earlier versions of
  the data were removed from the repository history.
- No rows or columns were added or removed.

## artesianwells 0.1.0

- Initial release to GitHub
- Dataset contains information on 44 artesian well sites across 10
  districts in Malawi
- Includes 29 variables covering:
  - Geospatial coordinates for mapping
  - Water flow measurements (time to fill 20L container)
  - Infrastructure details and well structures
  - Usage patterns and management information
  - Photographic documentation links
- Added comprehensive documentation including:
  - Variable dictionary with descriptions
  - README with usage examples and visualization
  - Roxygen documentation for data access
- Configured pkgdown website with Plausible analytics
- Added GitHub Actions for R CMD checks
- Package meets all openwashdata standards
