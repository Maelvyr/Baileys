# 7.0.1.wasm.3 (2026-12-03)

- Sincroniza el código oficial de Baileys v7.0.1.
- Incluye el manejo y ACK del stanza `<status>`.
- Guarda `fetchPrivacySettings` ante consultas sin resultado.
- Mantiene previews de links sin imagen.
- Envía a dispositivos alcanzables cuando WhatsApp rechaza prekeys de algunos.
- Mantiene el bridge WASM y el backend legacy del fork.

## 7.0.1 (2026-12-03)

### Bug Fixes

* **messages:** handle and ack the `<status>` stanza ([#2958](https://github.com/WhiskeySockets/Baileys/pull/2958))

# 7.0.0-rc14.wasm.2 (2026-11-30)

- Actualiza el bridge WASM a `whatsapp-rust` v0.8.0.
- Adapta el protobuf del bridge a `waproto::protobuf`.
- Reconstruye el WASM vendorizado y actualiza hashes.
- Incluye pruebas vivas de texto y media en el VPS.
- Mantiene el backend legacy seleccionable.

# 7.0.0-rc14 (2026-07-29)
