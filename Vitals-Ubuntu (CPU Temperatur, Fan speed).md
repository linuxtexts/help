# Vitals в Ubuntu: температуры и вентиляторы в верхней панели

Инструкция для установки на новый ноутбук. Проверено на HP ZBook Studio 16 G9 (Ubuntu, ядро 7.0).

Все команды вводятся в терминале (Ctrl+Alt+T).

---

## 1. Установить зависимости

```bash
sudo apt install gnome-shell-extension-manager gir1.2-gtop-2.0 lm-sensors
```

- `gnome-shell-extension-manager` — программа для установки расширений GNOME.
- `gir1.2-gtop-2.0` — без неё раздел **Storage** в Vitals показывает «No Data».
- `lm-sensors` — чтение датчиков (команда `sensors`).

## 2. Найти датчики

```bash
sudo sensors-detect --auto
sensors
```

В конце вывода `sensors-detect` может предложить модули для загрузки, например `nct6775` или `coretemp`. Загрузить такой модуль:

```bash
sudo modprobe имя_модуля
```

## 3. Установить Vitals

1. Открыть **Extension Manager**.
2. Вкладка **Browse**, найти **Vitals**, нажать **Install**.
3. В верхней панели появится значок Vitals.

---

## 4. Проверить, видит ли система вентиляторы

```bash
sensors
ls /sys/class/hwmon/hwmon*/fan*_input
```

- Есть строки с `RPM`: всё в порядке, переходите к шагу 6.
- Строк с `RPM` нет, а `ls` пишет «No such file or directory»: система вентиляторы не видит (в Vitals будет `Fan: No Data`). Переходите к шагу 5.

Узнать производителя, модель, код платы и версию ядра:

```bash
cat /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/board_name
uname -r
```

## 5. Включить вентиляторы (зависит от производителя)

| Ноутбук | Что сделать |
|---|---|
| **HP бизнес-серия** (ZBook, EliteBook, ProBook) | `sudo modprobe hp_wmi_sensors` |
| **HP Omen / Victus** | Обороты отдаёт драйвер `hp-wmi`, но только для плат из списка ядра. Помогает обновление ядра; проверить по коду платы (`board_name`). |
| **HP Pavilion / Envy** | Обычно обороты в Linux недоступны. |
| **Dell** | `sudo modprobe dell_smm_hwmon` |
| **Lenovo ThinkPad** | Обычно работает сразу (драйвер `thinkpad_acpi`). |
| **ASUS** | На многих моделях работает сразу (драйвер `asus_wmi`). |
| **Настольный ПК** | Модуль, который предложил `sensors-detect` (часто `nct6775` или `it87`). |

После `modprobe` снова запустить `sensors` и проверить, что появились строки с `RPM`.

Пример для HP ZBook: появился блок

```
hp_wmi_sensors-virtual-0
CPU Fan:                       2409 RPM
GPU Fan:                       2194 RPM
CPU Temperature:                +44.0°C
Discrete Graphics Temperature:  +40.0°C
```

### Загружать модуль автоматически при включении

Иначе после перезагрузки вентиляторы снова пропадут. Подставьте свой модуль:

```bash
echo hp_wmi_sensors | sudo tee /etc/modules-load.d/hp-wmi-sensors.conf
```

Проверить, что файл создан:

```bash
cat /etc/modules-load.d/hp-wmi-sensors.conf
```

## 6. Перезапустить Vitals

**Важно:** кнопка обновления в меню Vitals только перечитывает значения уже известных датчиков. Новые датчики, появившиеся после загрузки модуля, Vitals увидит только после перезапуска расширения.

```bash
gnome-extensions disable Vitals@CoreCoding.com
gnome-extensions enable Vitals@CoreCoding.com
```

Если не помогло, выйти из системы и зайти снова (или перезагрузиться).

Подсказка: если в настройках Vitals (шестерёнка → Fan → выпадающий список) вентиляторы уже есть, а в меню всё ещё «No Data», значит, расширение просто нужно перезапустить.

## 7. Вывести показатели в верхнюю панель

1. Открыть меню Vitals.
2. Раскрыть разделы **Temperature** и **Fan**.
3. Нажать на нужные строки (например, CPU Temperature, Discrete Graphics Temperature, CPU Fan, GPU Fan). Они появятся в панели.
4. Повторное нажатие убирает строку из панели.

Ненужные разделы отключаются в настройках Vitals (шестерёнка → раздел → переключатель **Monitor ...**).

---

## Видеокарта NVIDIA

На HP ZBook температура дискретной видеокарты приходит через `hp_wmi_sensors` (`Discrete Graphics Temperature`). На других ноутбуках её можно смотреть так:

```bash
watch -n 1 nvidia-smi --query-gpu=name,temperature.gpu,fan.speed,utilization.gpu --format=csv
```

На ноутбуках столбец `fan.speed` обычно показывает `[N/A]`: это нормально.

## Нормальные температуры

- В простое: 35–50 °C.
- Под нагрузкой: процессор и видеокарта до 85–90 °C, вентиляторы при этом разгоняются.
- Если температура долго держится у 95–100 °C, стоит почистить ноутбук от пыли и проверить термопасту.

---

## Быстрая диагностика

| Проблема | Решение |
|---|---|
| `Fan: No Data` | Шаги 4 и 5: загрузить нужный модуль, затем шаг 6 |
| Вентиляторы видны в `sensors`, но не в Vitals | Шаг 6: перезапустить расширение или выйти и зайти снова |
| `Storage: No Data` | `sudo apt install gir1.2-gtop-2.0`, затем выйти и зайти снова |
| После перезагрузки вентиляторы пропали | Не создан файл в `/etc/modules-load.d/` (шаг 5) |
| `Voltage: +12.6 V` | Это напряжение батареи ноутбука, всё нормально |

## Дополнительно: посмотреть железо

```bash
sudo apt install inxi
inxi -Fxz          # полная сводка: процессор, видеокарта, память, диски, сеть
lscpu              # процессор
free -h            # память
lsblk              # диски
sudo lshw -short   # всё железо списком
```
