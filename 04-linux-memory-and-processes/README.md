# Домашнее задание 4. Linux. Работа с памятью и процессами

## Подготовка окружения

Проверяем версию ОС, ядра, systemd, используемую иерархию cgroups и доступную память

```bash
yuri@ubuntu-hp:~$ cat /etc/os-release | grep '^PRETTY_NAME='
PRETTY_NAME="Ubuntu 22.04.4 LTS"

yuri@ubuntu-hp:~$ uname -r
6.8.0-138-generic

yuri@ubuntu-hp:~$ ps -p 1 -o comm=
systemd

yuri@ubuntu-hp:~$ systemctl --version | head -n 1
systemd 249 (249.11-0ubuntu3.23)

yuri@ubuntu-hp:~$ stat -fc %T /sys/fs/cgroup
cgroup2fs

yuri@ubuntu-hp:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:            15Gi       2,1Gi       7,2Gi       473Mi       6,1Gi        12Gi
Swap:          2,0Gi          0B       2,0Gi
```

Устанавливаем пакеты

```bash
yuri@ubuntu-hp:~$ sudo apt update
yuri@ubuntu-hp:~$ sudo apt install -y build-essential python3 stress htop numactl
```

## Задание 1. Systemd

### Шаг 1.1. Скрипт для фонового сервиса

Создаем скрипт `/usr/local/bin/homework_service.sh`

```bash
yuri@ubuntu-hp:~$ sudo tee /usr/local/bin/homework_service.sh > /dev/null << 'EOF'
#!/bin/bash
echo "My custom service has started."
while true; do
  echo "Service heartbeat: $(date)" >> /tmp/homework_service.log
  sleep 15
done
EOF
```

Устанавливаем разрешение на исполнение и проверяем
```bash
yuri@ubuntu-hp:~$ sudo chmod 755 /usr/local/bin/homework_service.sh

yuri@ubuntu-hp:~$ ls -l /usr/local/bin/homework_service.sh
-rwxr-xr-x 1 root root 146 ноя 15 10:56 /usr/local/bin/homework_service.sh
```

При запуске скрипт печатает сообщение о старте, затем каждые 15 секунд дописывает в `/tmp/homework_service.log` строку со временем (`heartbeat`).

### Шаг 1.2. Создание и включение systemd-сервиса

Создаем файл `/etc/systemd/system/homework.service`:

```bash
yuri@ubuntu-hp:~$ sudo tee /etc/systemd/system/homework.service > /dev/null << 'EOF'
[Unit]
Description=Homework service: heartbeat every 15 seconds

[Service]
Type=simple
ExecStart=/usr/local/bin/homework_service.sh
Restart=on-failure
RestartSec=15s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF
```

```bash
yuri@ubuntu-hp:~$ sudo systemd-analyze verify /etc/systemd/system/homework.service
/lib/systemd/system/snapd.service:23: Unknown key name 'RestartMode' in section 'Service', ignoring.

yuri@ubuntu-hp:~$ sudo systemctl daemon-reload

yuri@ubuntu-hp:~$ sudo systemctl enable --now homework.service
Created symlink /etc/systemd/system/multi-user.target.wants/homework.service → /etc/systemd/system/homework.service.

yuri@ubuntu-hp:~$ sudo systemctl is-enabled homework.service
enabled

yuri@ubuntu-hp:~$ sudo systemctl status homework.service --no-pager -l
● homework.service - Homework service: heartbeat every 15 seconds
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2026-11-15 11:03:54 MSK; 3min 51s ago
   Main PID: 6010 (homework_servic)
      Tasks: 2 (limit: 18719)
     Memory: 588.0K
        CPU: 27ms
     CGroup: /system.slice/homework.service
             ├─6010 /bin/bash /usr/local/bin/homework_service.sh
             └─6063 sleep 15

ноя 15 11:03:54 ubuntu-hp systemd[1]: Started Homework service: heartbeat every 15 seconds.
ноя 15 11:03:54 ubuntu-hp homework_service.sh[6010]: My custom service has started.


yuri@ubuntu-hp:~$ sudo systemctl cat homework.service
# /etc/systemd/system/homework.service
[Unit]
Description=Homework service: heartbeat every 15 seconds

[Service]
Type=simple
ExecStart=/usr/local/bin/homework_service.sh
Restart=on-failure
RestartSec=15s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

 Unit хранится в `/etc/systemd/system`, поэтому обычные обновления системных пакетов не должны перезаписать локальную конфигурацию администратора. `enable` добавляет автозапуск при загрузке, `Restart=on-failure` задаёт перезапуск после непользовательской остановки, `RestartSec=15s` — задержку перед повторным запуском. `Type=simple` подходит для неотделяющегося от терминала bash-процесса.

### Шаг 1.3. Проверка heartbeat

```bash
yuri@ubuntu-hp:~$ sudo tail -n 5 /tmp/homework_service.log
Service heartbeat: Вс 15 ноя 2026 11:09:24 MSK
Service heartbeat: Вс 15 ноя 2026 11:09:39 MSK
Service heartbeat: Вс 15 ноя 2026 11:09:54 MSK
Service heartbeat: Вс 15 ноя 2026 11:10:09 MSK
Service heartbeat: Вс 15 ноя 2026 11:10:24 MSK

yuri@ubuntu-hp:~$ sudo systemctl show homework.service -p Restart -p RestartUSec -p MainPID -p NRestarts
Restart=on-failure
RestartUSec=15s
MainPID=6010
NRestarts=0
```

При корректной работе сервис находится в состоянии `active (running)`, временные метки соседних строк heartbeat разделены примерно 15 секундами.

### Шаг 1.4. Имитация падения и автоматическое восстановление

В отличие от штатной остановки `systemctl stop`, отправка `SIGKILL` главному процессу имитирует внезапную аварию

```bash
yuri@ubuntu-hp:~$ OLD_PID=$(systemctl show homework.service -p MainPID --value)
yuri@ubuntu-hp:~$ echo "Old PID: $OLD_PID"
Old PID: 6010

yuri@ubuntu-hp:~$ sudo kill -KILL "$OLD_PID"

yuri@ubuntu-hp:~$ sudo systemctl status homework.service --no-pager -l
● homework.service - Homework service: heartbeat every 15 seconds
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; vendor preset: enabled)
     Active: activating (auto-restart) (Result: signal) since Sun 2026-11-15 15:40:34 MSK; 11s ago
    Process: 6010 ExecStart=/usr/local/bin/homework_service.sh (code=killed, signal=KILL)
   Main PID: 6010 (code=killed, signal=KILL)
        CPU: 1.954s

ноя 15 15:40:34 ubuntu-hp systemd[1]: homework.service: Failed with result 'signal'.
ноя 15 15:40:34 ubuntu-hp systemd[1]: homework.service: Consumed 1.954s CPU time.


yuri@ubuntu-hp:~$ NEW_PID=$(systemctl show homework.service -p MainPID --value)
yuri@ubuntu-hp:~$ echo "Old PID: $OLD_PID | New PID: $NEW_PID"
Old PID: 6010 | New PID: 10358

yuri@ubuntu-hp:~$ sudo systemctl status homework.service --no-pager -l
● homework.service - Homework service: heartbeat every 15 seconds
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2026-11-15 15:40:49 MSK; 48s ago
   Main PID: 10358 (homework_servic)
      Tasks: 2 (limit: 18719)
     Memory: 576.0K
        CPU: 7ms
     CGroup: /system.slice/homework.service
             ├─10358 /bin/bash /usr/local/bin/homework_service.sh
             └─10386 sleep 15

ноя 15 15:40:49 ubuntu-hp systemd[1]: Started Homework service: heartbeat every 15 seconds.
ноя 15 15:40:49 ubuntu-hp homework_service.sh[10358]: My custom service has started.

yuri@ubuntu-hp:~$ sudo systemctl status homework.service --no-pager -l
● homework.service - Homework service: heartbeat every 15 seconds
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2026-11-15 15:40:49 MSK; 48s ago
   Main PID: 10358 (homework_servic)
      Tasks: 2 (limit: 18719)
     Memory: 576.0K
        CPU: 7ms
     CGroup: /system.slice/homework.service
             ├─10358 /bin/bash /usr/local/bin/homework_service.sh
             └─10386 sleep 15

ноя 15 15:40:49 ubuntu-hp systemd[1]: Started Homework service: heartbeat every 15 seconds.
ноя 15 15:40:49 ubuntu-hp homework_service.sh[10358]: My custom service has started.
yuri@ubuntu-hp:~$ sudo journalctl -u homework.service -n 25 --no-pager
ноя 15 11:03:54 ubuntu-hp systemd[1]: Started Homework service: heartbeat every 15 seconds.
ноя 15 11:03:54 ubuntu-hp homework_service.sh[6010]: My custom service has started.
ноя 15 15:40:34 ubuntu-hp systemd[1]: homework.service: Main process exited, code=killed, status=9/KILL
ноя 15 15:40:34 ubuntu-hp systemd[1]: homework.service: Failed with result 'signal'.
ноя 15 15:40:34 ubuntu-hp systemd[1]: homework.service: Consumed 1.954s CPU time.
ноя 15 15:40:49 ubuntu-hp systemd[1]: homework.service: Scheduled restart job, restart counter is at 1.
ноя 15 15:40:49 ubuntu-hp systemd[1]: Stopped Homework service: heartbeat every 15 seconds.
ноя 15 15:40:49 ubuntu-hp systemd[1]: homework.service: Consumed 1.954s CPU time.
ноя 15 15:40:49 ubuntu-hp systemd[1]: Started Homework service: heartbeat every 15 seconds.
ноя 15 15:40:49 ubuntu-hp homework_service.sh[10358]: My custom service has started.
```

По журналу и изменению PID можно проверить, что systemd заметил аварийное завершение и автоматически запустил сервис заново примерно через 15 секунд. 

### Шаг 1.5. Топ-5 самых долгих unit-ов

```bash
yuri@ubuntu-hp:~$ systemd-analyze time
Startup finished in 3.213s (kernel) + 34.842s (userspace) = 38.056s 
graphical.target reached after 34.825s in userspace


yuri@ubuntu-hp:~$ systemd-analyze blame | head -n 5
2min 12.780s apt-daily.service
     21.344s plymouth-quit-wait.service
      7.965s snapd.apparmor.service
      5.170s apt-daily-upgrade.service
      4.870s NetworkManager-wait-online.service
```

`systemd-analyze blame` сортирует unit'ы по времени инициализации. Сервисы `Type=simple` могут быть не видны в этой статистике из-за почти мгновенного перехода в состояние запущенного сервиса.

## Задание 2. Межпроцессное взаимодействие (IPC) с разделяемой памятью

### Шаг 2.1. Исходный код программ

Для демонстрации используем разделяемую память System V. В отличие от минимального примера, оба процесса подключают сегмент через `shmat()`, читатель дополнительно получает строку, записанную создателем.

`shm_creator.c`
```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <unistd.h>

#define SHM_SIZE 1024

int main(int argc, char *argv[]) {
    int seconds = (argc > 1) ? atoi(argv[1]) : 120;
    if (seconds <= 0) {
        fprintf(stderr, "Duration must be a positive number of seconds\n");
        return EXIT_FAILURE;
    }

    key_t key = ftok("homework_key", 65);
    if (key == (key_t)-1) {
        perror("ftok");
        return EXIT_FAILURE;
    }

    int shmid = shmget(key, SHM_SIZE, IPC_CREAT | IPC_EXCL | 0666);
    if (shmid == -1) {
        perror("shmget (remove an old *own* segment if it exists)");
        return EXIT_FAILURE;
    }

    char *data = shmat(shmid, NULL, 0);
    if (data == (void *)-1) {
        perror("shmat");
        shmctl(shmid, IPC_RMID, NULL);
        return EXIT_FAILURE;
    }

    snprintf(data, SHM_SIZE, "Hello from shared memory! Creator PID: %ld", (long)getpid());
    printf("Creator PID: %ld\nShared segment ID: %d\nKey: 0x%x\nData: %s\n"
           "Holding the segment for %d seconds...\n",
           (long)getpid(), shmid, (unsigned int)key, data, seconds);
    fflush(stdout);

    sleep((unsigned int)seconds);

    if (shmdt(data) == -1) perror("shmdt");
    if (shmctl(shmid, IPC_RMID, NULL) == -1) {
        perror("shmctl(IPC_RMID)");
        return EXIT_FAILURE;
    }
    puts("Shared segment removed.");
    return EXIT_SUCCESS;
}
```

`shm_reader.c`
```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <unistd.h>

#define SHM_SIZE 1024

int main(int argc, char *argv[]) {
    int seconds = (argc > 1) ? atoi(argv[1]) : 45;
    if (seconds <= 0) {
        fprintf(stderr, "Duration must be a positive number of seconds\n");
        return EXIT_FAILURE;
    }

    key_t key = ftok("homework_key", 65);
    if (key == (key_t)-1) {
        perror("ftok");
        return EXIT_FAILURE;
    }

    int shmid = shmget(key, SHM_SIZE, 0666);
    if (shmid == -1) {
        perror("shmget");
        return EXIT_FAILURE;
    }

    const char *data = shmat(shmid, NULL, SHM_RDONLY);
    if (data == (void *)-1) {
        perror("shmat");
        return EXIT_FAILURE;
    }

    printf("Reader PID: %ld\nShared segment ID: %d\nRead: %s\n"
           "Keeping the segment attached for %d seconds...\n",
           (long)getpid(), shmid, data, seconds);
    fflush(stdout);

    sleep((unsigned int)seconds);
    if (shmdt(data) == -1) {
        perror("shmdt");
        return EXIT_FAILURE;
    }
    puts("Reader detached.");
    return EXIT_SUCCESS;
}
```

Файлы создадим через  vim и копирование
```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo vim shm_creator.c
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo vim shm_reader.c
```

### Шаг 2.2. Компиляция и запуск создателя

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ touch homework_key

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ gcc -std=c11 -Wall -Wextra -O2 shm_creator.c -o shm_creator
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ gcc -std=c11 -Wall -Wextra -O2 shm_reader.c -o shm_reader

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ./shm_creator 120
Creator PID: 11834
Shared segment ID: 91
Key: 0x41044ea0
Data: Hello from shared memory! Creator PID: 11834
Holding the segment for 120 seconds...
```

### Шаг 2.3. Анализ `ipcs -m` при одном подключённом процессе

В другом терминале (пока создатель активен):

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ipcs -m

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status      
..................
0x41044ea0 91         yuri       666        1024       1                       


yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ipcs -m -p

------ Shared Memory Creator/Last-op PIDs --------
shmid      owner      cpid       lpid      
.......
91         yuri       11834      11834     
```

`key` идентифицирует сегмент, `shmid` -- его системный ID, `bytes` -- размер 1024 байта, `owner` -- владелец, `perms` --  разрешения. `nattch` -- число текущих подключений. В нашей реализации ожидаем `nattch=1`, так как создатель вызывает `shmat()`

### Шаг 2.4. Подключение второго процесса

Во втором терминале запускаем читатель, в третьем фиксируем `ipcs`
```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ./shm_reader 45
Reader PID: 11863
Shared segment ID: 91
Read: Hello from shared memory! Creator PID: 11834
Keeping the segment attached for 45 seconds...

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ipcs -m

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status      
....
0x41044ea0 91         yuri       666        1024       2                       


yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ipcs -m -i 91

Shared memory Segment shmid=91
uid=1000	gid=1000	cuid=1000	cgid=1000
mode=0666	access_perms=0666
bytes=1024	lpid=11863	cpid=11834	nattch=2
att_time=Sun Nov 15 17:10:36 2026  
det_time=Not set                   
change_time=Sun Nov 15 17:10:02 2026  
```

Когда читатель завершился, но создатель ещё работает

```bash

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ipcs -m

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status      
....
0x41044ea0 91         yuri       666        1024       1                       
```

После завершения создателя

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ipcs -m

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status      
....
0x00000000 90         yuri       600        524288     2          dest         
0x00000000 92         yuri       600        524288     2          dest         
0x00000000 93         yuri       600        524288     2          dest         
0x00000000 94         yuri       600        524288     2          dest         
0x00000000 95         yuri       600        524288     2          dest         
0x00000000 96         yuri       600        524288     2          dest         
```

Изменение `nattch` с 1 до 2 и обратно подтверждает подключение и отключение читателя; одинаковый `shmid` и строка из общей памяти подтверждают обмен данными между процессами. В конце вызов `shmctl(..., IPC_RMID, ...)` удаляет сегмент

## Задание 3. Анализ памяти процессов: VSZ и RSS

### Шаг 3.1. Создание 250-MiB строки в Python

Терминал 

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ python3 -c "print('Allocating memory...', flush=True); a = 'X' * (250 * 1024 * 1024); import os,time; print('Memory allocated. Sleeping... PID:', os.getpid(), flush=True); time.sleep(120)"
Allocating memory...
Memory allocated. Sleeping... PID: 12071
```

### Шаг 3.2. Измерение памяти процесса

В другом терминале подставляем PID из вывода Python

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ps -o pid,user,%mem,rss,vsz,comm -p 12071
    PID USER     %MEM   RSS    VSZ COMMAND
  12071 yuri      1.6 264264 274752 python3
  
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ cat /proc/12071/status | grep -E '^(Name|VmSize|VmRSS|VmData|VmStk):'
Name:	python3
VmSize:	  274752 kB
VmRSS:	  264264 kB
VmData:	  259868 kB
VmStk:	     132 kB

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ ps -o rss=,vsz= -p 12071 | awk '{printf "RSS = %.1f MiB; VSZ = %.1f MiB\n", $1/1024, $2/1024}'
RSS = 258,1 MiB; VSZ = 268,3 MiB
```

VSZ -- Virtual Memory Size
RSZS -- Resident Set Size

**Почему VSZ больше RSS?** `VSZ`-- это всё виртуальное адресное пространство процесса: отображённые библиотеки, стек, heap, отображения файлов и участки, которые не обязательно полностью находятся в RAM. `RSS` -- резидентные страницы, то есть та часть отображённой памяти, которая реально находится в оперативной памяти в момент измерения. Поэтому VSZ обычно больше RSS.

**Почему RSS далеко не 0?** Python создаёт строку размером 250 MiB, записывая символы в выделенную память, из-за чего соответствующие страницы затрагиваются и становятся резидентными. Дополнительно RAM нужна интерпретатору, его объектам, коду и загруженным библиотекам. Ожидаем RSS порядка 250 MiB.

## Задание 4. NUMA и cgroups

### Шаг 4.1. NUMA-топология

```bash
yuri@ubuntu-hp:~$ numactl --hardware
available: 1 nodes (0)
node 0 cpus: 0 1 2 3 4 5 6 7
node 0 size: 15762 MB
node 0 free: 8853 MB
node distances:
node   0 
  0:  10 

yuri@ubuntu-hp:~$ lscpu | grep -i 'NUMA'
NUMA node(s):                            1
NUMA node0 CPU(s):                       0-7

yuri@ubuntu-hp:~$ cat /sys/devices/system/node/online
0
```

В системе доступно одна NUMA-нода (15762 M занято, 8853 M свободно) `size` -- объём памяти узла, `free` -- свободный объём памяти на момент выполнения команды.

### Шаг 4.2. Проверка cgroups v2

```bash
yuri@ubuntu-hp:~$ stat -fc %T /sys/fs/cgroup
cgroup2fs
```

В cgroups v2 настройки `MemoryMax` и `CPUWeight` транслируются в `memory.max` и `cpu.weight`. `testing.slice` задаёт иерархическую группу, свойства `--property` из команды применяются к запускаемому service unit, который находится внутри slice.

### Шаг 4.3 -- Тест 300 MiB при MemoryMax=150M

```bash
yuri@ubuntu-hp:~$ sudo systemd-run --unit=highload-stress-test --slice=testing.slice \
    --property="MemoryMax=150M" \
    --property="CPUWeight=100" \
    stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
Running as unit: highload-stress-test.service
```

Наблюдаем в другой вкладке

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo systemd-cgls --no-pager /testing.slice
[sudo] password for yuri: 
Control group /testing.slice:
└─highload-stress-test.service 
  ├─12483 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
  ├─12484 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
  └─12485 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ CG=/sys/fs/cgroup/testing.slice/highload-stress-test.service

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ for f in memory.max memory.current memory.peak memory.events cpu.weight; do     if [ -r "$CG/$f" ]; then echo "=== $f ==="; cat "$CG/$f"; fi;   done
=== memory.max ===
157286400
=== memory.current ===
156372992
=== memory.peak ===
157286400
=== memory.events ===
low 0
high 0
max 4260
oom 0
oom_kill 0
oom_group_kill 0
=== cpu.weight ===
100

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo systemctl show highload-stress-test.service -p Slice -p MemoryMax -p CPUWeight -p Result
Result=success
Slice=testing.slice
CPUWeight=100
MemoryMax=157286400
```

Проверяем результат и сообщения после завершения

```bash
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo systemctl status highload-stress-test.service --no-pager -l
● highload-stress-test.service - /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
     Loaded: loaded (/run/systemd/transient/highload-stress-test.service; transient)
  Transient: yes
     Active: active (running) since Sun 2026-11-15 19:14:55 MSK; 6s ago
   Main PID: 13923 (stress)
      Tasks: 3 (limit: 18719)
     Memory: 149.8M (max: 150.0M available: 176.0K)
        CPU: 7.125s
     CGroup: /testing.slice/highload-stress-test.service
             ├─13923 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
             ├─13924 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
             └─13925 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s

ноя 15 19:14:55 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s.
ноя 15 19:14:55 ubuntu-hp stress[13923]: stress: info: [13923] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo journalctl -u highload-stress-test.service -n 40 --no-pager
ноя 15 17:29:22 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s.
ноя 15 17:29:22 ubuntu-hp stress[12483]: stress: info: [12483] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
ноя 15 17:29:52 ubuntu-hp stress[12483]: stress: info: [12483] successful run completed in 30s
ноя 15 17:29:52 ubuntu-hp systemd[1]: highload-stress-test.service: Deactivated successfully.
ноя 15 17:29:52 ubuntu-hp systemd[1]: highload-stress-test.service: Consumed 38.428s CPU time.
ноя 15 19:14:06 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s.
ноя 15 19:14:06 ubuntu-hp stress[13875]: stress: info: [13875] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
ноя 15 19:14:36 ubuntu-hp stress[13875]: stress: info: [13875] successful run completed in 30s
ноя 15 19:14:36 ubuntu-hp systemd[1]: highload-stress-test.service: Deactivated successfully.
ноя 15 19:14:36 ubuntu-hp systemd[1]: highload-stress-test.service: Consumed 37.625s CPU time.
ноя 15 19:14:55 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s.
ноя 15 19:14:55 ubuntu-hp stress[13923]: stress: info: [13923] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
ноя 15 19:15:25 ubuntu-hp stress[13923]: stress: info: [13923] successful run completed in 30s
ноя 15 19:15:25 ubuntu-hp systemd[1]: highload-stress-test.service: Deactivated successfully.
ноя 15 19:15:25 ubuntu-hp systemd[1]: highload-stress-test.service: Consumed 33.929s CPU time.
```

**Будет ли работать, если запросить 300 MiB и ограничить 150 MiB?** 
Система разрешит запустить временный сервис, но это не означает, что процесс сможет удерживать 300 MiB резидентной памяти при лимите 150 MiB. При нехватке возвращаемой памяти cgroup может войти в OOM и ядро завершит процесс-воркер. Если есть swap, часть памяти может быть выгружена и результат будет другим. 
Мой результат эксперимента: OOM не произошло, во время теста systemctl status показал **Memory: 149.8M (max: 150.0M available: 176.0K)** -- потребление памяти группой уперлось в memory.max и не превысило его. При достижении лимита ядро выполняло reclaim и вытесняло анонимные страницы в swap (MemoryMaxSwap не задан). stress завершился штатно.

**Превысило ли потребление 150 MiB?** 
Нет --   Memory: 149.8M (max: 150.0M available: 176.0K)
В оперативной памяти держалось не больше 150 MiB, остальное ушло в swap. Swap не учитывает memory.current, для него есть отдельный счетчик memory.swap.current.

### Шаг 4.4. -- Тест 100 MiB при MemoryMax=150M

```bash
yuri@ubuntu-hp:~$ sudo systemd-run --unit=highload-stress-ok --slice=testing.slice \
    --property="MemoryMax=150M" \
    --property="CPUWeight=100" \
    stress --cpu 1 --vm 1 --vm-bytes 100M --vm-keep --timeout 60s
Running as unit: highload-stress-ok.service

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo systemd-cgls --no-pager /testing.slice
Control group /testing.slice:
└─highload-stress-ok.service 
  ├─14406 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 100M --vm-keep --timeout 60s
  ├─14407 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 100M --vm-keep --timeout 60s
  └─14408 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 100M --vm-keep --timeout 60s

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo journalctl -u highload-stress-ok.service -n 18 --no-pager
ноя 15 19:28:12 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 100M --vm-keep --timeout 60s.
ноя 15 19:28:12 ubuntu-hp stress[14406]: stress: info: [14406] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
```

Запрошенная память меньше заданного предела, поэтому ожидаем нормальную работу без cgroup OOM (при наличии достаточных ресурсов системы).

### Шаг 4.5. -- Тест 300 MiB при MemoryMax=400M

```bash
yuri@ubuntu-hp:~$ sudo systemd-run --unit=highload-stress-401m --slice=testing.slice \
    --property="MemoryMax=400M" \
    --property="CPUWeight=300" \
    stress --cpu 1 --vm 1 --vm-bytes 300M --vm-keep --timeout 45s
Running as unit: highload-stress-401m.service

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo systemd-cgls --no-pager /testing.slice
Control group /testing.slice:
└─highload-stress-401m.service 
  ├─15030 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --vm-keep --timeout 45s
  ├─15031 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --vm-keep --timeout 45s
  └─15032 /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --vm-keep --timeout 45s

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ CG=/sys/fs/cgroup/testing.slice/highload-stress-401m.service
yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ for f in memory.max memory.current memory.peak memory.events cpu.weight; do
    if [ -r "$CG/$f" ]; then echo "=== $f ==="; cat "$CG/$f"; fi;
  done
=== memory.max ===
419430400
=== memory.current ===
315645952
=== memory.peak ===
315830272
=== memory.events ===
low 0
high 0
max 0
oom 0
oom_kill 0
oom_group_kill 0
=== cpu.weight ===
300

yuri@ubuntu-hp:~/src/repos/vk-expluatation-experiements$ sudo journalctl -u highload-stress-401m.service -n 20 --no-pager
ноя 15 19:34:27 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --vm-keep --timeout 45s.
ноя 15 19:34:27 ubuntu-hp stress[15030]: stress: info: [15030] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
ноя 15 19:35:12 ubuntu-hp stress[15030]: stress: info: [15030] successful run completed in 45s
ноя 15 19:35:12 ubuntu-hp systemd[1]: highload-stress-401m.service: Deactivated successfully.
ноя 15 19:35:12 ubuntu-hp systemd[1]: highload-stress-401m.service: Consumed 1min 29.954s CPU time.
ноя 15 19:35:33 ubuntu-hp systemd[1]: Started /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --vm-keep --timeout 45s.
ноя 15 19:35:33 ubuntu-hp stress[15090]: stress: info: [15090] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
```

Аналогично.
### Шаг 4.6. MemoryMax и CPUWeight

**`MemoryMax=`** -- жёсткий предел потребления памяти для процессов service/cgroup. В cgroups v2 задаёт `memory.max`; если страницы нельзя вытеснить/вернуть и предел не позволяет новую аллокацию, возможен cgroup OOM. Используется для ограничения сервисов, защиты соседних нагрузок и контроля потребления ресурсов. Swap контролируется отдельно (через `MemorySwapMax=`).

**`CPUWeight=`** -- относительный вес CPU, влияющий на распределение процессорного времени между конкурирующими cgroups. При отсутствии конкуренции процесс может занимать доступный ему CPU. Для жёсткой квоты используется `CPUQuota=`. Вес полезен, например, чтобы критичный сервис получал большую долю CPU по сравнению с фоновыми задачами при перегрузке.
