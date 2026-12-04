# BrainGlobe Atlas Search

This is an entirely vibe coded search interface for the BrainGlobe atlases. It provides viewer and download links to each atlas along with a convenient interface for searching for regions. 



## Development

The index builder reads `atlases/last_versions.conf`, every atlas `manifest.json`, the OME-Zarr
metadata of each template/annotation/hemisphere store, every `terminology.csv`, and the
descriptions on the [atlas details](https://brainglobe.info/documentation/brainglobe-atlasapi/usage/atlas-details.html)
documentation page. It also samples each template to set a sensible neuroglancer contrast range.
It needs only the Python standard library (plus optional `numpy` and `zstandard` for contrast
ranges and previews).

```bash
npm install
python scripts/build_index.py      # ~5–15 min; writes public/data/
npm run dev                        # http://localhost:5173
npm run build                      # static site in dist/
```

Tests (need Python with `numpy tifffile nibabel pynrrd zarr>=3`):

```bash
npm test          # format writers vs tifffile / nibabel / pynrrd / zipfile
npm run test:e2e  # export a real atlas from S3 with the site's code, compare to zarr-python
```

## Deployment

`.github/workflows/deploy.yml` rebuilds the index nightly (so newly released atlases appear
automatically), runs the tests, and publishes `dist/` to GitHub Pages. The site uses relative
paths, so it can be hosted under any sub-path or on any static host.

Atlases open in the public neuroglancer instance at `https://neuroglancer-demo.appspot.com/`
(`DEFAULT_NEUROGLANCER` in `src/neuroglancer.js`).
