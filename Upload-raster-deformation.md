## Upload raster deformation datasets

1. Edit the template, see [`templates/template.defo_raster.json`](https://github.com/mapic/sdk/blob/master/templates/template.defo_raster.json)
```json

{
    // title
    "title" : "Project Title",
    
    // options
    "options" : {

        // type of layer
        "type" : "defo_raster",

        // the date format
        "dateformat" : "YYYYMMDD"
    },

    // datasets for queries
    "datasets" : "/path/to/folder/",

    // mvel dataset, to be displayed
    "mvel_dataset" : "/path/to/file.tif"
}
```

2. Upload the datasets with the command 
```bash
./upload.defo_raster.api.sh templates/template.defo_raster.json
```