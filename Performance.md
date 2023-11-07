# 
## Optimization
### Parser
- Light&Permissive indexing parse
  - Also sets us up nicely for telemetry collection, bc that will be on access, not up-front.
### SIMD
Looks promising, but until we see performance it's not worth the required conditional deploy (bundle.js vs bundle-simd.js).
- when enabled, wasm-objdump shows ~3k v128 instructions in the conway.wasm, but not showing any performance diff in node v16 or v18 on Schep despite landing in v16 https://webassembly.org/roadmap/.
- Discussion: [discord#eng on simd](https://discord.com/channels/853953158560743424/1170065870874218546/1170502880093012018)
## Benchmarks
### Momentum
|Date/Ver|Parse|Geom|Note|
|-|-|-|-|
|July|386ms|?|Nick's|
|Share web-ifc v0.0.34|1000|1000|Pablo's|
|Conway commit#230 ([eef3da2](https://github.com/bldrs-ai/conway/commit/eef3da2a21e84215bf64719999458a896a83be6e))|240|1069|Pablo's|
|Conway PR#54|101|339|Conor|
### Schependomlaan
|Date/Ver|Parse|Geom|Note|
|-|-|-|-|
|Conway #230|1709ms|3829|Pablo's|
|Conway PR#54|528|1455|Conor|
|Share web-ifc v0.0.34|-|6000|Pablo's|
|web-ifc v0.0.44|-|3000|Pablo's|
## Turmfalke (255MB)
|Date/Ver|Parse|Geom|Note|
|-|-|-|-|
|Share web-ifc v0.0.34|-|14s|Pablo's|
|Conway #230|8443ms|21057|Pablo's|
|web-ifc v0.0.44|FAIL|-|Pablo's|
|Conway PR#54|2370|8926|Conor|
### Turmfalke-Test (348MB)
|Date/Ver|Parse|Geom|Note|
|-|-|-|-|
|Conway commit#230|11827|37667|Pablo's|
|Conway PR#54|3147|16516|Conor|
### PSB (860MB)
|Date/Ver|Parse|Geom|Share|Note|
|-|-|-|-|-|
|Conway PR#54|7420|41899||Conor, crashing on GLB alloc|
|Conway PR#55|6500|39470||Conor, GLB works!|
|Conway PR#66||42886|66000|Oct 26 for slides|
|Conway PR#73||41066|66000|rc1 for share; Nick's specs.|
