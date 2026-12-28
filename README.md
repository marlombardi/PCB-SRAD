# PCB-SRAD

Computadora de telemetría SRAD (KiCad 10).

Abrir: `SRAD_Flight_Computer/SRAD_Flight_Computer.kicad_pro`

## Carpetas

| Carpeta | Contenido |
|---|---|
| `SRAD_Flight_Computer/` | Proyecto de KiCad: esquemáticos y PCB |
| `Librerias/Symbolos/` | Símbolos. En KiCad es la librería `Simbolos` |
| `Librerias/Footprints/` | Footprints. En KiCad es la librería `Footprints` |
| `Librerias/3D/` | Modelos 3D |
| `Librerias/SD_NAND.pretty/` | Footprint original de la SD NAND (la placa usa el de KiCad) |
| `Librerias/Descargas/` | Archivos originales del fabricante. KiCad no los usa |

## Reglas

- El proyecto ya trae las librerías configuradas con rutas relativas (`${KIPRJMOD}`). No usar rutas como `C:/Users/...`: solo funcionan en una computadora.
- Componente nuevo: símbolo en `Symbolos/`, footprint en `Footprints/`, modelo en `3D/`.
- El campo Footprint siempre lleva la librería adelante: `Footprints:NOMBRE`.
- Las resistencias y capacitores usan `TCLib`, que no está en este repositorio. Cada uno debe tenerla instalada en su KiCad.
- Cerrar KiCad antes de hacer pull.
