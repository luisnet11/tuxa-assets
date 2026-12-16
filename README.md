# Tuxa-Assets

Registro de tokens nativos de **Tuxachain** (oficiales de la red + comunidad curada) y sus logos.

## Estructura
tuxa-assets/
├── README.md
├── tokenlist.json          ← índice de todos los tokens
└── tokens/
└── <folder>/
├── token.json      ← metadatos completos
└── logo.svg        ← logo (SVG, máx 100 KB)
## Cómo añadir un token

1. Crea una carpeta dentro de `tokens/` con un nombre corto y único (ej: `bles`).
2. Dentro, crea `token.json` con este formato:

```json
{
  "address": "0x...",
  "name": "Nombre del Token",
  "symbol": "TKN",
  "decimals": 18,
  "type": "native",
  "isStable": false
}
address: dirección del contrato del token (checksum EIP-55)
· type: siempre "native" (tokens creados en Tuxachain, no punteados)
· isStable: true si es stablecoin

3. Sube el logo en formato .svg como logo.svg en la misma carpeta.
   · Máx 100 KB
   · Sin <script>, <foreignObject>, on*=, javascript:
4. Añade una entrada al índice tokenlist.json:
{
  "folder": "bles",
  "address": "0x...",
  "symbol": "TKN"
}
5. Commit + Pull Request.
