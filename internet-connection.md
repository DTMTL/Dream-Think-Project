# "internet"

this is a guide of wireless connection

in this guide is soo fast, so now, we gonna start

edit /Exosystem/etc/wpa_supplicant.conf (whit u country and ssid)

now do:

ip link show

wpa_passphrase "NAME" "PASSWORD" >> /Exosystem/etc/wpa_supplicant

ip link set *NAME* up

wpa_supplicant -B -i *NAME* -c /Exosystem/etc/wpa_supplicant.conf

sdhcp -e /Exosystem/etc/sdhcp.sh *NAME* up

this is for now, in future, i gonna make better this, like on Tentor (DT 0.2)
