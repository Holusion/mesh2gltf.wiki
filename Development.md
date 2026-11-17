# Development

```sh
cargo fmt --check
RUSTFLAGS='-D warnings' cargo build --locked
cargo test --locked
cargo clippy --all-targets -- -D warnings
```

Tests cover coordinate precision, scientific notation, negative indices, UV seams, material parameters, mesh ranges, VRML defaults, concave polygons, one primitive per material under shuffled and interleaved face orders, 16/32-bit index selection, output cleanup, reference confinement and messages safe to show for untrusted files. The glTF writer uses Serde for metadata and a small binary writer, with no mesh-owning library or C/C++ dependency. CI builds and tests on Linux, macOS and Windows.

Optional format validation with Khronos's validator, for models that fit in memory (it loads the whole `.bin`):

```sh
npm install --prefix /tmp/mesh2gltf-validator gltf-validator
NODE_PATH=/tmp/mesh2gltf-validator/node_modules node tools/validate_gltf.cjs terrain.gltf
```

For a real import with Linux process-memory monitoring:

```sh
python3 tools/monitor_import.py input.obj destination/model.gltf --center --progress --tmp-dir destination
```

The monitor writes import logs, one-second RSS samples and a peak-memory report beside the model. RSS includes the mapped spools (evictable page cache); the anonymous figure is the importer's own heap.

## Documentation

The README covers installation and the complete command reference. This wiki has two sections: Conversion for format support and conversion policies, and How it works for implementation details. It has its own Git repository and history. Wiki sources are not tracked in the main repository.

Clone the wiki to read or edit its Markdown pages locally:

```sh
git clone git@github.com:Holusion/mesh2gltf.wiki.git ../mesh2gltf.wiki
```

Edit the relevant pages in that checkout, then review and publish the changes:

```sh
git -C ../mesh2gltf.wiki diff
git -C ../mesh2gltf.wiki add -- '*.md'
git -C ../mesh2gltf.wiki commit -m "Update documentation"
git -C ../mesh2gltf.wiki push
```

For an existing checkout, run `git -C ../mesh2gltf.wiki pull --ff-only` before editing. Update the README and wiki at the appropriate level of detail when user-visible behaviour changes.

[How it works](How-it-works) · [Documentation home](Home)
