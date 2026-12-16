# Dream-Think Internet connection guide (is HORRORFUL)

Dream-Think manages the internet without D-Bus or iwd, uses **wpa_supplicant** and **sdhcp**, no OpenSSL, yes LibreSSL (i'm larp larp larp sahur)

---

## check wifi

---
ip link
---

normal interfaces:

* eth0 or enp3s0
* wireless: **wlan** or **wlp5s0**

## for the users what using ethernet, it's literally soo simple

---
ip link set *NAME* up
sdhcp -e /Exosystem/etc/sdhcp.sh *NAME*
---

## wireless users have support, but, i don't know if the support is good (i only know support of rtw88, sorry for other internet cards :< )

## 1

edit /Exosystem/etc/wpa_supplicant.conf

so, looks like this:

---
ctrl_interface=/run/wpa_supplicant
country=US
---

now do:

---
wpa_passphrase "U WIFI" "U PASSWORD" >> /Exosystem/etc/wpa_supplicant
chmod 0600 /Exosystem/etc/wpa_supplicant.conf
---

## 2

clear everithing (not at all dud)

---
killall wpa_supplicant sdhcp 2>/dev/null
rm -rf /run/wpa_supplicant/*

ip link set *NAME* up
wpa_supplicant -B -i *NAME* -c /Exosystem/etc/wpa_supplicant.conf
sleep 4
sdhcp -e /Exosystem/etc/sdhcp.sh *NAME* &
---

## now verify if the connection works... if dosen't, make to me a pull request, but if is an another wifi card, i'm sorry, i dosen't have an another wifi card :(

---
ip addr show *NAME*
## now on here, check if it is up
ping -c 3 1.1.1.1
links https://github.com/DTMTL/Dream-Think-Project/tree/main
---

congratulations, u have internet now!!! now enjoy u system :)
