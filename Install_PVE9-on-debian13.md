# 🚀 Установка Proxmox VE 9 поверх Debian 13 (Trixie)

> Сервер: `server1` · Доступ: только SSH (нет rescue/KVM) · Системный диск: `sda` (Toshiba DT01ACA300)
> Метод: установка **поверх существующего Debian 13**, т.к. ISO/KVM недоступны.

---

## ⚠️ Перед стартом — про риск перезагрузок

🔌 У сервера **нет rescue и нет KVM-консоли**. Каждая перезагрузка — «вслепую»:
если новое ядро или GRUB не загрузятся, экран вы не увидите.

Поэтому:
- 🧯 **Не удаляем Debian-ядро**, пока Proxmox-ядро не докажет, что грузится (Шаг 4 — только после проверки в Шаге 2).
- 🪟 Работаем в `tmux`, чтобы обрыв SSH не убил процесс:
  ```bash
  tmux new -s pve
  ```
- ☎️ Держим под рукой провайдера (может сделать hard-reset / выдать другой сервер).
- 🔁 Трафик при падении узла уходит на 2 других сервера — простой не критичен.

---

## 🧭 Шаг 0 — Префлайт: проверка резолва имени

Proxmox требует, чтобы хостнейм резолвился в **реальный IP** (не в `127.0.x.x`).

```bash
hostname --ip-address     # должен вернуть публичный IP, НЕ 127.0.x.x
cat /etc/hosts
```

➕ Если строки с публичным IP и FQDN нет — добавьте в `/etc/hosts` (подставьте свой IP и имя):
```
192.168.1.100   server1.вашдомен.tld server1
```

✅ **Чек:** `hostname --ip-address` показывает публичный IP.

---

## 🔑 Шаг 1 — Репозиторий и GPG-ключ Proxmox

```bash
wget https://enterprise.proxmox.com/debian/proxmox-archive-keyring-trixie.gpg \
  -O /usr/share/keyrings/proxmox-archive-keyring.gpg

cat > /etc/apt/sources.list.d/pve-install-repo.sources << 'EOL'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOL
```

✅ **Чек:** `apt update` проходит без ошибок по ключу/репозиторию.

---

## 🧩 Шаг 2 — Ядро Proxmox + 🔄 Перезагрузка №1

```bash
apt update && apt full-upgrade -y
apt install -y proxmox-default-kernel
systemctl reboot
```

После возврата — **обязательно** убедиться, что загрузились в PVE-ядро:
```bash
uname -r          # должно содержать -pve  (напр. 7.0.x-x-pve)
```

🛑 Если `-pve` нет — **дальше НЕ идём**, разбираемся.
(Debian-ядро ещё на месте → сервер жив.)

✅ **Чек:** `uname -r` → `*-pve`.

---

## 📦 Шаг 3 — Установка Proxmox VE

```bash
apt install -y proxmox-ve postfix open-iscsi chrony
```

📧 На вопрос **postfix** выберите **«Local only»** (почта не нужна → меньше проблем).

🖥️ Во время установки появится меню **grub-pc** — куда ставить GRUB:
- отметить **пробелом** только ⬛ `/dev/sda` (системный Toshiba-диск)
- ❌ НЕ отмечать `sda2` / `sda5` (разделы)
- ❌ НЕ отмечать `sdb` / `sdc` / `sdd` (будущий ZFS-пул)
- Tab → `<Ok>`

✅ **Чек:** GRUB отмечен ровно на одном диске — `[*] /dev/sda`.

---

## 🧹 Шаг 4 — Удаление Debian-ядра + 🔄 Перезагрузка №2

> ⚠️ Выполнять **только** после того, как Шаг 2 подтвердил загрузку в `-pve`!

```bash
apt remove -y linux-image-amd64 'linux-image-6.12*'
apt remove -y os-prober
update-grub
systemctl reboot
```

После возврата — финальная проверка:
```bash
uname -r                      # снова *-pve
systemctl status pveproxy     # active (running)
pveversion                    # версия Proxmox VE
ls /boot/vmlinuz-*            # только -pve ядра, без deb13
```

🌐 Открываем веб-интерфейс: **https://ВАШ_IP:8006**
(логин `root` + системный пароль)

✅ **Чек:** `pveproxy` активен, веб-морда открывается, в наличии только `-pve` ядра.

---

## 🎉 Готово — база Proxmox установлена!

Дальше:
- 🗄️ **Шаг 5** — ZFS-пул `tank` (stripe на `sdb/sdc/sdd`)
- 🔗 **Шаг 6** — подключить `tank` как Storage в GUI
- 🩺 **Шаг 7** — `smartd` + еженедельный `zpool scrub`
- 📦 **Финал** — LXC-контейнер для раздачи медиа + bind-mount `/tank/content`
