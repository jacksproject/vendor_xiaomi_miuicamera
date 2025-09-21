# MiuiCamera Variant Selection

This project supports multiple MiuiCamera variants. You can choose which one to build
by setting a flag in your **lineage_sweet.mk**.

## Available Variants

| Flag                          | Camera Variant Name                |
|--------------------------------|-------------------------------------|
| TARGET_USES_STOCK_MIUICAMERA  | Stock MiuiCamera                    |
| TARGET_USES_LEICA_SEV47       | Leica Camera SEV 4.7                 |
| TARGET_USES_LEICA_SEV50       | Leica Camera SEV 5.0                 |
| TARGET_USES_LEICA_HOLY45      | Leica Camera Holy 4.5                |
| TARGET_USES_LEICA_HOLY50      | Leica Camera Holy 5.0                |

## Example Configuration

In **lineage_sweet.mk**:
```make
# Choose one camera variant
TARGET_USES_LEICA_HOLY50 := true
