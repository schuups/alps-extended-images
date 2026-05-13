# Build command example

Tested in `clariden`:

```sh
podman build --format=docker \
    --build-arg BASE_IMAGE=nvcr.io/nvidia/vllm:26.04-py3 \
    -f Containerfile \
    -t docker.io/schups/alps-vllm:ngc-26.04-py3 .
```