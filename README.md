# Varnholt Refinery Digital Twin

Static Three.js refinery viewer, prepared for Vercel.

- Entry page: `index.html` (about 274 KB)
- Compressed 3D model: `refinery-v8-7ebd12aeac.glb.gz` (17.9 MB gzip)
- The page starts without downloading the 3D model. Select **OPEN 3D STATION** to load it.
- The geometry uses EXT_meshopt_compression and is decoded by Three.js MeshoptDecoder. The gzip asset is decompressed in the browser and cached for one year by its content hash.
- Mobile rendering uses a lower pixel ratio and disables antialiasing to reduce GPU load.

All process diagrams and equipment descriptions remain conceptual and based on the supplied model; this is not a live control system.
