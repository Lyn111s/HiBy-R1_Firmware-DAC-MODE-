# HiBy R1 — Low-Latency USB DAC

**English** | [Русский](#русская-версия)

A firmware mod for the **HiBy R1** that turns it into a USB DAC with minimal latency — for example for games (CS2 etc.), where sound has to match the picture.

It is based on the [bidhata/Hiby-R1-Mod](https://github.com/bidhata/Hiby-R1-Mod) **2.0** mod (built on the official HiBy 2.0 firmware). Everything from that mod is kept: the normal player, the equalizer (PEQ), playlists and the Bidhata boot menu.

> ⚠️ This is a hobby mod, not an official HiBy release. Flash at your own risk. The versions with the kernel patch (v2–v6) cannot be recovered from the SD card if the kernel does not boot. All of them were built and checked in an emulator the same way, and v2, v5 and v6 have booted on a real player.

---

## Which version to use

**v6** is recommended. It adds a separate **USB DAC LOW LATENCY** mode to the boot menu with a latency of a few milliseconds, and the normal player works as in v2.

If you only need the DAC mode inside the HiBy player (with the equalizer), **v2** is fine too.

---

## Versions

| Version | Release file | What it changes | R1's own latency* | MD5 |
|---|---|---|---|---|
| base | — | bidhata 2.0 mod | ~340 ms | `1e2dd2d9711ee7294385c704007e0be1` |
| v1 | `r1-v1-player-buffer.upt` | `hiby_player` patch: DAC-mode buffer 4×512 instead of 4×4096 | ~140 ms | `fb31620c83cf425989d0502bba664c7c` |
| v2 | `r1-v2-player-kernel.upt` | v1 + kernel patch: USB driver buffer 4× smaller | ~41 ms | `175af0b68d323456fb68bf56dffdb758` |
| v3 | `r1-v3-2periods-experimental.upt` | v2 + 2 periods instead of 4 (`soc_aic.ko`) | ~75 ms ❌ | `1c9a3b758c0256d28b1d61cfb114b85e` |
| v4 | `r1-v4-3periods.upt` | v2 + 3 periods (`soc_aic.ko`) | not measured | `b6129de712c229552bf8498e41a0ca20` |
| v5 | `r1-v5-lowlat-dac.upt` | v2 + separate `lowlat-dac` mode in the menu (clock drift handled by dropping samples) | LOW 27 ms, ULTRA 19 ms | `38dd307473afd52d24556efef8e167fb` |
| **v6** | `r1-v6-lowlat-dac-smooth.upt` | like v5, but `lowlat-dac` with a constant 1 ms clock and smooth resampling | **ULTRA ~5–7 ms** | `308cb1a4d4add6280ad3f35009264979` |

\* "Own latency" = measurement through the R1 minus measurement through the PC's built-in sound card (`tools/measure_latency.py`, Windows, MME, webcam microphone). The error is a few milliseconds. v1–v4 were measured in the HiBy Player DAC mode, v5/v6 in the separate mode from the menu.

**Notes on the versions:**
- **v3** is worse than v2: 2 periods of 512 frames are too few for the HiBy player, the buffer runs dry and the latency grows. Kept for history.
- **v5:** the PC and player clocks differ slightly (~0.06%), and v5 dropped the extra samples, about 30 per second. On some tracks this is audible as a faint crackle. v6 turns this into a smooth speed change.
- **v5 and v6:** to save space, the debug tools `strace`, `strace-log-merge` and `btmon` were removed, so the rootfs is not larger than the tested one.

---

## Installation

1. Download the file you want from **Releases**.
2. Rename it to **`r1.upt`** — the player only looks for that name.
3. Put it in the **root of the SD card**.
4. In the boot menu choose **UTILITIES → FIRMWARE UPDATE (SD)**, or update from the card the usual way.

To roll back, flash the original `r1.upt` of the bidhata mod (or the official HiBy firmware) the same way.

---

## USB DAC LOW LATENCY mode (v5, v6)

A small separate program, `lowlat-dac`, is started from the boot menu **instead of** the HiBy player and does only one thing: USB → CS43131 DAC → headphone output. The mode is chosen at power-on; switching does not need reflashing.

| Menu item | Where | DAC buffer |
|---|---|---|
| **USB DAC LOW LATENCY** | main screen | 12 ms |
| **USB DAC SAFE 25MS** | UTILITIES | 25 ms |
| **USB DAC ULTRA 6MS** | UTILITIES | 6 ms |

**Controls:**
- **Vol + / Vol −** — volume (0–100, remembered between runs);
- **Power** — screen on/off (turns off by itself after 30 s);
- **hold Play/Pause ~1.5 s** — exit: the player reboots into the menu, where **HIBY PLAYER** starts the normal player.

**Screen (v6):**
- `PLAYING` / `READY (SILENCE)` — audio is coming in / the PC is sending nothing, the output keeps running and plays silence;
- `BUFFER` — DAC buffer fill, `INPUT` — input queue;
- `SPEED` — speed trim to the PC clock, around ±0.06% is normal;
- `GAPS` / `XRUN` — input gaps / DAC buffer underruns, both should be 0.

In v5 there was a `SLIP` counter instead of `SPEED`/`GAPS`: the number of dropped or repeated samples, it keeps growing.

There is no equalizer in this mode: PEQ is part of the HiBy player. DSD (native and DoP) is not supported, the output is muted.

---

## How it works

```
PC ──USB (UAC2, async)──► kernel: f_uac_sa (ring buffer) ──/dev/uac_sa──► player ──ALSA──► CS43131 ──► headphones
```

### Why the stock DAC mode has a large latency

1. `hiby_player` sends DAC audio down the same path as music (`ot_tiny_alsa`): 4 periods of 4096 frames (32768 at 192 kHz). The writer blocks, so the buffer is always full: ~341 ms at 48 kHz, ~683 ms at 192 kHz.
2. The `uac_sa` driver uses asynchronous feedback to keep its own buffer half full: another ~85 ms at 48 kHz.

### `hiby_player` patch (v1–v6)

In `pcm_tiny_alsa_init` (`0x725298`) a call is inserted to a small stub in free space at the end of the code (`0x875b70`). While the USB DAC thread is running (flag `0x928d68`), the stub picks the period as the smallest power of two ≥ 4096 bytes for which `period × 100 ≥ rate`, which gives ~43 ms of buffer at any sample rate. Normal playback is not affected. The USB read chunk is reduced from 10 to 5 ms (`0x719e80`). The `PT_LOAD` segment is extended by the size of the stub. In v3/v4 the stub also lowers the number of periods.

### Kernel patch (v2–v6)

`afunc_set_alt`, VA `0x8036a724`: `sll s1,a0,5` → `sll s1,a0,3`. The `uac_sa` ring buffer becomes 4× smaller, which at half fill is ~21 ms instead of ~85. The kernel is recompressed with GNU `gzip -9` using the same name and mtime (the original kernel is reproduced byte for byte this way), and the uImage CRCs are recalculated. The stock kernel decompressor was run in an emulator (`tools/emu_zboot.py`): the unpacked kernel matches the expected one, and execution jumps to `kernel_entry`.

### `lowlat-dac` (v5, v6)

- Turns off the feedback in the kernel (`/sys/class/android_usb/f_uac_sa/dynamic_feedback = 0`) and reads from `/dev/uac_sa` every 0.25 ms, so the kernel buffer stays almost empty.
- **v6:** the DAC output runs **all the time** on a 1 ms clock (`clock_nanosleep` with absolute time, `SCHED_FIFO` thread, `mlockall`). The ALSA buffer is constantly topped up to the target; when the PC sends nothing, silence is written, with no stream restarts.
- **v6:** USB audio goes into an input queue (~3 ms) and is played through a cubic (Catmull-Rom) resampler. Its ratio follows the queue level (proportional control, ~100 ms smoothing), so the clock difference between the PC and the player becomes a smooth speed trim instead of dropped samples.
- **v5:** ALSA was filled as data arrived, and clock drift was handled by dropping or repeating one sample (at most 1 per ms).
- Volume uses the codec controls `Left/Right Playback Volume` with the `MDB` table from `usr/resource/ot_devices.json`, like HiBy does. The output is `Output Port Switch = 2` (headset).
- USB is switched to UAC mode with HiBy's own script `uac_device_config.sh` (VID `0x32BB`, PID `0x0004`); mass storage and ADB are turned off first (`scripts/lowlat-dac-usb.sh`).

**The `/dev/uac_sa` interface** (reverse-engineered from the kernel):
- `ioctl(0)` — 1 when the buffer is half full;
- `ioctl(1)` — `{format (1 = PCM, 2 = DSD), rate, 32}`;
- `read()` — 32-bit stereo samples (16/24-bit are left-justified), 0 if less data than requested is available, −1 if the stream stopped or the sample rate changed.

**Hardware limits:** the sound driver `soc_aic.ko` requires a period of at least 4096 bytes (512 frames of S24_LE stereo) and at least 4 periods. `lowlat-dac` keeps the buffer only partly filled, so these limits do not set the latency.

---

## Repository layout

| Path | What it is |
|---|---|
| `src/lowlat_dac.c` | the USB DAC mode program (v6) |
| `legacy/lowlat_dac_v5.c` | the v5 version (dropped samples) |
| `src/platform.c`, `src/font.c`, `include/` | screen and font code from [bidhata-menu](https://github.com/bidhata/Hiby-R1-Mod/tree/main/bidhata-menu) |
| `scripts/lowlat-dac-usb.sh` | switches USB to UAC mode → `/usr/bin` |
| `scripts/bidhata-menu.conf` | menu config with the USB DAC items → `/usr/bin` |
| `tools/patch_dac_latency.py` | `hiby_player` patch (argument = number of periods in DAC mode: 4 = v1/v2, 2 = v3, 3 = v4) |
| `tools/patch_kernel_uac_buffer.py` | `xImage` kernel patch |
| `tools/patch_soc_aic_periods.py` | `periods_min` in `soc_aic.ko` (v3/v4) |
| `tools/emu_zboot.py` | runs the kernel decompressor in an emulator (unicorn) for verification |
| `tools/measure_latency.py` | measures latency PC → device → microphone |
| `test/` | host simulation: fake USB and DAC, checks for clicks |

---

## Building

You need Ubuntu/Debian and these packages: `gcc-mipsel-linux-gnu binutils-mips-linux-gnu squashfs-tools p7zip-full genisoimage python3`.

```sh
make                 # lowlat-dac for MIPS32r2 (static, FP32 — same as the stock binaries)
make test            # host simulation: 0 clicks, 0 underruns
```

Building the firmware (v6 as an example):

```sh
# 1. unpack r1.upt of the bidhata 2.0 mod (ISO 9660)
7z x -oiso r1.upt
cat iso/ota_v0/xImage.*          > xImage
cat iso/ota_v0/rootfs.squashfs.* > rootfs.squashfs
sudo unsquashfs -d root rootfs.squashfs

# 2. patches
python3 tools/patch_dac_latency.py root/usr/bin/hiby_player          # 4 periods (v1/v2/v5/v6)
python3 tools/patch_kernel_uac_buffer.py xImage xImage.new
install -m 0755 lowlat-dac scripts/lowlat-dac-usb.sh root/usr/bin/
install -m 0644 scripts/bidhata-menu.conf root/usr/bin/
rm root/usr/bin/strace root/usr/bin/strace-log-merge root/usr/bin/btmon

# 3. rootfs
mksquashfs root rootfs.new -comp lzo -b 131072 -noappend
```

**Packing `r1.upt`:**
- images are cut into 512 KiB chunks: `<img>.NNNN.<md5>`, where the name of chunk N contains the MD5 of chunk N−1, and the first one contains the MD5 of the whole image;
- `ota_md5_<img>.<image md5>` — list of the chunk MD5s;
- `ota_update.in` — image sizes and MD5s;
- `ota_compatibility.in` = `compatibility=hiby_r1_x1600_auto_rf_auto`, plus `ota_v0.ok` and `ota_config.in`;
- everything is packed into an ISO: `genisoimage -f -U -J -joliet-long -r -allow-lowercase -allow-multidot -o r1.upt .`

Ready-made unpack/repack scripts are in [bidhata/Hiby-R1-Mod/unpack_pack](https://github.com/bidhata/Hiby-R1-Mod/tree/main/unpack_pack). Their `repack.sh` does not write `ota_compatibility.in` — for 2.0 you need to add it.

---

## Measuring latency

```sh
pip install sounddevice numpy
python tools/measure_latency.py              # list devices
python tools/measure_latency.py <output> <input>
```

Put the earphone right against the microphone. Take two measurements: through the R1 and through the PC's built-in sound card; the difference is the R1's own latency. The absolute numbers include Windows and microphone buffers, so only the difference is meaningful. Device numbers change when devices are reconnected, so check the list every time.

---

## Credits

- [bidhata/Hiby-R1-Mod](https://github.com/bidhata/Hiby-R1-Mod) — the base mod, the boot menu, the 2.0 firmware teardown, unpack/repack scripts.
- HiBy — the original firmware and drivers.

---

<a id="русская-версия"></a>

# Русская версия

[English](#hiby-r1--low-latency-usb-dac) | **Русский**

Мод прошивки для плеера **HiBy R1**, который превращает его в USB-ЦАП с минимальной задержкой. Например, для игр (CS2 и т. п.), где звук должен совпадать с картинкой.

Основа — мод [bidhata/Hiby-R1-Mod](https://github.com/bidhata/Hiby-R1-Mod) версии **2.0** (база — официальная прошивка HiBy 2.0). Всё, что было в моде, сохраняется: обычный плеер, эквалайзер (PEQ), плейлисты, загрузочное меню Bidhata.

> ⚠️ Это любительский мод, не официальный релиз HiBy. Прошиваешь на свой риск. Версии с патчем ядра (v2–v6) нельзя восстановить с SD-карты, если ядро не загрузится. Все они собраны и проверены в эмуляторе одинаково, а v2, v5 и v6 загрузились на реальном плеере.

---

## Какую версию брать

**v6** — рекомендуемая. В меню появляется отдельный режим **USB DAC LOW LATENCY** с задержкой в единицы миллисекунд, а обычный плеер работает как в v2.

Если нужен только режим DAC внутри плеера HiBy (с эквалайзером), подойдёт и **v2**.

---

## Версии

| Версия | Файл релиза | Что меняет | Своя задержка R1* | MD5 |
|---|---|---|---|---|
| база | — | мод bidhata 2.0 | ~340 мс | `1e2dd2d9711ee7294385c704007e0be1` |
| v1 | `r1-v1-player-buffer.upt` | патч `hiby_player`: буфер в режиме DAC 4×512 вместо 4×4096 | ~140 мс | `fb31620c83cf425989d0502bba664c7c` |
| v2 | `r1-v2-player-kernel.upt` | v1 + патч ядра: буфер USB-драйвера в 4 раза меньше | ~41 мс | `175af0b68d323456fb68bf56dffdb758` |
| v3 | `r1-v3-2periods-experimental.upt` | v2 + 2 периода вместо 4 (`soc_aic.ko`) | ~75 мс ❌ | `1c9a3b758c0256d28b1d61cfb114b85e` |
| v4 | `r1-v4-3periods.upt` | v2 + 3 периода (`soc_aic.ko`) | не мерялась | `b6129de712c229552bf8498e41a0ca20` |
| v5 | `r1-v5-lowlat-dac.upt` | v2 + отдельный режим `lowlat-dac` в меню (компенсация часов выбрасыванием сэмплов) | LOW 27 мс, ULTRA 19 мс | `38dd307473afd52d24556efef8e167fb` |
| **v6** | `r1-v6-lowlat-dac-smooth.upt` | как v5, но `lowlat-dac` с постоянным тактом 1 мс и плавным ресемплингом | **ULTRA ~5–7 мс** | `308cb1a4d4add6280ad3f35009264979` |

\* «Своя задержка» = замер через R1 минус замер через встроенную звуковую карту ПК (`tools/measure_latency.py`, Windows, MME, микрофон веб-камеры). Погрешность — несколько миллисекунд. Для v1–v4 указан режим DAC в HiBy Player, для v5/v6 — отдельный режим из меню.

**Замечания по версиям:**
- **v3** хуже v2: 2 периода по 512 кадров — слишком мало для плеера HiBy, буфер опустошается, и задержка растёт. Оставлена для истории.
- **v5:** часы ПК и плеера расходятся (~0,06%), и v5 выбрасывала лишние сэмплы, ~30 в секунду. На некоторых треках это слышно как лёгкий треск. v6 делает это плавным изменением скорости.
- **v5 и v6:** ради места убраны отладочные утилиты `strace`, `strace-log-merge`, `btmon`, чтобы rootfs не стал больше проверенного.

---

## Установка

1. Скачай нужный файл из **Releases**.
2. Переименуй его в **`r1.upt`** — плеер ищет файл только с этим именем.
3. Положи в **корень SD-карты**.
4. В загрузочном меню выбери **UTILITIES → FIRMWARE UPDATE (SD)** или обнови прошивку с карты обычным способом.

Откат — прошить оригинальный `r1.upt` мода bidhata (или официальный HiBy) тем же способом.

---

## Режим USB DAC LOW LATENCY (v5, v6)

Отдельная маленькая программа `lowlat-dac` запускается из загрузочного меню **вместо** плеера HiBy и делает только одно: USB → ЦАП CS43131 → выход на наушники. Режим выбирается при включении, перепрошивка для переключения не нужна.

| Пункт меню | Где | Буфер ЦАП |
|---|---|---|
| **USB DAC LOW LATENCY** | главный экран | 12 мс |
| **USB DAC SAFE 25MS** | UTILITIES | 25 мс |
| **USB DAC ULTRA 6MS** | UTILITIES | 6 мс |

**Управление:**
- **Vol + / Vol −** — громкость (0–100, сохраняется между запусками);
- **Power** — экран вкл/выкл (сам гаснет через 30 с);
- **удерживать Play/Pause ~1,5 с** — выход: плеер перезагрузится в меню, оттуда **HIBY PLAYER** запускает обычный плеер.

**Экран (v6):**
- `PLAYING` / `READY (SILENCE)` — звук идёт / ПК ничего не шлёт, выход работает и выдаёт тишину;
- `BUFFER` — заполнение буфера ЦАП, `INPUT` — входная очередь;
- `SPEED` — подстройка скорости под часы ПК, около ±0,06% — норма;
- `GAPS` / `XRUN` — провалы входа / опустошения буфера ЦАП, должны быть 0.

В v5 вместо `SPEED`/`GAPS` был счётчик `SLIP`: число выброшенных или повторённых сэмплов, он постоянно растёт.

Эквалайзера в этом режиме нет: PEQ — часть плеера HiBy. DSD (native и DoP) не поддерживается, выход глушится.

---

## Как это работает

```
ПК ──USB (UAC2, async)──► ядро: f_uac_sa (кольцевой буфер) ──/dev/uac_sa──► плеер ──ALSA──► CS43131 ──► наушники
```

### Почему у стокового режима DAC большая задержка

1. `hiby_player` выводит звук DAC через тот же путь, что и музыку (`ot_tiny_alsa`): 4 периода по 4096 кадров (при 192 кГц — по 32768). Писатель блокируется, поэтому буфер всегда полный: ~341 мс при 48 кГц, ~683 мс при 192 кГц.
2. Драйвер `uac_sa` через асинхронную обратную связь держит свой буфер наполовину заполненным: ещё ~85 мс при 48 кГц.

### Патч `hiby_player` (v1–v6)

В `pcm_tiny_alsa_init` (`0x725298`) вставлен вызов небольшой вставки в свободное место в конце кода (`0x875b70`). Пока работает поток USB DAC (флаг `0x928d68`), она выбирает период — наименьшую степень двойки ≥ 4096 байт, при которой `period × 100 ≥ rate` — то есть ~43 мс буфера на любой частоте. Обычное воспроизведение не затронуто. Порция чтения с USB уменьшена с 10 до 5 мс (`0x719e80`). Сегмент `PT_LOAD` расширен на размер вставки. В v3/v4 вставка ещё и уменьшает число периодов.

### Патч ядра (v2–v6)

`afunc_set_alt`, VA `0x8036a724`: `sll s1,a0,5` → `sll s1,a0,3`. Кольцевой буфер `uac_sa` становится в 4 раза меньше, при половинном заполнении это ~21 мс вместо ~85. Ядро сжимается заново через GNU `gzip -9` с теми же именем и mtime (исходное ядро так воспроизводится байт в байт), CRC uImage пересчитываются. Родной распаковщик ядра проверен в эмуляторе (`tools/emu_zboot.py`): распакованное ядро совпадает с ожидаемым, переход идёт в `kernel_entry`.

### `lowlat-dac` (v5, v6)

- Выключает обратную связь в ядре (`/sys/class/android_usb/f_uac_sa/dynamic_feedback = 0`) и забирает данные из `/dev/uac_sa` каждые 0,25 мс, поэтому буфер ядра почти пуст.
- **v6:** выход ЦАП работает **постоянно** с тактом 1 мс (`clock_nanosleep` с абсолютным временем, поток `SCHED_FIFO`, `mlockall`). Буфер ALSA всё время доливается до цели; при тишине с ПК пишется тишина, без перезапусков потока.
- **v6:** звук с USB идёт во входную очередь (~3 мс) и проигрывается через ресемплер с кубической интерполяцией (Catmull-Rom). Коэффициент следует за уровнем очереди (пропорциональное регулирование, сглаживание ~100 мс), поэтому расхождение часов ПК и плеера становится плавной подстройкой скорости, а не выброшенными сэмплами.
- **v5:** ALSA заполнялся по мере прихода данных, расхождение часов компенсировалось выбрасыванием или повтором одного сэмпла (до 1 за мс).
- Громкость — регуляторы кодека `Left/Right Playback Volume` по таблице `MDB` из `usr/resource/ot_devices.json`, как у HiBy. Выход — `Output Port Switch = 2` (headset).
- USB переключается в режим UAC штатным скриптом HiBy `uac_device_config.sh` (VID `0x32BB`, PID `0x0004`); перед этим выключаются режим накопителя и ADB (`scripts/lowlat-dac-usb.sh`).

**Интерфейс `/dev/uac_sa`** (разобран по ядру):
- `ioctl(0)` — 1, когда буфер заполнен наполовину;
- `ioctl(1)` — `{format (1 = PCM, 2 = DSD), rate, 32}`;
- `read()` — 32-битные стерео-сэмплы (16/24 бит дополняются влево), 0 если данных меньше запрошенного, −1 если поток остановлен или сменилась частота.

**Ограничения железа:** драйвер звука `soc_aic.ko` требует период не меньше 4096 байт (512 кадров S24_LE стерео) и минимум 4 периода. `lowlat-dac` держит буфер заполненным лишь частично, поэтому эти ограничения задержку не задают.

---

## Структура репозитория

| Путь | Что это |
|---|---|
| `src/lowlat_dac.c` | программа режима USB DAC (v6) |
| `legacy/lowlat_dac_v5.c` | версия из v5 (выбрасывание сэмплов) |
| `src/platform.c`, `src/font.c`, `include/` | экран и шрифт из [bidhata-menu](https://github.com/bidhata/Hiby-R1-Mod/tree/main/bidhata-menu) |
| `scripts/lowlat-dac-usb.sh` | переключение USB в режим UAC → `/usr/bin` |
| `scripts/bidhata-menu.conf` | конфиг меню с пунктами USB DAC → `/usr/bin` |
| `tools/patch_dac_latency.py` | патч `hiby_player` (аргумент — число периодов в DAC: 4 = v1/v2, 2 = v3, 3 = v4) |
| `tools/patch_kernel_uac_buffer.py` | патч ядра `xImage` |
| `tools/patch_soc_aic_periods.py` | `periods_min` в `soc_aic.ko` (v3/v4) |
| `tools/emu_zboot.py` | запуск распаковщика ядра в эмуляторе (unicorn) для проверки |
| `tools/measure_latency.py` | замер задержки ПК → устройство → микрофон |
| `test/` | симуляция для ПК: фальшивые USB и ЦАП, проверка на щелчки |

---

## Сборка

Нужны Ubuntu/Debian и пакеты: `gcc-mipsel-linux-gnu binutils-mips-linux-gnu squashfs-tools p7zip-full genisoimage python3`.

```sh
make                 # lowlat-dac для MIPS32r2 (static, FP32 — как родные бинарники)
make test            # симуляция на ПК: 0 щелчков, 0 опустошений
```

Сборка прошивки (на примере v6):

```sh
# 1. распаковать r1.upt мода bidhata 2.0 (ISO 9660)
7z x -oiso r1.upt
cat iso/ota_v0/xImage.*          > xImage
cat iso/ota_v0/rootfs.squashfs.* > rootfs.squashfs
sudo unsquashfs -d root rootfs.squashfs

# 2. патчи
python3 tools/patch_dac_latency.py root/usr/bin/hiby_player          # 4 периода (v1/v2/v5/v6)
python3 tools/patch_kernel_uac_buffer.py xImage xImage.new
install -m 0755 lowlat-dac scripts/lowlat-dac-usb.sh root/usr/bin/
install -m 0644 scripts/bidhata-menu.conf root/usr/bin/
rm root/usr/bin/strace root/usr/bin/strace-log-merge root/usr/bin/btmon

# 3. rootfs
mksquashfs root rootfs.new -comp lzo -b 131072 -noappend
```

**Упаковка `r1.upt`:**
- образы режутся на куски по 512 КиБ: `<img>.NNNN.<md5>`, где в имени куска N стоит MD5 куска N−1, а у первого — MD5 всего образа;
- `ota_md5_<img>.<md5 образа>` — список MD5 кусков;
- `ota_update.in` — размеры и MD5 образов;
- `ota_compatibility.in` = `compatibility=hiby_r1_x1600_auto_rf_auto`, плюс `ota_v0.ok` и `ota_config.in`;
- всё собирается в ISO: `genisoimage -f -U -J -joliet-long -r -allow-lowercase -allow-multidot -o r1.upt .`

Готовые скрипты распаковки и упаковки — в [bidhata/Hiby-R1-Mod/unpack_pack](https://github.com/bidhata/Hiby-R1-Mod/tree/main/unpack_pack). Их `repack.sh` не пишет `ota_compatibility.in` — для 2.0 его нужно добавить.

---

## Как мерить задержку

```sh
pip install sounddevice numpy
python tools/measure_latency.py              # список устройств
python tools/measure_latency.py <выход> <вход>
```

Наушник кладётся вплотную к микрофону. Сделай два замера: через R1 и через встроенную звуковую карту ПК, разница — собственная задержка R1. Абсолютные числа включают буферы Windows и микрофона, поэтому смысл имеет только разница. Номера устройств меняются при переподключении, так что каждый раз смотри список заново.

---

## Благодарности

- [bidhata/Hiby-R1-Mod](https://github.com/bidhata/Hiby-R1-Mod) — база мода, загрузочное меню, разбор прошивки 2.0, скрипты распаковки и упаковки.
- HiBy — оригинальная прошивка и драйверы.
