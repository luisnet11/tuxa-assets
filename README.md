# Tuxa-Assets

Registro oficial de tokens y DApps de **Tuxachain** para TuxaWallet y cualquier DApp del ecosistema.

## Estructura

    tuxa-assets/
    |-- README.md
    |-- bridge-token.json       <- tokens punteados (Rainbow/OmniBridge)
    |-- tokenlist.json          <- indice de tokens nativos Tuxachain (community)
    |-- dapp-registry.json      <- DApps conocidas
    |-- tokens/
    |   `-- <folder>/
    |       |-- token.json      <- metadata token nativo Tuxachain
    |       `-- logo.svg        <- logo (SVG, max 100 KB)
    `-- dapps/
        `-- <folder>/
            `-- logo.svg        <- logo de DApp (SVG, max 100 KB)

## Servido via CDN

Todos los archivos se sirven con jsDelivr:

- Bridged:   https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/bridge-token.json
- Community: https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/tokenlist.json
- DApps:     https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/dapp-registry.json
- Logos:     https://cdn.jsdelivr.net/gh/luisnet11/tuxa-assets@main/<ruta>

---

## 1. Tokens punteados (bridge-token.json)

Tokens traidos del puente oficial (Rainbow/OmniBridge) desde NEAR, Aurora y Ethereum.

**Archivo central**: `bridge-token.json`. Los cambios aqui los hace el mantenedor.

### Estructura de una entrada

    {
      "address": "0x...",
      "name": "Nombre",
      "symbol": "SYM",
      "decimals": 18,
      "type": "bridged",
      "coingeckoId": "id-en-coingecko",
      "isStable": false,
      "logoURI": "https://cdn.jsdelivr.net/gh/aurora-is-near/bridge-assets@master/tokens/<symbol>.svg"
    }

### Campos

- `address`: direccion del contrato en Tuxachain (checksum EIP-55)
- `name`: nombre completo
- `symbol`: simbolo corto
- `decimals`: decimales del token
- `type`: siempre `"bridged"`
- `coingeckoId`: id en CoinGecko (para precio de mercado). Puede ser `null` si no esta indexado.
- `isStable`: `true` si es stablecoin
- `logoURI`: URL al logo (CDN de Aurora o propio)

**Nota**: cuando sale un nuevo token punteado, se a~nade aqui. La wallet lo detecta automaticamente en el siguiente arranque.

---

## 2. Tokens nativos Tuxachain (community)

Tokens creados en la red Tuxachain (no punteados), curados por la comunidad.

**Indice**: `tokenlist.json` (contiene `{ folder, address, symbol }` por cada token).

**Metadata completa**: `tokens/<folder>/token.json`.

**Logo**: `tokens/<folder>/logo.svg`.

### Como anadir un token

#### Paso 1: Crear carpeta

Dentro de `tokens/`, crea una carpeta con nombre corto y unico (ej: `bles`).

#### Paso 2: Crear `token.json`

    {
      "address": "0x...",
      "name": "Nombre del Token",
      "symbol": "TKN",
      "decimals": 18,
      "type": "native",
      "isStable": false
    }

Campos:

- `address`: direccion del contrato (checksum EIP-55)
- `name`: nombre completo
- `symbol`: simbolo corto
- `decimals`: decimales del token
- `type`: siempre `"native"` (tokens creados en Tuxachain)
- `isStable`: `true` si es stablecoin

#### Paso 3: Subir el logo

En la misma carpeta, sube el logo como `logo.svg`.

- Max 100 KB
- Sin `<script>`, `<foreignObject>`, `on*=`, `javascript:`

#### Paso 4: Anadir entrada al indice `tokenlist.json`

    {
      "folder": "bles",
      "address": "0x...",
      "symbol": "TKN"
    }

#### Paso 5: Commit + Pull Request

---

## 3. DApps (dapp-registry.json)

DApps conocidas de Tuxachain (DEX, lending, NFTs, gaming, etc.).

**Archivo**: `dapp-registry.json` (array `dapps`).

**Logos**: `dapps/<folder>/logo.svg`.

### Estructura de una entrada

    {
      "address": "0x<direccion del contrato>",
      "name": "Nombre DApp",
      "category": "DeFi",
      "logoURI": "https://cdn.jsdelivr.net/gh/luisnet11/tuxa-assets@main/dapps/<folder>/logo.svg",
      "methods": {
        "0x<selector8bytes>": { "kind": "swap", "label": "Swap" }
      }
    }

### Campos

- `address`: direccion del contrato principal (lowercase). Requerido.
- `name`: nombre visible de la DApp. Requerido.
- `category`: "DeFi", "NFT", "Gaming", "Social" (opcional, informativo).
- `logoURI`: URL jsDelivr al logo. Requerido si hay logo, o `null`.
- `methods`: mapa de selectores a `{ kind, label }`. Opcional.

### Valores de `kind` (extensibles)

Los `kind` conocidos hoy son: `swap`, `approve`, `bridge`, `contract`.

Cuando se necesite uno nuevo (ej. `stake`, `claim`, `mint`), se a~nade:

1. El `kind` en el registro (data, sin codigo).
2. (Opcional) El visual en `src/config/dappKinds.config.js` de la wallet.

Sin el paso 2, el kind funciona con el visual de `contract` (burbuja gris).

### Como obtener el selector de un metodo

El selector son los primeros 4 bytes (8 caracteres hex) del `input` de la transaccion. Se puede ver en el explorador de Tuxachain:

    https://0x4e4542e3.explorer.aurora-cloud.dev

Buscar una transaccion contra el contrato de la DApp y mirar el campo `input` (ej: `0x38ed1739...`).

---

## Contribuir

1. Fork del repositorio
2. Crear rama con nombre descriptivo
3. Anadir token o DApp siguiendo las instrucciones
4. Pull Request con descripcion
5. El mantenedor revisa y mergea
