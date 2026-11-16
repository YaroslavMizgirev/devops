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
adduser newuser
```
```bash
usermod -aG sudo newuser
```
```bash
mkdir -p /home/newuser/.ssh
```
```bash
vi /home/newuser/.ssh/authorized_keys
```
```bash
chmod 700 /home/newuser/.ssh
```
```bash
chmod 600 /home/newuser/.ssh/authorized_keys
```
```bash
chown -R newuser:newuser /home/newuser/.ssh
```

## SSH Port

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

## UFW

```bash
apt update
```
```bash
apt install ufw
```
```bash
#ufw default deny incoming
#ufw default allow outgoing
ufw allow 2222/tcp
```
```bash
ufw enable
```
```bash
ufw status verbose
```

## FILE2BAN

```bash
apt update
```
```bash
apt install fail2ban
```
```bash
vi /etc/fail2ban/jail.local
```

```ini
[sshd]
enabled = true
port = 2587
# Если ваша система использует systemd для управления логами (по умолчанию в новых версиях Ubuntu),
# может потребоваться следующая строка, чтобы указать Fail2ban читать журнал systemd, а не файл
backend = systemd
```

```bash
systemctl restart fail2ban
```
```bash
fail2ban-client status sshd
```
