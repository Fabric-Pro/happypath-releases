# HappyPath releases

Install packages for HappyPath. This repository holds only release files. It contains no source code.

## Run HappyPath on your computer

Download the newest package: [happypath-local.tar.gz](https://github.com/Fabric-Pro/happypath-releases/releases/latest/download/happypath-local.tar.gz)

```bash
tar -xzf happypath-local*.tar.gz
cd happypath
./local.sh --help
```

Then follow `README.md` in the package. It covers the GitHub address, the first start, and how to connect your own model server, such as an NVIDIA DGX Spark. The images come from `ghcr.io/fabric-pro/happypath-local` and need no sign-in.

Each release lists `checksums.txt`. Check the download with `sha256sum -c checksums.txt --ignore-missing`.

Documentation: https://factory.happypath.one/docs/
