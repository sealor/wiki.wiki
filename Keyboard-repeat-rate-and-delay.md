# Get and set via GNOME settings

```
$ gsettings reset-recursively org.gnome.desktop.peripherals.keyboard
$ gsettings list-recursively org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.keyboard delay uint32 500
org.gnome.desktop.peripherals.keyboard remember-numlock-state true
org.gnome.desktop.peripherals.keyboard numlock-state false
org.gnome.desktop.peripherals.keyboard repeat true
org.gnome.desktop.peripherals.keyboard repeat-interval uint32 30

$ xset q | grep "repeat delay"
  auto repeat delay:  500    repeat rate:  33

$ gsettings set org.gnome.desktop.peripherals.keyboard repeat-interval 20
$ gsettings set org.gnome.desktop.peripherals.keyboard delay 250

$ gsettings list-recursively org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.keyboard delay uint32 250
org.gnome.desktop.peripherals.keyboard remember-numlock-state true
org.gnome.desktop.peripherals.keyboard numlock-state false
org.gnome.desktop.peripherals.keyboard repeat true
org.gnome.desktop.peripherals.keyboard repeat-interval uint32 20

$ xset q | grep "repeat delay"
  auto repeat delay:  250    repeat rate:  50
```

# Get and set via X tools

```
$ xset r rate # reset
$ xset q | grep "repeat delay"
  auto repeat delay:  660    repeat rate:  25

$ xset r rate 250 35
$ xset q | grep "repeat delay"
  auto repeat delay:  250    repeat rate:  35
$ gsettings list-recursively org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.keyboard delay uint32 500
org.gnome.desktop.peripherals.keyboard remember-numlock-state true
org.gnome.desktop.peripherals.keyboard numlock-state false
org.gnome.desktop.peripherals.keyboard repeat true
org.gnome.desktop.peripherals.keyboard repeat-interval uint32 30
```
