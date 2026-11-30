# Bridge WASM contra core v0.8.0

Actualización del bridge de PR #2067 al release estable de
`oxidezap/whatsapp-rust` v0.8.0.

```text
Core:  f326af669b36263a23ecbf682ab64580098b1faa (tag v0.8.0)
Base:  WhiskeySockets/Baileys PR #2067, head 3a788d3d
Build: npx wasm-pack build --target web --out-dir pkg --no-pack --no-opt
Rust:  nightly-2026-01-30, wasm32-unknown-unknown
```

Cambios de API respecto del parche b8a159:

- `buffa::{Message, MessageField}` → `waproto::protobuf::{Message, MessageField}`.
- El resto se mantiene: `core` layout, `KeyPair::new`,
  `SignedPreKeyRecord::new` con `Result`, y sin derivation cache.

`source.patch` se aplica desde la raíz del paquete con `patch -p2`.
El `Cargo.lock` actualizado se guarda junto al parche.
