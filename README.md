# Portafolio — Daniel Sotelo Rodríguez

Estadístico · Analista de Datos y Business Intelligence. Nueve casos con **tableros** en Power BI, web y Excel,
**informes de resultados**, **manuales de uso** y **archivos de Excel validados**, que se recorren en el sitio página por página, sin descargar nada.

🔗 **Sitio:** https://dasoteloro.github.io/portafolio/

| Caso | Sector | Entregables |
|---|---|---|
| **Tándem** · pauta digital | Marketing | Tablero Power BI · presentación de hallazgos · manual de uso |
| **FiduciaTrust** · estudio CX | Finanzas | Informe de 73 láminas · tablero web |
| **Maré Serena** · reservas de un resort | Turismo | Tablero Power BI · manual de uso · documentación técnica |
| **Óptica Vértice** · estudio CX | Retail | Informe de 103 láminas · tablero web |
| **Classic Models** · ventas | Ventas B2B | Tablero Power BI · manual de uso |
| **Tres Robles** · facturas PDF a Excel | Comercio | 49 PDF de origen · Excel con controles de calidad |
| **Empaques Mezquite** · evaluación NOM-035 | Manufactura | Excel de calificación (Guías I y III) · informe de resultados |
| **La Ceiba** · tablero de ventas | Alimentos | Tablero en Excel con selector de mes y canal · guía de uso y actualización |
| **Valle Alto** · cuota de mercado | Consumo masivo | Excel de soporte con cuotas, precio y oportunidad · informe de 7 páginas |

Enlace directo a un caso y entregable: `#<caso>/<tipo>`, por ejemplo
`https://dasoteloro.github.io/portafolio/#fiduciatrust/presentacion` o `#mare-serena/tecnica`.

## Estructura
```
index.html                 la landing con el visor
assets/casos.js            los casos, sus vistas (tablero, presentación, manual, técnica) y textos
assets/pantallas/<caso>/   capturas de cada página de los tableros
assets/entregables/<caso>/ láminas y páginas de manuales elegidas (JPG 1600 px)
descargas/<caso>/          .pbix, manuales y presentación en PDF
fiduciatrust/, vertice/    páginas de caso con vista previa para LinkedIn + dashboard.html + informe.pdf
```
Los enlaces antiguos (`/fiduciatrust/` y `/vertice/`) siguen funcionando.

## Aviso
Las empresas de los casos son **ficticias**. Los datos son públicos (Hotel Booking Demand, base de práctica de
ventas, base de práctica de pauta digital) o fueron creados para el portafolio.
