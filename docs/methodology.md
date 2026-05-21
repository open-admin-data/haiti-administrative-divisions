# Methodology

## Data Sources

- **OCHA COD-AB Haiti** (CC BY-IGO) — 10 departments, 140 communes, 570 communal sections with P-codes, centroid coordinates, and bilingual names (English + French + Haitian Creole)
- **GeoNames** (CC BY 4.0) — 236 postal codes matched by proximity

## Processing

1. Administrative records from OCHA COD-AB XLSX gazetteer with French names from `name1` column
2. Postal codes matched from GeoNames postal dump by lat/lon proximity (100% coverage)
3. Multi-format export: JSON, NDJSON, CSV

## Accuracy

- Coordinates: 100% at all levels (from OCHA COD-AB centroids)
- French names: 100% at all levels (from OCHA official gazetteer)
- Postal codes: 100% at commune and section levels
- Build script is idempotent: same input always produces same output