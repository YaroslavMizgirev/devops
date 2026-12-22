# Install additional utility

## AFTER .BASHRC

### Git

Если после запуска у вас `__git_ps1: command not found`:

```bash
apt update
```
```bash
apt install git
```
```bash
source ~/.bashrc
```

### Time

Если после запуска время неправильное: 

```bash
apt update
```
```bash
apt install chrony
```
```bash
systemctl enable --now chrony
```
```bash
chronyc tracking
```
Информационно: В утилите chrony (как и в любом другом NTP-клиенте или сервере) нет понятия часового пояса.

### Timezone

Если после запуска неправильный часовой пояс: 

```bash
timedatectl set-timezone Africa/Nairobi
```

## New user

```bash
apt install sudo
```
```bash
adduser mym
```
```bash
usermod -aG sudo mym
```
```bash
install -d -m 700 -o mym -g "$(id -gn mym)" /home/mym/.ssh
```
```bash
nano /home/mym/.ssh/authorized_keys
```
```bash
chown mym:"$(id -gn mym)" /home/mym/.ssh/authorized_keys
```
```bash
chmod 600 /home/mym/.ssh/authorized_keys
```

## SSH

### UBUNTU

```bash
systemctl edit ssh.socket
```
```ini
[Socket]
ListenStream=
ListenStream=0.0.0.0:2222
ListenStream=[::]:2222
```
```bash
systemctl daemon-reload
```
```bash
systemctl restart ssh.socket
```
```bash
systemctl status ssh.socket
```
```bash
sudo ss -tlnp | grep :2222
```

### DEBIAN
```bash
nano /etc/ssh/sshd_config.d/00-norah-hardening.conf
```
```ini
PubkeyAuthentication yes
AuthenticationMethods publickey
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```
```bash
/usr/sbin/sshd -t
/usr/sbin/sshd -T -C user=mym,addr=XX.XX.XX.XX,laddr=192.168.0.3,lport=22 | grep -E '^(pubkeyauthentication|authenticationmethods|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```
> где `XX.XX.XX.XX` - IP твоего сервера
```bash
systemctl daemon-reload
```
```bash
systemctl reload ssh
```

## UFW

```bash
printf '%s\n' "$SSH_CONNECTION"
```
```bash
sudo ss -lntup
```
```bash
systemctl is-active nftables firewalld ufw
```
```bash
apt update
```
```bash
sudo apt install ufw
```
```bash
sudo ufw status verbose
```
```bash
sudo ufw show added
```

```bash
sudo ufw default deny incoming
```
```bash
sudo ufw default allow outgoing
```
```bash
sudo ufw allow from <ipv4>/32 to any port 22 proto tcp
```
```bash
sudo ufw enable
```
```bash
sudo ufw status verbose
```

### UFW in resque mode

```bash
mkdir -p /mnt/sysroot
```
```bash
mount -o ro /dev/sda1 /mnt/sysroot
```
```bash
cat /mnt/sysroot/etc/hostname
```
```bash
cat /mnt/sysroot/etc/ufw/user.rules
```
1. Разреши запись в подключённый раздел:
```bash
mount -o remount,rw /mnt/sysroot
```
2. Сохрани резервную копию:
```bash
cp -p /mnt/sysroot/etc/ufw/user.rules /mnt/sysroot/etc/ufw/user.rules.bak
```
3. Резервная копия у нас уже есть. Проверим:
```bash
ls -l /mnt/sysroot/etc/ufw/user.rules.bak
```
4. Теперь присвой свой новый IP переменной (замени пример своим адресом):
```bash
IP=203.0.113.10
```
```bash
echo "$IP"
```
```bash
sed -e "s|^### tuple ### allow tcp 22 0\.0\.0\.0/0 any [^ ]* in$|### tuple ### allow tcp 22 0.0.0.0/0 any $IP/32 in|" -e "s|^-A ufw-user-input -p tcp --dport 22 -s [^ ]* -j ACCEPT$|-A ufw-user-input -p tcp --dport 22 -s $IP/32 -j ACCEPT|" /mnt/sysroot/etc/ufw/user.rules.bak > /tmp/ufw-new.rules
```
Проверь:
```bash
diff -u /mnt/sysroot/etc/ufw/user.rules.bak /tmp/ufw-new.rules
```
Если diff недоступен:
```bash
grep 'tcp 22\|dport 22' /tmp/ufw-new.rules
```
Убедись, что в обеих строках указан новый IP и больше ничего не изменено. Только после этого записывай:
```bash
cat /tmp/ufw-new.rules > /mnt/sysroot/etc/ufw/user.rules
```
```bash
sync
```
```bash
umount /mnt/sysroot
```

## FILE2BAN

```bash
apt update
```
```bash
sudo apt install fail2ban python3-systemd
```
```bash
sudo nano /etc/fail2ban/jail.d/99-local-sshd.local
```
Содержимое файла:
```text
[sshd]
enabled = true
port = 22
backend = systemd
findtime = 600
maxretry = 5
bantime = 1800
```
Числа времени здесь в секундах. backend = systemd читает системный журнал, поэтому logpath не добавляй.

```bash
sudo fail2ban-client -t
```
```bash
sudo systemctl restart fail2ban
```
```bash
sudo systemctl enable fail2ban
```
```bash
sudo fail2ban-client status sshd
```
```bash
sudo fail2ban-client get sshd bantime
```

Если забанишь себя, зайди в веб-консоль хостинга. Посмотри адрес в `sudo fail2ban-client status sshd`, затем подставь его сюда:
```bash
sudo fail2ban-client set sshd unbanip ТВОЙ_ВНЕШНИЙ_IP
```
