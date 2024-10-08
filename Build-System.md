## How it originally worked

- If an Anki employee wanted to build `victor`, they'd run `./project/victor/build-victor.sh -c Release` on their x86_64 Mac.
- `build-victor.sh` checks for build dependencies, invokes a set of Python 2 scripts to download these dependencies, invokes another Python script to make sure the animations are encoded (flatc), then invokes cmake and starts actually building the software.
- `dependencies.py` looks at the `DEPS` file in the root of the repo to know what it needs to get. If the dependencies are already there, it won't try to fetch them again.
- `build-victor.sh` would also invoke `fetch-build-deps.sh`, which downloads Go 1.11, CMake 3.9.6, and a `vicos-sdk` for the correct platform.
  - `vicos-sdk` contains the toolchain and Vector sysroot.
  - `boko3` would be used to fetch `vicos-sdk` from an S3 bucket.
- Most of the stuff in `DEPS` was deprecated by the time of Anki's end. `dependencies.py` still only really exists to fetch animation and audio assets and encode them.
  - Animation and audio assets are placed in `(repo)/EXTERNALS`; `vicos-sdk`, CMake, Go, and the WWise SDK are placed in `~/.anki`.
- The build system was designed to run on macOS High Sierra and Ubuntu 16.04, and was only really designed to work in Anki's internal network only.
  - `ankicore.com` was a domain registered on their network only, and pointed to an internal server (referenced as "the box").

## What I did

- I added a `(repo)/wire` folder. This contains `build.sh`, which fetches the dependencies from git repos rather than from S3 buckets, then invokes build-victor.sh.
- `build.sh` will still only work in an Ubuntu 16.04-era environment, so I also modified the `(repo)/docker` folder to include an ubuntu:xenial Dockerfile for building. This can be invoked with either `./docker/build-v.sh` or `./wire/build-d.sh`.
- Since `build.sh` fetches the dependencies before running `build-victor.sh`, `build-victor.sh` won't try to fetch them. So, you can disregard ALL of the dependencies code in the victor repo.


