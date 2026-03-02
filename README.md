# ADA WiSe2025 – Gruppe 17
## Marzougui & Aloui

## Beschreibung
Dieses Projekt analysiert den **Haushaltsstromverbrauch** anhand eines realen Datensatzes aus dem UCI Machine Learning Repository.

## Datensatz
Der Datensatz `household_power_consumption.txt` ist **nicht** in diesem Repository enthalten, da er sehr groß ist (~127 MB).

**Download:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Individual+household+electric+power+consumption)

Nach dem Download die Datei in den Projektordner (neben `energy.ipynb`) legen.

## Projektinhalt

| Datei | Beschreibung |
|-------|--------------|
| `energy.ipynb` | Jupyter Notebook mit vollständiger Analyse |
| `ADA_WiSe2025_Template_Report.docx` | Projektbericht |
| `abschluss_päs - Kopie.pptx` | Präsentation |

## Verwendete Technologien
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Analysierte Spalten
| Spalte | Bedeutung |
|--------|-----------|
| `Global_active_power` | Gesamter aktiver Strom (kW) |
| `Global_reactive_power` | Gesamter reaktiver Strom (kW) |
| `Voltage` | Spannung (V) |
| `Global_intensity` | Stromstärke (A) |
| `Sub_metering_1` | Küche |
| `Sub_metering_2` | Waschmaschine / Kühlschrank |
| `Sub_metering_3` | Klimaanlage / Boiler |

## Ausführung
```bash
# Jupyter Notebook starten
jupyter notebook energy.ipynb
```

---
*FH Aachen – Applied Data Analysis – Wintersemester 2025*
