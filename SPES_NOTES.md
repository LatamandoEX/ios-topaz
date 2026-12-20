# Notas del port a Xiaomi Redmi Note 11 (`spes`, 4 GB RAM)

Base: `MakrSas/ios-topaz` (rama `topaz`, `xnu-8796` + iOS 16.7.16 iPhone X) adaptado con los DTS reales de `knyplaygrnd/android_kernel_xiaomi_spes` (rama `asano-spes`).

## Diferencias de hardware detectadas (`spes` vs `topaz`)

| Subsistema | `topaz` (Redmi Note 12 4G) | `spes` (Redmi Note 11 4 GB) | Parche / cambio |
| --- | --- | --- | --- |
| SoC / CPU / GIC / UFS | SM6225 khaje (`0x100`–`0x103` Gold, `0x0`–`0x3` Silver, GIC `0xf200000`, UFS `0x4804000`, splash `0x5c000000`) | Igual | Sin cambios |
| RAM | `--highmem` (`0x1_40000000` + 4 GiB) o `--midmem` (7 GiB) | 4 GB totales (`0x80000000` + 3 GiB bajo 4 GiB para GPU) | `tools/mkadt.py --spes-4g` |
| Touch AVDD | GPIO 36 (TLMM EAST `0x00d00000`) | **GPIO 98 (TLMM SOUTH `0x00900000`)**; GPIO 36 es el vibrador en `spes` | `0960-spes-touch-avdd-gpio98.patch` |
| GPU Adreno 610 zap | `ZAP_REGION = 0x55B15000` | **`0x56615000`** (`pil_gpu_mem` en `khaje.dtsi`) | `0961-spes-gpu-zap-region.patch` |
| ADSP carveout | `0x53800000` + `0x02300000` | `0x53800000` + **`0x02e00000`** (`pil_adsp_region` en `khaje.dtsi`) | `0962-spes-adsp-carveout-and-safe-amp.patch` |
| Amplificador altavoz | Mono `sia8159` en I2C `0x2b` | Dual estéreo **`awinic,aw87xxx_pa`** en `0x5b` (GPIO 35) y `0x58` (GPIO 106) | `0962` desactiva escrituras a `0x2b` salvo `topaz_amp=1` |
| Firmware `modem_a` (Wi-Fi / ADSP) | Offsets y CRC32 fijos de HyperOS 2.0.208 (`topaz`) | Partición `modem_a` distinta | `0963-spes-modem-fat-reader.patch` (lector FAT16/FAT32 dinámico read-only; `spes_fat=0` para fallback) |
| Batería / cargador | `sm5602@71` + `bq2589x@6a` | Revisión `spes-sm5602` (igual) o `spes` (`max77729@66` + `sc8551@65`) | Verificar en log de boot si `SweetBattery` lee `sm5602` |
| GitHub Actions CI | `macos-14` (retirado 2026-11-02) + Xcode 15 | `macos-15` + Xcode 16 | `.github/workflows/xnu.yml` + `0964-build-xcode16-iig-compat.patch` (`IORPC::kernelContent`) |

## Compilar el kernel en GitHub Actions

1. Sube esta carpeta `ios-topaz/` a un fork/repo propio en GitHub (rama `spes` o `topaz`).
2. En **Actions → `xnu` → Run workflow**:
   - **16K estable (4 núcleos Gold)**: deja `topaz_4k = false`.
   - **4K experimental (8 núcleos AMP: 4 Gold + 4 Silver)**: marca `topaz_4k = true`.
3. Descarga el artifact `xnu-kernel` (`kernel.development.sweet`).

## Generar `spes.adt` y `shim-boot.img`

En Linux (o WSL/Docker con `python3`, `aarch64-linux-gnu-gcc`, `cpio`, `gzip` y `mkbootimg.py`):

```sh
python3 tools/mkadt.py shim/out/spes.adt --spes-4g
python3 tools/mkpayload.py xnu/out/kernel.development.sweet shim/out/spes.adt shim/out/payload.bin \
    --cmdline 'debug=0xc serial=3 cpus=4 keepsyms=1 -noprogress rd=ufsroot0 unentitled_ios_sim_launch=1 ignition_level=1 wdt_test=no_user_checkin ufsrw=1 rootrw=1 launchd_unsecure_cache=1 wdt=-1 sweetfb_noconsole=1 sweetfb_hz=30'
MKBOOTIMG=/ruta/a/mkbootimg.py shim/build.sh ../shim/out/payload.bin
fastboot boot shim/out/shim-boot.img
```

### Pruebas incrementales de boot-args

1. **Arranque base (recuperar kernel estable)**: el cmdline de arriba (`cpus=4`, `sweetfb_noconsole=1`).
2. **Probar Wi-Fi**: añade `modem=1 wifi=1` (el lector FAT dinámico de `0963` busca los archivos en `modem_a`).
3. **Probar GPU Adreno 610**: añade `gpu=1` (nota: para aceleración completa de UI con CoreAnimation además hace falta `libtopaz-gl.dylib` + `libtopaz-inject.dylib` en `/topaz/lib/` y `topaz_inject`; y si el zap shader firmado de `topaz` embebido en `0905` es rechazado por TrustZone en `spes`, habrá que extraer `a610_zap.*` del `/vendor/firmware` de tu `spes`).
4. **Probar ADSP (sin tocar altavoces)**: añade `adsp=1` (`0962` mantiene `topaz_amp=0` por seguridad hasta portar `aw87xxx` en `0x5b`/`0x58`).
5. **Probar 8 núcleos (AMP)**: compila con `topaz_4k=true` y usa `cpus=8`.

## Nota sobre almacenamiento en este PC

`C:\` tiene poco espacio libre (~1.6 GB); mantener clones, herramientas y salidas en `O:\`.
