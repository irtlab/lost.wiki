This page describes the Docker-based virtual environment that can instantiate a hierarchy of LoST servers, responders, and publishers. This environment can be used for prototyping, testing, and performance evaluation.

The entire hierarchy is in a model file stored in [data/model.json](https://github.com/irtlab/lost/blob/main/data/model.json). This file represents the single source of truth. All other files (Docker compose file, data to include in Docker containers) are generated from it.

