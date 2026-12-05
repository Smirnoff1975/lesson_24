# lesson_24
ДЗ. Пользователи и группы. Авторизация и аутентификация

# Домашнее задание
PAM

# Исполнитель
Павел Смирнов

# Цель
Цель:
научиться создавать пользователей и добавлять им ограничения;

Описание/Пошаговая инструкция выполнения домашнего задания:
🎯 Что нужно сделать?

Ограничить доступ к системе для всех пользователей, кроме группы администраторов, в выходные дни (суббота и воскресенье), за исключением праздничных дней.

# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, ВМ - Ubuntu 22.04, хост Windows-10


# Протокол выполнения
Запустим нашу ВМ на основе vagrantfile приложенного к этому уроку - vagrant up.
Ограничение доступа в праздничные дни обычных пользователей выполним через PAM, а именно будем использовать модуль pam_exec.so для файла настройки /etc/pam.d/sshd, типа auth. Этот модуль будет запускать скрип проверки, который создадим чуть ниже.
Подключаемся и создаем тестовых пользователей otus и otusadm, устанавливаем пароли. Создаем группу admin (вдруг ее нет) и делаем ее членами otusadm и root, vagrant чтоб не потерять управление. Проверяем, что пользователи успешно заходят по ssh.
```
vagrant@pam:~$ sudo -i
root@pam:~# sudo useradd otusadm && sudo useradd otus
root@pam:~# echo "otus:Otus2022!" | sudo chpasswd && echo "otusadm:Otus2022!" | sudo chpasswd
root@pam:~# groupadd -f admin
root@pam:~# usermod otusadm -a -G admin && usermod root -a -G admin && usermod vagrant -a -G admin
root@pam:~# cat /etc/group|grep admin
admin:x:118:otusadm,root,vagrant
```
<img width="660" height="628" alt="image" src="https://github.com/user-attachments/assets/c9b38269-69fb-497d-b5f1-9899b2393aab" />

Теперь создаем наш скрипт проверки /usr/local/bin/login.sh, даем ему всем права на исполнение.

<img width="663" height="624" alt="image" src="https://github.com/user-attachments/assets/de1a6649-c286-4898-a5be-ce30c9cb1f53" />

```
root@pam:~# nano /usr/local/bin/login.sh
root@pam:~# cat /usr/local/bin/login.sh
#!/bin/bash
#Первое условие: если день недели суббота или воскресенье
if [ $(date +%a) = "Sat" ] || [ $(date +%a) = "Sun" ]; then
 #Второе условие: входит ли пользователь в группу admin
 if getent group admin | grep -qw "$PAM_USER"; then
        #Если пользователь входит в группу admin, то он может подключиться
        exit 0
      else
        #Иначе ошибка (не сможет подключиться)
        exit 1
    fi
  #Если день не выходной, то подключиться может любой пользователь
  else
    exit 0
fi
root@pam:~#chmod +x /usr/local/bin/login.sh
```


Посмотрим /etc/pam.d/sshd, убрав комментарии. Добавляем в самое начало строку auth requisite pam_exec.so debug /usr/local/bin/login.sh
Модуль pam_exec.so вызывает скрипт /usr/local/bin/login.sh, который проверяет сокращенное название дня недели на выходной и наличие пользователя в группе admin.

<img width="666" height="630" alt="image" src="https://github.com/user-attachments/assets/c8cd92b0-97f0-4138-8370-89d58a0e6f81" />

```
root@pam:~#cat /etc/pam.d/sshd|grep -v \#

@include common-auth

account    required     pam_nologin.so


@include common-account

session [success=ok ignore=ignore module_unknown=ignore default=bad]        pam_selinux.so close

session    required     pam_loginuid.so

session    optional     pam_keyinit.so force revoke

@include common-session

session    optional     pam_motd.so  motd=/run/motd.dynamic
session    optional     pam_motd.so noupdate


session    required     pam_limits.so

session    required     pam_env.so user_readenv=1 envfile=/etc/default/locale

session [success=ok ignore=ignore module_unknown=ignore default=bad]        pam_selinux.so open

@include common-password
root@pam:~#nano /etc/pam.d/sshd
```
<img width="662" height="627" alt="image" src="https://github.com/user-attachments/assets/c77433a3-886c-401a-b2bd-ae66254f47d2" />


Для проверки изменим дату на субботу, но сначала выключим синхронизацию времени по ntp.

```
root@pam:~# timedatectl status
               Local time: Fri 2026-12-03 21:33:49 UTC
           Universal time: Fri 2026-12-03 21:33:49 UTC
                 RTC time: Fri 2026-12-03 21:26:32
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
root@pam:~#timedatectl set-ntp false
root@pam:~#date -s "20261205 21:34:30"
Sat Dec  5 21:34:30 UTC 2026
root@pam:~#timedatectl set-ntp yes
root@pam:~#date

```
<img width="666" height="490" alt="image" src="https://github.com/user-attachments/assets/e2c76f15-3c19-4dd2-9804-aaf29739463f" />


В субботу член группы admin заходит в систему по ssh, а обычный пользователь получает отказ.
Возвращаем актуальное время.

<img width="1144" height="735" alt="image" src="https://github.com/user-attachments/assets/7c19caf3-cf27-47b5-ae1e-d4505c942ed2" />

<img width="995" height="683" alt="image" src="https://github.com/user-attachments/assets/7a819934-915d-4923-a250-9e3343585b05" />



