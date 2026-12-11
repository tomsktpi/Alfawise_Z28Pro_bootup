# Alfawise Z28 Pro: mainline U-Boot и DTB

Поддержка ТВ-приставки **Alfawise Z28 Pro** (Rockchip RK3328, 2 ГБ RAM, 16 ГБ eMMC) в mainline
U-Boot **v2024.10** и Device Tree для mainline-ядра Linux. Проверено с Armbian (ophub),
ядро `6.18.57-ophub`, система на microSD.

## Что работает

| Узел | Состояние | Примечание |
|---|---|---|
| eMMC (HS200, 150 МГц) | работает | |
| microSD (слот TF, `sdmmc_ext`) | работает | BootROM с него не грузится, см. «Ограничения» |
| Gigabit Ethernet (RTL8211E, RGMII) | работает | 1000/Full, SMB-чтение ~56 МБ/с без ошибок |
| Wi-Fi RTL8822BS (Fn-Link 6222B, SDIO) | работает | `rtw88_8822bs`, SDIO 50 МГц high-speed, ~3 МБ/с при −62 dBm |
| Bluetooth RTL8822BS (UART H5) | работает | нужны файлы из `linux/`, см. [docs/BLUETOOTH.md](docs/BLUETOOTH.md) |
| USB 3.0 порт (xhci) | работает | SuperSpeed 5 Гбит/с, `uas`: HDD через ASM1153E читается со скоростью 193–214 МБ/с (это предел диска); USB 2.0-устройства тоже работают |
| USB 2.0 порт (EHCI + OHCI) | работает | full-speed устройство (C-Media CM106) работает через OHCI |
| USB OTG | в U-Boot | нужен для rockusb; в Linux переключён в host |
| USB-клавиатура в U-Boot | работает | прерывание автозагрузки и ввод команд; изредка теряется нажатие (см. «Ограничения») |
| HDMI (видео) | работает | в U-Boot: логотип и текстовая консоль; в Linux: консоль на мониторе, EDID и DDC читаются, 1080p60 (148,5 МГц) из EDID; звук по HDMI не проверялся |
| ИК-приёмник (`gpio-ir-receiver`, gpio2 PA2) | работает | сканкоды приходят; раскладка `rc-beelink-gs1` не совпадает с родным пультом (NEC extended, адрес `0x4040`), для кнопок нужна своя |
| S/PDIF (оптика), spdifm0 = gpio0 PD3 | работает | проверено петлёй: тон 1 кГц с S/PDIF записан на вход USB-карты, частота и уровень совпали |
| Аналоговый кодек | включён, как в стоке | разъёма на плате нет |
| Датчик температуры (tsadc) | работает | аварийный сброс через CRU, как в стоке |

## Структура

```
patches/   патчи к U-Boot v2024.10
boot/      готовые образы U-Boot, загрузчик для RKDevTool и DTB для Linux
linux/     файлы для корневой ФС (Bluetooth/Wi-Fi)
build/     конфиг сборки U-Boot и команда сборки в Docker
docs/      подробности по Bluetooth и Wi-Fi
SHA256SUMS контрольные суммы boot/ и linux/
```

## Патчи (`patches/`)

Серия к тегу `v2024.10` (git://source.denx.de/u-boot.git):

| Файл | Что делает |
|---|---|
| `0001-…board-support.patch` | плата: DTS (алиасы eMMC = `mmc0`, microSD = `mmc2`; OTG в режиме host), `-u-boot.dtsi` (OTG в U-Boot для rockusb/ums), defconfig `z28pro-rk3328_defconfig`, адрес boot-mode регистра |
| `0002-…SDMMC_EXT-clock-support.patch` | драйвер клоков RK3328: `SCLK_SDMMC_EXT` (CLKSEL_CON43); без него слот microSD в U-Boot не работает |
| `0003-…fix-PHY-reset-GPIO-and-IO-domains.patch` | сброс PHY на gpio2 PC1, vccio5/6 = 3,3 В |
| `0004-…add-RTL8822BS-Bluetooth.patch` | узел Bluetooth на `uart2` |
| `0005-…enable-OHCI-on-host.patch` | OHCI для USB 1.1 на host0 |
| `0006-…enable-S-PDIF-tune-….patch` | S/PDIF (spdifm0 + `linux,spdif-dit`), SDIO 50 МГц + `cap-sdio-irq`, свойства tsadc, `compatible = "alfawise,z28-pro"`, удалены неиспользуемые узлы, исправлен SMBIOS |
| `0007-…HDMI-console-in-U-Boot-sync-d….patch` | консоль U-Boot на HDMI (`stdin`/`stdout`/`stderr` в `z28pro.env`); defconfig приведён к прошитому образу: видео, Rockusb по кнопке Recovery, USB gadget, окружение из `z28pro.env`, сохранённое окружение на eMMC |
| `0008-…USB-keyboard-in-U-Boot.patch` | USB-клавиатура в U-Boot: `USB_KEYBOARD`, опрос через очередь interrupt-запросов, `usb start` в `preboot`, `stdin=serial,usbkbd`, отсчёт 3 с |
| `z28pro-v2024.10-full.diff` | всё вышеперечисленное одним diff-ом (только файлы платы) |

Применение:

```sh
git clone https://source.denx.de/u-boot/u-boot.git && cd u-boot
git checkout v2024.10
git am /path/to/patches/000*.patch
```

Те же коммиты есть веткой `z28pro` в форке: https://github.com/tomsktpi/u-boot/tree/z28pro

## Сборка

Сборка в `debian:bookworm` (Docker), полная команда в [build/docker-build.txt](build/docker-build.txt).
Нужны `rkbin` (`rk322xh_bl31_v1.49.elf` и `rk3328_ddr_333MHz_v1.22.bin`). Defconfig из патчей 0007–0008
содержит всё нужное, дополнительные правки `.config` не требуются. Итоговый `.config` лежит в
[build/u-boot.config](build/u-boot.config).

```sh
make z28pro-rk3328_defconfig
make CROSS_COMPILE=aarch64-linux-gnu- BL31=<bl31.elf> ROCKCHIP_TPL=<ddr.bin> -j$(nproc)
```

DTB для Linux собирается из DTS платы обычными `cpp`+`dtc`, без `-u-boot.dtsi`. `make dtbs` в
дереве U-Boot для этого не подходит: U-Boot подмешивает свой `-u-boot.dtsi` во все DTB, и в Linux
попали бы `dr_mode = "otg"` и служебные узлы U-Boot.

```sh
cd dts/upstream
cpp -nostdinc -undef -D__DTS__ -x assembler-with-cpp -I include -I src/arm64 \
    -I src/arm64/rockchip src/arm64/rockchip/rk3328-z28pro.dts \
  | dtc -I dts -O dtb -@ -o rk3328-z28pro.dtb -
```

Тот же DTS можно собрать и в дереве ядра Linux (`arch/arm64/boot/dts/rockchip/`).

## Готовые образы (`boot/`)

Ровно то, что сейчас загружает проверенную приставку.

| Файл | Куда | Происхождение |
|---|---|---|
| `idbloader.img` | eMMC, сектор 64 | TPL+SPL, считан с работающей eMMC |
| `u-boot.itb` | eMMC, сектор 16384 | U-Boot с HDMI и USB-клавиатурой + ATF (патчи 0001–0008), совпадает с eMMC побайтно |
| `u-boot-rockchip.bin` | eMMC, сектор 64 | `idbloader.img` и `u-boot.itb`, склеенные с нужными смещениями |
| `rk3328_loader_v1.22.250.bin` | не записывается | загрузчик для RKDevTool / `rkdeveloptool` (`RKBOOT/RK3328MINIALL.ini` из rkbin, лицензия Rockchip в `LICENSE.rkbin`) |
| `rk3328-z28pro.dtb` | `/boot/dtb/rockchip/` на SD | DTB для Linux (0001–0006), собран из DTS через `cpp`+`dtc` |

Проверка: `sha256sum -c SHA256SUMS`.

### Окружение U-Boot

Настройки U-Boot встроены в образ из файла `z28pro.env`:

```
boot_targets=mmc2 usb0 mmc0      # сначала microSD, потом USB, потом eMMC
preboot=... rockusb ...; usb start; mmc dev 2; mmc rescan
bootcmd=bootflow scan
stdin=serial,usbkbd              # ввод с UART и с USB-клавиатуры
stdout=serial,vidconsole         # консоль и на UART, и на HDMI
stderr=serial,vidconsole
```

- Окружение может храниться и на eMMC (смещение `0x3F8000`, 32 КиБ). Сохранённое окружение
  **перекрывает** встроенное. На проверенной приставке его нет, поэтому при каждой загрузке U-Boot
  пишет `*** Warning - bad CRC, using default environment`. Так и задумано.
- **Не выполняйте `saveenv`**, если не хотите закрепить текущие настройки: после этого изменения
  `z28pro.env` в новых сборках перестанут действовать. Сбросить сохранённое окружение можно,
  обнулив эту область (из Linux, eMMC = `/dev/mmcblk0`):
  ```sh
  dd if=/dev/zero of=/dev/mmcblk0 bs=512 seek=8128 count=64 conv=fsync
  ```
- `stdin` обязателен. Без него U-Boot не может настроить консоль и молча оставляет вывод
  только на UART, хотя в логе печатает `Out: serial,vidconsole`. Пока USB не запущен, `usbkbd`
  просто пропускается, а после `usb start` клавиатура подключается к `stdin` сама.
- `usb start` в `preboot` добавляет к загрузке 1–2 секунды: без него клавиатура во время отсчёта
  не работает.
- Пустая строка в `z28pro.env` обрывает окружение: всё, что после неё, не попадёт в образ.

## Файлы для Linux (`linux/`)

- `firmware/updates/rtl_bt/rtl8822bs_config.bin`: конфиг BT с выключенным аппаратным flow control
  (на плате нет RTS/CTS), класть в `/lib/firmware/updates/rtl_bt/`.
- Для Wi-Fi своих файлов прошивки не нужно: подходят стандартный `rtw88/rtw8822b_fw.bin` и
  немодифицированные модули `rtw88_*` из ядра.
- `modprobe.d/rtw88-8822bs-retry.conf`: загружает `hci_uart` раньше `rtw88_8822bs` (Wi-Fi нормально
  инициализируется только при поднятом BT_REG_ON). Класть в `/etc/modprobe.d/`.
- В `/boot/armbianEnv.txt`:
  ```
  fdtfile=rockchip/rk3328-z28pro.dtb
  console=display
  ```
  `console=display` обязателен: пины отладочного UART2 заняты Bluetooth.
  Консоль U-Boot при этом всё равно выводится и на HDMI, и на UART2.
- **Не используйте `video=HDMI-A-1:1920x1080@60e`** в `extraargs` (так стоит в образе ophub). Из этой
  строки ядро вычисляет тайминги с частотой пикселей 172,78 МГц, а HDMI-PHY RK3328 её не поддерживает
  (`User-defined mode not supported`), и режим откатывается к 1024×768. Без `video=` ядро берёт режим
  из EDID: 1080p60 на 148,5 МГц.

## Настройка стокового образа Armbian (ophub)

Проверено на Armbian 26.11 (trixie) от ophub с ядром `6.18.57-ophub`, образ для RK3328.
Пакеты ставить не нужно, всё делается копированием файлов и правкой `armbianEnv.txt`.
Bluetooth через `realtek,rtl8822bs-bt` поддерживает только `hci_uart` ядра ophub.

1. **DTB:**
   ```sh
   cp boot/rk3328-z28pro.dtb /boot/dtb/rockchip/
   ```
2. **`/boot/armbianEnv.txt`:**
   - `fdtfile=rockchip/rk3328-z28pro.dtb`;
   - `console=display`, а не `serial` или `both`. Отладочный UART2 занят Bluetooth, и консоль на
     `ttyS2` не даст ему работать;
   - из `extraargs` убрать `video=HDMI-A-1:1920x1080@60e`, если есть (см. «Файлы для Linux»).
3. **Bluetooth** (конфиг без аппаратного flow control):
   ```sh
   mkdir -p /lib/firmware/updates/rtl_bt
   cp linux/firmware/updates/rtl_bt/rtl8822bs_config.bin /lib/firmware/updates/rtl_bt/
   ```
   Оригинальный `/lib/firmware/rtl_bt/rtl8822bs_config.bin` трогать не нужно: каталог `updates`
   имеет приоритет.
4. **Порядок загрузки модулей BT → Wi-Fi:**
   ```sh
   cp linux/modprobe.d/rtw88-8822bs-retry.conf /etc/modprobe.d/
   ```
5. Перезагрузиться и проверить:
   ```sh
   cat /proc/device-tree/compatible        # alfawise,z28-pro
   ethtool eth0 | grep Speed               # 1000Mb/s
   ip link show wlan0                      # интерфейс есть
   bluetoothctl list                       # есть контроллер
   aplay -l | grep SPDIF                   # карта SPDIF
   dmesg | grep -i 'rtw88\|hci0'           # без ошибок -110 / tx timeout
   ```

Если ядро не загрузилось с новым DTB, верните прежнее значение `fdtfile`, смонтировав
`/boot` на другой машине.

## Ограничения

- **BootROM не грузится со слота microSD**, поэтому U-Boot должен стоять в eMMC. Уже он находит
  систему на microSD и грузит её.
- **Wi-Fi без UHS.** В стоковом Android стоит SDR104 на 150 МГц. В mainline для UHS нужна команда
  CMD11, а модуль на неё не отвечает (IO у него фиксированно 1,8 В), и карта перестаёт
  определяться. Поэтому SDIO работает в high-speed на 50 МГц. Скорость Wi-Fi упирается в драйвер
  и эфир, а не в шину: на 15 МГц результат тот же.
- Поддержка Bluetooth через `realtek,rtl8822bs-bt` есть только в `hci_uart` ядра ophub.
- **USB-клавиатура в U-Boot иногда теряет нажатие.** Проверены три режима опроса: по умолчанию
  (interrupt) нажатия теряются часто; через control endpoint клавиатура, отвечающая STALL на
  GET_REPORT (проверено на 1ea7:0907), вообще не подключается; очередь interrupt-запросов
  (`SYS_USB_EVENT_POLL_VIA_INT_QUEUE`) работает лучше всех, её и используем.
- **Отладочный UART2** (1 500 000 бод, 3,3 В) делит линии с Bluetooth. Для чтения логов достаточно
  подключить GND и RX адаптера к TX платы. TX адаптера подключайте через резистор ~1 кОм и только
  на время отладки U-Boot: в Linux Bluetooth-модуль сам передаёт по этой линии, и с подключённым TX
  адаптера прошивка BT не загружается (`Invalid header checksum`, `download fw command failed`).
- Безобидные сообщения в dmesg: `avdd-0v9/avdd-1v8 supply not found` (HDMI) и
  `failed to get ack on domain 'hevc'`.
- Для отправки в upstream нужно ещё прописать вендора `alfawise` в `vendor-prefixes.yaml`.

## Прошивка

> **Внимание.** Запись загрузчика в eMMC заменяет стоковый U-Boot, и Android с eMMC после этого не
> загрузится. Ошибка в адресе или файле может сделать приставку «кирпичом», который
> восстанавливается только через режим MaskROM (замыкание контактов на плате). Всё на свой риск.

Записываются два образа:

| Файл | Сектор eMMC | Размер | Блоков по 512 Б | CRC32 |
|---|---|---|---|---|
| `idbloader.img` | `0x40` (64) | `0x1E000` | `0xF0` | `18d4b9cd` |
| `u-boot.itb` | `0x4000` (16384) | `0x10CC00` | `0x866` | `91eb8c42` |

Вместо них можно записать один `u-boot-rockchip.bin` в сектор `0x40`: это те же два образа,
уже разнесённые по нужным смещениям. Он больше, около 9 МБ, поэтому для UART неудобен.

Система (Armbian) ставится на microSD, см. раздел «Настройка стокового образа Armbian». U-Boot сам
найдёт её на карте: сначала проверяется microSD, потом USB, потом eMMC.

### Бэкап

До первой прошивки сохраните первые 16 МиБ eMMC (секторы `0`…`0x7FFF`): загрузчик, таблицу
разделов, стоковые `uboot` и `trust`. **Бэкап публиковать нельзя:** там же лежит vendor storage
Rockchip с серийным номером, MAC-адресами и ключами конкретной приставки.

- **RKDevTool:** приставка в режиме Loader или MaskROM (см. ниже), вкладка «Advanced Function»,
  кнопка «Export Image»: Start Sector `0x0`, Count `0x8000`.
- **`rkdeveloptool` (Linux):** `rkdeveloptool rl 0 0x8000 z28pro-emmc-16M.bin`.

Стоковый U-Boot умеет только принимать файлы по X/YMODEM, а отдать бэкап по UART не может.
Поэтому даже при прошивке через UART бэкап делается через USB.

### Через UART

Проверен только приём файла по YMODEM в стоковом U-Boot. Вся последовательность целиком на
стоковой приставке не прогонялась, поэтому команды сверяйте с `help` своего U-Boot.

Нужен USB-UART адаптер на **3,3 В** (не 5 В), подключённый к отладочному UART2 платы:
1 500 000 бод, 8N1, без управления потоком. Терминал должен уметь отправлять файлы по YMODEM:
TeraTerm, ExtraPuTTY или `minicom` с `lrzsz`. TX адаптера лучше подключать через резистор
около 1 кОм (см. «Ограничения»).

1. Включите приставку и прервите автозагрузку стокового U-Boot (любая клавиша или Ctrl+C).
2. Найдите eMMC и выберите её. Это устройство размером около 14,7 ГиБ, обычно номер `0`:
   ```
   mmc list
   mmc dev 0
   mmc info
   ```
3. Примите `idbloader.img` по YMODEM, проверьте и запишите в сектор `0x40`:
   ```
   loady 0x02000000
   ```
   В терминале: отправить файл по YMODEM, выбрать `idbloader.img`. U-Boot должен сообщить
   `Total Size = 0x0001e000`. Дальше:
   ```
   crc32 0x02000000 0x1e000
   mmc write 0x02000000 0x40 0xf0
   ```
   `crc32` должен показать `18d4b9cd`. Если результат другой, ничего не записывайте и повторите
   приём.
4. Так же с `u-boot.itb` (`Total Size = 0x0010cc00`, CRC32 `91eb8c42`):
   ```
   loady 0x02000000
   crc32 0x02000000 0x10cc00
   mmc write 0x02000000 0x4000 0x866
   ```
5. Проверьте, что записалось, прочитав образы обратно с eMMC:
   ```
   mmc read 0x04000000 0x40 0xf0
   crc32 0x04000000 0x1e000
   mmc read 0x04000000 0x4000 0x866
   crc32 0x04000000 0x10cc00
   ```
   Должны получиться `18d4b9cd` и `91eb8c42`. После этого выполните `reset`.

Если появятся образы новой версии, размеры, число блоков и CRC32 возьмите из этого раздела для неё.
Число блоков равно размеру файла, делённому на 512 с округлением вверх.

### Через RKDevTool, без UART (не проверено)

Нужны RKDevTool (Windows, вместе с драйвером `DriverAssitant`) и кабель USB A–A к OTG-порту
приставки.

1. Переведите приставку в режим Loader: удерживайте кнопку Recovery/Reset и подключите питание. RKDevTool должен показать `Found One LOADER Device`. Если устройство
   определяется как `MASKROM`, это тоже подходит.
2. Сделайте бэкап (см. выше).
3. Вкладка «Download Image». Заполните таблицу:

   | Адрес | Имя | Путь |
   |---|---|---|
   | — (тип Loader) | Loader | `rk3328_loader_v1.22.250.bin` |
   | `0x00000040` | idbloader | `idbloader.img` |
   | `0x00004000` | uboot | `u-boot.itb` |

   Галка «Write by Address» должна стоять. Нажмите «Run».
4. После прошивки приставка перезагрузится в новый U-Boot.

С уже установленным mainline U-Boot режим Loader включается так же: удерживайте Recovery при
включении, и U-Boot запустит `rockusb`.

### Откат на стоковый загрузчик

Запишите бэкап обратно в сектор `0`: в RKDevTool строкой `0x00000000` с файлом бэкапа или через
`rkdeveloptool wl 0 z28pro-emmc-16M.bin`. Через UART: `loady 0x02000000` (16 МиБ), затем
`mmc write 0x02000000 0 0x8000`.
