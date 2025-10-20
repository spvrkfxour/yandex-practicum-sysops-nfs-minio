## Задание №1. Настройка NFS и монтирование директории
Установим на VM-01 пакеты nfs-kernel-server и nfs-common
```console
sudo apt update && sudo apt upgrade -y
sudo apt install nfs-kernel-server nfs-common -y
```
Создадим общую директорию
```console
sudo mkdir -p /srv/share/nfs
```
Изменим владельца директории, чтобы пользователь с соответствующим UID на клиенте имел права на запись и чтение через NFS
```console
sudo chown ${USER}:${USER} -R /srv/share/nfs/
```
Редактируем конфиг /etc/exports<br>
<img width="704" height="142" alt="image" src="https://github.com/user-attachments/assets/ba4a337d-929a-4f38-a702-de63774857f2" />

Директория /srv/share/nfs/ будет доступна для записи для всех VM в подсети 10.0.0.0/8

Применим изменения и запустим службу
```console
sudo exportfs -a
sudo systemctl start nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```

<img width="456" height="83" alt="image" src="https://github.com/user-attachments/assets/340f44db-6a1a-43c4-8c13-6fc2a5a2c59b" />

Установим на VM-02 пакет nfs-common
```console
sudo apt update && sudo apt upgrade -y
sudo apt install nfs-common -y
```
Создадим точку монтирования и также изменим владельца. На VM-01 и VM-02 это одинаковый пользователь
```console
sudo mkdir -p /mnt/share
sudo chown ${USER}:${USER} /mnt/share
```
Монтируем удаленную директорию
```console
sudo mount -t nfs 10.10.2.33:/srv/share/nfs /mnt/share/
```
Создадим на VM-02 файл в директории /mnt/share/ и проверим его наличие на VM-01
```console
touch nfs-practice /mnt/share/
```

<img width="416" height="59" alt="image" src="https://github.com/user-attachments/assets/b53546a5-6435-4659-b7c9-01ba08840971" />

Добавим соответствующую запись в /etc/fstab чтобы NFS-шара монтировалась автоматически при каждой загрузке
```console
echo "10.10.2.33:/srv/share/nfs /mnt/share nfs defaults 0 0" | sudo tee -a /etc/fstab
```

## Задание №2. Установка и настройка MinIO
Скачиваем пакет MinIO и устанавливаем его на VM-01
```console
sudo apt update && sudo apt upgrade -y
wget https://dl.min.io/server/minio/release/linux-amd64/minio_20250907161309.0.0_amd64.deb
sudo dpkg -i minio_20250907161309.0.0_amd64.deb
```
Создаем пользователя и группу minio-user если его нет
```console
sudo groupadd -r minio-user
sudo useradd -M -r -g minio-user minio-user
```
Создадим директорию /media/minio и назначим пользователя и группу minio-user владельцем.
```console
sudo mkdir /media/minio
sudo chown minio-user:minio-user /media/minio/
```
Редактируем конфиг /etc/default/minio<br>
<img width="526" height="223" alt="image" src="https://github.com/user-attachments/assets/b16591a4-3c85-4d37-9682-97a9888f979f" />

И запускаем сервис
```console
sudo systemctl daemon-reload
sudo systemctl start minio
sudo systemctl enable minio.service
```
Устанавливаем mc и настроим
```console
curl https://dl.min.io/client/mc/release/linux-amd64/mc \
--create-dirs \
-o $HOME/minio-binaries/mc
chmod +x $HOME/minio-binaries/mc
export PATH=$PATH:$HOME/minio-binaries/
echo 'export PATH="$PATH:$HOME/minio-binaries"' >> ~/.bashrc
mc alias set ypminio http://10.10.2.33:9000 minioadmin miniopassword
```
Проверим<br>
<img width="700" height="277" alt="image" src="https://github.com/user-attachments/assets/0aa10f9a-a80d-4b67-a83f-2ce09b798138" />

Создадим пользователя minio-s758434
```console
mc admin user add ypminio minio-s758434 minio-s758434-password
```
Бакет для этого пользователя
```console
mc mb ypminio/minio-s758434
```
И политики доступа<br>
<img width="387" height="624" alt="image" src="https://github.com/user-attachments/assets/97b69a4a-78de-45f2-8bfa-376659155ba5" />
```console
mc admin policy create ypminio minio-s758434-policy minio-s758434-policy.json
mc admin policy attach ypminio minio-s758434-policy -u minio-s758434
```
Создадим файл minio-practice и переместим его в бакет
```console
sudo touch minio-practice
mc cp minio-practice ypminio/minio-s758434/
```
<img width="741" height="330" alt="image" src="https://github.com/user-attachments/assets/2b61c61f-909a-4e14-81c9-7284fc7f6e9f" />

Создадим статический контент<br>
Создадим бакет ypminio/static
```console
mc mb ypminio/static
```
Для статического контента используем готовую html страницу
```console
wget -O index.html https://sysadmin.education-services.ru/downloads/example-static-index.html
```
И загрузим её в бакет
```console
mc cp index.html ypminio/static
```
<img width="761" height="254" alt="image" src="https://github.com/user-attachments/assets/eef4680c-a709-44dc-8442-471b8def5766" />

Настроим анонимный доступ
```console
mc anonymous set download ypminio/static
```
Скачаем пакет nginx на VM-02
```console
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
```
И отредактируем конфиг /etc/nginx/sites-available/default<br>
<img width="685" height="150" alt="image" src="https://github.com/user-attachments/assets/bd81c164-aa97-4219-903a-e05d5b166574" />

Проверим<br>
<img width="766" height="427" alt="image" src="https://github.com/user-attachments/assets/9d86a674-ec04-407e-b430-868e0edc466f" />
