The docker compose stack will build a custom image and include things like `ffmpeg`, `x264`, `x265` and others.  You can extend the configuration to include additional RPMs if you need to.  This allows you to incorporate tools like `ccextractor` within your image.  The build file you can modify is located at `./Dockerfile`.

One you make your changes to the Dockerfile, run `make build` to rebuild the docker image.  To start with your changes, run `make up` to bring up the container.

Similarly, to extend the Elasticsearch image, edit the `es/Dockerfile` file to include more packages or setup instructions. Build elasticsearch `make build` and bring it up: `make up`.

## Extend

The upstream Nuxeo Docker image has several additional features to bake in existing packages.  Please see the upstream image README at: https://github.com/nuxeo/nuxeo/tree/master/docker