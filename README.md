---

## Añadir una DApp

Las DApps conocidas (DEX, lending, NFTs, etc.) se registran en `dapp-registry.json`.

### Estructura de una entrada

    {
      "address": "0x<dirección del contrato>",
      "name": "Nombre DApp",
      "category": "DeFi",
      "logoURI": "https://cdn.jsdelivr.net/gh/luisnet11/tuxa-assets@main/dapps/<folder>/logo.svg",
      "methods": {
        "0x<selector8bytes>": { "kind": "swap", "label": "Swap" }
      }
    }

### Campos

- `address`: dirección del contrato principal (lowercase). Requerido.
- `name`: nombre visible de la DApp. Requerido.
- `category`: "DeFi", "NFT", "Gaming", "Social" (opcional, informativo).
- `logoURI`: URL jsDelivr al logo. Requerido si hay logo, o `null`.
- `methods`: mapa de selectores a `{ kind, label }`. Opcional.

### Valores de `kind` (extensibles)

Los `kind` conocidos hoy son: `swap`, `approve`, `bridge`, `contract`.

Cuando se necesite uno nuevo (ej. `stake`, `claim`, `mint`), se añade:

1. El `kind` en el registro (data, sin código).
2. (Opcional) El visual en `src/config/dappKinds.config.js` de la wallet.

Sin el paso 2, el kind funciona con el visual de `contract` (burbuja gris).
