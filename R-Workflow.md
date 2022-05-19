The R [`targets`](https://docs.ropensci.org/targets/) package is preferred for managing workflows.

Note that using `terra` objects (e.g. SpatVector or SpatRaster) as a target input/output with `targets` will require you to "wrap" the object before saving to and loading from an .rds/.Rdata object. Otherwise an error ("External pointer is not valid") will be raised when trying to read the object back. See [here](https://cran.r-project.org/web/packages/future/vignettes/future-4-non-exportable-objects.html) for more details.

```{r}
library(terra)

v <- terra::vect("ABS_data/ABS_meshblocks/abs_meshblocks_2011_data_provided/MB_2011_NSW.shp")
## wrap to save as an RDS file
v <- terra::wrap(v)
saveRDS(v, "abs_mb11_nsw.rds")

## read back with rast or vect as appropriate
v2 <- terra::vect("abs_mb11_nsw.rds")
```
