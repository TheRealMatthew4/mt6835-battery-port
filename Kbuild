ccflags-y += -I$(src)/include -I$(src)/src -include $(src)/vegas_compat.h -Wno-error -Wno-unused-variable -Wno-unused-function
obj-m += mtk-spmi-pmic-adc.o mt6377-battery.o
mtk-spmi-pmic-adc-y := src/mtk-spmi-pmic-adc.o
mt6377-battery-y := src/mtk_battery_coulomb_service.o src/mtk_battery.o src/mtk_battery_algo.o src/mt6377-gauge.o src/mtk_battery_daemon.o
