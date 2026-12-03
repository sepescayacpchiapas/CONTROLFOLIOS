# Sistema de diseño — SICOFO

## Paleta
- Primario: `#D80069` (`--primario`)
- Primario oscuro: `#A5004F` (`--primario-oscuro`)
- Verde institucional: `#009884` (`--verde`)
- Rojo: `#DC0000` (`--rojo`)
- Vino: `#801828` (`--vino`)
- Azul: `#283870` (`--azul`)
- Beige: `#EFE7E0` (`--gris-bg-2`)
- Texto: `#0C0206` (`--texto-oscuro`), secundario `#585F69` (`--texto-gris`)

## Tipografía
- Familia base: Raleway
- Escala: `--fs-h1`, `--fs-h2`, `--fs-h3`, `--fs-body`, `--fs-caption`

## Componentes
- Botones: `.btn-asiste-primary` (acción principal), `.btn-asiste-secondary` (secundaria).
- Tarjetas: `.card-asiste`, `.fp-panel-form`, `.rail-card` (radio `--radius-md`, sombra `--shadow-soft`).
- Tablas: `.table-asiste` (preferir sobre `.table` de Bootstrap).
- Modales: `.modal-header-asiste`.
- Navegación: estado activo con fondo `--primario` y texto blanco.

## Radios y sombras
- `--radius-sm` (12px), `--radius-md` (16px), `--radius-lg` (20px)
- `--shadow-soft`, `--shadow-raised`, `--shadow-button`

## Formularios
- Campos: `.form-control` / `.form-select`
- Etiquetas: `.form-label` (peso 600)
- Foco: borde `--primario` + sombra suave magenta

## Reglas de consistencia
1. No crear nuevos estilos de botón sin agregarlos aquí.
2. Usar variables CSS en lugar de valores literales.
3. Mantener la misma navegación y espaciado en todas las pantallas.
4. Preferir componentes existentes antes de inventar nuevos.
EOF
echo done