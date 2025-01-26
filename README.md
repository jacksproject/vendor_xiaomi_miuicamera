# proprietary_vendor_xiaomi_camera

Prebuilt stock MIUI/Leica Camera for Mi 10S (thyme), to include in custom ROM builds.

### How to use?

1. Clone this repo to `vendor/xiaomi/miuicamera-thyme`

2. Inherit it from `device.mk` in device tree:

```
# Camera
$(call inherit-product-if-exists, vendor/xiaomi/miuicamera-thyme/miuicamera.mk)
```

3. Ensure that you added misys vintf dependencies in your framework_compatibility_matrix.xml:

```
    <hal format="hidl" optional="true">
        <name>vendor.xiaomi.hardware.misys</name>
        <version>1.0</version>
        <version>2.0</version>
        <version>3.0</version>
        <version>4.0</version>
        <interface>
            <name>IMiSys</name>
            <instance>default</instance>
        </interface>
    </hal>
```
