# Beelink ME mini: Debian 13 + Proxmox VE, шифрование дисков (LUKS2), разблокировка через TPM 2.0 + PIN, ZFS RAIDZ1 для данных

> **Версия 2.5, 26.12.2026.** Сверена с работающим сервером 24.12.2026 (версия 2.3): скрипты раздела 9 совпадают с установленными. Новый раздел 16.4 на сервере **не проверялся**.
> Проверено на: Beelink ME mini (Intel N150, 16 ГБ, Intel PTT 600.18, BIOS AMI Aptio M1V404),
> Debian 13 «trixie» + Proxmox VE 9, ядро `7.0.14-35-pve`, tpm2-tools 5.7, Secure Boot включён.
> Первая версия отработана на HP ProBook 650 G5 (отличия — в [разделе 22](#s22)).
> Скрипты дополнительно проверены на программном TPM (swtpm).

**Что изменилось**

- **2.5:** Tailscale — в отдельной VM 399 `router`, а не на хосте; вторая сеть `vnet2`, файрвол `router-fw`, ограничение адресов для Proxmox ([7.6](#s7-6)); лишние службы — ещё SPICE и Avahi ([7.7](#s7-7)); PIN подходит и с подключённым монитором ([17.4](#s17-4)); грабли 21; [список файлов](#s23) дополнен. Разделы про LUKS, TPM и диски не менялись.
- **2.4:** шифрование нового диска ([16.4](#s16-4)) — **без файла-ключа**, только по паролю; отдельный диск открывается вручную ([16.4.1](#s16-4-1)). Файл-ключ — только для дисков пула `tank` ([16.4.2](#s16-4-2)). Объяснено, зачем нужны `.key` и `.img`. В [7.4](#s7-4) исправлена причина замираний Wi-Fi: канал 5 ГГц, а не AirDrop на Mac.
- **2.3:** инструкция приведена в соответствие с сервером:
  - сеть хоста ([7.2](#s7-2)): NetworkManager читает только свои профили и управляет Wi-Fi и обоими портами RJ-45; профили домашнего Wi-Fi (`.88`), порта 1 (DHCP) и сервисного порта 2; **моста `vmbr0` нет**;
  - корень 166 ГиБ и thin-пул `local-lvm` 750 ГиБ ([7.5](#s7-5)); сеть контейнеров SDN, проброс портов, адрес `.88` на `lo` ([7.6](#s7-6)); лишние службы — CUPS, rpcbind ([7.7](#s7-7));
  - **GRUB в текстовом режиме** до запечатки ([раздел 11](#s11)) и ввод PIN без монитора ([17.4](#s17-4));
  - перенос на RAIDZ1 ([16.5](#s16-5)) — с учётом CT 170, CT 180 и копии в pCloud; грабли 18–20; список файлов дополнен.
- **2.2:** Wi-Fi хоста — без энергосбережения, домашняя сеть только 5 ГГц: новый раздел [7.4](#s7-4) (пинг до сервера скакал до сотен миллисекунд и секунд); грабли 16–17; файл `91-wifi-powersave.conf` в [списке файлов](#s23).
- **2.1:** подробный раздел BIOS (Secure Boot, TPM, закрытие загрузки с флешки, пароль); диски данных — RAIDZ1 вместо зеркала; сквозная нумерация разделов и рабочие ссылки в содержании.
- **2.0:** скрипт разблокировки различает причины отказа; эталон `/boot`; пароль на сброс блокировки TPM; раздел LUKS по UUID (`$LUKS`); Wi-Fi + Proxmox; диск данных LUKS + ZFS; порядок действий при тревоге.

---

## Содержание

**Обзор**

1. [Что получится](#s1)
2. [Почему именно так](#s2)
3. [Цепочка загрузки и PCR](#s3)
4. [Параметры этой установки](#s4)

**Установка**

5. [BIOS Beelink](#s5) — [5.1 CSM](#s5-1) · [5.2 Secure Boot](#s5-2) · [5.3 TPM](#s5-3) · [5.4 Флешки](#s5-4) · [5.5 Питание](#s5-5) · [5.6 Пароль](#s5-6) · [5.7 Проверка](#s5-7)
6. [Установка Debian 13](#s6)
7. [Proxmox VE и сеть](#s7) — [7.2 Сеть хоста](#s7-2) · [7.4 Wi-Fi: без энергосбережения, 5 ГГц](#s7-4) · [7.5 Корень и local-lvm](#s7-5) · [7.6 Сеть контейнеров](#s7-6) · [7.7 Лишние службы](#s7-7)
8. [Подготовка и проверки](#s8)
9. [Файлы](#s9)
10. [Проверка запасного пути](#s10)
11. [crypttab, initrd, перезагрузка](#s11)
12. [Запечатка ключа в TPM](#s12)
13. [Проверки](#s13)
14. [Уборка и резервные копии](#s14)

**Диски данных**

15. [Диск для данных: LUKS + ZFS](#s15)
16. [Добавление SSD и RAIDZ1](#s16) — [16.4 Шифрование](#s16-4) · [16.4.1 Отдельный диск без ключа](#s16-4-1) · [16.4.2 Диск для `tank`](#s16-4-2) · [16.5 Переход на RAIDZ1](#s16-5) · [16.6 Расширение](#s16-6) · [16.7 Замена диска](#s16-7)

**Эксплуатация**

17. [Обновления, PIN, блокировка](#s17) — [17.4 PIN без монитора](#s17-4)
18. [Если PIN не подошёл: порядок действий](#s18)
19. [Аварийные ситуации](#s19)
20. [Как убрать TPM-разблокировку](#s20)
21. [Грабли, на которые мы наступили](#s21)
22. [Приложение: HP ProBook 650 G5](#s22)
23. [Список файлов](#s23)

> Если ссылки в вашей программе не работают, ищите раздел по номеру: номера в содержании и в заголовках совпадают.

---

<a id="s1"></a>
## 1. Что получится

- **Системный диск** зашифрован LUKS2, внутри LVM (`root`, `swap`, свободное место). `/boot` и EFI остаются незашифрованными, это схема установщика Debian.
- **При загрузке** спрашивается PIN. TPM отдаёт ключ системного диска, только если одновременно:
  - PIN верный;
  - цепочка загрузки не изменилась: прошивка, Secure Boot, команды GRUB и параметры ядра, файлы ядра и initrd (**PCR 0, 2, 7, 8, 9**).
- **Если что-то не так**, скрипт пишет причину и спрашивает обычный пароль LUKS.
- **Монитор не нужен:** GRUB в текстовом режиме, PIN вводится вслепую с клавиатуры ([17.4](#s17-4)).
- **Диски с данными** зашифрованы своим LUKS2. Их ключевые файлы лежат на зашифрованном корне, поэтому они открываются автоматически после разблокировки системы. Один PIN открывает всё.
- **За подбор PIN** TPM блокируется: 32 попытки, потом одна попытка в 2 часа. Сбросить блокировку можно только нашим паролем.

### Что пишет скрипт при загрузке

| Сообщение | Значит | Что делать |
|---|---|---|
| — (загрузка пошла) | PIN верный, цепочка не менялась | ничего |
| `TPM: wrong PIN (1/3)` | опечатка в PIN | ввести снова |
| `!!! TPM: BOOT CHAIN CHANGED…` | изменилась прошивка, Secure Boot, GRUB, ядро или initrd; PIN **не проверялся** | после обновления: пароль → `tpm2-reseal`. Иначе: [раздел 18](#s18) |
| `TPM: locked after too many wrong PINs…` | 32 неверных PIN | если не вы — кто-то подбирал. Пароль или ждать |
| `TPM: no sealed key at 0x81200001…` | в TPM нет ключа (TPM очищен, BIOS сброшен) | если не вы — тревога. Иначе пароль → `tpm2-reseal` |

### Ключи

| Диск | Слот | Что это | Где хранится |
|---|---|---|---|
| системный | 0 | основной пароль (из установщика) | в голове / на бумаге |
| системный | 1 | резервный пароль (здесь = пароль SN770M) | на бумаге, отдельно |
| системный | 2 | случайный ключ 512 бит | запечатан в TPM `0x81200001` + `/root/tpm.key` |
| SN770M | 0 | пароль диска данных | на бумаге (тот же, что слот 1 системного) |
| SN770M | 1 | ключевой файл | `/etc/luks-keys/sn770m.key` на зашифрованном корне |

### От чего защищает

- **Кража сервера или дисков:** без PIN и этого же TPM, или без пароля, данные не прочитать.
- **Evil maid:** подмена ядра, initrd, `grub.cfg` или параметров ядра меняет PCR 8/9, и TPM не отдаёт ключ даже с верным PIN.
- **Загрузка чужой системы с флешки:** другие PCR.
- **Подбор PIN:** блокировка TPM, сбросить которую без нашего пароля нельзя.

### От чего не защищает

- **Атаки на включённую систему:** ключи дисков в это время в памяти.
- **Аппаратный кейлоггер,** записавший пароль.
- **Ввод пароля в подменённый initrd.** Подменённый initrd может нарисовать любые запросы, получить пароль и тихо его сохранить. TPM подмену заметит (PIN не сработает), но остановить вас не может. Поэтому правило: **неожиданный отказ PIN — тревога, а не повод вводить пароль.**

---

<a id="s2"></a>
## 2. Почему именно так

Proxmox VE требует **initramfs-tools**, а с ним штатные «современные» способы не работают:

| Способ | Почему не подходит |
|---|---|
| `systemd-cryptenroll` + `tpm2-device=` в crypttab | Классический `cryptroot` игнорирует `tpm2-device=`, плагин токенов TPM и библиотеки `libtss2` в initrd не попадают |
| dracut вместо initramfs-tools | Конфликтует с `proxmox-ve` |
| clevis + clevis-initramfs | Нет PIN |
| **Свой `keyscript=` на `tpm2-tools`** | ✅ `cryptroot` поддерживает `keyscript=`, политика «PCR + PIN» делается командами `tpm2` |

---

<a id="s3"></a>
## 3. Цепочка загрузки и PCR

```
UEFI-прошивка ──────────────► PCR 0 (код прошивки), PCR 2 (option ROM)
   │ Secure Boot проверяет подпись
   ▼
shim (подписан Microsoft) ──► PCR 7 (режим Secure Boot и сертификаты)
   ▼
GRUB (подписан Proxmox) ────► PCR 8 (команды GRUB + командная строка ядра)
   │                          PCR 9 (прочитанные GRUB файлы: grub.cfg, vmlinuz, initrd)
   ▼
ядро + initrd → cryptroot → keyscript tpm2-pin-unlock
   │  спрашивает PIN; TPM проверяет: PCR 0,2,7,8,9 совпадают? PIN верный?
   ├─ да  → 64-байтный ключ → системный диск открыт → корень
   │        → /etc/luks-keys/*.key → диски данных → ZFS tank
   └─ нет → сообщение о причине → запрос пароля LUKS
```

| PCR | Что измеряется | Когда меняется |
|---|---|---|
| 0 | код прошивки | обновление BIOS |
| 2 | option ROM | обновление BIOS, иногда смена железа |
| 7 | режим Secure Boot, ключи PK/KEK/db/dbx | выключение Secure Boot, обновление db/dbx, смена shim |
| 8 | команды GRUB и командная строка ядра | правка в меню GRUB (`e`, `c`), новое ядро |
| 9 | файлы, прочитанные GRUB | **любая** пересборка initrd, новое ядро, `update-grub` |

Ключ запечатывается под **текущие** PCR. Поэтому: сначала все изменения initrd и GRUB → перезагрузка → только потом запечатка.

**Графический режим GRUB делает PCR 8 и 9 зависимыми от монитора:** без монитора GRUB не загружает картинку меню, команды и файлы получаются другими → `BOOT CHAIN CHANGED`, хотя ничего не подменяли. Поэтому GRUB — в текстовом режиме (`GRUB_TERMINAL=console`, [раздел 11](#s11)).

---

<a id="s4"></a>
## 4. Параметры этой установки

| Что | Значение |
|---|---|
| Системный диск | Crucial CT1000E100SSD8, 1 ТБ |
| EFI | vfat, UUID `ECC1-070F`, `/boot/efi` |
| /boot | ext4, UUID `12746d1c-34ff-446c-99af-cba2dba59592` |
| LUKS системы | UUID `ade3093d-9584-46cc-bc9d-c4829827551b` → переменная `$LUKS` |
| Имя расшифрованного устройства | `nvme0n1p3_crypt` (метка от установщика, на работу не влияет) |
| LVM `debian-vg` | 929,6 ГиБ: `root` 166 ГиБ (хранилище `local`), `swap_1` 4,8 ГиБ, thin-пул `data` 750 ГиБ (хранилище `local-lvm`), **~8,6 ГиБ свободно — запас для метаданных пула, не занимать** ([7.5](#s7-5)) |
| Диск данных | WD_BLACK SN770M 2 ТБ (2230, с переходником), LUKS UUID `305c5c0c-f380-4d90-b5db-ccc347caaaab` → `sn770m_crypt` → ZFS-пул `tank` |
| TPM | Intel PTT, CRB, банк SHA256; чужие адреса `0x81000001`, `0x81010001` — не трогать |
| Ключ в TPM | `0x81200001`, политика PCR `sha256:0,2,7,8,9` + PIN |
| Блокировка TPM | 32 попытки / 7200 с / 86400 с, пароль сброса — `/root/tpm-lockout-auth.txt` |
| Сеть | хост по Wi-Fi `wlo1`, `192.168.178.88` (NetworkManager; только 5 ГГц, без энергосбережения — [7.2](#s7-2), [7.4](#s7-4)); порт 1 `enp1s0` — DHCP, порт 2 `enp2s0` — сервисный `169.254.88.1`; **моста `vmbr0` нет**; контейнеры — SDN `10.10.20.0/24` ([7.6](#s7-6)) |
| GRUB | текстовый режим `GRUB_TERMINAL=console` ([раздел 11](#s11)) |

> **Имена `nvme0n1` / `nvme1n1` не постоянны** и меняются местами, когда дисков несколько. Во всех командах используйте пути `/dev/disk/by-uuid/…` или `/dev/disk/by-id/…`.

---

<a id="s5"></a>
## 5. BIOS Beelink

- **Вход в BIOS:** сразу после включения несколько раз нажимать **Del**.
- **Разовое меню загрузки:** **F7**.
- **Сохранить и выйти:** **F4**, затем **Yes**.

Делайте пункты по порядку: Secure Boot нельзя включить, пока не выключен CSM. Всё, что меняет PCR (Secure Boot, TPM), настраивается **до** запечатки ключа (раздел 12). Если что-то поменяли после — при загрузке будет `BOOT CHAIN CHANGED`, тогда пароль → `tpm2-reseal`.

<a id="s5-1"></a>
### 5.1. Выключить CSM (режим совместимости со старым BIOS)

1. **Advanced → CSM Configuration → CSM Support → Disabled.**
2. F4 → Yes, перезагрузка.

Если пропустить этот пункт, при попытке включить Secure Boot появится «WARNING: CSM is Loaded!».

<a id="s5-2"></a>
### 5.2. Включить Secure Boot

1. Del → **Security → Secure Boot**.
2. **Secure Boot → Enabled**, **Secure Boot Mode → Standard**.
3. F4 → Yes.
4. Снова зайти в BIOS и проверить: Secure Boot **Enabled / Active**, System Mode **User** (ключи установлены).

**Не трогать:** Restore Factory Keys, Reset To Setup Mode, Expert Key Management (последний доступен только в режиме Custom). Исключение: если загрузчик Debian/Proxmox не запускается с ошибкой Secure Boot — **Restore Factory Keys**.

Проверка сертификатов Microsoft в базе Secure Boot (из Windows, пока она есть; PowerShell от администратора):

```powershell
$db = [System.Text.Encoding]::ASCII.GetString((Get-SecureBootUEFI db).bytes)
$db -match 'Microsoft Corporation UEFI CA 2011'
$db -match 'Microsoft UEFI CA 2023'
```

Хотя бы одно `True` — загрузчики Debian и Proxmox запустятся. Практическая проверка: флешка Debian грузится при активном Secure Boot.

<a id="s5-3"></a>
### 5.3. Включить TPM (Intel PTT)

1. **Advanced → PCH-FW Configuration → PTT Configuration → TPM Device Selection → PTT.**
2. Там же, в **PCH-FW Configuration**: **ME State → Enabled**. TPM работает на прошивке Intel ME: без неё TPM пропадёт.
3. **Advanced → Trusted Computing:**

| Пункт | Значение |
|---|---|
| Security Device Support | **Enable** |
| SHA256 PCR Bank | **Enabled** |
| SHA384 / SM3_256 PCR Bank | Disabled |
| Platform / Storage / Endorsement Hierarchy | Enabled |
| Pending operation | **None** (здесь же **TPM Clear**, когда нужно очистить TPM) |

Вверху экрана должно быть «TPM 2.0 Device Found», Vendor **INTC**. Пункт **Extend CSME Measurement to TPM-PCR** не менять (влияет на PCR).

<a id="s5-4"></a>
### 5.4. Закрыть загрузку с флешки

Secure Boot не мешает загрузиться с **подписанной** флешки (Ubuntu, Debian Live и т.п.). Загрузку с внешних носителей закрываем отдельно — **после** установки системы.

1. **Boot → FIXED BOOT ORDER Priorities:**
   - **Boot Option #1** — системный диск (запись `debian` / диск CT1000E100SSD8);
   - **Boot Option #2–#7** (Hard Disk, CD/DVD, SD, USB Device, Network, UEFI Shell) → **Disabled**.
2. **Advanced → USB Configuration → USB Mass Storage Driver Support → Disabled** (если пункт есть): прошивка перестанет видеть флешки совсем, клавиатура продолжит работать.
3. **Boot:** Fast Boot → Disabled, Setup Prompt Timeout → **3**.
4. F4 → Yes.
5. **Проверка:** вставить флешку, перезагрузить, нажать **F7** — флешки в списке быть не должно.

Встроенная EFI Shell (Boot Option #7) — командная оболочка прошивки, через неё можно запустить загрузку в обход обычного пути. Поэтому она тоже отключена.

**Понадобилась загрузка с флешки** (восстановление, проверка /boot): войти в BIOS паролем администратора, временно включить USB Mass Storage Driver Support и вариант загрузки USB, после работы — снова выключить.

<a id="s5-5"></a>
### 5.5. Включение после отключения света

**Chipset → PCH-IO Configuration → State After G3** (может называться Restore AC Power Loss) → **S0**. Сервер сам включится, когда дадут свет; останется ввести PIN.

<a id="s5-6"></a>
### 5.6. Пароль администратора BIOS (в самом конце)

1. **Security → Administrator Password** → ввести пароль дважды. Длина 3–20 символов: используйте все 20.
2. **User Password** — оставить пустым (иначе пароль спрашивается при каждом включении, вдобавок к PIN).
3. F4 → Yes.
4. Проверка: перезагрузка → Del → BIOS спрашивает пароль. Без него настройки (Secure Boot, порядок загрузки, USB) не поменять.
5. Пароль — в менеджер паролей.

Пароль AMI сбрасывается батарейкой или перемычкой CMOS. Защиту это не ломает: сброс вернёт заводские настройки (Secure Boot, порядок загрузки), изменится PCR 7, и TPM ключ не отдаст.

<a id="s5-7"></a>
### 5.7. Итоговая проверка

| Где | Что должно быть |
|---|---|
| BIOS → Security → Secure Boot | Enabled, **Active** |
| BIOS → Advanced → Trusted Computing | TPM 2.0 Device Found, SHA256 |
| F7 с флешкой | флешки нет в списке |
| Del | спрашивает пароль |
| Linux: `mokutil --sb-state` | `SecureBoot enabled` |
| Linux: `ls /dev/tpm0 /dev/tpmrm0` | оба есть |

---

<a id="s6"></a>
## 6. Установка Debian 13

1. **Ставьте систему, когда в Beelink только системный диск.** Диски для данных добавляйте после, чтобы не перепутать.
2. **Разметка:** Guided – use entire disk and set up encrypted LVM.
3. **«Erasing data on …»:** можно нажать Cancel. Стойкость шифрования не меняется. На SSD с `discard` польза почти нулевая, а заполнение 1 ТБ идёт долго.
4. **«Amount of volume group to use for guided partitioning»:** **`100 GB`**. Остаток останется свободным внутри шифрования. После установки Proxmox корень расширяется до 166 ГиБ и создаётся thin-пул для контейнеров ([7.5](#s7-5)).
5. **Имя хоста** — `debian`, домен — `debian.pve` (на имя завязаны настройки Proxmox и архив настроек).
6. **Пароль root:** задать обязательно. Он нужен для входа в веб-интерфейс Proxmox (`root@pam`) и для `su -`.
7. **popularity-contest:** No.
8. **Software selection:** только **SSH server** и **standard system utilities**. Если поставили рабочий стол — см. [7.7](#s7-7).
9. **Раскладка:** пароли и раскладку консоли не менять после установки. Пароль, набранный в одной раскладке, может не подойти в другой (`y`/`z`, символы). PIN из цифр от раскладки не зависит.
10. **После установки** вернуться к BIOS: закрыть загрузку с флешки (5.4) и поставить пароль администратора (5.6).

---

<a id="s7"></a>
## 7. Proxmox VE и сеть

Установка Proxmox VE на Debian 13 — по отдельной инструкции. Для этой схемы важно:

<a id="s7-1"></a>
### 7.1. Обязательно

- **`proxmox-secure-boot-support` установлен,** иначе ядро Proxmox не загрузится при Secure Boot. В выводе `apt` не должно быть `REMOVING: proxmox-secure-boot-support`.
- **`uname -r` → `…-pve`,** старые ядра Debian удалены.
- **В `/etc/hosts`** напротив имени сервера — его постоянный IP (закрепить в Fritz!Box): `192.168.178.88  debian.debian.pve	debian`. Адрес `.88` есть на сервере в любой сети ([7.6](#s7-6)), поэтому строку не менять и при переезде.

<a id="s7-2"></a>
### 7.2. Сеть хоста: NetworkManager

Proxmox перезаписывает `/etc/network/interfaces` и вписывает туда все порты (`iface … inet manual`). NetworkManager в Debian читает этот файл (плагин `ifupdown`) и такие порты не трогает — Wi-Fi «пропадает» (`nmcli device` → `unmanaged`). Решение: NetworkManager читает **только свои профили** (`plugins=keyfile`) и управляет Wi-Fi и обоими портами RJ-45. Интерфейсы контейнеров (`veth…`), SDN (`vnet1`, `vnet2`) он сам не трогает.

```bash
mkdir -p /etc/NetworkManager/conf.d
cat > /etc/NetworkManager/conf.d/90-wifi-only.conf <<'EOF'
[main]
plugins=keyfile
EOF
systemctl restart NetworkManager
nmcli device status    # wlo1 connected; enp1s0, enp2s0 — unavailable (нет кабеля) или connected; veth… — unmanaged
```

> На работающем сервере в этом файле есть ещё строка `unmanaged-device=except:interface-name:wlo1` — **с опечаткой** (без `s`). NetworkManager её не понимает и пропускает (`NetworkManager --print-config` → `WARNING: unknown key 'unmanaged-device'`), действует только `plugins=keyfile`, как выше. **Не «исправлять» её на `unmanaged-devices`:** порты RJ-45 перестанут управляться — пропадут порт 1 и сервисный порт 2. Имя файла историческое; на него ссылаются архив настроек и инструкция восстановления.

Профили. Имя сети — **в одинарных кавычках** (в двойных bash понимает `!` как историю команд):

```bash
# домашний Wi-Fi: постоянный адрес .88 (в Fritz!Box закрепить .88 за MAC Wi-Fi: ip -br link show wlo1)
nmcli --ask device wifi connect 'FRITZ!Box 6660 Cable HQ' ifname wlo1
nmcli connection modify 'FRITZ!Box 6660 Cable HQ' ipv4.method manual ipv4.addresses 192.168.178.88/24 ipv4.gateway 192.168.178.1 ipv4.dns 1.1.1.1 ipv4.ignore-auto-dns yes

# порт 1: кабель в любой роутер — адрес по DHCP
nmcli connection add type ethernet ifname enp1s0 con-name lan-dhcp ipv4.method auto connection.autoconnect yes

# порт 2: сервисный — ноутбук напрямую кабелем, затем ssh root@169.254.88.1
nmcli connection add type ethernet ifname enp2s0 con-name service-port ipv4.method manual ipv4.addresses 169.254.88.1/16 ipv4.never-default yes ipv6.method link-local connection.autoconnect yes
```

- Если Wi-Fi подключили ещё при установке Debian, первая команда скажет, что сеть уже есть, — продолжайте со второй.
- Новый адрес домашний профиль получит при следующем подключении. Сразу — только **за сервером**, с клавиатурой: `nmcli connection up 'FRITZ!Box 6660 Cable HQ'` (SSH через Wi-Fi оборвётся).
- Затем — две настройки Wi-Fi из [7.4](#s7-4).

Проверка:

```bash
ip -br -4 address show wlo1                                         # 192.168.178.88/24
nmcli -f NAME,DEVICE,AUTOCONNECT,AUTOCONNECT-PRIORITY connection show
```

- **Моста `vmbr0` нет** и не нужно: хост работает по Wi-Fi, а мост через Wi-Fi, как правило, не работает. В `/etc/network/interfaces` должны остаться только `iface … inet manual` у портов и строка `source /etc/network/interfaces.d/*` (её использует SDN). Контейнеры — в своей сети SDN ([7.6](#s7-6)).
- Запасная сеть через точку доступа iPhone, работа в другой сети, вход по сервисному порту — инструкция `Beelink-New-Location-Network-v1.2.md`.

<a id="s7-3"></a>
### 7.3. Mac не видит сервер

macOS 15+ требует для приложений разрешение **«Локальная сеть»**: Системные настройки → Конфиденциальность и безопасность → Локальная сеть → включить для терминала и браузера. Симптом: роутер пингуется, сервер — `No route to host`.

<a id="s7-4"></a>
### 7.4. Wi-Fi: без энергосбережения, только 5 ГГц

Сервер работает по Wi-Fi, поэтому нужны ещё две настройки (добавлены 24.12.2026):

- **Выключить энергосбережение Wi-Fi.** Иначе модуль Wi-Fi «дремлет», и роутер придерживает входящие пакеты, пока он не проснётся: пинг до сервера скачет от единиц до сотен миллисекунд, SSH и веб-интерфейсы подтормаживают. Соединения, которые начинает сам сервер, при этом в порядке — с сервера проблему не видно.
- **Домашней сети оставить только 5 ГГц.** Fritz!Box раздаёт одно имя сети в двух диапазонах. При сигнале 5 ГГц около −62 dBm сервер то и дело переходил на 2,4 ГГц (там сигнал сильнее, но канал медленнее и теснее) и обратно — до 50 раз в день, каждый переход — обрыв связи на доли секунды или на секунды.

Имя сети с `!` — **только в одинарных кавычках**: в двойных bash понимает `!` как ссылку на историю команд (`bash: !Box: event not found`).

```bash
# 1. энергосбережение — выключить сейчас и после каждой загрузки (общий файл — для всех профилей Wi-Fi)
iw dev wlo1 set power_save off
printf '[connection]\nwifi.powersave = 2\n' > /etc/NetworkManager/conf.d/91-wifi-powersave.conf

# 2. домашняя сеть — только 5 ГГц
nmcli connection modify 'FRITZ!Box 6660 Cable HQ' 802-11-wireless.band a
```

Проверка:

```bash
iw dev wlo1 get power_save                                                # Power save: off
cat /etc/NetworkManager/conf.d/91-wifi-powersave.conf                     # [connection] и wifi.powersave = 2
nmcli -g 802-11-wireless.band connection show 'FRITZ!Box 6660 Cable HQ'   # a
```

После перезагрузки:

```bash
iw dev wlo1 link | grep freq                                  # freq: 5xxx — 5 ГГц
journalctl -k -b | grep -c 'wlo1: associated'                 # подключений с загрузки: единицы, не десятки
```

- **`band a` действует со следующего подключения**, то есть после перезагрузки. Удалённо `nmcli connection up` не запускать: Wi-Fi переподключится, SSH оборвётся. Если вы за сервером, можно сразу: `nmcli connection up 'FRITZ!Box 6660 Cable HQ'`.
- **Учесть:** запасного 2,4 ГГц у домашней сети больше нет. Если 5 ГГц на Fritz!Box выключен или ещё не поднялся, сервер ждёт и подключается сам, позже. После перезагрузки Fritz!Box на каналах 52–140 роутер около минуты проверяет эфир на радары (DFS) и только потом включает 5 ГГц.
- Другие профили Wi-Fi (точка доступа iPhone, сеть на новом месте) по диапазону не ограничены; энергосбережение выключено и для них — общим файлом.
- **Проверка с Mac:** `ping -c 40 192.168.178.88` и `ping -c 40 192.168.178.1` — до сервера должно быть почти как до роутера (единицы миллисекунд в среднем). Если скачет до обоих — следующий пункт.
- **Замирания на 1–3 с до роутера и сервера сразу:** одновременно пинговать `192.168.178.1` с Mac и с сервера не меньше 3 минут (короткий тест обманывает). Замирают оба в одни и те же секунды → дело в Fritz!Box или канале; только Mac → в самом Mac. 24.12.2026 помогла смена канала 5 ГГц с 52 на **36** (WLAN → Funkkanal → «Funkkanal-Einstellungen anpassen»); вероятная причина — помехи на канале 52, не доказано. Автоканал не возвращать, 5 ГГц не выключать.
- **Вернуть как было:** `iw dev wlo1 set power_save on`, `rm /etc/NetworkManager/conf.d/91-wifi-powersave.conf`, `nmcli connection modify 'FRITZ!Box 6660 Cable HQ' 802-11-wireless.band ""`.


<a id="s7-5"></a>
### 7.5. Корень и хранилище `local-lvm`

Разметка на сервере (диск 1 ТБ, группа `debian-vg` 929,6 ГиБ):

| Том | Размер | Для чего |
|---|---|---|
| `root` | 166 ГиБ | система и хранилище `local`: ISO, шаблоны, **архивы vzdump** (~60 ГБ) |
| `swap_1` | 4,8 ГиБ | от установщика |
| `data` (thin-пул) | 750 ГиБ | хранилище `local-lvm`: диски контейнеров и VM |
| свободно в VG | ~8,6 ГиБ | **не занимать:** запас для метаданных thin-пула; при их переполнении весь `local-lvm` уходит в аварию |

После установки (раздел 6: 100 GB под систему) — сначала корень, потом пул:

```bash
lvextend -r -L 166G debian-vg/root          # на ходу; -r расширяет и ext4
lvcreate --type thin-pool -L 750G -n data debian-vg
pvesm add lvmthin local-lvm --vgname debian-vg --thinpool data --content rootdir,images
vgs debian-vg; lvs debian-vg; df -h /
```

Ожидается: `VFree` ~8–10g, `data` 750g, корень ~163G в `df`.

- Предупреждения `lvcreate` про zeroing и размер блока (chunk 512 KiB) — норма, zeroing оставить включённым.
- **Размеры — сразу:** thin-пул не уменьшить (только пересоздать с переносом всех томов), корень тоже (только с внешнего носителя, а он закрыт в BIOS).
- Тонкие тома занимают место по мере записи, поэтому сумма их объявленных размеров может быть больше пула. Следить за `Data%` и `Meta%` в `lvs debian-vg`; новые контейнеры лучше ставить на `tank`.

<a id="s7-6"></a>
### 7.6. Сеть контейнеров и доступ к ним

Контейнеры живут в своей сети, без моста на кабельный порт:

| Что | Как устроено |
|---|---|
| Сеть | SDN: зона `sdn1` (Simple), VNet `vnet1`, подсеть `10.10.20.0/24`, шлюз `10.10.20.1`, SNAT (Datacenter → SDN) |
| Адреса контейнеров | статические `10.10.20.<номер CT>/24`, шлюз `.1`, DNS `8.8.8.8`. **DHCP в `vnet1` нет** — скрипты с `ip=dhcp` падают |
| Проброс портов | служба `host-dnat` (своя цепочка `HOST-DNAT`): порт хоста → контейнер, например 2283 → CT 170 (Immich), 8007 → CT 110 (PBS) |
| Выход в интернет | MASQUERADE для `10.10.20.0/24` и `10.10.30.0/24` на `wlo1` и `enp1s0` (`/etc/systemd/system/host-dnat.service.d/masquerade.conf` и `masquerade-vnet2.conf`) — работает в любой сети и по кабелю |
| Адрес `.88` | `192.168.178.88/32` на `lo` (`host-dnat.service.d/home-ip.conf`) + `net.ipv4.conf.all.arp_ignore=1` (`/etc/sysctl.d/90-home-ip.conf`): один адрес сервера в любой сети |
| Пересылка | `net.ipv4.ip_forward = 1` в `/etc/sysctl.d/99-tailscale.conf`. **Файл не удалять**, хотя Tailscale на хосте нет: без него контейнеры и VM останутся без сети |
| Tailscale | **в отдельной VM 399 `router`** (`10.10.30.150`), subnet router: `--advertise-routes=192.168.178.88/32`. На хосте с 26.12.2026 выключен, в контейнеры не ставится |
| Сеть VM | VNet `vnet2` в той же зоне `sdn1`: `10.10.30.0/24`, шлюз `10.10.30.1`, SNAT, без DHCP |
| Файрвол VM | служба `router-fw`: из `vnet2` открыты сервер и интернет, закрыты контейнеры напрямую и домашняя сеть |
| Панель Proxmox (8006) | только с адресов из `/etc/default/pveproxy`: `127.0.0.1`, `192.168.178.0/24`, `10.10.30.150` (все клиенты Tailscale), `100.64.120.114`. По кабелю через порт 2 — туннелем: `ssh -L 8006:127.0.0.1:8006 root@169.254.88.1` |

**Почему Tailscale в VM:** на хосте он работал от root, и дыра в нём отдала бы весь сервер. У VM своё ядро. Отдельная `vnet2` нужна, потому что из `vnet1` Immich отвечал бы VM напрямую, мимо хоста, и `192.168.178.88:2283` не открывался бы.

Тексты файлов и порядок — разделы 7 и 10 инструкции `Beelink-Host-Restore-v1.3.md` и разделы 5 и 7e `CLAUDE.md` проекта.

> ⚠️ **После любого Apply в SDN — `systemctl restart host-dnat`.** Apply стирает `192.168.178.88` с `lo`. Дома это незаметно, а в другой сети сервер перестанет открываться. Проверка: `ip -br -4 address show lo`.


- **Правила iptables не сохранять** (`netfilter-persistent save`, `iptables-save` в автозагрузку): у них несколько хозяев — SDN, `host-dnat` и `router-fw`; сохранённые копии встают первыми, получаются дубли и устаревшие правила.
- **Файрвол Proxmox на уровне Datacenter не включать** без подготовки: по умолчанию он закрывает сам хост, кроме доступа из локальной сети, и вход через Tailscale пропадёт.
- DNAT в PREROUTING не действует на соединения самого хоста: с хоста к контейнерам — напрямую по `10.10.20.x`.

<a id="s7-7"></a>
### 7.7. Лишние службы

Рабочий стол GNOME, если установлен, лучше не запускать:

```bash
systemctl set-default multi-user.target        # текстовый режим при загрузке
systemctl isolate graphical.target             # запустить GNOME разово
```

Печать (CUPS) и rpcbind (нужен только для NFS) серверу не нужны — на сервере замаскированы (20.12.2026):

```bash
systemctl mask --now cups.socket cups.path cups.service cups-browsed.service   # печать, порт 631
systemctl mask --now rpcbind.socket rpcbind.service                            # rpcbind, порт 111
```

SPICE и Avahi — замаскированы 26.12.2026:

```bash
systemctl mask --now spiceproxy                                                # SPICE, порт 3128
systemctl mask --now avahi-daemon.socket avahi-daemon.service                  # имя debian.local, UDP 5353
```

Проверка:

```bash
systemctl is-enabled cups.service rpcbind.service spiceproxy.service avahi-daemon.service   # четыре раза masked
ss -tulpn | grep -E ':(111|631|3128|5353)\b'            # пусто
```

По сети хост слушает только 22 (SSH) и 8006 (Proxmox).

- **Не выключать `pvedaemon`** (`127.0.0.1:85`): через него работает панель Proxmox. По сети он недоступен.
- `postfix` (`127.0.0.1:25`) оставлен: через него Proxmox может слать письма об ошибках. По сети тоже недоступен.
- Консоль VM и контейнеров в браузере работает без SPICE.

- CUPS ещё и засорял журнал: ~270 строк AppArmor DENIED в час.
- Понадобится NFS — `systemctl unmask rpcbind.socket rpcbind.service`, затем `systemctl start rpcbind.socket`.

---

<a id="s8"></a>
## 8. Подготовка и проверки

Все шаги — под root через **`su -`** (с дефисом, иначе нет `/usr/sbin` в `PATH`).

### 8.1. Переменная `$LUKS` и пакеты

```bash
echo 'LUKS=/dev/disk/by-uuid/ade3093d-9584-46cc-bc9d-c4829827551b' >> /root/.bashrc
LUKS=/dev/disk/by-uuid/ade3093d-9584-46cc-bc9d-c4829827551b
ls -l "$LUKS"                                   # ссылка на ../../nvmeXn1p3
apt install tpm2-tools mokutil
mokutil --sb-state                              # SecureBoot enabled
uname -r                                        # …-pve
tpm2_pcrread sha256:0,2,7,8,9                   # все значения ненулевые
```

> UUID своего раздела LUKS: `lsblk -f` → строка `crypto_LUKS` системного диска.
> Если `cryptsetup` пишет `Device  does not exist` (два пробела) — переменная `$LUKS` пустая: новая сессия, задайте её снова.

### 8.2. Резервный пароль и копия заголовка

```bash
cryptsetup luksAddKey "$LUKS"                     # сначала текущий пароль, потом дважды новый
cryptsetup luksDump "$LUKS" | grep -E '^\s+[0-9]+: luks2'   # слоты 0 и 1
cryptsetup open --test-passphrase -v "$LUKS"      # новый пароль → «Key slot 1 unlocked»
cryptsetup luksHeaderBackup "$LUKS" --header-backup-file /root/root-header.img
```

С Mac скопировать копию заголовка с сервера:

```bash
scp root@192.168.178.88:/root/root-header.img .
```

### 8.3. Проверки TPM

```bash
tpm2_getcap handles-persistent
tpm2_getcap properties-variable | grep -E 'AuthSet|inLockout|LOCKOUT|MAX_AUTH'
TPM2TOOLS_TCTI=device:/dev/tpm0 tpm2_createprimary -Q -C o -G ecc -c /tmp/p.ctx && echo OWNER-OK; \
  TPM2TOOLS_TCTI=device:/dev/tpm0 tpm2_flushcontext -t; rm -f /tmp/p.ctx
grep -E 'CONFIG_TCG_(TIS|CRB)=' /boot/config-$(uname -r)
```

| Проверка | Нужно | Beelink |
|---|---|---|
| `handles-persistent` | `0x81200001` свободен | `0x81000001`, `0x81010001` (не наши) |
| `ownerAuthSet` / `OWNER-OK` | `0` / выводится | ✅ |
| `lockoutAuthSet` | `1` (см. 8.4) | был `0` → поставили |
| `MAX_AUTH_FAIL` / `LOCKOUT_INTERVAL` | для сведения | 32 / 7200 с |
| `CONFIG_TCG_*` | `=y` или `=m` | `=y` |

Нет `OWNER-OK` → на TPM пароль владельца → очистить TPM в BIOS (Advanced → Trusted Computing → Pending operation → TPM Clear).

### 8.4. Пароль на сброс блокировки TPM

Если `lockoutAuthSet: 0`, сбросить счётчик неверных PIN может кто угодно, например загрузившись с флешки. Тогда PIN можно подбирать бесконечно: 32 попытки → сброс → 32 попытки… Ставим свой пароль:

```bash
LA=$(openssl rand -hex 16)
(umask 077; echo "$LA" > /root/tpm-lockout-auth.txt)
tpm2_changeauth -c lockout "$LA"
tpm2_getcap properties-variable | grep lockoutAuthSet      # 1
```

Пароль из `/root/tpm-lockout-auth.txt` скопировать в менеджер паролей. Если потерять — не страшно: блокировка снимается сама со временем, а TPM можно очистить из BIOS.

---

<a id="s9"></a>
## 9. Файлы

### 9.1. Хук initramfs (кладёт tpm2-tools в initrd)

```bash
cat > /etc/initramfs-tools/hooks/tpm2-unlock <<'EOF'
#!/bin/sh
PREREQ=""
prereqs() { echo "$PREREQ"; }
case "$1" in prereqs) prereqs; exit 0;; esac
. /usr/share/initramfs-tools/hook-functions
copy_exec /usr/bin/tpm2
for f in /usr/lib/x86_64-linux-gnu/libtss2-tcti-device.so*; do copy_exec "$f"; done
EOF
chmod 755 /etc/initramfs-tools/hooks/tpm2-unlock
```

Драйверы TPM встроены в ядро (`=y`). Если были бы модулями (`=m`), в хук добавить `manual_add_modules tpm_tis tpm_crb`.

### 9.2. Скрипт разблокировки

```bash
cat > /usr/local/sbin/tpm2-pin-unlock <<'EOF'
#!/bin/sh
# keyscript для cryptroot: PIN -> ключ из TPM (политика PCR+PIN), иначе пароль LUKS
H=0x81200001
PCRS=sha256:0,2,7,8,9
ASK=${TPM_ASKPASS:-/lib/cryptsetup/askpass}
export TPM2TOOLS_TCTI=device:/dev/tpm0
T=/run/tpm2-unlock
say() { echo "$*" >&2; }
cleanup() { tpm2 flushcontext -t >/dev/null 2>&1; tpm2 flushcontext -l >/dev/null 2>&1
            tpm2 flushcontext -s >/dev/null 2>&1; rm -rf $T; }
unseal() {
  mkdir -p $T; : > $T/err
  tpm2 createprimary -Q -C o -G ecc -c $T/p.ctx 2>>$T/err && tpm2 flushcontext -t &&
  tpm2 startauthsession -Q --policy-session -c $T/p.ctx -S $T/s.ctx 2>>$T/err && tpm2 flushcontext -t &&
  tpm2 policypcr -Q -S $T/s.ctx -l $PCRS 2>>$T/err &&
  tpm2 policyauthvalue -Q -S $T/s.ctx 2>>$T/err &&
  tpm2 unseal -c $H -p "session:$T/s.ctx+$1" 2>>$T/err
}
if [ "${CRYPTTAB_TRIED:-0}" -eq 0 ] && [ -c /dev/tpm0 ]; then
  n=0
  while [ $n -lt 3 ]; do
    n=$((n+1))
    PIN=$($ASK "TPM PIN for $CRYPTTAB_NAME (Enter = passphrase): ")
    [ -n "$PIN" ] || break
    if unseal "$PIN"; then cleanup; exit 0; fi
    if grep -qs 'Unseal(0x98E)' $T/err; then
      cleanup; say "TPM: wrong PIN ($n/3)"; continue
    elif grep -qs 'Unseal(0x99D)' $T/err; then
      say ""
      say "!!! TPM: BOOT CHAIN CHANGED (PCR mismatch). The PIN was NOT checked."
      say "!!! Normal only right after a kernel/initrd/GRUB/BIOS update."
      say "!!! Otherwise: DO NOT enter the passphrase - power off!"
    elif grep -qs 'Unseal(0x921)' $T/err; then
      say "TPM: locked after too many wrong PINs (1 attempt back per 2 h of uptime)."
    elif grep -qs 'FromTPMPublic(0x18B)' $T/err; then
      say "TPM: no sealed key at $H (TPM cleared?) - if you did not do this: power off!"
    else
      say "TPM error: $(grep -E '^ERROR: Esys|^ERROR:' $T/err | head -n1)"
    fi
    cleanup; break
  done
fi
exec $ASK "Passphrase for $CRYPTTAB_NAME: "
EOF
chmod 755 /usr/local/sbin/tpm2-pin-unlock
```

Как он работает:

- **Первая попытка** (`CRYPTTAB_TRIED=0`): до 3 вводов PIN. Пустой PIN (Enter) → сразу пароль.
- **Коды TPM:** `0x98E` — неверный PIN (засчитывается в блокировку); `0x99D` — не совпали PCR (PIN не проверялся, попытка не тратится); `0x921` — TPM заблокирован; `0x18B` — ключа по адресу нет.
- **Повторные попытки** после неверного пароля → сразу пароль.
- **Сессия «засолена»** ключом TPM (`startauthsession -c`): параметры к TPM и обратно шифруются.
- **`flushcontext -t` после каждого шага обязателен:** при работе напрямую с `/dev/tpm0` команды `tpm2` оставляют в TPM загруженные объекты, а мест под них всего 3. Без очистки — `out of memory for object contexts`.

### 9.3. Эталон /boot

```bash
cat > /usr/local/sbin/boot-snapshot <<'EOF'
#!/bin/sh
# Эталон контрольных сумм /boot и EFI. Хранится на зашифрованном корне.
OUT=/root/boot-hashes.txt
find /boot -type f ! -name grubenv -exec sha256sum {} + | LC_ALL=C sort -k2 > "$OUT"
echo "boot-snapshot: $(wc -l < "$OUT") files -> $OUT"
EOF
chmod 700 /usr/local/sbin/boot-snapshot
```

### 9.4. Перезапечатка (сама обновляет эталон /boot)

```bash
cat > /usr/local/sbin/tpm2-reseal <<'EOF'
#!/bin/sh
# Перезапечатать /root/tpm.key в TPM под текущие PCR + PIN
set -e
H=0x81200001
PCRS=sha256:0,2,7,8,9
K=/root/tpm.key
export TPM2TOOLS_TCTI=device:/dev/tpm0
T=$(mktemp -d)
trap 'stty echo 2>/dev/null; tpm2 flushcontext -t >/dev/null 2>&1; tpm2 flushcontext -s >/dev/null 2>&1; rm -rf "$T"' EXIT
[ -s "$K" ] || { echo "no $K"; exit 1; }
stty -echo; printf "New PIN: "; read -r PIN; printf "\nAgain: "; read -r PIN2; stty echo; echo
[ -n "$PIN" ] && [ "$PIN" = "$PIN2" ] || { echo "PIN mismatch"; exit 1; }
tpm2 flushcontext -t
tpm2 startauthsession -Q -S $T/trial.ctx
tpm2 policypcr -Q -S $T/trial.ctx -l $PCRS
tpm2 policyauthvalue -Q -S $T/trial.ctx -L $T/policy
tpm2 flushcontext $T/trial.ctx
tpm2 createprimary -Q -C o -G ecc -c $T/p.ctx;                     tpm2 flushcontext -t
tpm2 create -Q -C $T/p.ctx -L $T/policy -a "fixedtpm|fixedparent" \
     -p "$PIN" -i "$K" -u $T/s.pub -r $T/s.priv;                    tpm2 flushcontext -t
tpm2 load -Q -C $T/p.ctx -u $T/s.pub -r $T/s.priv -c $T/s.ctx
tpm2 evictcontrol -Q -C o -c $H >/dev/null 2>&1 || true
tpm2 evictcontrol -Q -C o -c $T/s.ctx $H >/dev/null
echo "OK: sealed to $PCRS at $H"
/usr/local/sbin/boot-snapshot
EOF
chmod 700 /usr/local/sbin/tpm2-reseal
```

- **Политика** — PolicyPCR (0,2,7,8,9) + PolicyAuthValue (PIN), вычисляется пробной сессией по текущим PCR.
- **Атрибуты** `fixedtpm|fixedparent`, намеренно без `userwithauth` (ключ только через политику) и без `noda` (неверный PIN засчитывается в блокировку).
- **Постоянный адрес `0x81200001`,** а не файл в initrd: initrd входит в PCR 9, иначе был бы замкнутый круг.

### 9.5. Помощник для проверок в терминале

```bash
cat > /usr/local/sbin/ask-tty <<'EOF'
#!/bin/sh
printf '%s' "$1" >&2; stty -echo; read -r x; stty echo; echo >&2; printf '%s' "$x"
EOF
chmod 755 /usr/local/sbin/ask-tty
```

Проверить, что стоят новые версии:

```bash
grep -c "BOOT CHAIN" /usr/local/sbin/tpm2-pin-unlock     # 1
grep -c boot-snapshot /usr/local/sbin/tpm2-reseal        # 1
```

---

<a id="s10"></a>
## 10. Проверка запасного пути

```bash
TPM_ASKPASS=/usr/local/sbin/ask-tty CRYPTTAB_NAME=test /usr/local/sbin/tpm2-pin-unlock \
  | cryptsetup open --test-passphrase --key-file=- "$LUKS" && echo OK
```

На запрос PIN — **Enter**, затем пароль LUKS → **`OK`**. Если `OK` нет — дальше не идти.

---

<a id="s11"></a>
## 11. crypttab, initrd, перезагрузка

Сначала **GRUB — в текстовый режим.** Графический GRUB без монитора не загружает картинку меню, и меняются PCR 8 и 9 (раздел 3). В текстовом режиме PCR от монитора не зависят, и PIN можно вводить вслепую:

```bash
mkdir -p /root/grub-backup && cp -a /etc/default/grub /boot/grub/grub.cfg /root/grub-backup/
grep -q '^#\?GRUB_TERMINAL=' /etc/default/grub \
  && sed -i 's/^#\?GRUB_TERMINAL=.*/GRUB_TERMINAL=console/' /etc/default/grub \
  || echo 'GRUB_TERMINAL=console' >> /etc/default/grub
grep '^GRUB_TERMINAL' /etc/default/grub         # GRUB_TERMINAL=console
update-grub
```

Затем crypttab и initrd:

```bash
cat /etc/crypttab
cp /boot/initrd.img-$(uname -r) /boot/initrd.img-$(uname -r).bak
sed -i.bak 's|x-initrd.attach$|x-initrd.attach,keyscript=/usr/local/sbin/tpm2-pin-unlock|' /etc/crypttab
cat /etc/crypttab
```

`keyscript=` должен появиться **только в строке системного диска**:

```
nvme0n1p3_crypt UUID=ade3093d-9584-46cc-bc9d-c4829827551b none luks,discard,x-initrd.attach,keyscript=/usr/local/sbin/tpm2-pin-unlock
sn770m_crypt UUID=305c5c0c-f380-4d90-b5db-ccc347caaaab /etc/luks-keys/sn770m.key luks,discard
```

```bash
update-initramfs -u -k all
lsinitramfs /boot/initrd.img-$(uname -r) | grep -E "bin/tpm2$|tcti-device|tpm2-pin-unlock"
lsinitramfs /boot/initrd.img-$(uname -r) | grep -E "luks-keys|sn770m"     # должно быть пусто!
reboot
```

- В initrd должны быть `usr/bin/tpm2`, `libtss2-tcti-device.so…`, `tpm2-pin-unlock`.
- Ключевые файлы дисков данных в initrd попасть **не должны**: `/boot` не зашифрован.
- `No /etc/kernel/proxmox-boot-uuids found, skipping ESP sync.` — нормально.

При загрузке: меню GRUB — текстом, без картинки. На запрос PIN нажмите **Enter**, введите пароль. Если введёте цифру — появится `no sealed key at 0x81200001` (ключа ещё нет; так можно убедиться, что в initrd новый скрипт). **В меню GRUB ничего не нажимать** — эта загрузка задаёт окончательные PCR.

> Не загружается: в GRUB `e`, в строке `initrd /initrd.img-…` дописать `.bak`, Ctrl+X.

---

<a id="s12"></a>
## 12. Запечатка ключа в TPM

Сразу после загрузки из раздела 11. Между ними не запускать `update-initramfs`, `update-grub`, `apt upgrade`.

```bash
umask 077
dd if=/dev/urandom of=/root/tpm.key bs=64 count=1
cryptsetup luksAddKey --key-slot 2 --pbkdf pbkdf2 --pbkdf-force-iterations 1000 "$LUKS" /root/tpm.key
cryptsetup config "$LUKS" --key-slot 2 --priority prefer
/usr/local/sbin/tpm2-reseal
tpm2_getcap handles-persistent              # появился 0x81200001
```

- `luksAddKey` спросит существующий пароль. Предупреждение про `--key-slot` нормальное.
- pbkdf2 с 1000 итераций для ключа из 512 случайных бит — не ослабление (так же делает `systemd-cryptenroll`), зато разблокировка 0,1 с вместо секунд на argon2id.
- `tpm2-reseal` дважды спросит **PIN**: только цифры, от 6 штук. В конце — `OK: sealed…` и `boot-snapshot: N files`.
- **Не запускайте `dd` повторно:** новый `/root/tpm.key` перестанет совпадать со слотом 2.

Проверка без перезагрузки:

```bash
TPM_ASKPASS=/usr/local/sbin/ask-tty CRYPTTAB_NAME=test /usr/local/sbin/tpm2-pin-unlock \
  | cryptsetup open --test-passphrase --key-file=- "$LUKS" && echo OK
```

Введите **PIN** → сразу `OK`.

> ⚠️ Эта проверка печатает `OK` и тогда, когда TPM отказал, а вы ввели пароль. Если после PIN появился **`Passphrase for test:`** — это провал: пароль не вводите, Ctrl+C, читайте сообщение выше.

---

<a id="s13"></a>
## 13. Проверки

| # | Действие | Ожидается |
|---|---|---|
| 1 | `reboot`, ввести PIN | загрузка без пароля; `zpool status tank` → `ONLINE` |
| 2 | `reboot`, на PIN — Enter, ввести **старый** пароль (слот 0) с клавиатуры сервера | загрузка (проверка раскладки консоли) |
| 3 | `reboot`, в GRUB `e`, в конец строки `linux …` дописать ` test=1`, Ctrl+X, ввести **верный** PIN | `!!! TPM: BOOT CHAIN CHANGED…` → пароль. Правка действует одну загрузку |
| 4 | после загрузки: `tpm2_getcap properties-variable \| grep LOCKOUT_COUNTER` | `0x0` (несовпадение PCR попытки не тратит) |
| 5 | один раз ввести неверный PIN, потом верный | `TPM: wrong PIN (1/3)`, затем загрузка; счётчик `0x1` (через 2 ч работы → `0x0`) |

Дополнительно, по желанию:

- **`break=premount`** в строке `linux` — оболочка `(initramfs)` до открытия диска, взгляд злоумышленника. В ней: `ls /dev/mapper` (диска нет), `CRYPTTAB_NAME=test /usr/local/sbin/tpm2-pin-unlock > /dev/null` с верным PIN → `BOOT CHAIN CHANGED`. Выход: `reboot -f`.
- **`init=/bin/bash`** — классический обход пароля root; здесь PIN отвергнут.
- **Secure Boot → Disabled** в BIOS → PIN отвергнут (PCR 7); после включения обратно PIN снова работает.

---

<a id="s14"></a>
## 14. Уборка и резервные копии

```bash
rm /boot/initrd.img-$(uname -r).bak
cryptsetup luksHeaderBackup "$LUKS" --header-backup-file /root/root-header-2.img
```

Хранить вне сервера:

- [ ] основной пароль LUKS (слот 0);
- [ ] резервный пароль (слот 1 = пароль дисков данных), на бумаге, отдельно;
- [ ] копии заголовков: `root-header*.img`, `sn770m-header.img`, `data*-header.img`;
- [ ] пароль администратора BIOS;
- [ ] пароль сброса блокировки TPM (`/root/tpm-lockout-auth.txt`).

На этом сервере всё перечисленное — в KeePass (21.12.2026); резервный пароль — ещё и на бумаге.

> Копии заголовков открываются паролями, которые были на момент копии. Если пароль сменили из-за утечки — уничтожьте и старые копии.

---

<a id="s15"></a>
## 15. Диск для данных: LUKS + ZFS

Под TPM ставится **только системный диск**. Диск данных открывается ключевым файлом с зашифрованного корня:

```
PIN → TPM → системный диск → /etc/luks-keys/sn770m.key → SN770M → ZFS-пул tank
```

- PIN вводится один раз.
- Ключевой файл защищён так же, как корень, и в initrd не попадает.
- У диска есть и свой пароль на бумаге: его можно открыть на другом компьютере без TPM.

> Мастер **Create: ZFS** в веб-интерфейсе Proxmox зашифрованные диски не видит («No Disks unused»): он работает только с «сырыми» дисками. Зашифрованные диски добавляем из командной строки. Расширение пула и RAIDZ1 — в разделе 16.

### 15.1. Найти диск по постоянному имени

```bash
ls -l /dev/disk/by-id/ | grep -i 770 | grep -v part
DATA=/dev/disk/by-id/nvme-WD_BLACK_SN770M_2TB_XXXXXXXX
lsblk -o NAME,MODEL,SIZE "$DATA"
```

**Дальше только если** виден нужный диск и нужного размера. Если видите системный диск (CT1000) — стоп.

### 15.2. Стереть разметку, создать раздел

```bash
wipefs -a "$DATA"-part2 "$DATA"-part1      # разделы, если были
wipefs -a "$DATA"
blkdiscard "$DATA"
printf 'label: gpt\ntype=CA7D7CCB-63ED-4C53-861C-1742536059CC, name="sn770m"\n' | sfdisk "$DATA"
udevadm settle
lsblk "$DATA"
```

Тип раздела `CA7D7CCB-…` = «Linux LUKS».

### 15.3. Шифрование и ключевой файл

```bash
cryptsetup luksFormat --type luks2 --label sn770m "$DATA"-part1
mkdir -m 700 -p /etc/luks-keys
(umask 077; dd if=/dev/urandom of=/etc/luks-keys/sn770m.key bs=64 count=1 conv=excl)
cryptsetup luksAddKey --pbkdf pbkdf2 --pbkdf-force-iterations 1000 "$DATA"-part1 /etc/luks-keys/sn770m.key
cryptsetup luksHeaderBackup "$DATA"-part1 --header-backup-file /root/sn770m-header.img
```

`luksFormat` попросит `YES` (большими буквами) и пароль диска — длинный, на бумагу.

- `No such file or directory` — нет папки `/etc/luks-keys`: сначала `mkdir`.
- `File exists` — ключ с таким именем уже есть (`conv=excl` не даёт его перезаписать). **Не удалять:** возможно, им открывается работающий диск. Проверить имя диска.

### 15.4. Автооткрытие при загрузке

```bash
UUID=$(blkid -s UUID -o value "$DATA"-part1)
echo "sn770m_crypt UUID=$UUID /etc/luks-keys/sn770m.key luks,discard" >> /etc/crypttab
systemctl daemon-reload
systemctl start systemd-cryptsetup@sn770m_crypt.service
ls -l /dev/mapper/sn770m_crypt
```

### 15.5. ZFS-пул и хранилище Proxmox

```bash
zpool create -o ashift=12 -o autotrim=on \
  -O compression=lz4 -O atime=off -O xattr=sa -O acltype=posixacl \
  tank /dev/mapper/sn770m_crypt
zpool status tank
pvesm add zfspool tank --pool tank --content images,rootdir --sparse 1
```

Ограничить кеш ZFS (иначе может занять до половины RAM). `update-initramfs` **не нужен** (иначе перезапечатка):

```bash
echo "options zfs zfs_arc_max=2147483648" > /etc/modprobe.d/zfs.conf
echo 2147483648 > /sys/module/zfs/parameters/zfs_arc_max
```

После перезагрузки: `zpool status tank` → `ONLINE` без всякого ввода.

---

<a id="s16"></a>
## 16. Добавление SSD и RAIDZ1

<a id="s16-1"></a>
### 16.1. Как это устроено

- **Пул** (`tank`) состоит из одной или нескольких групп дисков — **vdev**. Надёжность задаётся **внутри** vdev. Если погибает любой vdev — погибает весь пул.
- **RAIDZ1** (аналог RAID5) — vdev из 3+ дисков. Данные и контрольные суммы (чётность) распределены по всем дискам. Ёмкость = (число дисков − 1) × меньший диск. Переживает смерть **одного любого** диска.
- **Зеркало** (RAID1) — полные копии на 2+ дисках. Ёмкость = один диск.
- **RAID — не бэкап.** От удаления, шифровальщика, пожара и ошибок защищают только бэкапы (PBS, pCloud).

| Дисков по 2 ТБ | RAIDZ1 | Зеркала | RAIDZ2 |
|---|---|---|---|
| 3 | **~4 ТБ**, переживает 1 диск | 2 ТБ (тройное зеркало), переживает 2 | — |
| 4 | ~6 ТБ, 1 диск | 4 ТБ (RAID10), по 1 в каждой паре | ~4 ТБ, любые 2 |
| 5 | ~8 ТБ, 1 диск | — | ~6 ТБ, любые 2 |

Цифры приблизительные: ZFS берёт немного места на служебные данные.

**Для этого сервера выбран RAIDZ1:** SN770M + 2 новых диска по 2 ТБ → ~4 ТБ, один диск может умереть без потерь. Дальше пул можно расширять **по одному диску** (RAIDZ expansion, OpenZFS 2.3+, есть в Proxmox VE 9). При 6 дисках стоит подумать о RAIDZ2.

Правила:

- **Все диски — одной ёмкости** (2 ТБ). Больший диск считается как меньший.
- **Никогда не добавлять одиночный диск** командой `zpool add tank <диск>`: получится «склейка» без защиты. ZFS ответит `mismatched replication level` — **не обходите это ключом `-f`**.
- Мастер **Create: ZFS** в веб-интерфейсе зашифрованные диски не видит («No Disks unused»). Всё — из командной строки.

<a id="s16-2"></a>
### 16.2. Слоты ME mini

6 слотов M.2 2280: слот 4 — PCIe 3.0 x2, остальные — x1. Для фото и VM скорости x1 хватает. Диск 2230 — через переходник 2230→2280.

<a id="s16-3"></a>
### 16.3. Установка дисков

1. Выключить сервер, вставить диски, включить.
2. PIN обычно продолжает работать: NVMe-диски не меняют PCR 0/2/7. Если появилось `BOOT CHAIN CHANGED` — причина известна (железо): пароль → `tpm2-reseal`.
3. В BIOS проверить, что Boot Option #1 — по-прежнему системный диск (раздел 5.4).

<a id="s16-4"></a>
### 16.4. Шифрование нового диска

Диск шифруется **паролем**. Файл-ключ для самого шифрования не нужен.

| Для чего диск | Как открывается | Что выполнять |
|---|---|---|
| отдельный диск (архив, копии) | вручную, паролем | шаги 1–4, затем [16.4.1](#s16-4-1) |
| диск в пул `tank` (RAIDZ1, зеркало) | сам при загрузке, файлом-ключом | шаги 1–4, затем [16.4.2](#s16-4-2) |

Что за файлы:

| Файл                       | Зачем                                                                                                                         | Обязателен               |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `/etc/luks-keys/<имя>.key` | второй «пароль» в файле, чтобы диск открывался сам при загрузке                                                               | только для дисков `tank` |
| `/root/<имя>-header.img`   | копия заголовка LUKS на случай его повреждения. Без заголовка диск не открыть даже с верным паролем. Данных диска в копии нет | нет, но очень желательна |

Блоки выполнять **по одному**, в одной сессии root.

**Шаг 1. Выбрать диск.**

```bash
ls -l /dev/disk/by-id/ | grep nvme | grep -v part
```

```bash
NAME=data3                                         # data2, data3, …
DATA=/dev/disk/by-id/nvme-<МОДЕЛЬ>_<СЕРИЙНЫЙ>      # новый диск
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS "$DATA"
```

> ⚠️ **Дальше только если это точно новый диск.** Видите системный (CT1000E100SSD8) или SN770M с данными — стоп: шаг 2 стирает диск полностью.

**Шаг 2. Стереть диск, создать раздел.**

```bash
wipefs -a "$DATA"-part* 2>/dev/null
wipefs -a "$DATA"
blkdiscard "$DATA"
printf 'label: gpt\ntype=CA7D7CCB-63ED-4C53-861C-1742536059CC, name="%s"\n' "$NAME" | sfdisk "$DATA"
udevadm settle
lsblk "$DATA"                                      # один раздел на весь диск
```

**Шаг 3. Зашифровать.** Ввести `YES` (большими буквами) и дважды длинный пароль. Пароль сразу сохранить: без него данные не восстановить.

```bash
cryptsetup luksFormat --type luks2 --label "$NAME" "$DATA"-part1
```

**Шаг 4. Копия заголовка (`.img`) — не обязательно, но желательно.** Диск работает и без неё; она нужна, только если заголовок LUKS повредится. Для диска в `tank` этот шаг выполнить **после** добавления ключа (16.4.2), чтобы ключ попал в копию.

```bash
cryptsetup luksHeaderBackup "$DATA"-part1 --header-backup-file /root/$NAME-header.img
```

Файл унести с сервера: при поломке системного диска он пропадёт вместе с ним. Копию хранить закрыто: вместе с паролем, действовавшим на момент копии, она открывает диск, даже если пароль потом сменили. Восстановление — [раздел 19](#s19).

<a id="s16-4-1"></a>
#### 16.4.1. Отдельный диск: без файла-ключа

В `/etc/crypttab` ничего не добавлять: при загрузке сервер этот диск не трогает и пароль не ждёт.

Открыть (`--persistent` запоминает разрешение на TRIM):

```bash
cryptsetup open --allow-discards --persistent "$DATA"-part1 ${NAME}_crypt
```

Создать **отдельный** пул, здесь `archive` (не `tank`):

```bash
zpool create -o ashift=12 -o autotrim=on -o cachefile=none \
  -O compression=lz4 -O atime=off -O xattr=sa -O acltype=posixacl \
  archive /dev/mapper/${NAME}_crypt
zpool status archive                               # state: ONLINE; файлы — в /archive
```

**После каждой перезагрузки** (по SSH; `data2` — имя диска):

```bash
cryptsetup open /dev/disk/by-label/data2 data2_crypt
```

```bash
zpool import -d /dev/mapper archive
```

Закрыть диск:

```bash
zpool export archive && cryptsetup close data2_crypt
```

- Пока диск не открыт, `/archive` пустая или отсутствует. Автоматические копии туда не настраивать: они запишутся на системный диск.
- Контейнеры с автозапуском на нём не размещать: они не стартуют.
- Это один диск, от поломки он не защищён.

<a id="s16-4-2"></a>
#### 16.4.2. Диск для `tank`: с файлом-ключом

> **Файл-ключ (`.key`) для шифрования не обязателен:** он нужен только для автоматического открытия диска при загрузке. Отдельному диску не нужен — [16.4.1](#s16-4-1).

Диски `tank` должны открываться сами при загрузке. Иначе зеркало стартует без второго диска, а RAIDZ1 без двух дисков не соберётся, и Immich не запустится. Ключ лежит на зашифрованном корне: без PIN или пароля LUKS до него не добраться.

Для каждого диска — своё имя (`data2`, `data3`, …) и свой ключевой файл. Пароль можно взять тот же, что у SN770M: один пароль на бумаге для всех дисков данных.

После шага 3 создать ключ и добавить его в LUKS (спросит пароль диска):

```bash
mkdir -m 700 -p /etc/luks-keys                     # папка для ключей; если уже есть — ничего не изменится
(umask 077; dd if=/dev/urandom of=/etc/luks-keys/$NAME.key bs=64 count=1 conv=excl)
cryptsetup luksAddKey --pbkdf pbkdf2 --pbkdf-force-iterations 1000 "$DATA"-part1 /etc/luks-keys/$NAME.key
```

- `No such file or directory` — нет папки `/etc/luks-keys`: сначала `mkdir`.
- `File exists` — ключ с таким именем уже есть (`conv=excl` не даёт его перезаписать). **Не удалять:** возможно, им открывается работающий диск. Проверить имя диска.

Сделать копию заголовка (шаг 4), затем включить автооткрытие:

```bash
UUID=$(blkid -s UUID -o value "$DATA"-part1)
echo "${NAME}_crypt UUID=$UUID /etc/luks-keys/$NAME.key luks,discard" >> /etc/crypttab
systemctl daemon-reload
systemctl start systemd-cryptsetup@${NAME}_crypt.service
ls -l /dev/mapper/${NAME}_crypt
```

Повторить для второго диска с `NAME=data3`. Копии заголовков `/root/data*-header.img` унести с сервера.

<a id="s16-5"></a>
### 16.5. Переход: SN770M + 2 новых диска → RAIDZ1

**Сложность:** на SN770M уже лежат данные, а превратить одиночный диск в RAIDZ нельзя. Поэтому:

1. создаём новый RAIDZ1 из двух новых дисков и **файла-заглушки** вместо SN770M, заглушку сразу отключаем;
2. копируем все данные со старого пула;
3. старый пул удаляем, новый называем `tank`;
4. SN770M встаёт на место заглушки.

> ⚠️ **Пока идёт перенос, защиты от смерти диска нет** ни у старого пула (один диск), ни у нового (без заглушки). Перед началом — **полная проверенная копия фото в pCloud** (CT 180, `rclone cryptcheck`): фото в PBS не входят.

```bash
# 0. Проверки: data2 и data3 зашифрованы и открываются ключом (16.4.2), старый пул в порядке
zpool status tank
zfs list -o name,used,avail tank
ls -l /dev/mapper/sn770m_crypt /dev/mapper/data2_crypt /dev/mapper/data3_crypt

# 1. Новый пул tank2: два новых диска + заглушка размером с меньший из трёх дисков
SIZE=$(blockdev --getsize64 /dev/mapper/sn770m_crypt /dev/mapper/data2_crypt /dev/mapper/data3_crypt | sort -n | head -n1)
truncate -s $SIZE /root/placeholder.img
zpool create -o ashift=12 -o autotrim=on \
  -O compression=lz4 -O atime=off -O xattr=sa -O acltype=posixacl \
  tank2 raidz1 /dev/mapper/data2_crypt /dev/mapper/data3_crypt /root/placeholder.img
zpool offline tank2 /root/placeholder.img
rm /root/placeholder.img
zpool status tank2          # DEGRADED, заглушка OFFLINE — так и должно быть
```

Если `zpool create` ругается `raidz contains devices of different sizes`: диски отличаются по размеру больше чем на 16 МБ. Это допустимо (ёмкость считается по меньшему) — повторите ту же команду с `-f` после `create`. **Это единственный случай, когда `-f` можно.**

```bash
# 2. Остановить всё, что пишет в tank или держит его открытым
pct exec 180 -- pgrep -a rclone              # копирование в pCloud идёт? Дождаться (идёт с 22:00 до 06:00)
pct stop 170; pct stop 180                   # Immich (фото на tank) и rclone (читает том фото через bind mount)
systemctl stop host-config-backup.timer      # архив настроек хоста пишется на tank в 21:45
pct list; qm list                            # других гостей на tank нет?

# 3. Копия всех данных со старого пула
zfs snapshot -r tank@move
zfs send -R tank@move | zfs recv -Fu tank2
zfs list -r -o name,used tank tank2           # объёмы старого и нового должны совпадать
```

**Дальше только если** объёмы совпали. Следующая команда удаляет старый пул.

```bash
# 4. Старый пул удалить, новый переименовать в tank
zpool destroy tank
zpool labelclear -f /dev/mapper/sn770m_crypt
zpool export tank2
zpool import tank2 tank
zfs mount -a

# 5. SN770M встаёт на место заглушки
zpool replace tank /root/placeholder.img /dev/mapper/sn770m_crypt
zpool status tank            # resilver in progress → затем raidz1-0 ONLINE, 3 диска

# 6. Убрать снапшот переноса, запустить всё обратно
zfs destroy -r tank@move
pct start 170; pct start 180
systemctl start host-config-backup.timer
zpool list tank              # SIZE ~5.4T (вместе с чётностью), свободное место — в zfs list
```

- Пул снова называется `tank`, поэтому хранилище Proxmox, диски контейнеров (`tank:subvol-…`) и bind mount CT 180 (`/tank/subvol-170-disk-1`) работают без изменений.
- Строки всех трёх дисков остаются в `/etc/crypttab`: при загрузке они открываются ключевыми файлами, затем ZFS собирает пул.
- Восстановление чётности (resilver) на NVMe идёт быстро; сервер в это время работает.

<a id="s16-6"></a>
### 16.6. Дальше: 4-й, 5-й диск

Новый диск шифруется по 16.4 с файлом-ключом ([16.4.2](#s16-4-2), `NAME=data4`), затем добавляется **в тот же RAIDZ1**:

```bash
zpool attach tank raidz1-0 /dev/mapper/data4_crypt
zpool status tank            # expansion of raidz1-0 in progress
```

- Расширение идёт в фоне, сервер работает.
- Ёмкость растёт на один диск.
- Данные, записанные **до** расширения, хранятся с прежним соотношением данных и чётности и занимают чуть больше места; новые — уже с новым.

<a id="s16-7"></a>
### 16.7. Если диск умер

1. `zpool status -x` → пул `DEGRADED`, у диска `FAULTED` / `UNAVAIL`. Данные целы: RAIDZ1 переживает один отказ.
2. Выключить, заменить диск, включить.
3. Убрать из `/etc/crypttab` строку мёртвого диска (иначе система при загрузке будет его ждать), удалить его ключевой файл.
4. Зашифровать новый диск по 16.4 с файлом-ключом ([16.4.2](#s16-4-2); новое имя, например `data5`).
5. Заменить в пуле:

```bash
zpool replace tank data2_crypt /dev/mapper/data5_crypt
zpool status tank            # resilver → ONLINE
```

Пока пул `DEGRADED`, второй отказ уничтожит его — менять диск без промедления.

<a id="s16-8"></a>
### 16.8. Вариант: зеркало вместо RAIDZ1

Если нужен не RAIDZ1, а зеркало: один новый диск (зашифрован с файлом-ключом, [16.4.2](#s16-4-2)) присоединяется к SN770M без всякого переноса данных:

```bash
zpool attach tank sn770m_crypt /dev/mapper/data2_crypt
```

Ёмкость остаётся 2 ТБ. Зеркало в RAIDZ потом не превратить — только новый пул и перенос, как в 16.5.

<a id="s16-9"></a>
### 16.9. Обслуживание

- `zpool status -x` — коротко: «all pools are healthy» или проблема.
- Проверка целостности (scrub) по умолчанию раз в месяц (`/etc/cron.d/zfsutils-linux`). Вручную: `zpool scrub tank`.
- Уведомления о сбоях: Datacenter → Notifications в веб-интерфейсе Proxmox (нужна почта).
- Квота тома с фото у контейнера (`mp0`) не должна быть больше свободного места пула: `pct resize 170 mp0 +1000G` после расширения.

---

<a id="s17"></a>
## 17. Обновления, PIN, блокировка

### 17.1. Обновления

Новое ядро, **любая пересборка initrd** (в выводе apt: `update-initramfs: Generating …`), обновление GRUB/shim, BIOS или ключей Secure Boot меняют PCR.

1. `apt full-upgrade` на хосте. Проверить, что нет `REMOVING: proxmox-secure-boot-support`.
2. `reboot`.
3. PIN → `!!! TPM: BOOT CHAIN CHANGED…` (ожидаемо) → пароль.
4. `tpm2-reseal` (можно тот же PIN). Он же обновит эталон `/boot`.
5. По желанию `reboot` — проверить, что PIN снова работает.

> `tpm2-reseal` запечатывает ключ под PCR **текущей** загрузки. Запускать только после загрузки, которой вы доверяете (после своих обновлений, без правок в GRUB).
>
> Обновления **внутри** VM и контейнеров (apt, Docker, Immich) на загрузку хоста не влияют — перезапечатка не нужна.
>
> **Не возвращать графику в GRUB** (`GRUB_TERMINAL`, `GRUB_BACKGROUND`, темы): снова появится зависимость PCR от монитора.

### 17.2. Сменить PIN

```bash
tpm2-reseal
```

### 17.3. Блокировка TPM

- После 32 неверных PIN TPM блокируется; каждые 2 часа работы возвращается одна попытка.
- Посмотреть: `tpm2_getcap properties-variable | grep -E 'LOCKOUT_COUNTER|inLockout'`.
- Сбросить вручную (только нашим паролем):

```bash
tpm2_dictionarylockout -c -p "$(cat /root/tpm-lockout-auth.txt)"
```

<a id="s17-4"></a>
### 17.4. PIN без монитора

GRUB в текстовом режиме, поэтому монитор не нужен — только клавиатура. Подключённый монитор тоже не мешает: PIN проверен без него (21.12.2026) и с ним (26.12.2026).

1. Включить сервер, подождать **около минуты** (BIOS, меню GRUB 5 с, загрузка ядра).
2. Набрать PIN вслепую, **Enter**.
3. Через минуту-две проверить с Mac: `ping 192.168.178.88` или веб-интерфейс.

- **Попытки:** 3 PIN за загрузку, затем пароль LUKS (3 попытки), затем перезагрузка — снова 3 PIN. Пустой PIN (Enter) — сразу пароль.
- Не загрузился — подключить монитор и посмотреть сообщение ([раздел 18](#s18)).

---

<a id="s18"></a>
## 18. Если PIN не подошёл: порядок действий

### 18.1. `TPM: wrong PIN`

Опечатка. Ввести снова (до 3 раз), затем — пароль или перезагрузка.

### 18.2. `!!! TPM: BOOT CHAIN CHANGED`, а обновлений не было

1. **Не вводить пароль.** Выключить кнопкой питания.
2. **Исключить безобидное:** отключить USB-устройства и док; вспомнить, не нажимали ли `e`/`c` в GRUB; не меняли ли BIOS и не возвращали ли графический режим GRUB. Включить, в GRUB ничего не трогать, PIN. Прошло — ложная тревога.
3. **BIOS:** спрашивает ли пароль администратора (если нет — очень серьёзно), версия та же, Secure Boot Active. Осмотреть корпус и пломбу на винте.
4. **Проверить /boot с доверенной флешки** (Debian 13 Live, образ проверен по SHA256SUMS и подписи, хранится отдельно). Загрузка с флешки закрыта (5.4): временно включить её в BIOS паролем администратора, после проверки — выключить. Здесь вводить пароль LUKS **безопасно** — система ваша:

```bash
sudo -i
cryptsetup open /dev/disk/by-uuid/ade3093d-9584-46cc-bc9d-c4829827551b check
vgchange -ay debian-vg
mount -o ro /dev/debian-vg/root /mnt
mount -o ro /dev/disk/by-uuid/12746d1c-34ff-446c-99af-cba2dba59592 /mnt/boot
mount -o ro /dev/disk/by-uuid/ECC1-070F /mnt/boot/efi
cd /mnt
sed 's|  /boot|  boot|' root/boot-hashes.txt | sha256sum -c --quiet && echo "BOOT OK"
diff <(awk '{print $2}' root/boot-hashes.txt | sed 's|^/||') <(find boot -type f ! -name grubenv | LC_ALL=C sort)
tail -n 20 var/log/apt/history.log
```

(Если в live-системе нет `cryptsetup`/`lvm2`: `apt install cryptsetup lvm2`.)

5. **Выводы:**
   - **В журнале apt — обновление** → ложная тревога: загрузиться, пароль, `tpm2-reseal`.
   - **Файлы /boot изменены без обновлений** → подмена. Данные целы, если пароль не вводили. С этого /boot не загружаться: переустановить систему (VM/контейнеры — из PBS) или пересобрать /boot из пакетов. Проверить USB-порты на лишние устройства.
   - **/boot совпадает, обновлений не было** → изменилась прошивка или Secure Boot (PCR 0/2/7). Самый тяжёлый случай: пароль на этом сервере не вводить, диски читать на другом компьютере, BIOS перепрошить.
6. **Если пароль уже ввели в подозрительной загрузке** — считать украденным: `cryptsetup reencrypt` (новый мастер-ключ), новые пароли, новые копии заголовков, старые уничтожить.

### 18.3. `TPM: no sealed key at 0x81200001`

TPM очищен (BIOS, сброс CMOS, обновление BIOS). Если не вы — тревога (раздел 18.2, п. 1–5). Если причина известна — пароль, затем `tpm2-reseal`.

---

<a id="s19"></a>
## 19. Аварийные ситуации

| Ситуация | Что делать |
|---|---|
| Не грузится после изменения initrd | GRUB → `e` → резервный initrd (если сохранён) → Ctrl+X. Или флешка Debian → rescue mode → открыть LUKS паролем → исправить → `update-initramfs -u -k all` |
| TPM очищен, заменена плата, диск перенесён в другой компьютер | вход по паролю → `tpm2-reseal` (на новой машине сначала разделы 8.3–9) |
| Повреждён заголовок LUKS | с флешки: `cryptsetup luksHeaderRestore <раздел> --header-backup-file <копия>` |
| Забыт PIN | пароль → `tpm2-reseal` |
| Забыты оба пароля, PIN работает | после загрузки: `cryptsetup luksAddKey --key-file /root/tpm.key "$LUKS"` |
| Диск данных не открылся при загрузке | `systemctl status systemd-cryptsetup@<имя>_crypt`; открыть вручную: `cryptsetup open <раздел> <имя>_crypt` (пароль с бумаги), затем `zpool import tank` |

---

<a id="s20"></a>
## 20. Как убрать TPM-разблокировку

```bash
sed -i 's|,keyscript=/usr/local/sbin/tpm2-pin-unlock||' /etc/crypttab
rm /etc/initramfs-tools/hooks/tpm2-unlock
update-initramfs -u -k all
tpm2_evictcontrol -C o -c 0x81200001
cryptsetup luksKillSlot "$LUKS" 2
shred -u /root/tpm.key
```

---

<a id="s21"></a>
## 21. Грабли, на которые мы наступили

1. **Установщик Debian не предлагает TPM** — нормально, привязка делается после.
2. **`cryptsetup: command not found`** — `su` без дефиса. Нужно `su -`.
3. **`systemd-cryptenroll` не подходит для Proxmox** — плагина TPM нет в initrd, dracut нельзя. Отсюда свой keyscript.
4. **Утечка объектов TPM:** без `tpm2 flushcontext -t` после каждого шага — `out of memory for object contexts` (в TPM всего 3 места под объекты).
5. **Неясный отказ PIN** в первой версии скрипта — теперь причина различается по коду TPM.
6. **На Beelink не было пароля сброса блокировки** (`lockoutAuthSet: 0`), в отличие от HP — поставили свой (раздел 8.4).
7. **Secure Boot не включался** — мешал CSM («CSM is Loaded»).
8. **Имена NVMe поменялись** после установки второго диска: системный стал `nvme1n1`. Команды с `/dev/nvme0n1p3` из первой версии указывали на другой диск. Решение — `$LUKS` по UUID.
9. **`Device  does not exist`** — пустая переменная `$LUKS` в новой сессии. Решение — строка в `/root/.bashrc`.
10. **Скрипты из старой инструкции** вместо новых — проверка `grep -c "BOOT CHAIN"`.
11. **Пропущены команды раздела 12** (`cryptsetup config`, `tpm2-reseal`) — PIN не был задан.
12. **Проверка «обманула»:** `OK` после ввода пароля на `Passphrase for test:` — это не успех TPM.
13. **Wi-Fi «пропал» после установки Proxmox** — `wlo1` стал `unmanaged`. Решение — раздел 7.2.
14. **Mac не видел сервер** — разрешение «Локальная сеть» в macOS (раздел 7.3).
15. **«Старый пароль не подошёл»** — пароль ввели в поле PIN. Два запроса подряд: PIN и пароль.
16. **Пинг до сервера скакал от 4 мс до 2 с, с потерями** — энергосбережение Wi-Fi и переходы между 2,4 и 5 ГГц (до 50 в день). Решение — раздел [7.4](#s7-4).
17. **`bash: !Box: event not found`** — имя сети `FRITZ!Box …` в двойных кавычках. Брать в одинарные.
18. **`BOOT CHAIN CHANGED` при загрузке без монитора** — графический GRUB без монитора не загружал картинку меню, PCR 8 и 9 менялись; подмены не было. Решение — `GRUB_TERMINAL=console` (раздел 11) и перезапечатка.
19. **Опечатка `unmanaged-device` в `90-wifi-only.conf`** — NetworkManager строку пропускает и управляет всеми портами; так и нужно (раздел 7.2). «Исправление» отключит порты RJ-45.
20. **Мост `vmbr0` на кабельном порту** из прежних версий инструкции не понадобился: хост на Wi-Fi, контейнеры — в SDN (раздел 7.6).
21. **Apply в SDN стёр `192.168.178.88` с `lo`** — ifupdown2 убирает адреса, которых нет в `/etc/network/interfaces`. Решение — `systemctl restart host-dnat` после каждого Apply (раздел 7.6).

---

<a id="s22"></a>
## 22. Приложение: HP ProBook 650 G5

Первая версия была отработана на ноутбуке. Отличия:

| | HP ProBook 650 G5 | Beelink ME mini |
|---|---|---|
| TPM | дискретный чип (шину можно прослушать; спасает «засоленная» сессия) | Intel PTT внутри процессора |
| `lockoutAuthSet` | `1` (поставила Windows) | `0` → поставили свой |
| BIOS | F10; пароль администратора не сбрасывается батарейкой | Del/F7; пароль сбрасывается CMOS (PCR 7 это ловит) |
| Диски | один NVMe → `/dev/nvme0n1p3` | два и больше → только по UUID |
| Раскладка консоли | `us` на немецкой клавиатуре | по выбору при установке |

---

<a id="s23"></a>
## 23. Список файлов

| Файл | Назначение |
|---|---|
| `/usr/local/sbin/tpm2-pin-unlock` | keyscript: PIN → TPM → ключ, иначе пароль; пишет причину отказа |
| `/usr/local/sbin/tpm2-reseal` | перезапечатка ключа под текущие PCR + PIN, обновляет эталон /boot |
| `/usr/local/sbin/boot-snapshot` | эталон контрольных сумм /boot и EFI → `/root/boot-hashes.txt` |
| `/usr/local/sbin/ask-tty` | ввод PIN/пароля для проверок в терминале |
| `/etc/initramfs-tools/hooks/tpm2-unlock` | кладёт `tpm2` и `libtss2-tcti-device` в initrd |
| `/etc/crypttab` | `keyscript=` у системного диска; строки дисков данных с ключевыми файлами |
| `/etc/luks-keys/*.key` | ключевые файлы дисков пула `tank` (только на зашифрованном корне); отдельному диску не нужны (16.4.1) |
| `/etc/default/grub` | `GRUB_TERMINAL=console` — текстовый режим, PCR не зависят от монитора |
| `/etc/NetworkManager/conf.d/90-wifi-only.conf` | `plugins=keyfile`: NetworkManager не читает `/etc/network/interfaces`, управляет Wi-Fi и портами RJ-45 (строка с опечаткой не действует) |
| `/etc/NetworkManager/conf.d/91-wifi-powersave.conf` | энергосбережение Wi-Fi выключено (`wifi.powersave = 2`) для всех профилей |
| профиль NetworkManager `FRITZ!Box 6660 Cable HQ` | домашний Wi-Fi: `192.168.178.88/24`, шлюз `.1`, DNS `1.1.1.1`; `802-11-wireless.band a` — только 5 ГГц |
| профили `lan-dhcp`, `service-port`, `iphone` | порт 1 — DHCP; порт 2 — `169.254.88.1/16`; точка доступа iPhone (приоритет −10) |
| `/usr/local/sbin/host-dnat`, `/etc/systemd/system/host-dnat.service` | проброс портов хоста в контейнеры (7.6) |
| `/etc/systemd/system/host-dnat.service.d/masquerade.conf`, `masquerade-vnet2.conf`, `home-ip.conf` | выход контейнеров и VM в интернет в любой сети; адрес `.88` на `lo` |
| `/etc/systemd/system/router-fw.service` | файрвол для VM 399 (7.6) |
| `/etc/sysctl.d/99-tailscale.conf` | `ip_forward=1` — нужен контейнерам и VM, не удалять (7.6) |
| `/etc/default/pveproxy` | с каких адресов открывается Proxmox (7.6) |
| `/etc/sysctl.d/90-home-ip.conf` | `arp_ignore=1` — не отвечать за чужой `.88` в другой сети |
| `/etc/pve/sdn/{zones,vnets,subnets}.cfg` | сети `10.10.20.0/24` (контейнеры) и `10.10.30.0/24` (VM 399) |
| `cups.*`, `cups-browsed.service`, `rpcbind.*`, `spiceproxy.service`, `avahi-daemon.*` | замаскированы (7.7) |
| `/etc/modprobe.d/zfs.conf` | ограничение кеша ZFS (2 ГБ) |
| `/root/tpm.key` | ключ слота 2 системного диска |
| `/root/tpm-lockout-auth.txt` | пароль сброса блокировки TPM |
| `/root/boot-hashes.txt` | эталон /boot |
| `/root/*-header*.img` | копии заголовков LUKS (держать копии вне сервера) |
| TPM `0x81200001` | запечатанный ключ, политика PCR 0,2,7,8,9 + PIN |
