# Домашнее задание к занятию "`Защита хоста`" - `Милованов Константин`
[Домашнее задание](https://github.com/netology-code/sdb-homeworks/blob/main/13-02.md)


### Задание 1

1. Установите eCryptfs.
2. Добавьте пользователя cryptouser.
3. Зашифруйте домашний каталог пользователя с помощью eCryptfs.

*В качестве ответа пришлите снимки экрана домашнего каталога пользователя с исходными и зашифрованными данными.*

### Решение

Скриншот до шифрования:

![Before crypt](./img/1_before_crypt.jpg)

Скриншот после шифрования:

![After crypt](./img/2_after_crypt.jpg)

---

### Задание 2


1. Установите поддержку LUKS.
2. Создайте небольшой раздел, например, 100 Мб.
3. Зашифруйте созданный раздел с помощью LUKS.

*В качестве ответа пришлите снимки экрана с поэтапным выполнением задания.*

### Решение

Подготовка раздела:

`cryptsetup -y -v --type luks2 luksFormat /dev/sda1`

![luksFormat](./img/3_luksformat.jpg)

Монтирование (открытие) раздела:

```
cryptsetup open /dev/sda1 disk
ls /dev/mapper/cryptdisk
```

![luks open](./img/4_crypt_open.jpg)

Форматирование раздела:

```
dd if=/dev/zero of=/dev/mapper/cryptdisk
mkfs.ext4 /dev/mapper/cryptdisk
```

![mkfs](./img/5_mkfs_ext4.jpg)

Монтирование «открытого» раздела:

```
mkdir .secret
mount /dev/mapper/cryptdisk .secret/
```

![mount](./img/6_mount_disk.jpg)

Работа в разделе:

![working](./img/7_working_dir.jpg)

Завершение работы:

```
umount .secret
cryptsetup luksClose cryptdisk
```

![close](./img/8_close.jpg)
