# SPDX-License-Identifier: GPL-2.0

# dt-bindings headers that are not part of the kernel tree live in ../include
DTC_INCLUDE += $(srctree)/$(src)/../include

ifneq ($(CONFIG_ARCH_QTI_VM), y)
ifeq ($(CONFIG_BUILD_ARM64_DT_OVERLAY),y)
# Only the base SoC dtbs are built; board overlays are supplied by device repos
dtb-$(CONFIG_ARCH_LAHAINA) += lahaina.dtb lahaina-v2.dtb lahaina-v2.1.dtb
else
dtb-$(CONFIG_ARCH_LAHAINA) += lahaina-v2.1-mtp.dtb
endif
else
dtb-$(CONFIG_ARCH_LAHAINA) += lahaina-vm-mtp.dtb \
	lahaina-vm-cdp.dtb \
	lahaina-vm-qrd.dtb
endif
