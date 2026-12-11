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
  }
}
EOF
id administrator@campus.test
```

---

## Комплекс 04. NFS-сервер (SRV-1) и автомонтирование (PC-1)
**SRV-1:**
```bash
apt update && apt install -y nfs-kernel-server
mkdir -p /srv/shared && chown nobody:nogroup /srv/shared && chmod 777 /srv/shared
echo '/srv/shared 10.20.20.5(rw,sync,no_subtree_check)' > /etc/exports
exportfs -rav && systemctl enable --now nfs-kernel-server && exportfs -v
```
**PC-1:**
```bash
apt update && apt install -y nfs-common
mkdir -p /mnt/shared
echo '10.20.10.10:/srv/shared /mnt/shared nfs defaults,_netdev 0 0' >> /etc/fstab
systemctl daemon-reload && mount -a && df -h /mnt/shared
echo 'NFS test OK' > /mnt/shared/test.txt && cat /mnt/shared/test.txt
```

---

## Комплекс 05. Динамическая маршрутизация OSPF (FRR) + MD5
*(Сначала выполнить комплекс 13! Подсеть `172.20.10.0/30` — пример, сверь через `ip -br a`.)*

**RTR-1, RTR-2, FW-1:**
```bash
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/sysctl.conf && sysctl --system
apt update && apt install -y frr
sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
systemctl enable --now frr && systemctl restart frr
```
**RTR-1:**
```bash
vtysh << 'EOF'
conf t
int tun1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssword
 exit
router ospf
 router-id 1.1.1.1
 network 10.255.0.0/30 area 0
 network 10.20.10.0/24 area 0
 network 10.20.20.0/28 area 0
 exit
end
wr
EOF
```
**RTR-2:**
```bash
vtysh << 'EOF'
conf t
int tun1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssword
 exit
router ospf
 router-id 2.2.2.2
 network 10.255.0.0/30 area 0
 network 172.20.10.0/30 area 0
 exit
end
wr
EOF
```
**FW-1:**
```bash
vtysh << 'EOF'
conf t
router ospf
 router-id 3.3.3.3
 network 172.20.10.0/30 area 0
 network 10.30.10.0/24 area 0
 exit
end
wr
EOF
```
**Проверка:**
```bash
vtysh -c 'show ip ospf neighbor'
vtysh -c 'show ip route ospf'
```

---

## Комплекс 06. Служба времени Chrony
**SRV-1 (сервер):**
```bash
apt update && apt install -y chrony
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
cat << 'EOF' >> /etc/chrony/chrony.conf
server ntp1.vniiftri.ru iburst prefer
local stratum 5
allow 10.0.0.0/8
allow 172.20.0.0/16
EOF
systemctl enable --now chrony && systemctl restart chrony
```
**PC-1, RTR-1, RTR-2 (клиенты):**
```bash
apt update && apt install -y chrony
sed -i 's/^pool/#pool/' /etc/chrony/chrony.conf
sed -i 's/^server/#server/' /etc/chrony/chrony.conf
echo 'server 10.20.10.10 iburst' >> /etc/chrony/chrony.conf
systemctl enable --now chrony && systemctl restart chrony
chronyc sources -v && chronyc tracking
```

---

## Комплекс 07. Единый Ansible + Nginx и сайт на PC-2 (SRV-2)
**На PC-1 и PC-2** *(делаем сразу на обоих для комплексов 07, 15, 20, 28)*:
```bash
apt update && apt install -y openssh-server
id sshuser || (adduser --disabled-password --gecos '' sshuser && echo 'sshuser:P@ssw0rd' | chpasswd)
usermod -aG sudo sshuser
echo 'sshuser ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/sshuser
chmod 440 /etc/sudoers.d/sshuser
systemctl enable --now ssh
```
**SRV-2** *(создаём ЕДИНЫЙ `/etc/ansible/hosts` для всех комплексов — дальше его не перезаписываем!)*:
```bash
apt update && apt install -y ansible sshpass python3-passlib
mkdir -p /etc/ansible

cat << 'EOF' > /etc/ansible/ansible.cfg
[defaults]
inventory = /etc/ansible/hosts
host_key_checking = False
EOF

cat << 'EOF' > /etc/ansible/hosts
[clients]
pc-2 ansible_host=10.20.20.6 ansible_user=sshuser ansible_password=P@ssw0rd

[workstations]
pc-1 ansible_host=10.20.20.5 ansible_user=sshuser ansible_password=P@ssw0rd new_hostname=pc-1.campus.test new_user=student1
pc-2 ansible_host=10.20.20.6 ansible_user=sshuser ansible_password=P@ssw0rd new_hostname=pc-2.campus.test new_user=student2

[servers]
srv-1 ansible_host=10.20.10.10 ansible_user=netuser ansible_password=P@ssw0rd ansible_port=2222

[all:vars]
ansible_become=true
ansible_become_method=sudo
ansible_become_password=P@ssw0rd
EOF

cat << 'EOF' > /etc/ansible/deploy_nginx.yml
---
- name: Deploy Nginx and index page on PC-2
  hosts: pc-2
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Deploy custom index.html
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <!DOCTYPE html>
          <html><head><meta charset="utf-8"><title>PC-2 Site</title></head>
          <body><h1>Nginx deployed via Ansible on PC-2</h1></body></html>
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Enable and start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
EOF

ansible clients -m ping
ansible-playbook --syntax-check /etc/ansible/deploy_nginx.yml
ansible-playbook /etc/ansible/deploy_nginx.yml
```
**Проверка [PC-1]:**
```bash
curl [http://10.20.20.6/](http://10.20.20.6/)
```

---

## Комплекс 08. Безопасный SSH на SRV-1 (порт 2222, netuser, фикс ssh.socket)
```bash
# [SRV-1]
apt update && apt install -y openssh-server
id netuser || (adduser --disabled-password --gecos '' netuser && echo 'netuser:P@ssw0rd' | chpasswd)
usermod -aG sudo netuser
echo 'netuser ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/netuser
chmod 440 /etc/sudoers.d/netuser

cat << 'EOF' > /etc/ssh_banner
********************************
*   Authorized access only!    *
********************************
EOF

cat << 'EOF' > /etc/ssh/sshd_config.d/99-hardening.conf
Port 2222
PermitRootLogin no
AllowUsers netuser
MaxAuthTries 2
Banner /etc/ssh_banner
EOF

sshd -t
systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service
systemctl restart ssh
ss -tlnp | grep 2222
```
**Проверка [PC-1]:**
```bash
ssh -p 2222 netuser@10.20.10.10
```

---

## Комплекс 09. Импорт пользователей из users.csv и группа staff
**SRV-2:**
```bash
samba-tool group add staff
cd /root/Additional
head -n 5 users.csv
bash import.sh
for u in $(tail -n +2 /root/Additional/users.csv | cut -d',' -f1 | cut -d';' -f1); do
  samba-tool group addmembers staff "$u" 2>/dev/null
done
samba-tool group listmembers staff
```
**Проверка [PC-1]:**
```bash
sss_cache -E
id egoff@campus.test
su - egoff@campus.test -c 'pwd && ls -la && groups'
```

---

## Комплекс 10. Принт-сервер CUPS (PDF-принтер)
**SRV-1:**
```bash
apt update && apt install -y cups printer-driver-cups-pdf
sed -i 's/^Listen localhost:631/Listen 0.0.0.0:631/' /etc/cups/cupsd.conf
systemctl enable --now cups && systemctl restart cups
cupsctl --remote-any --share-printers
lpstat -p
lpadmin -p PDF -o printer-is-shared=true && lpstat -p -d
```
**PC-1:**
```bash
apt update && apt install -y cups-client
lpadmin -p PDF -E -v ipp://10.20.10.10:631/printers/PDF
lpadmin -d PDF && lpstat -p -d
echo 'Test CUPS PDF print from PC-1' | lp -t test_page
```

---

## Комплекс 11. Жизненный цикл приложений на PC-1 (APT / .deb)
```bash
# [PC-1]
apt update && apt install -y mousepad galculator ristretto
ls /usr/share/applications/ | grep -E 'mousepad|galculator|ristretto'

apt install --only-upgrade -y mousepad && dpkg -l mousepad
apt remove -y galculator && apt install -y galculator

id user1 || (adduser --disabled-password --gecos '' user1 && echo 'user1:P@ssw0rd' | chpasswd)
su - user1 -c 'DISPLAY=:0 ristretto &'

apt-cache policy mousepad galculator ristretto && apt-cache depends mousepad
```

---

## Комплекс 12. Профиль AppArmor для Nginx в режиме enforce (SRV-1)
```bash
# [SRV-1]
apt update && apt install -y nginx apparmor apparmor-utils curl
systemctl enable --now apparmor nginx
echo '<h1>AppArmor Nginx Enforce OK</h1>' > /var/www/html/index.html

cat << 'EOF' > /etc/apparmor.d/usr.sbin.nginx
abi <abi/3.0>,
#include <tunables/global>

/usr/sbin/nginx flags=(complain) {
  #include <abstractions/base>
  #include <abstractions/nameservice>
  #include <abstractions/openssl>

  capability dac_override,
  capability dac_read_search,
  capability net_bind_service,
  capability setgid,
  capability setuid,

  /usr/sbin/nginx mr,
  /etc/nginx/** r,
  /var/www/html/** r,
  /var/log/nginx/** rw,
  /var/lib/nginx/** rwk,
  /run/nginx.pid rw,
  /usr/share/nginx/** r,
}
EOF

apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx
systemctl restart nginx
curl -I [http://127.0.0.1/](http://127.0.0.1/)
aa-enforce /etc/apparmor.d/usr.sbin.nginx
systemctl restart nginx && aa-status | grep nginx
```
**Проверка [PC-1]:**
```bash
curl [http://10.20.10.10/](http://10.20.10.10/)
```

---

## Комплекс 13. GRE-туннель и маршруты (RTR-1 ↔ RTR-2)
**RTR-1:**
```bash
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/sysctl.conf && sysctl --system
nmcli device status

# Способ А (если ens3 managed в NetworkManager):
nmcli connection add type ip-tunnel con-name gre mode gre ifname tun1 \
  parent ens3 ip-tunnel.local 172.20.1.2 ip-tunnel.remote 172.20.2.2 \
  ip-tunnel.ttl 64 ipv4.method manual ipv4.addresses 10.255.0.1/30 \
  +ipv4.routes '10.30.10.0/24 10.255.0.2'
nmcli connection up gre

# Способ Б (fallback, если ens3 unmanaged):
# ip tunnel add tun1 mode gre local 172.20.1.2 remote 172.20.2.2 ttl 64
# ip addr add 10.255.0.1/30 dev tun1 && ip link set tun1 up
# ip route add 10.30.10.0/24 via 10.255.0.2
ip -br a show tun1
```
**RTR-2:**
```bash
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/sysctl.conf && sysctl --system

# Способ А (если ens3 managed):
nmcli connection add type ip-tunnel con-name gre mode gre ifname tun1 \
  parent ens3 ip-tunnel.local 172.20.2.2 ip-tunnel.remote 172.20.1.2 \
  ip-tunnel.ttl 64 ipv4.method manual ipv4.addresses 10.255.0.2/30 \
  +ipv4.routes '10.20.10.0/24 10.255.0.1'
nmcli connection up gre

# Способ Б (fallback, если ens3 unmanaged):
# ip tunnel add tun1 mode gre local 172.20.2.2 remote 172.20.1.2 ttl 64
# ip addr add 10.255.0.2/30 dev tun1 && ip link set tun1 up
# ip route add 10.20.10.0/24 via 10.255.0.1
ip -br a show tun1
```

---

## Комплекс 14. Обновление Debian 13, Firefox ESR и откат (PC-1)
*(«Снимок» в PNETLab = **Clone** лабы до обновления.)*
```bash
# [PC-1]
cat /etc/debian_version && dpkg -l firefox-esr > /root/before_upgrade.txt
sed -i 's/^deb cdrom/#deb cdrom/' /etc/apt/sources.list
apt update && apt list --upgradable
DEBIAN_FRONTEND=noninteractive apt upgrade -y
firefox-esr --version
```

---

## Комплекс 15. LibreOffice Writer и .docx по умолчанию (PC-1 и Ansible на PC-2)
**PC-1:**
```bash
apt update && apt install -y libreoffice-writer xdg-utils
su - user1 -c 'xdg-mime default libreoffice-writer.desktop application/vnd.openxmlformats-officedocument.wordprocessingml.document'
su - user1 -c 'xdg-mime query default application/vnd.openxmlformats-officedocument.wordprocessingml.document'
```
**SRV-2 (плейбук для PC-2):**
```bash
cat << 'EOF' > /etc/ansible/deploy_writer.yml
---
- name: Install LibreOffice Writer and set docx default on PC-2
  hosts: pc-2
  become: true
  vars:
    target_user: user1
  tasks:
    - name: Install libreoffice-writer
      ansible.builtin.apt:
        name:
          - libreoffice-writer
          - xdg-utils
        state: present
        update_cache: true

    - name: Ensure config directory exists
      ansible.builtin.file:
        path: "/home/{{ target_user }}/.config"
        state: directory
        owner: "{{ target_user }}"
        group: "{{ target_user }}"
        mode: '0755'

    - name: Configure mimeapps.list for docx
      ansible.builtin.copy:
        dest: "/home/{{ target_user }}/.config/mimeapps.list"
        owner: "{{ target_user }}"
        group: "{{ target_user }}"
        mode: '0644'
        content: |
          [Default Applications]
          application/vnd.openxmlformats-officedocument.wordprocessingml.document=libreoffice-writer.desktop
EOF
ansible-playbook --syntax-check /etc/ansible/deploy_writer.yml
ansible-playbook /etc/ansible/deploy_writer.yml
```

---

## Комплекс 16. xrdp на SRV-1 с доступом только для PC-1
**SRV-1** *(XFCE обязателен; `rdpuser` не должен быть залогинен локально)*:
```bash
apt update && apt install -y xrdp xorgxrdp xfce4 xfce4-goodies dbus-x11
usermod -aG ssl-cert xrdp
id rdpuser || (adduser --disabled-password --gecos '' rdpuser && echo 'rdpuser:P@ssw0rd' | chpasswd)
echo 'xfce4-session' > /home/rdpuser/.xsession
chown rdpuser:rdpuser /home/rdpuser/.xsession && chmod 644 /home/rdpuser/.xsession
systemctl enable --now xrdp && systemctl restart xrdp

cat << 'EOF' > /etc/nftables.conf
#!/usr/sbin/nft -f
flush ruleset
table inet filter {
    chain input {
        type filter hook input priority 0; policy accept;
        ip saddr 10.20.20.5 tcp dport 3389 accept
        tcp dport 3389 drop
    }
    chain forward { type filter hook forward priority 0; policy accept; }
    chain output  { type filter hook output priority 0; policy accept; }
}
EOF
nft -f /etc/nftables.conf && systemctl enable --now nftables
```
**PC-1:**
```bash
apt update && apt install -y freerdp3-x11
xfreerdp3 /v:10.20.10.10:3389 /u:rdpuser /p:'P@ssw0rd' /cert:ignore
```

---

## Комплекс 17. Docker Compose: portal + database (SRV-2)
```bash
# [SRV-2]
apt update && apt install -y docker.io docker-compose
systemctl enable --now docker
docker image load -i /root/Additional/docker/site_latest.tar
docker image load -i /root/Additional/docker/mariadb_latest.tar

mkdir -p /root/portal && cd /root/portal
cat << 'EOF' > /root/portal/compose.yaml
services:
  portal:
    image: site:latest
    container_name: portal
    restart: always
    depends_on:
      - database
    ports:
      - "8080:8000"
    environment:
      DB_TYPE: maria
      DB_HOST: database
      DB_NAME: testdb
      DB_PORT: "3306"
      DB_USER: test
      DB_PASS: P@ssw0rd

  database:
    image: mariadb:10.11
    container_name: database
    restart: always
    environment:
      MARIADB_DATABASE: testdb
      MARIADB_USER: test
      MARIADB_PASSWORD: P@ssw0rd
      MARIADB_ROOT_PASSWORD: P@ssw0rd
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
EOF

docker compose config -q 2>/dev/null || docker-compose config -q
docker compose up -d 2>/dev/null || docker-compose up -d
docker ps && docker volume ls
```

---

## Комплекс 18. Яндекс Браузер: установка и обновление из .deb (PC-1)
```bash
# [PC-1]
uname -m
dpkg-deb --info /root/yandex-old.deb | grep -E 'Package|Version|Architecture'
dpkg-deb --info /root/yandex-new.deb | grep -E 'Package|Version|Architecture'

apt update && apt install -y /root/yandex-old.deb
ls -la /home/user1/.config/yandex-browser/

apt install -y /root/yandex-new.deb
dpkg -l yandex-browser-stable && ls -la /home/user1/.config/yandex-browser/Default/
```

---

## Комплекс 19. Мониторинг atop (7 мин) и htop (SRV-1)
```bash
# [SRV-1]
apt update && apt install -y atop htop
sed -i 's/^LOGINTERVAL=.*/LOGINTERVAL=420/' /etc/default/atop
systemctl enable --now atop && systemctl restart atop
systemctl status atop --no-pager
htop
# Внутри htop: F4 -> apache2 -> Enter
```

---

## Комплекс 20. Ansible: имя хоста, пользователь и Firefox ESR на PC-1 и PC-2 (SRV-2)
*(Использует единый `/etc/ansible/hosts` и `sshuser` из комплекса 07.)*
```bash
# [SRV-2]
apt install -y python3-passlib
ansible workstations -m ping

cat << 'EOF' > /etc/ansible/setup_pcs.yml
---
- name: Configure PC-1 and PC-2 (hostname, user, Firefox ESR)
  hosts: workstations
  become: true
  tasks:
    - name: Set hostname
      ansible.builtin.hostname:
        name: "{{ new_hostname }}"

    - name: Create local user
      ansible.builtin.user:
        name: "{{ new_user }}"
        shell: /bin/bash
        create_home: true
        password: "{{ 'P@ssw0rd' | password_hash('sha512') }}"
        state: present

    - name: Install Firefox ESR
      ansible.builtin.apt:
        name: firefox-esr
        state: present
        update_cache: true
EOF

ansible-playbook --syntax-check /etc/ansible/setup_pcs.yml
ansible-playbook /etc/ansible/setup_pcs.yml
ansible workstations -a 'hostnamectl --static'
```

---

## Комплекс 21. DHCP-сервер (RTR-1) с резервацией по MAC для PC-1
**PC-1 (узнать MAC):** `ip -br link show ens3`

**RTR-1** *(пул `.7–.14` не пересекается с `.1` RTR-1, `.2` EDGE-1, `.5` PC-1, `.6` PC-2)*:
```bash
apt update && apt install -y isc-dhcp-server
# Если делал комплекс 26 — vlan200, иначе физический интерфейс (например, ens5):
sed -i 's/^INTERFACESv4=.*/INTERFACESv4="vlan200"/' /etc/default/isc-dhcp-server

cat << 'EOF' > /etc/dhcp/dhcpd.conf
option domain-name "campus.test";
option domain-name-servers 10.20.10.10;
default-lease-time 600;
max-lease-time 7200;
ddns-update-style none;
authoritative;

subnet 10.20.20.0 netmask 255.255.255.240 {
    range 10.20.20.7 10.20.20.14;
    option routers 10.20.20.1;
}

host pc-1 {
    hardware ethernet 52:54:00:AA:BB:CC;
    fixed-address 10.20.20.5;
}
EOF
dhcpd -t -cf /etc/dhcp/dhcpd.conf
systemctl enable --now isc-dhcp-server && systemctl restart isc-dhcp-server
```
**PC-1:**
```bash
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback
auto ens3
iface ens3 inet dhcp
EOF
systemctl restart networking && ip -br a show ens3 && cat /etc/resolv.conf
```

---

## Комплекс 22. Антивирус ClamAV и карантин (PC-1)
```bash
# [PC-1] 1) Swap 2 ГБ (если ещё не включён)
swapon --show | grep -q . || (fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile)

# 2) Установка и обновление баз
apt update && apt install -y clamav clamav-freshclam
systemctl stop clamav-freshclam && freshclam
systemctl enable --now clamav-freshclam

# 3) Карантин и эталонный 68-байтный EICAR
id user1 || (adduser --disabled-password --gecos '' user1 && echo 'user1:P@ssw0rd' | chpasswd)
mkdir -p /var/quarantine && chmod 700 /var/quarantine
printf '%s' 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > /home/user1/eicar_test.txt
wc -c /home/user1/eicar_test.txt

# 4) Проверка с переносом в карантин (без удаления!)
clamscan -r -i --move=/var/quarantine /home/user1
ls -la /var/quarantine
```

---

## Комплекс 23. Ansible: dnsmasq + cron 08:00 на SRV-1 (SRV-2)
*(Использует единый `/etc/ansible/hosts` из комплекса 07.)*
```bash
# [SRV-2]
ansible srv-1 -m ping

cat << 'EOF' > /etc/ansible/dnsmasq_cron.yml
---
- name: Install dnsmasq and schedule daily restart at 08:00 on SRV-1
  hosts: srv-1
  become: true
  tasks:
    - name: Install dnsmasq and cron
      ansible.builtin.apt:
        name:
          - dnsmasq
          - cron
        state: present
        update_cache: true

    - name: Enable and start dnsmasq and cron
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - dnsmasq
        - cron

    - name: Add daily cron job to restart dnsmasq at 08:00
      ansible.builtin.cron:
        name: "Daily dnsmasq cache flush"
        minute: "0"
        hour: "8"
        user: root
        job: "/usr/bin/systemctl restart dnsmasq"
EOF

ansible-playbook --syntax-check /etc/ansible/dnsmasq_cron.yml
ansible-playbook /etc/ansible/dnsmasq_cron.yml
ansible srv-1 -a 'crontab -l'
```

---

## Комплекс 24. xrdp (SRV-1) и Remmina RDP (PC-1)
**SRV-1:**
```bash
apt update && apt install -y xrdp xorgxrdp xfce4 xfce4-goodies dbus-x11
usermod -aG ssl-cert xrdp
id rdpuser || (adduser --disabled-password --gecos '' rdpuser && echo 'rdpuser:P@ssw0rd' | chpasswd)
echo 'xfce4-session' > /home/rdpuser/.xsession && chown rdpuser:rdpuser /home/rdpuser/.xsession
systemctl enable --now xrdp && systemctl restart xrdp
```
**PC-1:**
```bash
apt update && apt install -y remmina remmina-plugin-rdp
# Remmina: «+» -> RDP -> 10.20.10.10:3389 -> rdpuser / P@ssw0rd -> 16 бит -> Сохранить и подключиться
ls -la ~/.local/share/remmina/
```

---

## Комплекс 25. SFTP (SSH:2222, transferuser) на SRV-1 и FileZilla на PC-1
**SRV-1** *(дописывает в существующий `99-hardening.conf` и отключает `ssh.socket`)*:
```bash
apt update && apt install -y openssh-server
id transferuser || (adduser --disabled-password --gecos '' transferuser && echo 'transferuser:P@ssw0rd' | chpasswd)
mkdir -p /home/transferuser/files && chown -R transferuser:transferuser /home/transferuser/files

if [ -f /etc/ssh/sshd_config.d/99-hardening.conf ]; then
  grep -q 'transferuser' /etc/ssh/sshd_config.d/99-hardening.conf || \
    sed -i 's/^AllowUsers .*/& transferuser/' /etc/ssh/sshd_config.d/99-hardening.conf
  grep -q '^Port 2222' /etc/ssh/sshd_config.d/99-hardening.conf || echo 'Port 2222' >> /etc/ssh/sshd_config.d/99-hardening.conf
else
  printf "Port 2222\nAllowUsers transferuser\n" > /etc/ssh/sshd_config.d/99-hardening.conf
fi
sshd -t
systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service
systemctl restart ssh
ss -tlnp | grep 2222
```
**PC-1:**
```bash
apt update && apt install -y filezilla
echo 'SFTP transfer test' > /home/user1/upload_test.txt && chown user1:user1 /home/user1/upload_test.txt
# FileZilla -> Менеджер сайтов -> SFTP -> 10.20.10.10:2222 -> transferuser / P@ssw0rd
sftp -P 2222 transferuser@10.20.10.10
```

---

## Комплекс 26. Open vSwitch и VLAN 100, 200, 999 (RTR-1)
```bash
# [RTR-1]
apt update && apt install -y openvswitch-switch
systemctl enable --now openvswitch-switch

ovs-vsctl add-br br0
ovs-vsctl add-port br0 ens4 tag=100
ovs-vsctl add-port br0 ens5 tag=200
ovs-vsctl add-port br0 ens6 tag=999
ovs-vsctl add-port br0 vlan100 tag=100 -- set interface vlan100 type=internal
ovs-vsctl add-port br0 vlan200 tag=200 -- set interface vlan200 type=internal
ovs-vsctl add-port br0 vlan999 tag=999 -- set interface vlan999 type=internal

cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.20.1.2/28
gateway 172.20.1.1

auto vlan100
iface vlan100 inet static
address 10.20.10.1/24

auto vlan200
iface vlan200 inet static
address 10.20.20.1/28

auto vlan999
iface vlan999 inet static
address 10.20.99.1/29

post-up ip link set br0 up || true
post-up nft -f /etc/nftables.conf || true
EOF
reboot
```

---

## Комплекс 27. Резервное копирование /etc через rsnapshot (SRV-1)
```bash
# [SRV-1] printf с \t гарантирует TAB вместо пробелов!
apt update && apt install -y rsnapshot cron
mkdir -p /var/backups/rsnapshot
printf 'config_version\t1.2\nsnapshot_root\t/var/backups/rsnapshot/\ncmd_cp\t/usr/bin/cp\ncmd_rm\t/usr/bin/rm\ncmd_rsync\t/usr/bin/rsync\ncmd_logger\t/usr/bin/logger\nretain\tdaily\t7\nverbose\t2\nloglevel\t3\nlockfile\t/var/run/rsnapshot.pid\nbackup\t/etc/\tlocalhost/\n' > /etc/rsnapshot.conf

rsnapshot configtest && rsnapshot daily
ls -la /var/backups/rsnapshot/daily.0/localhost/etc/
(crontab -l 2>/dev/null; echo '0 3 * * * /usr/bin/rsnapshot daily') | crontab -

echo 'important config' > /etc/test_backup.conf
rsnapshot daily && rm -f /etc/test_backup.conf
cp -a /var/backups/rsnapshot/daily.0/localhost/etc/test_backup.conf /etc/test_backup.conf
cat /etc/test_backup.conf
```

---

## Комплекс 28. Перенос /home с PC-1 на PC-2 через rsync (UID/GID)
**PC-1 (узнать UID/GID и создать тестовый файл):**
```bash
apt update && apt install -y rsync openssh-server && systemctl enable --now ssh
id user1
echo 'My private file' > /home/user1/doc.txt && chown user1:user1 /home/user1/doc.txt && chmod 600 /home/user1/doc.txt
```
**PC-2 (подставь точные UID/GID с PC-1):**
```bash
apt update && apt install -y rsync openssh-server && systemctl enable --now ssh
groupadd -g 1001 user1
useradd -u 1001 -g 1001 -m -d /home/user1 -s /bin/bash user1
echo 'user1:P@ssw0rd' | chpasswd
```
**PC-1 (перенос через `sshuser` + `sudo rsync`, без открытия root по паролю):**
```bash
rsync -aHAXv --numeric-ids --rsync-path='sudo rsync' /home/user1/ sshuser@10.20.20.6:/home/user1/
```
**Проверка [PC-2]:**
```bash
ls -ln /home/user1/doc.txt
su - user1 -c 'cat /home/user1/doc.txt && touch /home/user1/new_ok.txt'
```

---

## Комплекс 29. OpenSSL CA и HTTPS в Nginx (SRV-1 -> PC-1)
**SRV-1:**
```bash
apt update && apt install -y nginx openssl
mkdir -p /root/ca /etc/nginx/ssl && cd /root/ca

openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 30 -nodes -subj '/CN=Campus Root CA'
openssl req -newkey rsa:2048 -keyout web.key -out web.csr -nodes -subj '/CN=web.campus.test' -addext 'subjectAltName=DNS:web.campus.test'
openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out web.crt -days 30 -sha256 -copy_extensions copy
cp web.crt web.key /etc/nginx/ssl/

echo '<h1>HTTPS web.campus.test OK</h1>' > /var/www/html/index.html
cat << 'EOF' > /etc/nginx/sites-available/web.campus.test
server {
    listen 443 ssl;
    server_name web.campus.test;
    ssl_certificate /etc/nginx/ssl/web.crt;
    ssl_certificate_key /etc/nginx/ssl/web.key;
    root /var/www/html;
    index index.html index.php;
}
EOF
ln -sf /etc/nginx/sites-available/web.campus.test /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl enable --now nginx && systemctl restart nginx
scp /root/ca/ca.crt sshuser@10.20.20.5:/tmp/ca.crt
```
**PC-1 (доверие CA + снятие конфликта с комплексом 01):**
```bash
cp /tmp/ca.crt /usr/local/share/ca-certificates/campus-ca.crt && update-ca-certificates
echo '10.20.10.10 web.campus.test' >> /etc/hosts
curl -I [https://web.campus.test](https://web.campus.test)
# В браузере импортировать /tmp/ca.crt -> «Центры сертификации» -> открыть [https://web.campus.test](https://web.campus.test)
# После сдачи комплекса 29 убрать строку (чтобы комплекс 01 снова шёл через EDGE-1):
# sed -i '/10.20.10.10 web.campus.test/d' /etc/hosts
```

---

## Комплекс 30. Ansible: fail2ban для SSH:2222 на SRV-1 (SRV-2)
*(Использует единый `/etc/ansible/hosts` из комплекса 07.)*
```bash
# [SRV-2]
ansible srv-1 -m ping

cat << 'EOF' > /etc/ansible/deploy_fail2ban.yml
---
- name: Deploy and configure fail2ban for SSH on SRV-1
  hosts: srv-1
  become: true
  tasks:
    - name: Install fail2ban
      ansible.builtin.apt:
        name: fail2ban
        state: present
        update_cache: true

    - name: Configure jail.local (Debian 13 systemd + nftables)
      ansible.builtin.copy:
        dest: /etc/fail2ban/jail.local
        mode: '0644'
        content: |
          [sshd]
          enabled = true
          port = 2222
          filter = sshd
          backend = systemd
          banaction = nftables-multiport
          maxretry = 3
          bantime = 60

    - name: Enable and restart fail2ban
      ansible.builtin.service:
        name: fail2ban
        state: restarted
        enabled: true
EOF

ansible-playbook --syntax-check /etc/ansible/deploy_fail2ban.yml
ansible-playbook /etc/ansible/deploy_fail2ban.yml
ansible srv-1 -a 'fail2ban-client status sshd'
```
**Проверка бана:** 3 неверных пароля с PC-1 (`ssh -p 2222 netuser@10.20.10.10`), затем на SRV-1 сразу выполнить `fail2ban-client status sshd`.
