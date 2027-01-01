# `mt6835-battery-port` — MT6377 Fuel Gauge & AUXADC for MT6835 (`vegas`) on Linux 6.19

Out-of-tree port of the MediaTek MT6377 fuel gauge and SPMI PMIC AUXADC drivers for the Motorola Moto G Power 2026 (`vegas` / `XT2617V`) running mainline Linux `v6.19` ([`mt6835-linux-6.19`](https://github.com/TheRealMatthew4/mt6835-linux-6.19)).

## Components
- `mtk-spmi-pmic-adc.ko` — MT6377 SPMI PMIC AUXADC driver (provides `vbat`, `bat_temp`, and board ADC channels).
- `mt6377-battery.ko` — MT6377 fuel gauge and `battery` power-supply driver with the in-kernel battery algorithm (`src/mtk_battery_algo.c`, replacing Android's userspace `fuelgauged`).
  - Includes `fgr_chr_full_handler` (`FG_INTR_CHR_FULL`), which re-anchors SOC at `100%` (`DOD0 = 0`, coulomb counter reset) when the charger reports Full with `vbat >= 4250 mV`.

## Current State (Verified on `6.19.0-dirty #138`)
- **Fuel gauge & battery reporting**: Working — live `status`, `capacity`, `voltage_now`, and `current_now` exposed under `/sys/class/power_supply/battery/` (`Discharging`/`Charging`/`Full`), smooth discharge verified unplugged.
- **Charging**: Paired with `bq25890-charger-0` (`5 V`, ~`15 W` max). USB-C PD 30 W (`AW35615` at `i2c-2 0x22`) is not yet wired.
- **Overnight idle drain**: never measured on 6.19. On Linux 7.4 one phone went from 57 % to 53 % in 10 hours 50 minutes (9:12 PM to 8:02 AM), about 0.4 % an hour, asleep with cellular on; see [`mt6835-linux-7.4`](https://github.com/TheRealMatthew4/mt6835-linux-7.4).

## Building
```bash
make -C /path/to/mt6835-linux-6.19/build-v619 M="$PWD" ARCH=arm64 LLVM=1 -j"$(nproc)" modules
```

See [`mt6835-mainline`](https://github.com/TheRealMatthew4/mt6835-mainline) for the overall project status and [`mt6835-linux-6.19`](https://github.com/TheRealMatthew4/mt6835-linux-6.19) for the kernel tree.

## License

GPL-2.0, see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
