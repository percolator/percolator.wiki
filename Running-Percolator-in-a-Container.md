Percolator is available as ready‑to‑run containers through the GitHub Container Registry (GHCR), enabling:

* **Isolation** - avoid conflicts with your system environment,
* **Reproducibility** –  lock your workflow to a specific Percolator version for consistent results,
* **Portability** –  run seamlessly across local machines or HPC clusters.

---

## 1. Find the container for the Percolator version you need

All Percolator containers are hosted on GHCR:

```text
ghcr.io/percolator/percolator
```

See all available tags at
[https://github.com/percolator/percolator/pkgs/container/percolator](https://github.com/percolator/percolator/pkgs/container/percolator).

> **The commands below assume that you need to use the `master` tag.**  
> Replace `master` with any tag you need (e.g., `branch-3-07`).

---

## 2. Run Percolator

You can run Percolator with **Docker** (standard on local machines, requiring background daemon), **Podman** (a lightweight, daemonless alternative to Docker), or **Apptainer** (formerly Singularity, dominant on HPC clusters). On most clusters, only Apptainer is allowed.

When running Percolator, you need to bind a host directory into the container so that it can access your data. In the commands below, the host directory `/data` is binded to `/work` inside the container.

### A. Docker

```bash
docker run --rm -v /data:/work ghcr.io/percolator/percolator:master percolator /work/pin.tsv
```

### B. Podman

```bash
podman run --rm -v /data:/work ghcr.io/percolator/percolator:master percolator /work/pin.tsv
```

### C. Apptainer

```bash
# One‑time setup: convert the image to a self‑contained SIF
apptainer build percolator.sif docker://ghcr.io/percolator/percolator:<tag>
# Run
apptainer exec -B /data:/work percolator.sif percolator /work/pin.tsv
```

---
## 3. Try Percolator with a demo dataset

### Step 1. Download the example input

```bash
mkdir -p "$HOME/percolator_data"
curl -L -o "$HOME/percolator_data/percolatorTab.txt"   https://raw.githubusercontent.com/percolator/percolator/master/data/percolator/tab/percolatorTab
```

### Step 2. Run the demo (choose one)

```bash
# Docker
docker run --rm -v "$HOME/percolator_data":/work percolator:master percolator /work/percolatorTab.txt
```

```bash
# Podman
podman run --rm -v "$HOME/percolator_data":/work percolator:master percolator /work/percolatorTab.txt
```

```bash
# Apptainer
apptainer exec -B "$HOME/percolator_data":/work percolator.sif percolator /work/percolatorTab.txt
```