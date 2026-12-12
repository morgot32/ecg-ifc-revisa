# ECG_IFC_REVISA

Visor gráfico y de medición IFC en el navegador, con el aspecto de Revit.

**Abrir:** https://morgot32.github.io/ecg-ifc-revisa/

- Abre un archivo `.ifc` local (no se sube a ningún servidor) y lo muestra en 3D con ViewCube.
- Plantas por nivel, elevaciones y cortes por eje, con niveles y burbujas de ejes.
- Ocultar y aislar por elemento, categoría o nivel.
- Medición con referencia a vértices y aristas, notas, y edición simple (mover, copiar, cajas y muros).
- **Lee modelos de SAP2000** exportados como texto (`.$2k` / `.s2k`, *File > Export > SAP2000 .s2k Text File*): los convierte a IFC4 en el navegador con barras extruidas según su sección (I, C, L, 2L, 2C, T, cajón, tubo, circular, rectangular), áreas como losas o muros con su espesor, apoyos, ejes y niveles (desde los ejes Z). Clasifica pilares, vigas y diagonales por su inclinación y guarda los datos de SAP (etiqueta, sección, material, largo, grupos) en el set de propiedades `SAP2000`.

Es un único archivo HTML autocontenido (incluye el motor web-ifc en wasm), también funciona abriéndolo directamente desde el disco.
