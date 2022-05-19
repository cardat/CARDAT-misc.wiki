The packages `sf` (vector data) and `stars` (raster data) replace and are preferred to `sp` and `raster` respectively, though some packages may still require the use of `sp`/`raster`. `terra` also handles both vector and raster data and geoprocessing.

Links:
* [Introduction to mapping with `sf` & Co.](https://statnmap.com/2018-07-14-introduction-to-mapping-with-sf-and-co/)
* [How `raster` functions map to `stars` functions](https://r-spatial.github.io/stars/articles/stars6.html)
* [Comparison of `terra` and `stars` packages](https://www.seascapemodels.org/rstats/2021/06/01/STARS.html)
* [Progress in the R ecosystem for representing and handling spatial data](https://link.springer.com/article/10.1007/s10109-020-00336-0)

# Geoprocessing
## Rasterisation
`terra::rasterize` is most efficient, far faster than `raster::rasterize`.

## Extraction

Points: `terra::extract` is faster than `raster::extract`
Polygons: `exactextractr::exact_extract` is faster than `terra::extract` for larger numbers of polygons, but requires one to use `raster` and `sf` objects. (See more [here](https://tmieno2.github.io/R-as-GIS-for-Economists/extract-speed.html#polygons-exact_extract-terraextract-and-rasterextract).)

Notes for extraction functions:
* `exactextractr::exact_extract(r, sf, fun = "mean")` is equivalent to `terra::extract(r, v, fun = "mean", exact = TRUE)` (difference of 0.002% roughly)
* `terra::extract` has a `weights` argument (uses approximate area weighting) and an `exact` argument (uses exact area weighting) - it will use approximate area weights if you set both `weights` and `exact` to TRUE.
* `terra::extract` does not warn you if your raster and vector are not of the same CRS, whereas `exactextractr:exact_extract` will automatically transform vector to the raster's CRS if possible