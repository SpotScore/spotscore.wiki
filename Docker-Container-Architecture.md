## Docker Container Architecture

1. SpotScore application that provides the API is intended to run behind Nginx reverse proxy container.
2. SpotScore application itself runs in container that has installed Node.js v4.
3. Data is handled by PostgreSQL with PostGIS and Hstore extensions.

[![Iteration 1 containers](https://dl.dropboxusercontent.com/u/2060778/spotscore-docker-1.svg)](https://dl.dropboxusercontent.com/u/2060778/spotscore-docker-1.svg)