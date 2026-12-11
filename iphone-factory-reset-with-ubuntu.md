# Сброс iPhone до заводских настроек на Ubuntu

Инструкция по восстановлению (полной перепрошивке со стиранием данных) iPhone с компьютера на Ubuntu с помощью **idevicerestore** — аналог восстановления через iTunes / Finder.

---

## 1. Установка утилит

```bash
sudo apt update
sudo apt install -y build-essential git autoconf automake libtool-bin pkg-config \
  libssl-dev libcurl4-openssl-dev libusb-1.0-0-dev libzip-dev zlib1g-dev libreadline-dev
# старые пакеты лучше убрать, чтобы не мешали:
sudo apt remove -y idevicerestore libimobiledevice-utils libirecovery-1.0-dev
```

Сборка:
```bash
mkdir -p ~/idev && cd ~/idev
export PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH"
for r in libplist libimobiledevice-glue libusbmuxd libtatsu libimobiledevice libirecovery idevicerestore; do
  git clone https://github.com/libimobiledevice/$r.git || (cd $r && git pull)
  cd $r
  ./autogen.sh --prefix=/usr/local --without-cython && make -j4 && sudo make install || { echo "ОШИБКА в $r"; break; }
  cd ..
  [ "$(uname)" = Linux ] && sudo ldconfig
done
```


---

## 2. Перевод iPhone в режим восстановления (Recovery Mode)

Подключите iPhone к компьютеру кабелем, затем:

| Модель | Действия |
|---|---|
| **iPhone 8 и новее** (в т.ч. X, 11–17, SE 2/3) | Быстро нажать и отпустить **Громкость +**, затем **Громкость −**, затем зажать **боковую кнопку** и держать, пока не появится экран с кабелем и компьютером |
| **iPhone 7 / 7 Plus** | Одновременно зажать **Громкость −** и **боковую кнопку** до экрана восстановления |
| **iPhone 6s и старше** | Одновременно зажать **Домой** и **кнопку питания** до экрана восстановления |

---

## 3. Проверка, что телефон виден системе

```bash
lsusb | grep -i apple
```

Ожидаемый результат — строка с `Apple Mobile Device [Recovery Mode]`, например:

```text
Bus 003 Device 015: ID 05ac:1281 Apple, Inc. Apple Mobile Device [Recovery Mode]
```

---

## 4. Запуск восстановления

Перейдите в папку, где достаточно места (прошивка весит ~7–8 ГБ), например:

```bash
cd ~/Downloads
```

```bash
sudo idevicerestore --latest --erase
```

- `--latest` — скачать последнюю прошивку, подписываемую Apple
- `--erase` — полностью стереть устройство

Если `.ipsw` уже скачан заранее:

```bash
sudo idevicerestore --erase /путь/к/прошивке.ipsw
```

### Выбор прошивки

Утилита покажет список подписываемых прошивок:

```text
The following firmwares are currently being signed for iPhone14,7:
  [1] 27.2.1 (build 24B156)
Select the firmware you want to restore:
```

Введите номер (обычно `1`) и нажмите **Enter**. Если утилита попросит подтвердить стирание — подтвердите.

---

## 5. Процесс восстановления

1. Скачивание прошивки (зависит от скорости интернета).
2. Прошивка устройства — iPhone несколько раз перезагрузится, на экране логотип Apple с полосой прогресса (10–20 минут).
3. В конце в терминале появится `DONE`, а iPhone включится с экраном первоначальной настройки «Привет».

**Во время процесса:**

- не отключайте кабель;
- не закрывайте терминал;
- не давайте ноутбуку уйти в сон (лучше подключить к зарядке).

---

## Альтернатива: сброс через iCloud (без кабеля)

Если на iPhone включено «Найти iPhone»:

1. Открыть в браузере https://www.icloud.com/find
2. Войти под Apple ID владельца.
3. Выбрать устройство → **Стереть iPhone**.

## Альтернатива: сброс на самом iPhone

Если телефон включается и известен код-пароль:
**Настройки → Основные → Перенос или сброс iPhone → Стереть контент и настройки**.

---

## Важные замечания

- **Блокировка активации (Activation Lock) остаётся.** Если было включено «Найти iPhone», после сброса потребуется Apple ID и пароль прежнего владельца. Обойти это с Linux нельзя.
- Устанавливается только прошивка, которую Apple **подписывает в данный момент** — откат на старую iOS обычно невозможен.
- Все данные на устройстве будут удалены безвозвратно. Перед сбросом сделайте резервную копию, если она нужна.

---

## Возможные проблемы

| Проблема | Что попробовать |
|---|---|
| `lsusb` не показывает Apple | Другой кабель / USB-порт (лучше напрямую, без хаба); заново войти в Recovery Mode |
| `No device found` | `sudo systemctl restart usbmuxd`, переподключить телефон |
| Ошибка про неизвестную модель / прошивку | Обновить idevicerestore, libirecovery, libimobiledevice (собрать из исходников) |
| Процесс оборвался посередине | Снова ввести телефон в Recovery Mode и повторить шаг 4 |
