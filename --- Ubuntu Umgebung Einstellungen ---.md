---
title: Ubuntu Einstellungen
author: "@Max"
date: 2026-09-24
tags:
  - ubuntu
  - linux
  - keyd
  - setup
---

# Ubuntu Einstellungen

> [!abstract] Содержание
> 1. [[#Шаг 1. Установить keyd]]
> 2. [[#Шаг 2. Написать конфиг]]
> 3. [[#Шаг 3. Применить и проверить]]
> 4. [[#Шаг 4. Настроить терминал]]
> 5. [[#Шаг 5. Горячие клавиши для программ (Happy Appy Hotkey)]]
> 6. [[#Шаг 6. Немецкий язык — умлауты]]
> 7. [[#Шаг 7. KeePassXC и SSH-agent]]
> 8. [[#Шаг 8. Установить Edge]]
> 9. [[#Шаг 9. PIN для TPM2]]
> - [[#Если что-то не работает]]
> - [[#Шпаргалка]]

---

## Шаг 1. Установить keyd 

На Ubuntu 25.04 и новее keyd есть в официальном репозитории:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install vivid eza tmux autossh libreoffice ranger mc -y
sudo apt install keyd fzf curl git net-tools vim -y
sudo apt install remmina obs
snap install obsidian
sudo systemctl enable --now keyd
```

> [!warning] Важно: имя программы
> В пакете Ubuntu программа называется **`keyd.rvaiya`**, а не `keyd`.
> Имя `keyd` в Debian и Ubuntu уже занято другой программой, поэтому команда `sudo keyd reload` выдаёт `command not found`.
> Сервис при этом всё равно называется **`keyd`**.

> [!note]- Старые версии Ubuntu: сборка из исходников
> На более старых версиях Ubuntu пакета нет, и keyd собирают из исходников. В этом случае программа называется просто `keyd`:
>
> ```bash
> sudo apt install git build-essential
> git clone https://github.com/rvaiya/keyd
> cd keyd
> make && sudo make install
> sudo systemctl enable --now keyd
> ```

Узнать, какой файл запускает сервис (смотрите строку `ExecStart=`):

```bash
systemctl cat keyd
```

---

## Шаг 2. Написать конфиг

Откройте файл конфигурации:

```bash
sudo vim /etc/keyd/default.conf
```

Замените его содержимое на такое:

```ini
[ids]
*

[main]
leftalt = layer(alt_cmd)

[alt_cmd:A]
c = C-insert
v = S-insert
x = S-delete
a = C-a
z = C-z
s = C-s
f = C-f
t = C-t
w = C-w
```

| Сочетание | Действие            |
| --------- | ------------------- |
| `Alt+C`   | Копировать          |
| `Alt+V`   | Вставить            |
| `Alt+X`   | Вырезать            |
| `Alt+A`   | Выделить всё        |
| `Alt+Z`   | Отменить            |
| `Alt+S`   | Сохранить           |
| `Alt+F`   | Поиск               |
| `Alt+T`   | Новая вкладка       |
| `Alt+W`   | Закрыть вкладку     |

---

## Шаг 3. Применить и проверить

Перечитайте конфиг одной из двух команд:

```bash
sudo keyd.rvaiya reload
# или
sudo systemctl restart keyd
```

Подождите пару секунд и проверьте статус:

```bash
sleep 3; systemctl status keyd --no-pager
```

> [!success] Признаки того, что всё в порядке
> - статус `active (running)`;
> - в строке `CGroup` указан `/usr/bin/keyd.rvaiya` без скобок;
> - в логе есть строка `DEVICE: match ... (AT Translated Set 2 keyboard)` — встроенная клавиатура подхвачена.

---

## Шаг 4. Настроить терминал

**Preferences → Shortcuts →** изменить сочетания для:
- *Copy to Clipboard*
- *Paste from Clipboard*

> [!tip]
> Без этого шага `Alt+C` / `Alt+V` в терминале не работают — терминал не понимает `Ctrl+Insert` / `Shift+Insert`.

---

## Шаг 5. Горячие клавиши для программ (Happy Appy Hotkey)

1. Установить менеджер расширений:
   ```bash
   sudo apt install gnome-shell-extension-manager
   ```
2. В Менеджере расширений на вкладке **«Просмотр»** найдите **Happy Appy Hotkey** и нажмите **«Установить»**.
3. На вкладке **«Установленные»** откройте настройки расширения (шестерёнка).
4. Выберите программу и задайте сочетание.

> [!tip] Бэкап сочетаний
> См. [[#Шпаргалка]] — команды `dconf dump` / `dconf load`.

---

## Шаг 6. Немецкий язык — умлауты

Установить из Extension Manager: **Accent Hold**.

> [!warning]
> Работает пока не совсем стабильно.

---

## Шаг 7. KeePassXC и SSH-agent

### Установка KeePassXC

```bash
sudo add-apt-repository ppa:phoerious/keepassxc
sudo apt update
sudo apt install keepassxc
keepassxc --version   # должно показать 2.8.x
```

### or reinstall KeePassXC with right version
```bash
sudo apt remove keepassxc-full
sudo apt install --reinstall keepassxc
hash -r
keepassxc --version
```

### SSH-agent как systemd user-сервис

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/ssh-agent.service <<'EOF'
[Unit]
Description=SSH key agent

[Service]
Type=simple
Environment=SSH_AUTH_SOCK=%t/ssh-agent.sock
ExecStartPre=/bin/rm -f %t/ssh-agent.sock
ExecStart=/usr/bin/ssh-agent -D -a %t/ssh-agent.sock
ExecStartPost=/usr/bin/systemctl --user set-environment SSH_AUTH_SOCK=%t/ssh-agent.sock

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now ssh-agent.service
systemctl --user set-environment SSH_AUTH_SOCK=$XDG_RUNTIME_DIR/ssh-agent.sock
```

> [!bug] Исправлено
> В оригинале последняя строка указывала на `$HOME/.ssh-agent.sock`, но сервис создаёт сокет в `%t` = `$XDG_RUNTIME_DIR` (обычно `/run/user/1000`). Путь должен совпадать, иначе KeePassXC не найдёт агента.

### Вход по отпечатку пальца

```bash
sudo pam-auth-update
```

В списке отметить **Fingerprint authentication**.

---

## Шаг 8. Установить Edge

```bash
# 1. Установить нужные утилиты
sudo apt update
sudo apt install -y wget gpg

# 2. Добавить ключ Microsoft
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo install -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/
rm microsoft.gpg

# 3. Подключить репозиторий Edge
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft.gpg] https://packages.microsoft.com/repos/edge stable main" | sudo tee /etc/apt/sources.list.d/microsoft-edge.list

# 4. Установить браузер
sudo apt update
sudo apt install -y microsoft-edge-stable
```

---

## Шаг 9. PIN для TPM2

**Security Center → Disk Encryption → Add PIN**

---

## Если что-то не работает

| Симптом | Причина | Решение |
| --- | --- | --- |
| `sudo keyd: command not found` | В пакете Ubuntu программа называется иначе | Использовать `keyd.rvaiya` |
| После правки конфига ничего не поменялось | Конфиг не перечитан | `sudo systemctl restart keyd` |
| Клавиатура в логе в статусе `ignoring` | Конфиг не применён или нет секции `[ids]` со `*` | Проверить конфиг, перезапустить сервис |
| В терминале `Alt+C` не копирует | Терминал не знает `Ctrl+Insert` | Сделать [[#Шаг 4. Настроить терминал\|шаг 4]] |
| Сервис падает | Ошибка в конфиге | Смотреть лог (ниже) |

Лог текущей загрузки:

```bash
sudo journalctl -u keyd -b -n 30 --no-pager
```

Посмотреть, какие клавиши видит keyd (выход по `Ctrl+C`):

```bash
sudo keyd.rvaiya monitor
```

Временно отключить все переназначения:

```bash
sudo systemctl stop keyd
```

---

## Шпаргалка

### keyd

| Действие             | Команда                                       |
| -------------------- | --------------------------------------------- |
| Редактировать конфиг | `sudo vim /etc/keyd/default.conf`             |
| Применить конфиг     | `sudo keyd.rvaiya reload`                     |
| Перезапустить сервис | `sudo systemctl restart keyd`                 |
| Статус               | `systemctl status keyd --no-pager`            |
| Лог                  | `sudo journalctl -u keyd -b -n 30 --no-pager` |
| Монитор клавиш       | `sudo keyd.rvaiya monitor`                    |
| Остановить           | `sudo systemctl stop keyd`                    |
| Справка              | `man keyd.rvaiya`                             |

### Happy Appy Hotkey

Сохранить сочетания:

```bash
dconf dump /org/gnome/shell/extensions/happy-appy-hotkey/ > happy-appy-hotkey-settings.dconf
```

Восстановить сочетания:

```bash
dconf load /org/gnome/shell/extensions/happy-appy-hotkey/ < happy-appy-hotkey-settings.dconf
```
