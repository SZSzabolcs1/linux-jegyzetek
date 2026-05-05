# Személyes Linux adminisztrációs, virtualizációs és rendszerüzemeltetési jegyzetek.

## Tartalom
- VirtualBox
- File system és fájlkezelés
- Archíválás és tömörítés
- Szövegfeldolgozás
- Linkek
- RAID kezelés
- Networking
- DHCP / Apache
- AWS adatbázis kapcsolódás

---

### Virtuális gép disk méret ellenőrzés
```bash
df -h
```

---

## Package telepítés

### GPM
```bash
apt-get install gpm
```

### GUI komponensek
```bash
apt-get install xorg openbox firefox-esr firefox-esr-l10n-hu
```
## Xorg indítás

```bash
startx
setxkbmap hu
```

---

## Fájl nullázás / disk cleanup

### Null file létrehozása
```bash
dd if=/dev/zero of=/zero.txt
rm zero.txt
```

### Nagy null file létrehozása
```bash
dd if=/dev/zero of=/var/zero.txt
```

---

## Archíválás

### TAR archive
```bash
tar cf etc.tar /etc
```

### Gzip/Bzip tömörítés
```bash
tar -cjf etc.tar.gz /etc
tar -cjf etc.tgz /etc
```

### Kicsomagolás
```bash
tar -xf file.tar
```

---

## Fájlkezelés

### Fájltípus ellenőrzés
```bash
file /path/to/file
```

### Üres fájl létrehozás
```bash
touch file.txt
```

### File metadata
```bash
stat file.txt
```

---

## Redirect és pipe

### Output redirect
```bash
cat /etc/passwd > users.txt
```

### Első 20 sor
```bash
ls -l /etc | head -20
```

### Tail adott sortól
```bash
tail +3 file.txt
```

---

## Text processing

### Cut
```bash
command | cut -d: -f1-3,5
```

### Sed első sor törlése
```bash
sed 1d file.txt
```

### Grep előző 3 sorral
```bash
grep -B3 keyword file.txt
```

---

## Linkek

### Soft link
```bash
ln -s /source target.link
```

---

## RAID kezelés

### Disk lista
```bash
lsblk
```

### RAID1 létrehozás
```bash
mdadm -C /dev/md2 -l 1 -n 2 /dev/sdc1 /dev/sdd1
```

### Filesystem
```bash
mkfs -t ext4 /dev/md2
```

### Mount
```bash
mount /dev/md2 /home/ftp
```

---

## Fstab konfiguráció

```bash
nano /etc/fstab
```

Entry:
```bash
/dev/md2 /home/ftp ext4 defaults 0 2
```

---

## Networking

### IP forward
```bash
nano /etc/sysctl.conf
```

### IPTables NAT
```bash
iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

---

## DHCP

### DHCP server
```bash
apt install isc-dhcp-server
```

Config files:
```bash
/etc/default/isc-dhcp-server
/etc/dhcp/dhcpd.conf
```

---

## Apache

### SSL modul
```bash
a2enmod ssl
```

### Site enable
```bash
a2ensite example.conf
systemctl restart apache2
```

---

## Disk mount

```bash
mkfs -t ext4 /dev/sdb
mkdir /home/ftp
mount /dev/sdb /home/ftp
```

---

## AWS MySQL kapcsolat

```bash
mysql -p -u admin -h <endpoint>
```
