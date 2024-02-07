This page describes the Docker-based virtual environment that can instantiate a hierarchy of LoST servers, responders, and publishers. This environment can be used for prototyping, testing, and performance evaluation.

The entire hierarchy is described by a model stored in [data/model.json](https://github.com/irtlab/lost/blob/main/data/model.json). This file represents the single source of truth. All other files (Docker compose file, data to include in Docker containers) are generated from it. The model file consists of a hierarchy (tree) of records. Each record is a JSON object with a few attributes. If a record has children records, as is the case for the root or US servers, for example, then the record has a property called "children", for example:
```json
{
    "$port"      : 5000,
    "server"     : true,
    "$path"      : "root",
    "loadShapes" : "data/world/*.geojson",
    "children"   : {
        "United States": {
            "children": {
                "New York": {
                    "server" : true,
                    "osmId"  : "relation/61320",
                    "$path"  : "ny"
                },
            }
        }
    }
}
```
Property names starting with $ represent attributes that have automatically generated values. For example, the property `$port` will be set to a unique port number if not defined in a record. Some properties are inherited from parents if not defined in a record. For example, the property "server" will be implicitly set to `true` in the "United States" record because the parent (root) server has it set to `true`.

The following properties are supported:

| Name       | Inherited | Type    | Description                                                       |
|------------|-----------|---------|-------------------------------------------------------------------|
| $port      | No        | number  | Automatically generated unique port number the container can bind |
| server     | Yes       | boolean | true if this is a LoST server, false otherwise                    |
| $path      | No        | string  | Path to the container from the root                               |
| loadShapes | Yes       | string  | A glob pattern of .geojson files to load into the server          |
| children   | No        | object  | A dictionary (object) of children objects                         |
| profile    | Yes       | string  | A profile to apply to the generated docker compose service        |


