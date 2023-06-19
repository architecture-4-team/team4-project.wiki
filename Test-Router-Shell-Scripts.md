# Jitter
AddJitter.sh
```
#!/bin/bash
sudo tc qdisc add dev wlan0  root netem delay 300ms 50ms
sudo tc qdisc add dev wlan1  root netem delay 300ms 50ms
```

AddJitter_new.sh
```
#!/bin/bash
sudo tc qdisc add dev wlan0  root netem delay 300ms 50ms distribution normal rate 10Gbit
sudo tc qdisc add dev wlan1  root netem delay 300ms 50ms distribution normal rate 10Gbit
```

AddJitter_DemoDay.sh
```
#!/bin/bash
sudo tc qdisc add dev wlan0  root netem delay 10ms 20ms distribution normal rate 10Gbit
sudo tc qdisc add dev wlan1  root netem delay 10ms 20ms distribution normal rate 10Gbit
```

RemoveJitter.sh
```
#!/bin/bash
sudo tc qdisc del dev wlan0 root
sudo tc qdisc del dev wlan1 root
```
# Drop
AddDrop.sh
```
#!/bin/bash
sudo iptables -A FORWARD  -m statistic --mode random --probability 0.10  -j DROP
```

AddDrop_DemoDay.sh
```
#!/bin/bash
sudo iptables -A FORWARD -m statistic --mode random --probability 0.05 -j DROP
sudo iptables -A OUTPUT -m statistic --mode random --probability 0.05 -j DROP
```

RemoveDrop.sh
```
#!/bin/bash
sudo iptables -F
sudo iptables -X
```

# Misc
Scan.sh
```
#!/bin/bash
printf "\n%s\n" "--------- wlan0 --------------"
sudo iwlist wlan0 scan | bash ./parseiwl.sh
printf "%s\n\n" "--------- end ----------------"
printf "%s\n" "--------- wlan1 --------------"
sudo iwlist wlan1 scan | bash ./parseiwl.sh
printf "%s\n" "--------- end ----------------"
```

ShowTcState.sh
```
#!/bin/bash
sudo tc qdisc show dev wlan0
```

Down.sh
```
#!/bin/bash
sudo shutdown now
```

Reboot.sh
```
#!/bin/bash
sudo reboot
```

ShowIpTableState.sh
```
#!/bin/bash
sudo iptables -L
```

ShowWiFi.sh
```
#!/bin/bash

# show_wifi_clients.sh
# Shows MAC, IP address and any hostname info for all connected wifi devices
# written for openwrt 12.09 Attitude Adjustment
# modified by romano@rgtti.com from http://wiki.openwrt.org/doc/faq/faq.wireless#how.to.get.a.list.of.connected.clients

echo    "# All connected wifi devices, with IP address,"
echo    "# hostname (if available), and MAC address."
printf  "# %-20s %-30s %-20s\n" "IP address" "lease name" "MAC address"
leasefile=/var/lib/misc/dnsmasq.leases
# list all wireless network interfaces
# (for MAC80211 driver; see wiki article for alternative commands)
for interface in `iw dev | grep Interface | cut -f 2 -s -d" "`
do
  # for each interface, get mac addresses of connected stations/clients

  printf "%-20s\n" $interface
  maclist=`iw dev $interface station dump | grep Station | cut -f 2 -s -d" "`
  # for each mac address in that list...
  for mac in $maclist
  do
    # If a DHCP lease has been given out by dnsmasq,
    # save it.
    ip="UNKN"
    host=""
    ip=`cat $leasefile | cut -f 2,3,4 -s -d" " | grep $mac | cut -f 2 -s -d" "`
    host=`cat $leasefile | cut -f 2,3,4 -s -d" " | grep $mac | cut -f 3 -s -d" "`
    # ... show the mac address:
    printf "  %-20s %-30s %-20s\n" $ip $host $mac
  done
done
```

parseiwl.sh
```
#!/bin/bash

## print header lines

printf " %-17s %-26s %-5s %-3s %-5s %-3s %-4s\n" "mac" "essid" "frq" "chn" "qual" "lvl" "enc "
while IFS= read -r line; do

    ## test line contenst and parse as required
    [[ "$line" =~ Address ]] && mac=${line##*ss: }
    [[ "$line" =~ \(Channel ]] && { chn=${line##*nel }; chn=${chn:0:$((${#chn}-1))}; }
    [[ "$line" =~ Frequen ]] && { frq=${line##*ncy:}; frq=${frq%% *}; }
    [[ "$line" =~ Quality ]] && {
        qual=${line##*ity=}
        qual=${qual%% *}
        lvl=${line##*evel=}
        lvl=${lvl%% *}
    }
    [[ "$line" =~ Encrypt ]] && enc=${line##*key:}
    [[ "$line" =~ ESSID ]] && {
        essid=${line##*ID:}
        printf " %-17s %-26s %-5s %-3s %-5s %-3s %-4s\n" $mac "$essid" $frq $chn $qual $lvl $enc
    }

done
```