# Z28 Pro: Bluetooth RTL8822BS (Fn-Link 6222B)

Работает с 2026-12-11. Ядро `6.18.57-ophub`, драйвер `hci_uart` (H5, serdev) и `btrtl`.

## Подключение
- UART: `uart2` (`ff130000`, `ttyS2`), пины `uart2m1-xfer` (gpio2 PA0/PA1). Это те же пины,
  что у отладочной консоли, поэтому консоль ядра на `ttyS2` надо выключить.
- RTS/CTS не разведены.
- BT_REG_ON: gpio1 PD0 (gpio1-24), active high. Взято из Android DTB.
- Host-wake (gpio1 PD2 в Android) не подключён: в DTS эту линию держит регулятор `vcc_host1_5v`.
- Протокол H5 (3-wire), стартовая скорость 115200 8E1. Чип отвечает на H5 sync, ROM `lmp_subver=8822`, rom version 2.

## Что нужно
1. Узел в DTB (в `rk3328-z28pro.dts` он уже есть):
   ```
   &uart2 {
       bluetooth {
           compatible = "realtek,rtl8822bs-bt";
           enable-gpios = <&gpio1 RK_PD0 GPIO_ACTIVE_HIGH>;
       };
   };
   ```
   Совместимое `realtek,rtl8822bs-bt` есть только в `hci_uart` ядра ophub, в mainline его нет.
2. Убрать консоль ядра с `ttyS2`: в `/boot/armbianEnv.txt` строка `console=display`.
   Иначе на `ttyS2` сидят консоль и getty.
3. Конфиг прошивки без аппаратного контроля потока. Оригинальный `rtl_bt/rtl8822bs_config.bin`
   включает его: запись 0x000c, data[12] бит 2. После перехода на 1,5 Мбод драйвер ждёт CTS,
   и загрузка прошивки падает: `command 0xfc20 tx timeout`, `download fw command failed (-110)`.
   Исправленная копия лежит в `/lib/firmware/updates/rtl_bt/rtl8822bs_config.bin`
   (байт по смещению 21 изменён с `0x5f` на `0x5b`). Firmware loader берёт файл из `updates/`
   раньше основного, а пакет прошивок этот путь не перезаписывает. Как сделать копию:
   ```
   python3 -c "b=bytearray(open('/lib/firmware/rtl_bt/rtl8822bs_config.bin','rb').read()); b[21]&=~4; open('/lib/firmware/updates/rtl_bt/rtl8822bs_config.bin','wb').write(b)"
   ```
4. Пакет `bluez` (`bluetoothctl`, `btmgmt`).

## Проверено
- После перезагрузки `hci0` поднимается сам: `fw version 0xaa897e1c`, адрес `54:C9:DF:66:77:C6`.
  Статус `powered ssp br/edr le secure-conn`.
- `bluetoothctl scan on` видит устройства вокруг.
- В логе есть сообщение `broken local ext features page 2`. Оно безвредно, это известная особенность Realtek.
- Скорость после загрузки прошивки 1,5 Мбод без контроля потока. Если появятся потери на
  больших объёмах, можно снизить скорость в конфиге: запись 0x000c, data[0..3]
  (`0x0252C014` = 115200).

## Связь с Wi-Fi
BT_REG_ON нужен и для Wi-Fi: без него первая инициализация `rtw88` падает с `-110`
(см. `WIFI-RTW88.md`). Поэтому узел bluetooth нужен, даже если сам BT не используется.

## На SD сейчас
- DTB `rockchip/rk3328-z28pro-sd-v2.dtb`, собранный из ветки `z28pro` (коммит `d64c4277`,
  fix1 + bluetooth + OHCI) с `fdtput /usb@ff580000 dr_mode host`. Копия лежит в `out/sdext/`.
  Предыдущие DTB (`fix1-bt`, `fix1`, исходный) оставлены рядом.
- В `armbianEnv.txt` указаны `fdtfile=` на этот DTB и `console=display`.
- Включён `bluetooth.service`.
