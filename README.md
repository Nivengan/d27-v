# МДК 02.02 — Практический гайд v3 FINAL (Debian 13 / PNETLab)

## 0. Подготовка любой чистой ВМ Debian 13
Вход: `root` / `Test123`. Отключаем локальный CD-ROM репозиторий и обновляем индекс:

```bash
sed -i 's/^deb cdrom/#deb cdrom/' /etc/apt/sources.list
apt update
# Если нет разрешения имён на этапе подготовки:
echo 'nameserver 8.8.8.8' > /etc/resolv.conf
```

### Критичный порядок выполнения комплексов
* **0.1 (DNS-ядро)** → основа для 01, 03, 09, 21, 29
* **13 → 05** (OSPF работает поверх туннеля `tun1`)
* **26 → 21** (DHCP слушает `vlan200`)
* **08 → 25 → 23 / 30** (SSH на порту 2222 + `netuser` + отключённый `ssh.socket`)
* **06 → 03 → 09** (Chrony ±5 мин → ввод в домен → импорт `users.csv`)
* **11 → 22** (пользователь `user1` для EICAR)
* **Важно:** не запускайте `nft -f /etc/nftables.conf` (с `flush ruleset`) из комплекса 16 **после** комплекса 30 — он снесёт таблицу `fail2ban` (если запустили, сделайте `systemctl restart fail2ban`).

### Сводная таблица узлов стенда
| Узел | IP-адрес / Сеть | Основные роли |
| :--- | :--- | :--- |
| **EDGE-1** | `10.20.20.2/28` (GW `10.20.20.1`) | Nginx Reverse Proxy (`web.campus.test`, `apps.campus.test`), Basic Auth |
| **RTR-1** | `172.20.1.2`, `10.255.0.1/30` (GRE), `10.20.20.1/28` | DHCP (пул `.7–.14`), Open vSwitch (VLAN 100/200/999), GRE, OSPF (FRR + MD5) |
| **RTR-2** | `172.20.2.2`, `10.255.0.2/30` (GRE) | GRE к RTR-1, OSPF (FRR + MD5), маршрутизация к FW-1 |
| **FW-1** | Между RTR-2 и SRV-2 (проверь `ip -br a`) | OSPF (FRR) |
| **SRV-1** | `10.20.10.10` | DNS-ядро (`dnsmasq`), Apache/MariaDB/PHP, NFS, Chrony, SSH:2222, CUPS, AppArmor, xrdp, atop/htop, rsnapshot, CA/HTTPS, fail2ban |
| **SRV-2** | `10.30.10.10` | Samba AD DC (`CAMPUS.TEST`), `users.csv`, единый Ansible, Docker Compose (`:8080`) |
| **PC-1** | `10.20.20.5` (DHCP по MAC), DNS `10.20.10.10` | Доменный клиент, Firefox ESR, Яндекс, Remmina, FileZilla, ClamAV, LibreOffice, NFS/CUPS |
| **PC-2** | `10.20.20.6` | Второй клиент (Ansible, LibreOffice, rsync) |

---

## 0.1. DNS-ядро на SRV-1 (ДЕЛАТЬ ПЕРВЫМ)
*(Без `local=/campus.test/`, иначе форвард SRV-записей AD на SRV-2 не сработает.)*

```bash
# [SRV-1]
apt update && apt install -y dnsmasq dnsutils
cat << 'EOF' > /etc/dnsmasq.d/campus.conf
domain=campus.test
server=8.8.8.8
server=/campus.test/10.30.10.10
address=/web.campus.test/10.20.20.2
address=/apps.campus.test/10.20.20.2
host-record=srv-1.campus.test,10.20.10.10
host-record=srv-2.campus.test,10.30.10.10
EOF
systemctl enable --now dnsmasq && systemctl restart dnsmasq
dig @127.0.0.1 web.campus.test +short
dig @127.0.0.1 _ldap._tcp.campus.test SRV +short
```

---

## Комплекс 01. Обратный прокси Nginx и Basic Auth (EDGE-1)
**EDGE-1** (IP `10.20.20.2/28`, шлюз `10.20.20.1`):
```bash
apt update && apt install -y nginx apache2-utils
htpasswd -bc /etc/nginx/.htpasswd portaluser 'Portal#27'
chmod 640 /etc/nginx/.htpasswd && chown root:www-data /etc/nginx/.htpasswd

cat << 'EOF' > /etc/nginx/sites-available/web.campus.test
server {
    listen 80;
    server_name web.campus.test;

    auth_basic "Restricted Portal";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass [http://10.20.10.10](http://10.20.10.10);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF

cat << 'EOF' > /etc/nginx/sites-available/apps.campus.test
server {
    listen 80;
    server_name apps.campus.test;

    location / {
        # Если приложение SRV-2 на 80 порту — уберите :8080
        proxy_pass [http://10.30.10.10:8080](http://10.30.10.10:8080);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF

ln -sf /etc/nginx/sites-available/web.campus.test /etc/nginx/sites-enabled/
ln -sf /etc/nginx/sites-available/apps.campus.test /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
sed -i 's/# server_names_hash_bucket_size 64;/server_names_hash_bucket_size 64;/' /etc/nginx/nginx.conf
nginx -t && systemctl enable --now nginx && systemctl restart nginx
```
**Проверка [PC-1]:**
```bash
curl -I [http://web.campus.test](http://web.campus.test)
curl -I -u portaluser:'Portal#27' [http://web.campus.test](http://web.campus.test)
curl -I [http://apps.campus.test](http://apps.campus.test)
```

---

## Комплекс 02. Apache + MariaDB + PHP (SRV-1)
```bash
# [SRV-1]
apt update && apt install -y apache2 mariadb-server mariadb-client php libapache2-mod-php php-mysql
systemctl enable --now apache2 mariadb

mysql -u root << 'EOF'
CREATE DATABASE IF NOT EXISTS appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'appuser'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EOF

mysql -u root appdb < /root/Additional/web/database.sql
rm -f /var/www/html/index.html
cp /root/Additional/web/index.php /root/Additional/web/logo.png /var/www/html/
chown -R www-data:www-data /var/www/html && chmod -R 755 /var/www/html
nano /var/www/html/index.php
# Указать: $servername="localhost"; $username="appuser"; $password="P@ssw0rd"; $dbname="appdb";
systemctl restart apache2
```
**Проверка [PC-1]:**
```bash
curl -I [http://10.20.10.10/](http://10.20.10.10/)
```

---

## Комплекс 03. Ввод PC-1 в домен CAMPUS.TEST, Firefox ESR и доверие CA
```bash
# [PC-1] 1) Проверка времени (Kerberos ±5 мин) и DNS SRV
chronyc tracking 2>/dev/null || timedatectl
echo 'nameserver 10.20.10.10' > /etc/resolv.conf
apt update && apt install -y dnsutils
dig _ldap._tcp.campus.test SRV +short

# 2) Установка пакетов (Kerberos: CAMPUS.TEST -> srv-2.campus.test -> srv-2.campus.test)
apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit krb5-user samba-common firefox-esr libnss3-tools

# 3) Ввод в домен
realm discover campus.test
realm join -U administrator campus.test
pam-auth-update --enable mkhomedir
realm permit --all
realm list

# 4) Установка корневого CA в систему и в Firefox ESR (через политики)
scp root@10.20.10.10:/root/ca/ca.crt /usr/local/share/ca-certificates/campus-ca.crt
update-ca-certificates
mkdir -p /etc/firefox-esr/policies
cat << 'EOF' > /etc/firefox-esr/policies/policies.json
{
  "policies": {
    "Certificates": {
      "ImportEnterpriseRoots": true,
      "Install": ["/usr/local/share/ca-certificates/campus-ca.crt"]
    }
