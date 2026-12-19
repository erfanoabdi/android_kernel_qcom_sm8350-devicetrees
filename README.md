# android_kernel_qcom_sm8350-devicetrees

Out-of-tree SoC devicetrees for Qualcomm SM8350 (lahaina / lahainap), laid out
like LineageOS `android_kernel_qcom_sm8450-devicetrees`.

- `bindings/` – msm-5.4 vendor devicetree bindings (documentation)
- `include/dt-bindings/` – vendor dt-bindings headers not carried by the kernel
- `qcom/` – lahaina SoC/PMIC/board dts(i), `display/` and `camera/` (with their `bindings/`)

## Supported base

- Kernel: android12-5.10 GKI 5.10.272, KMI generation 9
- CLO tag: LA.UM.9.14.r1-26700-LAHAINA.QSSI16.0

## Consumption

Mount the repo as `arch/arm64/boot/dts/vendor` (symlink or kernel_dtstree);
`qcom/Makefile` adds `../include` to `DTC_INCLUDE`. Device overlays and panels
come from the device devicetree repos built on top of this one.

`include/dt-bindings/clock/mdss-5nm-pll-clk.h` changes IDs of a header that
already exists in the kernel (shadow CPHY clocks added), and kbuild searches the
kernel's `include/dt-bindings` first. The kernel's copy (also used by the
display driver) must be replaced by this one.
