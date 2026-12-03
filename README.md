# Varnholt Refinery Digital Twin

Static Three.js refinery viewer, prepared for Vercel.

- Entry page: `index.html` (about 274 KB)
- Compressed 3D model: `refinery-v8-90ceda9f07.glb.gz` (4.23 MB gzip; about 3.89 MiB, WebP textures)
- The 3D model starts loading automatically when the page opens. The 4.23 MB WebP model is cached at the CDN edge for repeat visits. Browsers without WebP use the 11.35 MB compatibility model.
- The geometry uses EXT_meshopt_compression and is decoded by Three.js MeshoptDecoder. The gzip asset is decompressed in the browser and cached for one year by its content hash. The meshopt build reduced transfer by about 63% compared with the previous gzip version while retaining all 987 mesh nodes.
- Mobile rendering uses a lower pixel ratio and disables antialiasing to reduce GPU load.

All process diagrams and equipment descriptions remain conceptual and based on the supplied model; this is not a live control system.
