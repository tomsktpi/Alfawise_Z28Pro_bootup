# Alfawise Z28 Pro (2/16 GB) — Custom Firmware & U-Boot / DTB

## 🇷🇺 Описание и предупреждения (RU)

Сборка предназначена для «оригинальной» ревизии ТВ-приставки **Alfawise Z28 Pro (2 ГБ ОЗУ / 16 ГБ ПЗУ)**.

> 🚨 **ВНИМАНИЕ! ОПАСНОСТЬ ОКИРПИЧИВАНИЯ!**
> * Прошивка **НЕ ТЕСТИРОВАЛАСЬ** целиком (возможно, вообще не прошьётся).
> * Существует высокий риск получить «кирпич», восстановить который можно будет только замыканием контактов (пятаков) на материнской плате для принудительного входа в режим **MASKROM**.
> * Используйте на свой страх и риск!

### Особенности сборки
* **База:** `LUSHEN_XJH_RK28_V10_A7_1_RTL8822BS_lpddr3_z28pro*****`
* **Загрузчики:** Обновлённые `uboot` и `trust`.
* **Порядок загрузки (Boot order):** `SD-карта` ➔ `eMMC` ➔ `USB`.
* **Вход в MASKROM:** При зажатой аппаратной кнопке (Reset) устройство должно сразу выпадать в режим `MASKROM`.
* **Инструмент прошивки:** Подготовлено для **RKDevTool v2.39** (вкладка `Upgrade Firmware`).

### Статус тестирования
* **Образ прошивки:** Не проверялся.
* **`uboot.bin`:** Протестирован отдельно — загружался через терминал (припаянный к UART на материнской плате) по протоколу `YMODEM` с последующей прошивкой из оперативной памяти.

### Поддержка Armbian (`rk3328-z28pro-sd.dtb`)
В репозитории присутствует файл дерева устройств **`rk3328-z28pro-sd.dtb`**, подготовленный для образа:
`Armbian_26.11.0_rockchip_rk3318-box_trixie_6.18.57_server_2026.10.17.img`

* **Что работает (по тестам):**
  * Гигабитный Ethernet (1000 Мбит/с)
  * Порты `2× USB 2.0` и `1× USB 3.0`
  * Wi-Fi на стоковых драйверах (проверено сканирование и обнаружение сетей 2.4 ГГц и 5 ГГц).

---

### Расшифровка базовой платформы (`LUSHEN_XJH_RK28...`)

| Параметр | Значение | Описание |
| :--- | :--- | :--- |
| **`LUSHEN` / `XJH`** | OEM / ODM | Производитель/разработчик материнской платы (Alfawise, Topleo и др.). |
| **`RK28`** | SoC | Процессор **Rockchip RK3328** (4× ARM Cortex-A53, GPU Mali-450). |
| **`V10`** | Board Rev. | Ревизия материнской платы (версия 1.0). |
| **`A7_1`** | Base OS | Базовая версия ОС — **Android 7.1 (Nougat)**. |
| **`RTL8822BS`** | Wi-Fi / BT | Беспроводной модуль Realtek (Wi-Fi 2.4/5 ГГц 802.11ac + BT 4.1). |
| **`lpddr3`** | RAM | Тип оперативной памяти на плате (LPDDR3). |
| **`z28pro`** | Device | Коммерческое название модели (**Alfawise Z28 Pro**). |

---

## 🇬🇧 Description & Warnings (EN)

This build is intended for the "original" hardware revision of the **Alfawise Z28 Pro (2 GB RAM / 16 GB eMMC)** Android TV Box.

> 🚨 **WARNING! HIGH RISK OF BRICKING!**
> * The full firmware image is **UNTESTED** (it might fail to flash completely).
> * There is a high risk of hard-bricking the device, requiring you to short test points (pads) on the motherboard to force **MASKROM** mode for recovery.
> * Flash strictly at your own risk!

### Build Features
* **Base:** `LUSHEN_XJH_RK28_V10_A7_1_RTL8822BS_lpddr3_z28pro*****`
* **Bootloaders:** Updated `uboot` and `trust` binaries.
* **Boot Order:** `SD Card` ➔ `eMMC` ➔ `USB`.
* **MASKROM Entry:** Holding the hardware reset button during power-on should drop the device directly into `MASKROM` mode.
* **Flashing Tool:** Prepared for **RKDevTool v2.39** (`Upgrade Firmware` tab).

### Testing Status
* **Full Firmware Image:** Untested.
* **`uboot.bin`:** Tested standalone — loaded via a serial terminal (soldered to on-board UART) over `YMODEM` and flashed directly from RAM.

### Armbian Support (`rk3328-z28pro-sd.dtb`)
Includes the **`rk3328-z28pro-sd.dtb`** device tree blob tailored for:
`Armbian_26.11.0_rockchip_rk3318-box_trixie_6.18.57_server_2026.10.17.img`

* **Working & Verified Features:**
  * Gigabit Ethernet (1000 Mbps)
  * `2× USB 2.0` and `1× USB 3.0` ports
  * Wi-Fi with stock drivers (verified scanning and detection of both 2.4 GHz and 5 GHz networks).

---

### Base Platform Breakdown (`LUSHEN_XJH_RK28...`)

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **`LUSHEN` / `XJH`** | OEM / ODM | Motherboard manufacturer/developer (Alfawise, Topleo, etc.). |
| **`RK28`** | SoC | **Rockchip RK3328** processor (Quad-core ARM Cortex-A53, Mali-450 GPU). |
| **`V10`** | Board Rev. | Motherboard hardware revision (version 1.0). |
| **`A7_1`** | Base OS | Base operating system — **Android 7.1 (Nougat)**. |
| **`RTL8822BS`** | Wi-Fi / BT | Realtek dual-band wireless module (Wi-Fi 2.4/5 GHz 802.11ac + BT 4.1). |
| **`lpddr3`** | RAM | On-board memory type (LPDDR3). |
| **`z28pro`** | Device | Commercial device model (**Alfawise Z28 Pro**). |
