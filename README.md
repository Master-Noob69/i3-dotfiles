# i3-dotfiles

Mi configuración personal de **i3wm**.

## Componentes

| Carpeta | Programa | Función |
|---|---|---|
| `i3` | i3wm | Gestor de ventanas |
| `kitty` | kitty | Terminal |
| `picom` | picom | Compositor |
| `polybar` | Polybar | Barra de estado |
| `rofi` | Rofi | Lanzador de aplicaciones |

## Instalación

Primero instala los programas. En Debian o Ubuntu:

```bash
sudo apt install git i3 kitty picom polybar rofi
```

Después clona el repositorio y copia las configuraciones. Los archivos que se reemplacen quedan guardados como copia de seguridad (por ejemplo, `config.~1~`).

```bash
git clone https://github.com/Master-Noob69/i3-dotfiles.git
cd i3-dotfiles

mkdir -p ~/.config
cp -r --backup=numbered i3 kitty picom polybar rofi ~/.config/
```

Por último, reinicia i3 con `$mod+Shift+r` o cierra sesión y vuelve a entrar.

## Nota

Puede que algunos ajustes, como fuentes, rutas o nombres de monitor, dependan de mi equipo y tengas que adaptarlos.
