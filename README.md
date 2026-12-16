# Tuxa-Assets

Registro de tokens nativos de **Tuxachain** (oficiales de la red + comunidad curada) y sus logos.

## Estructura

    tuxa-assets/
    |-- README.md
    |-- tokenlist.json          <- indice de todos los tokens
    `-- tokens/
        `-- <folder>/
            |-- token.json      <- metadatos completos
            `-- logo.svg        <- logo (SVG, max 100 KB)

## Como anadir un token

### Paso 1: Crear carpeta

Dentro de `tokens/`, crea una carpeta con nombre corto y unico (ej: `bles`).

### Paso 2: Crear `token.json`

Dentro de la carpeta, crea `token.json`:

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
- `type`: siempre "native" (tokens creados en Tuxachain, no punteados)
- `isStable`: `true` si es stablecoin

### Paso 3: Subir el logo

En la misma carpeta, sube el logo como `logo.svg`.

- Max 100 KB
- Sin `<script>`, `<foreignObject>`, `on*=`, `javascript:`

### Paso 4: Anadir entrada al indice `tokenlist.json`

    {
      "folder": "bles",
      "address": "0x...",
      "symbol": "TKN"
    }

### Paso 5: Commit + Pull Request

## Servido via CDN

- Indice: `https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/tokenlist.json`
- Metadatos: `https://raw.githubusercontent.com/luisnet11/tuxa-assets/main/tokens/<folder>/token.json`
- Logo: `https://cdn.jsdelivr.net/gh/luisnet11/tuxa-assets@main/tokens/<folder>/logo.svg`
