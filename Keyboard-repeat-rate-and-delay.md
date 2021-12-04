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

$ gsettings set org.gnome.desktop.peripherals.keyboard repeat-interval 25
$ gsettings set org.gnome.desktop.peripherals.keyboard delay 300

$ gsettings list-recursively org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.keyboard delay uint32 300
org.gnome.desktop.peripherals.keyboard remember-numlock-state true
org.gnome.desktop.peripherals.keyboard numlock-state false
org.gnome.desktop.peripherals.keyboard repeat true
org.gnome.desktop.peripherals.keyboard repeat-interval uint32 25

$ xset q | grep "repeat delay"
  auto repeat delay:  300    repeat rate:  40
```

# Get and set via X tools

```
$ xset r rate # reset
$ xset q | grep "repeat delay"
  auto repeat delay:  660    repeat rate:  25

$ xset r rate 300 40
$ xset q | grep "repeat delay"
  auto repeat delay:  300    repeat rate:  40
$ gsettings list-recursively org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.keyboard delay uint32 500
org.gnome.desktop.peripherals.keyboard remember-numlock-state true
org.gnome.desktop.peripherals.keyboard numlock-state false
org.gnome.desktop.peripherals.keyboard repeat true
org.gnome.desktop.peripherals.keyboard repeat-interval uint32 30
```
