# ECG_IFC_REVISA

Visor gráfico y de medición IFC en el navegador, con el aspecto de Revit.

**Abrir:** https://morgot32.github.io/ecg-ifc-revisa/

- Abre un archivo `.ifc` local (no se sube a ningún servidor) y lo muestra en 3D con ViewCube.
- Plantas por nivel, elevaciones y cortes por eje, con niveles y burbujas de ejes.
- Ocultar y aislar por elemento, categoría o nivel.
- Medición con referencia a vértices y aristas, notas, y edición simple (mover, copiar, cajas y muros).
- **Lee modelos de SAP2000** exportados como texto (`.s2k` / `.$2k`, *File > Export > SAP2000 .s2k Text File*): barras con su sección, áreas como losas, muros o cubiertas, apoyos, ejes y niveles. Incluye un modelo de ejemplo (comando `S2K_DEMO`). Los `.sdb` son binarios cerrados de CSI: el visor explica cómo exportarlos a `.s2k`.

Es un único archivo HTML autocontenido (incluye el motor web-ifc en wasm), también funciona abriéndolo directamente desde el disco.
