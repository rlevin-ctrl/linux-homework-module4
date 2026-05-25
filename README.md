# Linux Homework 4 — Робота з пакетами, сервісами та логами  

---

## Завдання 1. Робота з пакетним менеджером APT

### Команди

Оновлення списку пакетів:

```bash
sudo apt update
```

Встановлення утиліти tree:

```bash
sudo apt install tree -y
```

Перевірка версії tree:

```bash
tree --version
```

Видалення tree:

```bash
sudo apt remove tree -y
```
<img width="804" height="483" alt="Screenshot 2026-05-25 214011" src="https://github.com/user-attachments/assets/2eab050c-0e91-46a0-9353-377ef1eafc18" />
<img width="816" height="531" alt="Screenshot 2026-05-25 214033" src="https://github.com/user-attachments/assets/b3bf9b8e-f58a-48b7-b8e4-d7a2c5b17aa9" />

<img width="805" height="482" alt="Screenshot 2026-05-25 214445" src="https://github.com/user-attachments/assets/86e542de-f9ef-4204-97bb-4f0103cc6331" />
<img width="809" height="531" alt="Screenshot 2026-05-25 214504" src="https://github.com/user-attachments/assets/74d9224f-e57e-4de0-a8e9-8f1180947abe" />

<img width="802" height="88" alt="Screenshot 2026-05-25 214541" src="https://github.com/user-attachments/assets/15686bde-acd1-4337-84f8-899810dd4bb9" />
<img width="804" height="273" alt="Screenshot 2026-05-25 214638" src="https://github.com/user-attachments/assets/0900508b-37c3-4d58-95a8-4c744cd8d9fc" />

---

## Завдання 2. Робота з сервісами

### Команди

Зупинка cron:

```bash
sudo systemctl stop cron
```

Перевірка ssh:

```bash
systemctl status ssh
```

Перевірка cron:

```bash
systemctl status cron
```
<img width="803" height="464" alt="Screenshot 2026-05-25 214938" src="https://github.com/user-attachments/assets/2bd0250b-652c-4da6-83fb-da87cba16c17" />

<img width="802" height="397" alt="Screenshot 2026-05-25 215336" src="https://github.com/user-attachments/assets/eb8b4445-07df-4c0a-96bf-247dbe742a7c" />

<img width="803" height="154" alt="Screenshot 2026-05-25 215552" src="https://github.com/user-attachments/assets/58d53fb4-d521-4b92-b3c3-e9f238b64e64" />

---

## Завдання 3. Робота з логами

### Команди

Перехід у каталог логів:

```bash
cd /var/log
```

Останні 10 рядків syslog:

```bash
sudo tail -n 10 syslog
```
<img width="808" height="440" alt="Screenshot 2026-05-25 215714" src="https://github.com/user-attachments/assets/d2f4e2e0-99c7-4d55-bbce-1d021efe3f46" />


---

## Завдання 4. Створення власного сервісу

### Bash-скрипт `/home/robert/myscript.sh`

```bash
#!/bin/bash
while true
do
    date >> /home/robert/myscript.log
    sleep 1
done
```

### Файл сервісу `/etc/systemd/system/myscript.service`

```ini
[Unit]
Description=My simple date logged script
After=network.target

[Service]
ExecStart=/home/robert/myscript.sh
Restart=always
User=robert

[Install]
WantedBy=multi-user.target
```

### Команди

Перечитати юніти:

```bash
sudo systemctl daemon-reload
```

Запустити сервіс:

```bash
sudo systemctl start myscript.service
```

Перевірити статус:

```bash
sudo systemctl status myscript.service
```

Увімкнути автозапуск:

```bash
sudo systemctl enable myscript.service
sudo systemctl is-enabled myscript.service
```

Перевірити лог:

```bash
tail -n 10 /home/robert/myscript.log
```

<img width="810" height="511" alt="Screenshot 2026-05-25 215745" src="https://github.com/user-attachments/assets/0ca4ba85-c9c0-4176-91db-6035cd2d2220" />

<img width="807" height="441" alt="Screenshot 2026-05-25 215924" src="https://github.com/user-attachments/assets/f63768c7-cdb3-4743-b1de-23fb33988f48" />

<img width="803" height="124" alt="Screenshot 2026-05-25 215958" src="https://github.com/user-attachments/assets/f21d6084-4916-442e-9c43-2507ed827533" />

<img width="808" height="315" alt="Screenshot 2026-05-25 220231" src="https://github.com/user-attachments/assets/65df8535-cdf8-4989-9377-5d4df0336922" /><img width="808" height="370" alt="Screenshot 2026-05-25 222719" src="https://github.com/user-attachments/assets/b6ad00ee-78a8-4eee-97d0-def48f2cc8cc" />
<img width="801" height="533" alt="Screenshot 2026-05-25 222515" src="https://github.com/user-attachments/assets/3364b1ba-91a9-4cb6-b2fb-517c248edeec" />

<img width="830" height="448" alt="Screenshot 2026-05-25 224034" src="https://github.com/user-attachments/assets/b238a0a9-193a-4251-8da4-4cdceb055eb4" />

<img width="807" height="332" alt="Screenshot 2026-05-25 224600" src="https://github.com/user-attachments/assets/a07d1f09-d891-44da-bd1a-1be80ec671d4" />

<img width="804" height="395" alt="Screenshot 2026-05-25 224802" src="https://github.com/user-attachments/assets/cda8c34a-70b8-401b-9bbd-843b1c247df9" />

<img width="812" height="536" alt="Screenshot 2026-05-25 224843" src="https://github.com/user-attachments/assets/6336df7c-2a5b-4aaf-8637-aba92d12fffd" />
