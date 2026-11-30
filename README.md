# OmniShot MWCO — Benchmarks & Interactive Spacing Demo

Static website for **OmniShot MWCO** ready to deploy on GitHub Pages (`*.github.io`), containing:

- **Main Page (`index.html`)**: Unified landing page with project overview, embedded **Polygon Spacing (SRC)** interactive demo, 20-pattern **MWCO Benchmark** gallery (`M1–M10` & `CPU1–CPU10`) with full-resolution lightbox preview and individual `.gds`/`.png` downloads, plus one-click `.zip` bundles.
- **Standalone Spacing Demo (`spacing/index.html`)**: Direct URL for the interactive contour spacing demo.
- **Benchmarks (`benchmark/`)**:
  - `benchmark/gds/`: `M1.gds`–`M10.gds`, `CPU1.gds`–`CPU10.gds`
  - `benchmark/png/`: `M1.png`–`M10.png`, `CPU1.png`–`CPU10.png` (`2048 × 2048`, 1-bit binary)
  - `benchmark/manifest.json`: Structured metadata for all 20 benchmarks
- **Bulk Archives (`downloads/`)**:
  - `mwco_benchmark.zip` (all 20 GDS + 20 PNG + manifest + license)
  - `mwco_benchmark_gds.zip` (all 20 GDS files)
  - `mwco_benchmark_png.zip` (all 20 PNG files)

## Local Preview

```bash
python3 -m http.server 8000
# Open http://localhost:8000/
```

## Publish to GitHub Pages (`github.io`)

All links are relative, so this site works seamlessly both as a **User/Org Pages** site (`https://<username>.github.io/`) and as a **Project Pages** site (`https://<username>.github.io/<repo>/`).

1. Create an empty public repository on GitHub (e.g., `omnishot-mwco` or `<username>.github.io`).
2. Link the remote and push from this directory:

```bash
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

3. In GitHub repository **Settings → Pages → Build and deployment**:
   - Select **GitHub Actions** (the included `.github/workflows/pages.yml` will automatically deploy on push to `main`), **or**
   - Select **Deploy from a branch** → Branch `main` / `/ (root)`.
