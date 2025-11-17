## Task_1
`1.1`    
`1)` Введём команду ipcalc 192.167.38.54/13 для вывода адреса сети   
![screen_terminal_2](screen/image1-1.png)    
`2.1)`  
![screen_terminal_2](screen/image1-2.png)    
Префиксная запись /24. Двоичная запись - 11111111.11111111.11111111.00000000    
`2.2)`     
![screen_terminal_2](screen/image1-3.png)    
Обычная запись - 255.254.0.0. Двоичная запись - 11111111.11111110.00000000.00000000     
`2.3)`   
![screen_terminal_2](screen/image1-4.png)    
* Обычная запись - 255.255.255.240. Префиксная запись - /28.      

`3)`   
* Минимальный хост - 12.0.0.1. Максимальный хост - 12.255.255.254     
* Минимальный хост - 12.167.0.1. Максимальный хост - 12.167.255.254             
* Минимальный хост - 12.167.38.1. Максимальный хост - 12.167.39.254   
* Минимальный хост - 0.0.0.1. Максимальный хост - 15.255.255.254      
    ![screen_terminal](screen/image1-5.png)       


`1.2`   
 ![screen_terminal](screen/iamge1-6.png)    
 ![screen_terminal](screen/image1-7.png)    
* Из вывода, интерфейс loopback присутствует со следующими ip: 127.0.0.2, 127.1.0.1. Их можно использовать как localhost.

`1.3`  
`1)`    
![screen_terminal](screen/image1-8.png)     
* IP: 10.0.0.45, 192.168.4.2, 172.20.250.4, 172.16.255.255, 10.10.10.10 можно использовать только в качестве частных.
* IP: 134.43.0.2, 172.0.2.1, 192.172.0.1, 172.68.0.2, 192.169.168.1 можно использовать в качестве публичных.

`2)`    
![screen_terminal](screen/image1-9.png)   
* Возможны адреса 10.10.0.2, 10.10.10.10 и 10.10.1.255

## Task_2

ip a посмотреть существующие сетевые интерфейсы     
![screen_terminal](screen/2-1.png)   

На обеих машинах выполняем команду sudo nano /etc/netplan/00-installer-config.yaml и вносим изменения       
![screen_terminal](screen/2-2.png)   

Для перезапуска сервиса сети используем netplan apply   
![screen_terminal](screen/2-3.png)   

`2.1`   
Добавить статический маршрут от одной машины до другой и обратно при помощи команды вида ip r add. И успешно пингуем с одной машины на другую       
![screen_terminal](screen/2-4.png)   

`2.2`   
Добавить статический маршрут от одной машины до другой с помощью файла etc/netplan/00-installer-config.yaml     
![screen_terminal](screen/2-5.png)   

Успешно пингуем с одной машины на другую        
![screen_terminal](screen/2-6.png)   

## Task_3
### 3.1 Скорость соединения
* 8 Mbps == 1 MB/s    
* 100 MB/s == 800000 Kbps     
* 1 Gbps == 1000 Mbps     

### 3.2 Утилита iperf3  
WS1 - выступал в роли сервера   
![screen_terminal](screen/3-1.png)   
WS2 - client    
![screen_terminal](screen/3-2.png)   

## Task_4

### 4.1 Утилита iptables    
WS1     
![screen_terminal](screen/4-1.png)      
WS2     
![screen_terminal](screen/4-2.png)      

Запустить файлы на обеих машинах командами chmod +x /etc/firewall.sh и /etc/firewall.sh     
WS1     
![screen_terminal](screen/4-3.png)      
WS2     
![screen_terminal](screen/4-4.png) 

На ws1 
* Сначала запрещаем ping (DROP)
* Потом разрешаем (ACCEPT)
* В результате ping будет работать (последнее правило имеет приоритет)  

На ws2 
* Сначала разрешаем ping (ACCEPT)
* Потом запрещаем (DROP)
* В результате ping не будет работать (последнее правило имеет приоритет)   

### 4.2 Проверка с помощью nmap     
ping    
![screen_terminal](screen/4-5.png)  
![screen_terminal](screen/4-7.png)      

вывод nmap  
![screen_terminal](screen/4-6.png)      
## Task_5
### 5.1  Настройка адресов машин

r1: Вывод команды cat /etc/netplan/00-installer-config.yaml и ip -4 a      
![screen_terminal](screen/5-1.png)      

r2: Вывод команды cat /etc/netplan/00-installer-config.yaml и ip -4 a      
![screen_terminal](screen/5-2.png)      

Вывод команды ws11:     
* cat /etc/netplan/00-installer-config.yaml
* ip -4 a      
* ping -c 3 10.10.0.1   
![screen_terminal](screen/5-3.png)      

Вывод команды ws21:     
* cat /etc/netplan/00-installer-config.yaml
* ip -4 a      
* ping -c 3 10.20.0.20       
![screen_terminal](screen/5-4.png)      

Вывод команды ws22:     
* cat /etc/netplan/00-installer-config.yaml
* ip -4 a            
![screen_terminal](screen/5-5.png)      

### 5.2 Включение переадресации IP-адресов  

Вывод команды sysctl -w net.ipv4.ip_forward=1 для r1:       
![screen_terminal](screen/5-6.png)      

Вывод команды sysctl -w net.ipv4.ip_forward=1 для r2:       
![screen_terminal](screen/5-7.png)      

Файл /etc/sysctl.conf для r1:       
![screen_terminal](screen/5-8.png)      

Файл /etc/sysctl.conf для r2:       
![screen_terminal](screen/5-9.png)      

### 5.3 Установка маршрута по умолчанию     

Файлы etc/netplan/00-installer-config.yaml для машин ws11/ws21/ws22:     
![screen_terminal](screen/5-10.png)     

Вывод ip r для машин ws11/ws21/ws22:        
![screen_terminal](screen/5-11.png)     

Пропинговал с ws11 роутер r2:       
![screen_terminal](screen/5-13.png)      

Вывод tcpdump -tn -i eth0 для r2:       
![screen_terminal](screen/5-12.png)         

### 5.4 Добавление статических маршрутов    

Файл etc/netplan/00-installer-config.yaml для r1:            
![screen_terminal](screen/5-14.png)     

Файл etc/netplan/00-installer-config.yaml для r2:         
![screen_terminal](screen/5-15.png)     

ip r для r1/r2:     
![screen_terminal](screen/5-16.png)   

На ws11 ip r list 10.10.0.0/18 и ip r list 0.0.0.0/0:       
![screen_terminal](screen/5-17.png)     

ws11 находится внутри сети 10.10.0.0/18 и для связи с ней ws11 использует свой собвтенный ip. Для чтобы связаться с другими сетями, ws11 использует маршрут по умолчанию и отправляет данные на роутер, чтобы тот доставил их в нужную сеть.    

### 5.5 Построение списка маршрутизаторов       

Вывода команды traceroute на ws11:      
![screen_terminal](screen/5-20.png)     

На r1 выполнена команда дампа tcpdump -tnv -i enp0s9:     
![screen_terminal](screen/5-18.png)     
![screen_terminal](screen/5-19.png)     

Принцип работы построения пути при помощи traceroute основан на использовании поля TTL (Time To Live) в IP-пакетах. Traceroute отправляет к целевому узлу серию пакетов с постепенным увеличением значения TTL, начиная с 1. Каждый маршрутизатор, через который проходит пакет, уменьшает TTL на 1; когда TTL достигает нуля, маршрутизатор отбрасывает пакет и возвращает отправителю сообщение об ошибке ICMP «time exceeded». Это позволяет traceroute узнать адрес и время отклика каждого промежуточного маршрутизатора на пути к целевому хосту. Процесс продолжается с увеличением TTL, пока пакет не достигнет назначения, который ответит ICMP-сообщением о недостижимости порта (если используются UDP-пакеты) или ICMP Echo Reply (если используются ICMP-запросы), сигнализируя об окончании трассировки.

### 5.6 Использование протокола ICMP при маршрутизации      

Запустил на r1 перехват сетевого трафика, проходящего через enp0s9 с помощью команды tcpdump -n -i eth0 icmp:       
![screen_terminal](screen/5-21.png)   

Пропинговал с ws11 несуществующий IP с помощью команды ping -c 1 10.30.0.111:       
![screen_terminal](screen/5-22.png)   

## Task_6 
### Динамическая настройка IP с помощью DHCP

Для r2 настроил в файле /etc/dhcp/dhcpd.conf конфигурацию службы DHCP:      
Указал адрес маршрутизатора по умолчанию, DNS-сервер и адрес внутренней сети    
![screen_terminal](screen/6-1.png)      

В файле resolv.conf прописал nameserver 8.8.8.8            
![screen_terminal](screen/6-2.png)      

Перезагрузил службу DHCP командой systemctl restart isc-dhcp-server. Машину ws21 перезагрузил при помощи reboot и через ip a продемонстрировал, что она получила адрес. Также пропингувал ws22 с ws21.      
![screen_terminal](screen/6-3.png)      
![screen_terminal](screen/6-4.png)      

Указал MAC-адрес у ws11, для этого в etc/netplan/00-installer-config.yaml надо добавить строки: macaddress: 10:10:10:10:10:BA, dhcp4: true      
![screen_terminal](screen/6-5.png)      

Для r1 настроил аналогично r2, но сделал выдачу адресов с жесткой привязкой к MAC-адресу (ws11)     
![screen_terminal](screen/6-6.png)      
![screen_terminal](screen/6-7.png)     

Пропингуем ws11 с ws22 по ее димнамичному адрессу      
![screen_terminal](screen/6-8.png)      

Чтобы запросить обновление ip адреса на для ws21 сперва используем команду для удаления старого адреса:
sudo dhclient -r

![screen_terminal](screen/6-9.png)      

Теперь используем команду для назначения нового адреса:

sudo dhclient -v    
![screen_terminal](screen/6-12.png)     

## Task_7 NAT

В файле /etc/apache2/ports.conf на ws22 и r1 изменил строку Listen 80 на Listen 0.0.0.0:80, то есть сделай сервер Apache2 общедоступным.     
![screen_terminal](screen/7-1.png)      
![screen_terminal](screen/7-2.png)      

Запустил веб-сервер Apache командой service apache2 start на ws22 и r1.      
![screen_terminal](screen/7-3.png)    

Добавил в фаервол, созданный по аналогии с фаерволом из Части 4, на r2 следующие правила:

1) Удаление правил в таблице filter — iptables -F;

2) Удаление правил в таблице «NAT» — iptables -F -t nat;

3) Отбрасывать все маршрутизируемые пакеты — iptables --policy FORWARD DROP.

Запустил файл также, как в Части 4.     
![screen_terminal](screen/7-4.png)      

Проверил соединение между ws22 и r1 командой ping     
При запуске файла с этими правилами, ws22 не должна «пинговаться» с r1        
![screen_terminal](screen/7-5.png)      

Добавил в файл ещё одно правило:

4) Разрешить маршрутизацию всех пакетов протокола ICMP.

Запустил файл также, как в Части 4.     
![screen_terminal](screen/7-6.png)      

Проверил соединение между ws22 и r1 командой ping.      
При запуске файла с этими правилами, ws22 должна «пинговаться» с r1.    
![screen_terminal](screen/7-7.png)      

Добавил в файл ещё два правила:

5) Включил SNAT, а именно маскирование всех локальных IPиз локальной сети, находящейся за r2 (по обозначениям из Части 5 — сеть 10.20.0.0).

6) Включил DNAT на 8080 порт машины r2 и добавить к веб-серверу Apache, запущенному на ws22, доступ извне сети.

SNAT (Source Network Address Translation) и DNAT (Destination Network Address Translation) - это два типа трансляции IP-адресов, используемых для изменения адресов источника и назначения в IP-пакетах при прохождении через маршрутизатор.

SNAT используется для изменения IP-адреса источника, когда пакет покидает локальную сеть и направляется во внешнюю сеть. Это позволяет скрыть реальный IP-адрес отправителя и использовать общедоступный IP-адрес маршрутизатора в качестве источника пакета.

DNAT используется для изменения IP-адреса назначения, когда пакет приходит во входящий интерфейс маршрутизатора. Это позволяет перенаправить трафик на другой IP-адрес в локальной сети, скрыть реальный IP-адрес получателя или разрешить доступ к локальным ресурсам из внешней сети.     
![screen_terminal](screen/7-8.png)      
Запусти файл также, как в Части 4       
### sudo chmid +x /etc/firewall.sh      

### sudo bash /etc/firewall.sh      

Проверил соединение по TCP для SNAT: для этого с ws22 подключиться к серверу Apache на r1 командой: telnet     
![screen_terminal](screen/7-9.png)     

Проверил соединение по TCP для DNAT: для этого с r1 подключиться к серверу Apache на ws22 командой telnet        
![screen_terminal](screen/7-10.png)     


## Task_8 Знакомство с SSH Tunnels

Запустил на r2 фаервол с правилами из Части 7.      

Запустил веб-сервер Apache на ws22 только на localhost   
![screen_terminal](screen/8-1.png)     

Воспользовался Local TCP forwarding с ws21 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws21. Команда sudo ssh -L 8080:ws22:80 ws22@10.20.0.20    
![screen_terminal](screen/8-2.png)   

Воспользовался Remote TCP forwarding c ws11 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws11. Команда sudo ssh -R 8080:ws22:80 ws22@10.20.0.20   
![screen_terminal](screen/8-3.png)   

Для проверки, сработало ли подключение выполнил команду: telnet 127.0.0.1 80    
![screen_terminal](screen/8-4.png)      
