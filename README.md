# Домашнее задание «Защита хоста»
# Антон Сап

## Задание 1.

### 1.1. Установка необходимых пакетов

```bash
sudo apt update
sudo apt install ecryptfs-utils rsync
sudo modprobe ecryptfs
```

### 1.2. Создание пользователя и тестовых файлов

```bash
sudo adduser cryptouser
sudo -iu cryptouser

echo "Information Security Lab" > test.txt
echo "Confidential test data" > secret.txt
mkdir documents
echo "Linux Administrator" > documents/report.txt
```

Исходное содержимое домашнего каталога:

![Исходные данные](IS2-1.jpg)

### 1.3. Шифрование домашнего каталога

После завершения сеанса пользователя выполнена миграция домашнего каталога.

```bash
sudo ecryptfs-migrate-home -u cryptouser
```

![Миграция домашнего каталога](IS2-2.jpg)

### 1.4. Проверка чтения и записи данных

```bash
su - cryptouser
findmnt -T /home/cryptouser -o SOURCE,TARGET,FSTYPE
cat secret.txt
echo "Encryption works" > encrypted-test.txt
cat encrypted-test.txt
```

![Проверка eCryptfs](IS2-3.jpg)

### 1.5. Просмотр зашифрованных данных

```bash
sudo ls -lah /home/.ecryptfs/cryptouser/.Private/
```

Имена файлов и их содержимое хранятся в зашифрованном виде.

![Зашифрованные данные](IS2-4.jpg)

При смонтированном домашнем каталоге суперпользователь root имеет доступ к расшифрованным данным.

![Доступ суперпользователя](IS2-5.jpg)

### 1.6. Размонтирование домашнего каталога

```bash
sudo umount /home/cryptouser
findmnt --mountpoint /home/cryptouser
sudo cat /home/cryptouser/secret.txt
```

После размонтирования файл недоступен по исходному пути.

![Размонтирование eCryptfs](IS2-6.jpg)

### 1.7. Повторный вход пользователя

Выполнен вход под пользователем cryptouser через TTY. Подтверждено автоматическое монтирование домашнего каталога и сохранение данных.

![Повторный вход пользователя](IS2-7.jpg)

## Задание 2. 

### 2.1. Установка Cryptsetup

```bash
sudo apt install cryptsetup
sudo modprobe dm_crypt
sudo cryptsetup --version
```

### 2.2. Подготовка диска

В VirtualBox подключён дополнительный виртуальный диск объёмом 1 ГиБ.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo fdisk -l
```

![Дополнительный диск](IS2-8.jpg)

### 2.3. Создание раздела

```bash
sudo fdisk /dev/sda
```

Создана таблица разделов GPT и раздел `/dev/sda1` объёмом 100 МиБ.

![Создание раздела](IS2-9.jpg)

### 2.4. Шифрование раздела LUKS2

```bash
sudo cryptsetup luksFormat --type luks2 /dev/sda1
sudo cryptsetup isLuks /dev/sda1
echo $?
sudo cryptsetup luksDump /dev/sda1
```

Параметры шифрования:

| Параметр | Значение |
|---|---|
| Формат | LUKS2 |
| Алгоритм | AES-XTS-Plain64 |
| Размер ключа XTS | 512 бит (2 x 256 бит) |
| PBKDF | Argon2id |
| Размер раздела | 100 МиБ |
| Область данных | 84 МиБ |
| Размер сектора | 512 байт |

![Параметры LUKS2](IS2-10.jpg)

### 2.5. Разблокировка контейнера

```bash
sudo cryptsetup open /dev/sda1 luks-lab
sudo cryptsetup status luks-lab
ls -l /dev/mapper/
```

Создано блочное устройство `/dev/mapper/luks-lab`.

![Разблокировка контейнера](IS2-11.jpg)

### 2.6. Создание и монтирование файловой системы

```bash
sudo mkfs.ext4 /dev/mapper/luks-lab
sudo mkdir -p /mnt/luks-lab
sudo mount /dev/mapper/luks-lab /mnt/luks-lab

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h /mnt/luks-lab
findmnt /mnt/luks-lab
```

![Файловая система ext4](IS2-12.jpg)

### 2.7. Запись данных и размонтирование

```bash
echo "LUKS encrypted data" | sudo tee /mnt/luks-lab/secret.txt

sudo umount /mnt/luks-lab
sudo cryptsetup status luks-lab
```

После размонтирования файловой системы контейнер LUKS остаётся активным.

![Размонтирование файловой системы](IS2-13.jpg)

### 2.8. Закрытие контейнера

```bash
sudo cryptsetup close luks-lab
sudo cryptsetup status luks-lab
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ls -l /dev/mapper/
```

Контейнер неактивен. Расшифрованное блочное устройство отсутствует.

![Закрытие контейнера](IS2-14.jpg)

### 2.9. Повторная разблокировка и проверка данных

```bash
sudo cryptsetup open /dev/sda1 luks-lab
sudo mount /dev/mapper/luks-lab /mnt/luks-lab
sudo ls -lh /mnt/luks-lab/
sudo cat /mnt/luks-lab/secret.txt
```

Содержимое файла:

```text
LUKS encrypted data
```

![Проверка сохранности данных](IS2-15.jpg)