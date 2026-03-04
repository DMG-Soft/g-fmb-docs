# FMB JSON Formatı

G-FMB Converter, Oracle Forms FMB dosyalarını aşağıdaki JSON yapısına dönüştürür.

## Genel Yapı

```json
{
  "Module": {
    "Name": "MODULE_NAME",
    "Title": "Form Title",
    "ConsoleWindow": "WINDOW1",
    "Blocks": [...],
    "Canvases": [...],
    "Windows": [...],
    "Alerts": [...],
    "ProgramUnits": [...],
    "Triggers": [...],
    "PropertyClasses": [...],
    "VisualAttributes": [...]
  }
}
```

## Temel Öğeler

### Block (Data Block)

```json
{
  "Name": "ORDERS",
  "QueryDataSourceType": "Table",
  "QueryDataSourceName": "ORDERS_TABLE",
  "DMLDataTargetName": "ORDERS_TABLE",
  "Items": [...],
  "Triggers": [...]
}
```

### Item (Form Öğesi)

```json
{
  "Name": "ORDER_ID",
  "ItemType": "Text Item",
  "DataType": "Number",
  "MaximumLength": 10,
  "CanvasName": "CANVAS1",
  "XPosition": 50,
  "YPosition": 100,
  "Width": 120,
  "Height": 20
}
```

### Trigger

```json
{
  "Name": "WHEN-VALIDATE-ITEM",
  "TriggerText": "BEGIN\n  IF :ORDERS.AMOUNT < 0 THEN\n    MESSAGE('Amount cannot be negative');\n    RAISE FORM_TRIGGER_FAILURE;\n  END IF;\nEND;"
}
```

### Program Unit

```json
{
  "Name": "CALCULATE_TOTAL",
  "ProgramUnitType": "Procedure",
  "ProgramUnitText": "PROCEDURE CALCULATE_TOTAL IS\nBEGIN\n  :ORDERS.TOTAL := :ORDERS.QUANTITY * :ORDERS.PRICE;\nEND;"
}
```

## Notlar

- Tüm alan adları Oracle Forms property adlarıyla eşleşir
- PL/SQL kodu `TriggerText` veya `ProgramUnitText` alanlarında string olarak saklanır
- Pozisyon ve boyut değerleri Oracle Forms koordinat biriminde verilir
