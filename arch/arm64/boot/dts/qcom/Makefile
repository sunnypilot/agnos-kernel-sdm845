#dtb-$(CONFIG_ARCH_QCOM)	+= apq8016-sbc.dtb msm8916-mtp.dtb
#dtb-$(CONFIG_ARCH_QCOM)	+= msm8996-mtp.dtb
#dtb-$(CONFIG_ARCH_QCOM)	+= apq8096-db820c.dtb

dtb-$(CONFIG_ARCH_SDM845) += comma_tizi.dtb
dtb-$(CONFIG_ARCH_SDM845) += comma_mici.dtb
dtb-$(CONFIG_ARCH_SDM845) += comma_ultimate_provisioning.dtb

# only in the comma three image, see tici_pcie.config
dtb-$(CONFIG_PCI_MSM) += comma_tici.dtb

always		:= $(dtb-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb
