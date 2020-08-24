### LaserJet 1020

1. `cd /usr/lib/udev/script`
1. `vim printer-usbdev-check.py`
  1. na konec `check_printer_add` přidat:

```python
time.sleep(8)
subprocess.call('cat /lib/udev/script/sihp1020.dl > /dev/usb/lp0', shell=True)
log_msg('Firmware sihp1020.dl sent to HP LaserJet 1020 printer')
time.sleep(8)
```

(soubor je např. na https://github.com/inveneo/hub-linux-ubuntu/blob/master/install/overlay/usr/share/foo2zjs/firmware/sihp1020.dl)