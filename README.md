[![CI](https://github.com/Sentieon/sentieon-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/Sentieon/sentieon-cli/actions/workflows/ci.yml)

# Building multiARCH container

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg SENTIEON_VERSION=202503.05 \
  --build-arg SENTIEON_ARM64_URL='https://s3.amazonaws.com/sentieon-release/software/arm-sentieon-genomics-202503.05.tar.gz' \
  --build-arg VCS_REF=$(git rev-parse --short HEAD) \
  --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ') \
  -t 480810437598.dkr.ecr.ap-south-1.amazonaws.com/sentieon-cli:latest \
  --push .

## Official sentieon packages

arm - https://s3.amazonaws.com/sentieon-release/software/arm-sentieon-genomics-202503.05.tar.gz

x86 (amd64) - https://s3.amazonaws.com/sentieon-release/software/sentieon-genomics-202503.05.tar.gz

## Sentieon CLI

A command-line interface for the Sentieon software

## Install using pip (recommended)

Install the sentieon-cli into your python environment with `pip`:
```sh
pip install sentieon_cli
```

## Install with docker/podman

Install the sentieon-cli through a container image:
```sh
docker pull sentieon/sentieon-cli:latest
docker run --rm -v "$PWD:/data" -w /data \
    sentieon/sentieon-cli:latest \
    sentieon-cli dnascope-pangenome --help
```

## Installation with Poetry

Create a new python virtual environment for the project, if needed:
```
# Create a new venv, if needed
python3 -m venv /path/to/new/virtual/environment/sentieon_cli

# Activate the venv
source /path/to/new/virtual/environment/sentieon_cli/bin/activate
```

`sentieon-cli` uses [poetry](https://pypi.org/project/poetry/) for packaging and dependency management. Initially, you will need to install poetry:
```
pip install poetry
```

Clone this repository and cd into the root directory:
```
git clone https://github.com/sentieon/sentieon-cli.git
cd sentieon-cli
```

Use poetry to install the `sentieon-cli` into the virtual environment:
```
poetry install
```

You can then run commands from the virtual environment:
```
sentieon-cli ...
```

## Global arguments
The `sentieon-cli` supports the following global arguments:
- `--verbose` (`-v`): verbose logging. This is the default.
- `--quiet` (`-q`): only log warnings and errors.
- `--debug` (`-d`): debugging mode for more verbose logging. Takes precedence over `--verbose` and `--quiet`.

## Logging
Each run writes its log files to a directory next to the output VCF, named after the output file with the `.vcf.gz` suffix replaced by `_logs`, so `sample.vcf.gz` produces `sample_logs/`. The directory records the invocation in `command.txt`, the pipeline's own messages in `run.log`, and the output of each tool under `task_logs/`. Run metrics are also written as tab-separated tables for analysis: `process_metrics.txt` (one row per process, with its CPU time, peak memory and exit code) and `job_metrics.txt` (one row per pipeline job). Every pipeline accepts a `--log_dir` argument to write these files elsewhere. Rerunning a pipeline with the same output overwrites the logs of the previous run.

## Supported pipelines
- [**DNAscope**](https://support.sentieon.com/docs/sentieon_cli/#dnascope) - DNAscope pipeline implementation for germline SNV and indel calling from short read data.
- [**DNAscope LongRead**](https://support.sentieon.com/docs/sentieon_cli/#dnascope-longread) - DNAscope LongRead pipeline implementations for germline SNV and indel calling from long read data.
- [**DNAscope Hybrid**](https://support.sentieon.com/docs/sentieon_cli/#dnascope-hybrid) - DNAscope short-long-hybrid pipeline.
- [**DNAscope Pangenome**](https://support.sentieon.com/docs/sentieon_cli/#dnascope-pangenome) - DNAscope pangenome alignment and variant calling. Our recommended pipeline for short-read small variant calling.

## License
Unless otherwise indicated, files in this repository are licensed under a BSD 2-Clause License.
