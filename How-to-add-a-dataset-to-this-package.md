1. Clone the repository to your computer.
2. Store the original data from the [GeoDa data site](https://geodacenter.github.io/data-and-lab/) as a .shp file (or other raw spatial data format) in `data-raw`.
3. Create a new cleaning script in `data-raw` called `clean-XXX.R`. You can copy one of the existing scripts. Make sure to save an sf object in the `data` folder using the `usethis::use_data()` function in the script.
5. Create a new documentation script in the `R` folder called the name of the dataset, ie `nyc.R`. Follow the same format as one of the existing scripts in `R`. You can look up information about the projection/EPSG code included with the dataset at [this link](https://www.spatialreference.org).
6. Run `devtools::document()` to change the R file into an .Rd file that's stored in the `man` folder.
7. Run `devtools::install()` to build the package and restart R. Check that `nyc` and `?nyc` both work. You added a new dataset to the package!
8. Run `pkgdown::build_site()` to build the package website from the new documentation.
8. Add, commit and push your changes.