# LBE AJK Infra 2020

## Tugas deploy CodeIgniter menggunakan Nginx: Introduction
<p>CodeIgniter adalah sebuah framework web rapid development open-source yang digunakan untuk membangun situs web dinamis dengan PHP. Nginx (dibaca: engine x) adalah sebuah web server yang memilili kelebihan (dibandingkan Apache) yaitu bisa digunakan untuk meng-handle 10.000 koneksi simultan (di saat yang bersamaan). Kelemahannya adalah nginx kurang bagus untuk memuat konten dinamis. Namun, hal ini dapat diatasi dengan menggunakan nginx bersamaan dengan Apache, dengan nginx diletakkan di depan, sehingga nginx dapat menjadi reverse proxy. Dalam kasus konten statis, nginx adalah server yang hebat, karena file disajikan secara langsung pada klien. Saat ada konten dinamis, nginx mem-proxy request pada Apache untuk diproses. Apache lalu akan memberikan halaman yang sudah di-render. Setelah itu, nginx dapat memberikannya kembali pada klien.</p>

## Hal-hal yang dibutuhkan
1. Sistem operasi GNU/Linux (untuk tutorial ini saya menggunakan Linux Mint, based on Ubuntu)<br>
2. CodeIgniter 3, dapat di-download di websitenya<br>
3. Ketelitian, Kesabaran, dan Ketekunan</p>

## Langkah-langkah
<p> 1. Install nginx terlebih dahulu menggunakan command</p>

    sudo apt update && sudo apt install nginx

<p> Cek status firewall apakah sudah menyala</p>

    sudo ufw status

<p> Bolehkan nginx untuk melewati firewall</p>

    sudo ufw allow 'Nginx HTTP'

<p> Perubahan status dapat dilihat dengan

	sudo ufw status
	
<p> Cari tahu alamat ip anda (jika belum) dengan

    ifconfig

<p> IP anda biasanya dimulai dengan 192.168. Tulis alamat tersebut di peramban (web browser) favorit anda (direkomendasikan Mozilla Firefox atau Chromium atau Chrome). Jika muncul 'Welcome to nginx!' maka anda berhasil.

<p> 2. Sekarang, install mysql dengan

    sudo apt install mysql-server
    sudo mysql_secure_installation

<p> Disarankan memilih opsi security 0/ weak karena ini masih latihan. Untuk yang lain terserah anda (sebaiknya pilih Yes).

<p> 3. Langkah ketiga, yaitu install mysql dan fpm

    sudo apt install php-fpm php-mysql

<p> 4. Kemudian pergi ke directory (menggunakan cd: change directory) /etc/nginx/sites-available dan buat file terlampir. Jika anda tidak yakin versi php-fpm yang anda gunakan, silahkan dicek dengan -v. Karena versi php saya 7.4.3, jadi saya akan menulis 7.4.

    cd /etc/nginx/sites-available
    php -v
    sudo nano semangat-lbe.conf

    server {
            listen 80;
            root /var/www/codeigniter;
            index index.php index.html index.htm index.nginx-debian.html;
            server_name localhost;

            location / {
                    try_files $uri $uri/ =404;
            }

            location ~ \.php$ {
                    include snippets/fastcgi-php.conf;
                    fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
            }

            location ~ /\.ht {
                    deny all;
            }
    }

<p> 5. Buat tautan simbolis (symlink: symbolic link) untuk file tadi.

    sudo ln -s /etc/nginx/sites-available/semangat-lbe.conf /etc/nginx/sites-enabled/

<p> Unlink file default

    sudo unlink /etc/nginx/sites-enabled/default

<p> Uji file konfigurasi tersebut.

    sudo nginx -t

<p> Reload dan restart nginx.

    sudo service nginx reload && sudo service nginx restart

<p> 6. Ekstrak file CodeIgniter 3 yang sudah anda download tadi. Rename menjadi 'codeigniter'. Lalu pindahkan/ salin ke /var/www/ (disarankan menggunakan file manager elevated). Untuk membuka file manager elevated pada Linux Mint bisa menggunakan:

    sudo nemo ~

<p> Untuk Ubuntu menggunakan:

    sudo nautilus ~

<p> setelah itu cd ke sana, dan beri permission agar tidak access forbidden

    cd /var/www
    sudo chmod -R 755 codeigniter/

<p> 7. Langkah terakhir, masukkan alamat 'localhost' di peramban favorit anda. Jika muncul 'Welcome to CodeIgniter!' berarti anda sudah berhasil men-deploy CI menggunakan nginx.

## Kesimpulan
<p> Men-deploy CI menggunakan nginx bukanlah hal yang mudah (dibandingkan dengan menggunakan XAMPP atau LAMPP) (menurut pengalaman saya). Namun ini adalah kemampuan yang harus anda kuasai jika anda ingin menjadi ahli infrastruktur dan arsitektur jaringan. Terima Kasih telah membaca tutorial instalasi saya. Jika ada kesalahan mohon maaf. Sekian.

Referensi:
- https://github.com/hipzi/LEMP
- https://github.com/franszhafran/codeigniter/blob/main/README.md