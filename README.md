# Varnholt Refinery Digital Twin

Static Three.js refinery viewer, prepared for Vercel.

- Entry page: `index.html` (about 274 KB)
- Compressed 3D model: `refinery-v8-28044cf11f.glb.gz` (3.74 MB gzip; about 3.57 MiB, WebP textures resized to a maximum of 512 px)
- The 3D model starts loading automatically when the page opens. The 3.74 MB WebP model is cached at the CDN edge for repeat visits. Browsers without WebP use the 11.35 MB compatibility model.
- The interactive view opens first with a lightweight 155-group refinery preview. Search, zone selection, diagrams, and camera modes are available while the full-detail 987-mesh model downloads and replaces the preview in the background.
- The geometry uses EXT_meshopt_compression and is decoded by Three.js MeshoptDecoder. The gzip asset is decompressed in the browser and cached for one year by its content hash. This version reduces transfer by about 67% compared with the original compatibility model, retains all 987 mesh nodes, and cuts total texture pixel count by about 48% versus the previous WebP model.
- Mobile rendering uses a lower pixel ratio and disables antialiasing to reduce GPU load.
- The scene toolbar includes spring, summer, autumn, and winter sky presets with matching light and atmosphere colors; the selected season is remembered on the device.

All process diagrams and equipment descriptions remain conceptual and based on the supplied model; this is not a live control system.
