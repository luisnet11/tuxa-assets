# Tuxa-Assets

Registro oficial de tokens y DApps de **Tuxachain** para TuxaWallet y cualquier DApp del ecosistema.

## Estructura

    tuxa-assets/
    |-- README.md
    |-- bridge-token.json       <- tokens punteados (Rainbow/OmniBridge)
    |-- tokenlist.json          <- indice de tokens nativos Tuxachain (community)
    |-- dapp-registry.json      <- indice de DApps conocidas
    |-- tokens/
    |   `-- <folder>/
    |       |-- token.json      <- metadata token nativo Tuxachain
    |       `-- logo.svg        <- logo (SVG, max 100 KB)
    `-- dapps/
        `-- <folder>/
            |-- dapp.json       <- metadata DApp
            `-- logo.svg        <- logo DApp (SVG, max 100 KB)

## Servido via CDN

- Bridged:   https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/bridge-token.json
- Community: https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/tokenlist.json
- DApps:     https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/dapp-registry.json
- Logos:     https://cdn.jsdelivr.net/gh/luisnet11/tuxa-assets@main/<ruta>

---

## 1. Tokens punteados (bridge-token.json)

Tokens traidos del puente oficial (Rainbow/OmniBridge) desde NEAR, Aurora y Ethereum.

**Archivo central**: `bridge-token.json`. Cambios solo por el mantenedor.

### Estructura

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

Campos:

- `address`: direccion del contrato (checksum EIP-55)
- `name`, `symbol`, `decimals`: metadata basica
- `type`: siempre "bridged"
- `coingeckoId`: id en CoinGecko (o null si no indexado)
- `isStable`: true si stablecoin
- `logoURI`: URL al logo (CDN Aurora o propio)

---

## 2. Tokens nativos Tuxachain (community)

Tokens creados en la red (no punteados), curados por la comunidad.

**Indice**: `tokenlist.json` con `{ folder, address, symbol }`.
**Metadata**: `tokens/<folder>/token.json`.
**Logo**: `tokens/<folder>/logo.svg`.

### Como anadir un token

1. Crea carpeta `tokens/<folder>/` (nombre corto y unico, ej: `bles`)
2. Crea `tokens/<folder>/token.json`:

       {
         "address": "0x...",
         "name": "Nombre del Token",
         "symbol": "TKN",
         "decimals": 18,
         "type": "native",
         "isStable": false
       }

3. Sube `tokens/<folder>/logo.svg` (max 100 KB; sin `<script>`, `<foreignObject>`, `on*=`, `javascript:`)
4. Anade entrada al indice `tokenlist.json`:

       { "folder": "bles", "address": "0x...", "symbol": "TKN" }

5. Commit + Pull Request

---

## 3. DApps (dapp-registry.json + dapps/<folder>/)

DApps conocidas de Tuxachain (DEX, lending, NFT, gaming, etc.).

**Indice**: `dapp-registry.json` con `{ folder, address, name }`.
**Metadata completa**: `dapps/<folder>/dapp.json`.
**Logo**: `dapps/<folder>/logo.svg`.

### Como anadir una DApp

1. Crea carpeta `dapps/<folder>/` (nombre corto y unico, ej: `tuxaswap`)
2. Crea `dapps/<folder>/dapp.json`:

       {
         "address": "0x...",
         "name": "TuxaSwap",
         "category": "DeFi",
         "methods": {
           "0x38ed1739": { "kind": "swap", "label": "Swap" },
           "0x095ea7b3": { "kind": "approve", "label": "Approve" }
         }
       }

   Campos:

   - `address`: direccion del contrato principal (lowercase). Requerido.
   - `name`: nombre visible de la DApp. Requerido.
   - `category`: "DeFi", "NFT", "Gaming", "Social" (opcional, informativo).
   - `methods`: mapa de selector (4 bytes = 8 hex chars) a `{ kind, label }`. Opcional. Metodos no listados se renderizan con kind "contract" (generico).

3. Sube `dapps/<folder>/logo.svg` (max 100 KB; mismas reglas de sanitizacion que tokens)

4. Anade entrada al indice `dapp-registry.json`:

       { "folder": "tuxaswap", "address": "0x...", "name": "TuxaSwap" }

5. Commit + Pull Request

### Valores de `kind` (extensibles)

Los `kind` conocidos hoy: `swap`, `approve`, `bridge`, `contract`.

Cuando se necesite uno nuevo (ej. `stake`, `claim`, `mint`):

1. Anade el `kind` en el `dapp.json` del contrato correspondiente (data, sin codigo).
2. (Opcional) Anade el visual en `src/config/dappKinds.config.js` de la wallet.

Sin el paso 2, el kind funciona con el visual de `contract` (burbuja gris).

### Como obtener el selector de un metodo

Los primeros 4 bytes (8 caracteres hex) del `input` de la transaccion. Visibles en el explorador:

    https://0x4e4542e3.explorer.aurora-cloud.dev

---

## Contribuir

1. Fork del repositorio
2. Crear rama descriptiva
3. Anadir token o DApp en su carpeta + indice
4. Pull Request con descripcion
5. El mantenedor revisa y mergea
