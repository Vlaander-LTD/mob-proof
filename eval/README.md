# Evaluation image

No evaluation image is available today. The files here (`Dockerfile`, `build-eval.sh`, `entrypoint.sh`)
and `.github/workflows/release.yml` describe how one would be built from the sealed source inside CI; no
release has been made, so no image exists at `ghcr.io/vlaander-ltd/mob-eval`.

If one is published later, it will stop working 30 days after it is built, its symbols will be stripped,
and it will be for evaluation only, not production. A licence is at https://www.vlaander.com/products/mob/.
