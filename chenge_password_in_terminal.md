```bash
cd "/sys/class/firmware-attributes/hp-bioscfg/authentication/Setup Password"
read -rsp "Текущий пароль: " OLD; echo
read -rsp "Новый пароль: " NEW; echo
read -rsp "Повторите новый: " NEW2; echo
if [ -n "$NEW" ] && [ "$NEW" = "$NEW2" ]; then
  printf '%s' "$OLD" | sudo tee current_password >/dev/null &&
  printf '%s' "$NEW" | sudo tee new_password >/dev/null &&
  echo "Команда принята"
else
  echo "Новый пароль пуст или не совпадает, ничего не изменено"
fi
unset OLD NEW NEW2
```
## Check
```
systemctl reboot --firmware-setup
```
