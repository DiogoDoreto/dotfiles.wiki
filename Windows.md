Things to remember when using Windows.

## Wezterm

Set default program as `fish` in WSL

```
default_prog = { 'wsl.exe', '--shell-type', 'login', '--cd', '~', '/home/linuxbrew/.linuxbrew/bin/fish' }
```