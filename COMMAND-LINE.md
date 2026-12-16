Sambung SSH ke AWS EC2 dari iPhone, Android dan komputer

|Tetapan   |Nilai                                      |
|----------|-------------------------------------------|
|Hostname  |`ec2-54-172-228-68.compute-1.amazonaws.com`|
|Port SSH  |`22`                                       |
|Username  |`ubuntu`                                   |
|Pengesahan|SSH key                                    |

##### *Contoh menggunakan Ubuntu dan port 22. Jika profil xTerminal yang sudah berfungsi menggunakan username atau port lain, ikut nilai dalam profil itu. Dalam AWS Console, semak bahawa instance sedang berjalan dan Public IPv4 DNS masih sepadan dengan hostname di atas.*

 ##### 1. Sediakan SSH key dalam aplikasi pilihan anda

 *Pilih bahagian yang sepadan dengan aplikasi anda. Untuk sambungan pertama dengan key baharu, buat key pada peranti, daftar public key di EC2 dalam langkah 2, kemudian sambung dalam langkah 3. Jika aplikasi anda sudah mempunyai private key yang berfungsi dengan EC2 ini, terus ke langkah 3 menggunakan key tersebut*

 *Untuk semua arahan ssh-keygen, masukkan passphrase bila diminta. Jika nama fail sudah wujud dan anda nampak soalan Overwrite (y/n)?, taip n untuk mengekalkan key lama. Anda boleh guna semula key itu atau cipta key dengan nama fail lain. Salin seluruh baris public key yang bermula dengan ssh-ed25519. Fail tanpa .pub ialah private key dan kekal pada peranti anda*

 # a-Shell — iPhone dan iPad

 *Jalankan dalam a-Shell sebelum masuk ke EC2. Klien SSH dan ssh-keygen tersedia dalam aplikasi.*

```sh
mkdir -p ~/Documents/.ssh
chmod 700 ~/Documents/.ssh
ssh-keygen -t ed25519 -C "iphone-ashell-ec2" -f ~/Documents/.ssh/ec2_ashell_ed25519
cat ~/Documents/.ssh/ec2_ashell_ed25519.pub
```

 # iSH — iPhone dan iPad

`Jalankan dalam iSH sebelum masuk ke EC2.`

```sh
apk update
apk add openssh-client
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "iphone-ish-ec2" -f ~/.ssh/ec2_ish_ed25519
cat ~/.ssh/ec2_ish_ed25519.pub
```

 # Termux — Android

 `Jalankan dalam Termux sebelum masuk ke EC2`

```sh
pkg update
pkg install openssh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "android-termux-ec2" -f ~/.ssh/ec2_termux_ed25519
cat ~/.ssh/ec2_termux_ed25519.pub
```

 # Termius — iPhone, Android dan komputer

 `1. Buka Keychain. Pada telefon, buka **Vaults** → Keychain.`

 `2. Tekan + dan pilih **Generate Key** . Pada Android, pilih **New SSH Key** → **Generate new SSH Key** jika pilihan itu dipaparkan.`

 `3. Pilih **Ed25519**, namakan key EC2 Termius, tetapkan passphrase dan simpan.`

 `4. Buka key yang baru disimpan dan salin Public Key. Nama menu boleh berubah mengikut versi.`

 `5. Daftar public key dalam langkah 2 dan buat profil sambungan dalam langkah 3.`

 # Blink Shell — iPhone dan iPad

- 1. `Taip config dalam Blink.`
- 2. `Buka Keys → + → Generate New. Pilih Ed25519 dan namakan key ec2-blink. Tetapkan passphrase jika pilihan itu tersedia.`
- 3. `Buka key yang disimpan dan salin public key. Daftarkannya dalam langkah 2.`
- 4. `Selepas pendaftaran, buat profil hos seperti dalam langkah 3.`

 # Terminal Linux atau macOS

 ### Jalankan dalam terminal komputer. Jika ssh tiada pada Ubuntu atau Debian, pasang klien dengan sudo apt update diikuti sudo apt install openssh-client. macOS menyediakan OpenSSH.

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "computer-ec2" -f ~/.ssh/ec2_computer_ed25519
cat ~/.ssh/ec2_computer_ed25519.pub
```

[Power Shell](https://console.aws.amazon.com/)

 `Jika ssh tiada, pasang OpenSSH Client melalui Optional features dalam Windows. Jalankan arahan ini dalam PowerShell.`

```tsx
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t ed25519 -C "windows-ec2" -f "$env:USERPROFILE\.ssh\ec2_windows_ed25519"
Get-Content "$env:USERPROFILE\.ssh\ec2_windows_ed25519.pub"
```

 ## `Daftar public key menggunakan xTerminal yang sudah login ke EC2`

- `Buka sesi xTerminal yang masih bersambung. Jalankan whoami dan pastikan hasilnya ubuntu, atau nama akaun yang akan anda gunakan untuk login.`

- **Dalam sesi EC2, jalankan:**

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

- **Pergi ke hujung fail dan tampal satu public key penuh pada satu baris baharu. Kekalkan baris sedia ada. Ulang pada baris baharu jika anda mendaftarkan key daripada beberapa aplikasi.**

- **Tekan Ctrl + O, kemudian Enter untuk simpan. Tekan Ctrl + X untuk keluar. Selepas itu jalankan:**

```sh
chmod 600 ~/.ssh/authorized_keys
```

 ##### `Jika nano tiada, gunakan arahan berikut dalam sesi EC2. Gantikan teks |`TAMPAL_BARIS_PUBLIC_KEY_DI_SINI`| dengan satu baris public key penuh. Kekalkan tanda petik tunggal dan gunakan cara ini sekali untuk setiap key yang belum didaftarkan.`

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
printf '\n%s\n' 'TAMPAL_BARIS_PUBLIC_KEY_DI_SINI' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

 ##### `Biarkan sesi xTerminal terbuka sehingga anda berjaya login dari aplikasi baharu. Jika tiada sesi lama, gunakan private key AWS asal yang masih dibenarkan atau kaedah akses yang tersedia untuk instance seperti EC2 Instance Connect.`

 # Sambung ke hos EC2 anda

- `Jalankan arahan ini dalam aplikasi tempatan, di luar sesi EC2 lama. Jika anda menggunakan nama fail key lain, ubah laluan selepas -i. Untuk key AWS asal .pem, gunakan laluan ke fail .pem tersebut. Pada terminal Unix, tetapkan akses fail itu kepada pemilik dengan chmod 600. Dalam klien berprofil, import fail melalui pengurus key aplikasi dan pilih key itu dalam profil.`

 # [a-Shell](https://www.ashell.com/)

```sh
ssh -p 22 -o IdentitiesOnly=yes -i ~/Documents/.ssh/ec2_ashell_ed25519 ubuntu@ec2-54-172-228-68.compute-1.amazonaws.com
```

# [iSH Terminal](https://www.ish.com/)

```sh
ssh -p 22 -o IdentitiesOnly=yes -i ~/.ssh/ec2_ish_ed25519 ubuntu@ec2-54-172-228-68.compute-1.amazonaws.com
```

# Termux

```sh
ssh -p 22 -o IdentitiesOnly=yes -i ~/.ssh/ec2_termux_ed25519 ubuntu@ec2-54-172-228-68.compute-1.amazonaws.com
```

# Termius, Blink Shell dan xTerminal

|Medan profil         |Nilai                                                |
|---------------------|-----------------------------------------------------|
|Label atau alias     |`ec2-ubuntu`                                         |
|Hostname atau Address|`ec2-54-172-228-68.compute-1.amazonaws.com`          |
|Port                 |`22`                                                 |
|Username             |`ubuntu`                                             |
|Key atau Identity    |Pilih private key yang public key-nya sudah berdaftar|
|Password             |Kosongkan jika menggunakan SSH key                   |

• Termius: Buka Hosts → + → New Host, isi tetapan di atas dan pilih EC2 Termius di bahagian Key. Simpan dan buka hos tersebut untuk sambung.
• Blink Shell: Jalankan config, buka Hosts, tambah hos, dan pilih ec2-blink dalam Keys. Simpan dan jalankan arahan di bawah.

# ssh ec2-ubuntu

• xTerminal atau klien SSH berprofil lain: Buka profil sedia ada atau tambah sambungan SSH dengan tetapan yang sama. Pilih key yang sudah berfungsi, kemudian tekan Connect.

# Terminal Linux atau macOS
```sh
ssh -p 22 -o IdentitiesOnly=yes -i ~/.ssh/ec2_computer_ed25519 ubuntu@ec2-54-172-228-68.compute-1.amazonaws.com
```

# Windows PowerShell

```sh
`ssh -p 22 -o IdentitiesOnly=yes -i "$env:USERPROFILE\.ssh\ec2_windows_ed25519" ubuntu@ec2-54-172-228-68.compute-1.amazonaws.com`
```

4. Sahkan sambungan pertama

***Jika app memaparkan host fingerprint jenis ED25519, jalankan arahan ini dalam sesi xTerminal yang sudah dipercayai dan bandingkan nilai SHA256:…. Jika jenis yang dipaparkan berlainan, bandingkan fingerprint untuk jenis itu. AWS juga menerangkan cara mendapatkan fingerprint daripada output konsol instance.***

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

- Terima hos apabila fingerprint sepadan. Masukkan passphrase key jika aplikasi memintanya. Selepas login, jalankan:

```bash
whoami
hostname
```

- Bandingkan akaun dan nama hos dengan sesi xTerminal yang lama. Selepas berjaya, gunakan key dan profil yang sama untuk sambungan seterusnya.

#  Sambung semula ke sesi kerja dengan tmux

***Jalankan pada EC2 Ubuntu. Jika tmux belum dipasang, jalankan dua baris pertama sekali sahaja.***

```bash
sudo apt update
sudo apt install tmux
tmux new -As kerja
```

*Jalankan kerja anda dalam sesi kerja. Untuk keluar sementara, tekan Ctrl + B, lepaskan, kemudian tekan D. Jika SSH terputus, login semula dari mana-mana aplikasi dan jalankan tmux new -As kerja untuk kembali ke sesi yang sama, selagi EC2 dan sesi itu masih berjalan.*

# Semak jika sambungan gagal

|Mesej                                   |Perkara yang perlu disemak                                                                                                                                                                                                                             |
|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`Permission denied (publickey)`         |Semak username dan key yang dipilih. Pastikan public key yang sepadan berada pada satu baris dalam `authorized_keys` akaun tersebut.                                                                                                                   |
|`Identity file ... not accessible`      |Semak nama fail dan lokasinya dalam aplikasi yang menjalankan SSH.                                                                                                                                                                                     |
|`Connection timed out`                  |Semak instance sedang berjalan dan DNS masih betul. Dalam **EC2 → Security → Security groups → Inbound rules**, semak port **TCP 22** dibenarkan daripada IP awam semasa anda. Semak semula IP sumber selepas bertukar Wi-Fi, data mudah alih atau VPN.|
|`REMOTE HOST IDENTIFICATION HAS CHANGED`|Semak semula hos dan sahkan fingerprint sebenar melalui sumber AWS yang dipercayai sebelum mengubah rekod hos yang disimpan.                                                                                                                           |

# Rujukan

• AWS — Sambung ke instance Linux melalui SSH
• AWS — Tambah public key pada instance Linux
• a-Shell — Lokasi key SSH
• iSH — Panduan penggunaan
• Termux — Pakej OpenSSH
• Termius — Langkah mencipta key pada telefon
• Blink Shell — SSH keys dan profil hos