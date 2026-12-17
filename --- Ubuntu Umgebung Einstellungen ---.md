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
sudo apt install syncthing -y
sudo systemctl enable --now keyd

systemctl --user enable --now syncthing.service
sudo apt install remmina obs
snap install obsidian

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
### Vimium settings
map ! visitPreviousTab
map b Vomnibar.activateTabSelection
map 1 visitPreviousTab
map g4 lastTab
map h goBack
map l goForward
map ^T restoreTab
map q previousTab
map w nextTab


## VIM

### Plugin installation
```
sudo apt install git vivid fzf eza tmux -y
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
  https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
  
# nach dem - :PlugInstall
```
###  .vimrc

```vim
set encoding=utf-8
scriptencoding utf-8

call plug#begin('~/.vim/plugged')
Plug 'jamessan/vim-gnupg'
Plug 'preservim/nerdtree'
Plug 'junegunn/fzf', { 'do': { -> fzf#install() } }
Plug 'junegunn/fzf.vim'
call plug#end()

augroup myvimrc
  autocmd!
augroup END

set noswapfile
set nobackup
set nowritebackup
set fileformat=unix
set fileencoding=utf-8
set viminfo=

set foldmethod=marker
set foldmarker=<---,--->
set fillchars+=fold:▸

set background=dark
set backspace=indent,eol,start
set cursorline
set laststatus=1
set numberwidth=5
set report=0
set showcmd
set showmatch
set ruler
set splitbelow splitright
set title
set scrolloff=5
set sidescrolloff=7
set sidescroll=1
set nomodeline
set nostartofline
set ignorecase
set smartcase
set hlsearch
set shortmess-=S
set clipboard=unnamedplus
set mouse=v
set ttimeout
set ttimeoutlen=10

nnoremap <F2> :NERDTreeToggle<CR>
let NERDTreeShowHidden = 1

nnoremap <Tab> <C-w>w

nnoremap <C-c> :.s/^\s*//\|y\|u\|nohlsearch

nnoremap Q <Nop>

autocmd myvimrc BufRead scp://* :doautocmd filetypedetect BufRead
autocmd myvimrc BufReadPost *.gpg silent! redraw!

function! MyAfterColors() abort
  highlight Folded     cterm=bold ctermfg=223 ctermbg=236
  highlight FoldColumn               ctermbg=236
  highlight Folded     guifg=#ebdbb2 guibg=#1d2021 gui=bold
  highlight FoldColumn guibg=#1d2021
endfunction
autocmd myvimrc ColorScheme * call MyAfterColors()

function! SetLightTheme() abort
  set background=light
  if has('termguicolors')
    set termguicolors
  endif
  colorscheme delek
  let g:current_theme = 'light'
  call writefile([g:current_theme], expand('~/.vim_theme'))
endfunction

function! SetDarkTheme() abort
  set background=dark
  if has('termguicolors')
    set termguicolors
  endif
  colorscheme koehler
  let g:current_theme = 'dark'
  call writefile([g:current_theme], expand('~/.vim_theme'))
endfunction

nnoremap <F10> :call SetLightTheme()<CR>
nnoremap <F9>  :call SetDarkTheme()<CR>

let s:theme_file = expand('~/.vim_theme')
let s:theme = filereadable(s:theme_file) ? get(readfile(s:theme_file), 0, '') : ''
if s:theme ==# 'light'
  call SetLightTheme()
else
  call SetDarkTheme()
endif

let g:fzf_preview_window = ['right:60%', 'ctrl-/']

nnoremap <F1> :call GrepGitHubDocs()<CR>
function! GrepGitHubDocs() abort
  let l:dir = '$HOME/git/'

  let l:rg_no_w   = 'rg --column --line-number --no-heading --color=always --ignore-case "{q}" "' . l:dir . '"'
  let l:rg_with_w = 'rg --column --line-number --no-heading --color=always --ignore-case -w "{q}" "' . l:dir . '"'

  let l:preview_cmd = 'bat --style=numbers --color=always --highlight-line {2} {1} 2>/dev/null || ' .
      \ 'rg --color=always --context 10 --line-number --ignore-case "{q}" {1}'

  let l:fzf_opts = {
        \ 'options': join([
        \   '--ansi',
        \   '--layout=reverse',
        \   '--query ""',
        \   '--prompt "Search> "',
        \   '--delimiter ":"',
        \   '--preview "' . l:preview_cmd . '"',
        \   '--preview-window=right:60%:wrap',
        \   '--bind "change:reload:' . l:rg_no_w . '"',
        \   '--bind "ctrl-w:reload:' . l:rg_with_w . '"'
        \ ]),
        \ 'window': { 'width': 0.99, 'height': 0.99, 'relative': v:true }
        \ }

  let l:start_cmd = 'rg --column --line-number --no-heading --color=always --ignore-case "qmenu" "' . l:dir . '"'

  call fzf#vim#grep(l:start_cmd, 1, l:fzf_opts, 0)
endfunction

nnoremap <F3> :BLines<CR>

xnoremap <F2> :<C-u>'<,'>call <SID>TmuxRunSelectionAll()<CR>

function! s:tmux_in() abort
  return !empty($TMUX)
endfunction

function! s:tmux_current_pane_id() abort
  return trim(system("tmux display-message -p '#{pane_id}'"))
endfunction

function! s:tmux_shell_pane_ids_all_sessions() abort
  let lines = systemlist("tmux list-panes -a -F '#{pane_id} #{pane_current_command}'")
  let ids = []
  for L in lines
    let parts = split(L)
    if len(parts) < 2 | continue | endif
    let id = parts[0]
    let cmd = substitute(parts[1], '.*/', '', '')
    if index(['bash','zsh','sh','ksh','fish','dash','ash'], cmd) >= 0
      call add(ids, id)
    endif
  endfor
  return ids
endfunction

function! s:tmux_send_block_to_panes(block_text, pane_ids) abort
  let block = a:block_text =~# "\n$" ? a:block_text : a:block_text . "\n"
  let bufname = '__VIMTMUX__'
  call system('tmux load-buffer -b ' . shellescape(bufname) . ' -', block)
  for id in a:pane_ids
    call system('tmux send-keys -t ' . shellescape(id) . ' C-c C-u')
    call system('tmux paste-buffer -b ' . shellescape(bufname) . ' -t ' . shellescape(id))
    call system('tmux send-keys -t ' . shellescape(id) . ' C-m')
    call system('tmux send-keys -t ' . shellescape(id) . ' : C-m')
  endfor
  call system('tmux delete-buffer -b ' . shellescape(bufname))
endfunction

function! s:TmuxRunSelectionAll() range abort
  if !s:tmux_in()
    echohl ErrorMsg | echom 'Не внутри tmux ($TMUX пуст)' | echohl None | return
  endif
  let cur   = s:tmux_current_pane_id()
  let panes = filter(s:tmux_shell_pane_ids_all_sessions(), {_, v -> v !=# cur})
  if empty(panes)
    echohl WarningMsg | echom 'Нет подходящих панелей (шеллов) для отправки' | echohl None | return
  endif
  let block = join(getline(a:firstline, a:lastline), "\n")
  call s:tmux_send_block_to_panes(block, panes)
  echo 'Отправлен блок из ' . (a:lastline - a:firstline + 1) . ' строк в ' . len(panes) . ' панелей (все сессии, кроме текущей).'
endfunction

autocmd myvimrc FileType markdown call s:MarkdownCustomColors()

function! s:MarkdownCustomColors() abort
  highlight MdH3 cterm=bold ctermfg=220
  call matchadd('MdH3', '^#### .*')
  highlight MdH2 cterm=bold ctermfg=214
  call matchadd('MdH2', '^## .*')
  highlight MdH1 cterm=bold ctermfg=75
  call matchadd('MdH1', '^# [^#].*')
endfunction

autocmd myvimrc FileType markdown call s:SetupNoteFolds()

function! s:SetupNoteFolds() abort
  setlocal foldmethod=expr
  setlocal foldexpr=MyNoteFold(v:lnum)
  setlocal foldenable
  setlocal foldlevel=99
endfunction

function! MyNoteFold(lnum) abort
  let m = matchlist(getline(a:lnum), '^\s*\(#\{4,}\)\s')
  return empty(m) ? '=' : '>' . strlen(m[1])
endfunction
```

## .screenrc
```
escape ^Kk
bindkey "^[k" command

term screen-256color
defutf8 on
altscreen on
defscrollback 10000
caption always "%{= dd}%=%-w%{= gW}%n %t%{-}%+w%="
termcapinfo xterm* 'ti=\E[?1049h\E]4;2;rgb\0723a/7d/44\007:te=\E]104;2\007\E[?1049l'
autotitle off
```

## Ranger

```
sudo apt install ranger
ranger --copy-config=all
sed -i 's/show_hidden false/show_hidden true/' ~/.config/ranger/rc.conf
```

~/.config/ranger/rc.conf → main config (keybindings, behavior)
~/.config/ranger/rifle.conf → program associations (like open PDFs with a viewer)
~/.config/ranger/scope.sh → file preview script



## Happy Appy Hotkey

Сохранить сочетания:

```bash
dconf dump /org/gnome/shell/extensions/happy-appy-hotkey/ > happy-appy-hotkey-settings.dconf
```

Восстановить сочетания:

```bash
dconf load /org/gnome/shell/extensions/happy-appy-hotkey/ < happy-appy-hotkey-settings.dconf
```
