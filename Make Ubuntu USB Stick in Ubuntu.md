# 1. Отмонтировать оба раздела флэшки
udisksctl unmount -b /dev/sda1
udisksctl unmount -b /dev/sda2

# 2. Записать образ (флэшка будет полностью стёрта)
sudo dd if=/home/user/Downloads/ubuntu-26.04.1-desktop-amd64.iso of=/dev/sda bs=4M status=progress conv=fsync

# 3. Безопасно извлечь
udisksctl power-off -b /dev/sda