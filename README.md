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
```
Соберем стенд в виде ВМ Ubuntu 22.04 и четырех контейнеров docker: prometheus, node-exporter, grafana и alertmanager.
Ubuntu hostname - srv, ip-192.168.0.114, user - vagrant/vagrant.
Все файлы первичной настройки контейнеров и систем разместим рядом с vargantfile, при запуске машины они будут синхронизированы в /home/vagrant/docker.
Для взаимодействия с контейнерами организуем проброс следующих портов на localhost ВМ
prometheus - порт 9090
node-exporter - порт 9100
grafana - порт 3000
alertmanager - порт 9093
В секции provision включается ssh аутентификация по паролю и происходит установка docker.

За основу настроек контейнеров возьмем пример monitoring.zip приложенный к уроку и слегка доработаем конфигурационные файлы.
Выделим для контейнеров сеть 172.20.0.0/16, шлюз 172.20.0.1 и распределим адреса
prometheus - 172.20.0.10
node-exporter - 172.20.0.11
grafana - 172.20.0.12
alertmanager - 172.20.0.13

Итак, запустим ВМ через vagrant up и подключимся к машине по ssh - vagrant ssh. 
sudo -i
cd /home/vagrant/docker
и запустим группу контейнеров
docker compose up -d
Системы запущены, запустим браузер и подключимся к grafanf через http://192.168.0.114:3000/
При первом входе меняем пароль пользователя admin.
Далее добавляем источник, переходим Connections - Data sources - New - Prometheus (строка подключения http://172.20.0.10:9090)
```
<img width="1393" height="970" alt="image" src="https://github.com/user-attachments/assets/0d1944d8-067d-4188-972d-cebdf7bc578e" />

```
Теперь добавим дашборд и первый график Dashboards - New - New dashboard - Add visualizations, аналогично добавляются еще три графика (панели), а при сохранении дашборда даем ему имя "Pavel Smirnov" согласно требования ДЗ.

Панель 1: CPU usage (загрузка процессора)
Тип: график, временной ряд
Метрика, в %: 100-(avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) )*100

Панель 2: Disk usage (% занятого места на файловых системах)
Тип: bar диаграмма, для FS за исключением tmpfs и ramfs
Метрика, в %: (1 - node_filesystem_avail_bytes{fstype!="tmpfs", fstype!="ramfs"} / node_filesystem_size_bytes{fstype!="tmpfs", fstype!="ramfs"}) * 100
Отсечка критического значения 60% (для примера)

Панель 3: RAM usage (% занятой оперативной памяти)
Тип: график, временной ряд
Метрика, в %: (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100)

Панель 4: Network (скорость вх/исх)
Тип: график, временной ряд
Метрика 1, в бит/сек: avg by (instance) (rate(node_network_receive_bytes_total{device!="lo"}[5m]))*8
Метрика 2, в бит/сек: avg by (instance) (rate(node_network_transmit_bytes_total{device!="lo"}[5m]))*8
```
<img width="1400" height="1050" alt="image" src="https://github.com/user-attachments/assets/0a6dc23b-aea1-453e-a31f-7b26ec24ce2e" />

```
Дашборд выгружен в "2Pavel Smirnov-1795979554964.json" и приложен к остальным файлам.
```



