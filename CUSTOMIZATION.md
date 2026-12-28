# Use your own county boundary

Start with a copy of SantaBarbara.html. Leave index.html unchanged.

1. In QGIS, open a county boundary layer you have permission to redistribute. Select your county and check that the selection includes any islands or separate areas you need. Decide whether offshore water should count.
2. Right-click the layer and choose **Export → Save Selected Features As…**. Select **GeoJSON** and **EPSG:4326 (WGS 84)**. Export only Polygon or MultiPolygon features. Deselect attribute fields to keep the file small and avoid publishing unnecessary data.
3. Open the exported file in a plain-text code editor. Copy the entire FeatureCollection. In your HTML copy, find the line beginning with `const COUNTY=`. Replace only the JSON between the equals sign and the terminating semicolon. Keep the semicolon. The result should be a JavaScript object, without extra quotes. For example, the line starts with `const COUNTY={"type":"FeatureCollection"`.
4. Replace every occurrence of Santa Barbara County with your county name. Update the source link, date, attribution and land or water description under **About the county check**. Save with a distinct filename such as Ventura.html.
5. Open the copy in a browser. Try known addresses well inside and outside the county and near the boundary. Verify the outside warning, both warning buttons and the resulting marker positions on a map. Test islands or holes if applicable.
6. Put the file beside index.html and link to it from your project page. Update the README and general page links in your own copy. Keep API keys out of all published files.

The boundary provides a plausibility check only. Refresh the data when boundaries change.
