### Replace datasets

You can replace datasets in a cube, by using the `./replace_datasets.sh` script with the `replace_datasets.json` configuration:

```json
{
    "folder" : "/home/ftp_globesar/2016_02/",
    "cube_id" : "cube-535a0ec3-8705-4215-8c94-8786b9680598",
    "granularity" : "day",
    "date_format" : "x_x_YYYYMMDD"
}
```


Simply add the `cube_id` for the cube which you would like to replace datasets in, and the folder from which to upload data. The `granularity` option is used when comparing dates of datasets (see below for more info on date parsing). `'day'` is appropriate for daily rasters. The `date_format` corresponds to the pre-defined functions created to parse date strings (see `Date parsing` below). 

**Then run script:**   
`./replace_datasets.sh replace_datasets.json`.


NB: Note that you may have to reload a couple of times in order to get the new datasets showing (work in progress).

To get the `cube_id`:  
![get-cubeid](https://cloud.githubusercontent.com/assets/2197944/15475233/561f349e-2109-11e6-8587-55c3cfb37631.gif)


