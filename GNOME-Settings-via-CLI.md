# Watch for GNOME Setting changes

```
$ dconf watch /org/gnome/
/org/gnome/desktop/peripherals/keyboard/repeat
  false
```


# List GNOME Settings

```
$ LANG=C gsettings list-recursively org.gnome.desktop
No such schema ?org.gnome.desktop?

$ gsettings list-recursively org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.keyboard delay uint32 500
org.gnome.desktop.peripherals.keyboard remember-numlock-state true
org.gnome.desktop.peripherals.keyboard numlock-state false
org.gnome.desktop.peripherals.keyboard repeat true
org.gnome.desktop.peripherals.keyboard repeat-interval uint32 30
```


# Set GNOME Settings
```
$ gsettings set org.gnome.desktop.peripherals.keyboard delay 400
```

# Reset GNOME Settings
```
$ gsettings reset-recursively org.gnome.desktop.peripherals.keyboard
$ gsettings reset org.gnome.desktop.peripherals.keyboard delay
```
