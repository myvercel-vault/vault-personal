 ## Untuk iPhone dan EC2 Ubuntu. Pilih satu aplikasi SSH. Selepas berjaya masuk, arahan Git, Docker, Node.js, Codex, MCP dan API boleh dijalankan dalam sesi SSH yang sama.

<!-- BADGE > DOCKER HUB > VERSION (For the Badge) -->
  [dockerhub-version-ftb-img]: https://img.shields.io/docker/v/antelle/keeweb/latest?style=for-the-badge&logo=docker&logoColor=FFFFFF&logoSize=34&label=%20&color=ba5225
  [dockerhub-version-ftb-uri]: https://hub.docker.com/repository/docker/antelle/keeweb/tags

<!-- BADGE > DOCKER HUB > PULLS -->
  [dockerhub-pulls-img]: https://img.shields.io/docker/pulls/antelle/keeweb?logo=docker&logoColor=FFFFFF&label=Docker%20Pulls&color=af9a00

<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

```tsx

1. Sediakan AWS EC2
2. Sambung dari a-Shell, iSH atau terminal lain
3. Daftar public key dan pendekkan arahan SSH
4. Sambung semula Codex dengan tmux
5. Editor, file explorer dan pemindahan fail
6. Git, Node.js, npm dan npx
7. Docker dan Docker Compose
8. Pasang MCP dalam Codex
9. Panggil API daripada terminal
10. Selesaikan masalah

```

 ## 1. Sediakan AWS EC2

Dalam **AWS Console** → EC2 → Instances, pilih instance anda. Semak Public IPv4 address atau Public IPv4 DNS dan pastikan instance sedang berjalan. Dalam Security → Security groups → Inbound rules, benarkan SSH, TCP 22 daripada IP awam semasa anda, contohnya melalui pilihan My IP. Jika bertukar antara Wi-Fi, data mudah alih atau WARP, semak semula IP sumber.

```bash

|Sistem **EC2**  |Nama pengguna lazim|
|------------|-------------------|
|**Ubuntu**      |`**ubuntu**`           |
|**Amazon** **Linux**|`**ec2-user**`         |
|**Debian**      |`**admin**`            |

```

Gantikan EC2_PUBLIC_IP di semua contoh dengan IP awam atau DNS sebenar. Jika prompt menunjukkan ubuntu@ip-172-31-..., bahagian ip-172-31-... biasanya nama hos dalaman AWS. Ambil alamat awam daripada AWS Console untuk sambungan terus dari iPhone. Jika instance tiada alamat awam, gunakan kaedah yang telah disediakan untuk rangkaian peribadi, seperti EC2 Instance Connect Endpoint atau Session Manager.

Pilih cara log masuk:
```bash

*** • Sudah ada private key .pem asal AWS. Import atau salin fail itu ke aplikasi SSH anda dan sambung terus.
*** • Mahu kunci khas setiap aplikasi. Cipta kunci pada aplikasi berkenaan dan daftar fail .pub menggunakan sesi EC2 yang masih terbuka. Jika tiada sesi terbuka, gunakan akses sedia ada seperti EC2 Instance Connect atau Session Manager jika tersedia.

```
Pada sambungan pertama, SSH mungkin memaparkan cap jari hos. Bandingkan dengan cap jari instance melalui AWS sebelum terima. Panduan SSH AWS · Pilihan sambungan EC2

## 2. Sambung dari iPhone atau komputer

### a-Shell pada iPhone 

*** Jalankan dalam a-Shell pada iPhone. a-Shell menyimpan kunci dan konfigurasi di ~/Documents/.ssh. Semak dahulu kandungan folder itu jika pernah mencipta kunci.
```bash

ssh -V
mkdir -p ~/Documents/.ssh
chmod 700 ~/Documents/.ssh
ls -la ~/Documents/.ssh

```

## Pilihan A — cipta kunci a-Shell. 

Jika fail bernama sama sudah ada, batalkan dan pilih nama lain. Masukkan passphrase apabila diminta.
```bash
ssh-keygen -t ed25519 -C "iphone-a-shell-ec2" -f ~/Documents/.ssh/ec2_ashell
cat ~/Documents/.ssh/ec2_ashell.pub

```

*** Salin satu baris bermula dengan ssh-ed25519, daftar ikut langkah 3, kemudian jalankan:
```bash
ssh -o IdentitiesOnly=yes -i ~/Documents/.ssh/ec2_ashell ubuntu@EC2_PUBLIC_IP

```

## Pilihan B — guna fail .pem. Dalam aplikasi Files → On My iPhone → a-Shell, letak fail sebagai ec2.pem. Kemudian jalankan:
```bash
mv ~/Documents/ec2.pem ~/Documents/.ssh/ec2.pem
chmod 600 ~/Documents/.ssh/ec2.pem
ssh -o IdentitiesOnly=yes -i ~/Documents/.ssh/ec2.pem ubuntu@EC2_PUBLIC_IP

```

Dokumentasi a-Shell · Lokasi fail SSH a-Shell

## iSH Shell pada iPhone

## Jalankan dalam iSH pada iPhone.
iSH menggunakan Alpine Linux. Pasang klien SSH melalui apk.
```bash

apk update
apk add openssh-client
ssh -V
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ls -la ~/.ssh

```

## Pilihan A — cipta kunci iSH. Pilih nama lain jika fail bernama sama sudah ada.
```bash

ssh-keygen -t ed25519 -C "iphone-ish-ec2" -f ~/.ssh/ec2_ish
cat ~/.ssh/ec2_ish.pub

```

## Salin satu baris public key, daftar ikut langkah 3, kemudian sambung:
```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/ec2_ish ubuntu@EC2_PUBLIC_IP

```

## Pilihan B — guna fail .pem. Dalam aplikasi Files, salin fail ke lokasi iSH pada aras atas sistem fail. Aktifkan lokasi itu di Browse → … → Edit jika perlu. Contoh berikut mengandaikan fail kelihatan sebagai /ec2.pem dalam iSH.
```bash

ls -l /ec2.pem
mv /ec2.pem ~/.ssh/ec2.pem
chmod 600 ~/.ssh/ec2.pem
ssh -o IdentitiesOnly=yes -i ~/.ssh/ec2.pem ubuntu@EC2_PUBLIC_IP

```

##### Wiki iSH

*** xTerminal, Termius dan Blink Shell pada iPhone
```bash
|Aplikasi       |Cara sambung                                                                                                                                                                                   |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**xTerminal**  |Tambah sambungan SSH. Isi host dengan IP awam atau DNS EC2, port `22`, pengguna `ubuntu`, dan pilih private key yang sepadan. Simpan dan tekan sambung. Nama menu boleh berbeza mengikut versi.|
|**Termius**    |Dalam bahagian Keys atau Keychain, import `.pem` atau cipta kunci baharu. Tambah entri dalam Hosts, isi host, port dan pengguna, kemudian pilih kunci tersebut.                                |
|**Blink Shell**|Taip `config`. Dalam Keys, import atau cipta kunci. Dalam Hosts, simpan hos dengan alias `ec2` dan pilih kunci. Kemudian taip `ssh ec2`.                                                       |

```

## Jika cipta kunci baharu dalam aplikasi, eksport public key dan ikut langkah 3 sebelum sambung. Simpan private key pada peranti atau dalam stor kunci aplikasi. Tampal hanya public key pada EC2.

*** xTerminal · Termius · Kunci Blink · Hos Blink
```bash
Linux, macOS dan Windows

Linux Ubuntu/Debian, jika ssh belum ada:

sudo apt update
sudo apt install openssh-client

Linux atau macOS, jika fail ec2.pem berada dalam folder semasa:

chmod 600 ./ec2.pem
ssh -o IdentitiesOnly=yes -i ./ec2.pem ubuntu@EC2_PUBLIC_IP

Windows PowerShell, jika fail berada dalam folder Downloads:

ssh -V
ssh -o IdentitiesOnly=yes -i "$env:USERPROFILE\Downloads\ec2.pem" ubuntu@EC2_PUBLIC_IP

Jika Windows tidak kenal arahan ssh, pasang OpenSSH Client melalui Optional Features. Jika muncul ralat permission pada fail, semak arahan Windows dalam prasyarat sambungan AWS.

```

## 3. Daftar public key dan pendekkan arahan SSH

*** Tambah kunci pada EC2

```bash
Jalankan dalam terminal yang sudah tersambung ke EC2, sebagai pengguna yang akan digunakan untuk log masuk, contohnya ubuntu. Biarkan sesi itu terbuka sementara menguji sambungan baharu.

whoami
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
nano ~/.ssh/authorized_keys

Dalam Nano, pergi ke baris kosong di hujung fail. Tampal satu baris lengkap daripada fail .pub. Kekalkan entri sedia ada. Tekan Ctrl+O → Enter → Ctrl+X. Jika Nano tiada, gunakan vi ~/.ssh/authorized_keys.

Uji daripada tab kedua pada iPhone. Selepas masuk, semak whoami dan hostname. Daftar public key daripada setiap aplikasi pada barisnya sendiri. Kunci kekal boleh digunakan selagi public key masih dibenarkan pada EC2 dan anda masih mempunyai private key yang sepadan. Sambungan yang terputus tetap perlu dibuka semula.

Guna alias ssh ec2

Edit fail pada peranti anda, bukan dalam sesi EC2. Untuk iSH atau Linux/macOS, buka ~/.ssh/config dengan vi atau nano. Untuk a-Shell, buka vim ~/Documents/.ssh/config. Tambah blok berikut. Jika sudah ada Host ec2, kemas kini blok itu.

Host ec2
    HostName EC2_PUBLIC_IP
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/ec2_ish
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3

Tukar IdentityFile mengikut aplikasi. Untuk a-Shell, gunakan ~/Documents/.ssh/ec2_ashell. Untuk fail AWS, gunakan laluan private key ec2.pem yang anda simpan. Di Linux, macOS atau iSH, kemas kini permission dengan chmod 600 ~/.ssh/config. Di a-Shell, gunakan chmod 600 ~/Documents/.ssh/config.

ssh ec2

Interval tersebut menghantar mesej SSH supaya sambungan boleh mengesan rangkaian yang terputus. Untuk kekalkan kerja apabila sesi SSH terputus, gunakan tmux di EC2.

4. Sambung semula Codex dengan tmux

Selepas masuk EC2 Ubuntu, pasang tmux dan semak sama ada Codex sudah ada.

sudo apt update
sudo apt install tmux
codex --version

Jika Codex belum dipasang, pasang Node.js ikut langkah 6. Kemudian, sebagai pengguna biasa:

npm install -g @openai/codex
codex login --device-auth
codex login status

Ikut pautan dan kod log masuk yang dipaparkan. Jika diminta, aktifkan device code authentication dalam tetapan keselamatan ChatGPT dan cuba lagi.

Masuk ke folder projek. Contoh ini gunakan ~/duitjom dan mengandaikan folder itu sudah wujud.

cd ~/duitjom && tmux new -A -s codex

Jika tmux memaparkan prompt biasa di dalam sesi itu, jalankan codex. Untuk tinggalkan sesi berjalan, tekan Ctrl+B, lepaskan, kemudian tekan D. Jika iPhone putus talian, masuk SSH semula dan jalankan:

tmux ls
tmux attach -t codex

Jika tmux masih ada tetapi proses Codex sudah ditutup, jalankan codex resume untuk pilih sesi terdahulu. tmux melindungi sesi daripada putus SSH. Jika EC2 reboot, buka sesi tmux baharu dan guna codex resume apabila sejarah sesi tersedia pada cakera.

Dokumentasi Codex CLI · Pemasangan Codex · Manual tmux

```

## 5. Editor, file explorer dan pemindahan fail

*** Dalam EC2 Ubuntu, pasang alat asas yang anda perlukan:
```bash
sudo apt update
sudo apt install nano vim mc tree git curl jq ca-certificates

|Command                                  |Kegunaan                                                                                                                                     |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
|`pwd`                                    |Paparkan lokasi folder semasa.                                                                                                               |
|`ls -lah`                                |Senaraikan fail, termasuk fail tersembunyi, dengan saiz yang mudah dibaca.                                                                   |
|`cd ~/duitjom`                           |Masuk folder projek DuitJom jika sudah wujud.                                                                                                |
|`cd ..`                                  |Naik satu aras.                                                                                                                              |
|`mkdir -p projek-baru`                   |Cipta folder jika belum ada.                                                                                                                 |
|`tree -L 2`                              |Paparkan struktur dua aras.                                                                                                                  |
|`find . -maxdepth 3 -name 'package.json'`|Cari fail dalam tiga aras dari lokasi semasa.                                                                                                |
|`less README.md`                         |Baca fail. Tekan `q` untuk keluar.                                                                                                           |
|`nano README.md`                         |Edit fail. Simpan dengan `Ctrl+O`, Enter, kemudian `Ctrl+X`.                                                                                 |
|`vim README.md`                          |Edit dengan Vim. Tekan `i` untuk menaip, Esc kemudian `:wq` untuk simpan dan keluar.                                                         |
|`mc`                                     |Buka Midnight Commander, file explorer dua panel dalam terminal. Anak panah dan Enter untuk navigasi, F10 atau Escape diikuti 0 untuk keluar.|
|`command -v node`                        |Semak lokasi suatu arahan.                                                                                                                   |
|`cat /etc/os-release`                    |Semak jenis Linux dalam sesi semasa.                                                                                                         |

File explorer tempatan. Dalam a-Shell, taip pickFolder untuk pilih folder dalam iOS Files. Untuk edit fail tempatan, guna vim nama-fail. Dalam iSH, boleh pasang utiliti tempatan dengan apk add nano vim mc tree. Pada komputer, open . membuka Finder di macOS dan explorer.exe . membuka Explorer di Windows. Pada EC2 tanpa desktop, guna mc atau SFTP.

Pindahkan fail. Jalankan pada peranti yang mempunyai alias ssh ec2. Tukar nama fail dan laluan mengikut projek. Dalam app SSH yang ada pelayar SFTP, anda boleh guna host, pengguna dan kunci yang sama.

# Muat naik fail tempatan ke folder home pengguna EC2.
scp ./nota.txt ec2:~/nota.txt

# Muat turun README projek ke folder tempatan.
scp ec2:~/duitjom/README.md ./README-ec2.md

# Buka pelayar fail SFTP dalam terminal.
sftp ec2

|Dalam prompt `sftp>`         |Kegunaan                                        |
|-----------------------------|------------------------------------------------|
|`ls` / `cd duitjom`          |Lihat atau masuk folder di EC2.                 |
|`lls` / `lpwd`               |Lihat fail atau lokasi folder pada peranti.     |
|`get README.md README-ec2.md`|Muat turun ke nama fail tempatan yang diberikan.|
|`put nota.txt`               |Muat naik fail tempatan ke folder EC2 semasa.   |
|`bye`                        |Keluar daripada SFTP.                           |

```

## 6. Git, Node.js, npm dan npx

```bash
# Git pada EC2 Ubuntu

git --version
git config --global user.name "Nama Anda"
git config --global user.email "EMAIL_GITHUB_ANDA"

# Dalam folder repo sedia ada, contohnya ~/duitjom.
git status -sb
git remote -v
git branch --show-current
git log --oneline -n 5
git diff
git fetch origin
git pull --ff-only

Untuk clone repo baharu, salin URL melalui butang Code di GitHub. Pilih nama folder yang belum wujud. Untuk repo peribadi, akses GitHub perlu disediakan pada komputer atau EC2 yang menjalankan Git.

git clone https://github.com/PEMILIK/REPO.git projek-saya
cd projek-saya

Contoh buat branch, stage satu fail yang sudah diedit, dan push branch:

git switch -c kemas-kini-readme
git add README.md
git diff --cached
git commit -m "Kemas kini README"
git push -u origin kemas-kini-readme

Pasang Node.js melalui nvm

Pada EC2 Ubuntu, sebagai pengguna biasa. Contoh menggunakan nvm v0.42.0. Pasang Node LTS untuk projek baharu. Jika projek ada .nvmrc atau menetapkan versi dalam package.json, gunakan versi projek.

sudo apt update
sudo apt install git curl ca-certificates
curl -fSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh -o /tmp/nvm-install-v0.42.0.sh
less /tmp/nvm-install-v0.42.0.sh
bash /tmp/nvm-install-v0.42.0.sh
export NVM_DIR="${XDG_CONFIG_HOME:+$XDG_CONFIG_HOME/nvm}"
export NVM_DIR="${NVM_DIR:-$HOME/.nvm}"
. "$NVM_DIR/nvm.sh"
nvm install --lts
node -v
npm -v
npx -v

Keluar daripada less dengan q sebelum sambung. Jika repo ada .nvmrc, masuk ke folder repo dan jalankan nvm install diikuti nvm use.

|Command dalam folder projek         |Kegunaan                                                                   |
|------------------------------------|---------------------------------------------------------------------------|
|`node app.js`                       |Jalankan fail JavaScript.                                                  |
|`npm install`                       |Pasang dependensi berdasarkan konfigurasi projek.                          |
|`npm ci`                            |Pasang daripada `package-lock.json` yang sepadan. Lazim digunakan untuk CI.|
|`npm install lucide-vue-next`       |Tambah pakej ikon untuk projek Vue.                                        |
|`npm run`                           |Senaraikan skrip projek.                                                   |
|`npm run dev`                       |Jalankan skrip pembangunan jika tersedia.                                  |
|`npm run build`                     |Bina projek jika skrip tersedia.                                           |
|`npm test`                          |Jalankan skrip ujian jika tersedia.                                        |
|`npm exec -- vite --version`        |Semak versi Vite bagi projek yang memasangnya.                             |
|`npx create-vite@latest projek-demo`|Jalankan alat penjana projek Vite. Ikut pilihan yang dipaparkan.           |

# Semak nama penerbit sebelum melaksanakan pakej dengan npx, terutamanya apabila menggunakan -y yang melangkau prompt pemasangan.

# nvm · Dokumentasi npx · Git

```

## 7. Docker dan Docker Compose

# Jalankan pada EC2 Ubuntu. Jika sudo docker info dan sudo docker compose version sudah berjaya, terus ke bahagian penggunaan. Arahan pemasangan ini untuk Ubuntu yang belum ada Docker Engine. Untuk pemasangan sedia ada yang menggunakan pakej distro atau menjalankan container, semak panduan migrasi pakej sebelum menukar repositori.
```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

docker_ubuntu_suite="$(. /etc/os-release && printf '%s' "${UBUNTU_CODENAME:-$VERSION_CODENAME}")"
docker_ubuntu_arch="$(dpkg --print-architecture)"
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $docker_ubuntu_suite
Components: stable
Architectures: $docker_ubuntu_arch
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version

Penggunaan harian

|Command pada EC2                           |Kegunaan                                                    |
|-------------------------------------------|------------------------------------------------------------|
|`sudo docker ps`                           |Senarai container yang berjalan.                            |
|`sudo docker ps -a`                        |Senarai semua container termasuk yang berhenti.             |
|`sudo docker images`                       |Senarai image tempatan.                                     |
|`sudo docker logs --tail 50 NAMA_CONTAINER`|Baca 50 baris log terakhir container.                       |
|`sudo docker exec -it NAMA_CONTAINER sh`   |Buka shell dalam container yang mempunyai `sh`.             |
|`sudo docker compose config --quiet`       |Semak sah atau tidak konfigurasi Compose.                   |
|`sudo docker compose up -d --build`        |Bina dan hidupkan perkhidmatan Compose di latar belakang.   |
|`sudo docker compose ps`                   |Semak status perkhidmatan.                                  |
|`sudo docker compose logs --tail 50 -f`    |Ikuti log. Tekan `Ctrl+C` untuk keluar daripada paparan log.|
|`sudo docker compose stop`                 |Hentikan perkhidmatan Compose.                              |

Jalankan arahan Compose dari folder yang mengandungi compose.yaml atau docker-compose.yml. Semak port yang akan diterbitkan oleh fail Compose sebelum memulakan perkhidmatan pada EC2 yang boleh dicapai melalui internet.

Docker Engine untuk Ubuntu · Rujukan Docker Compose

```

## 8. Pasang MCP dalam Codex

*** Jalankan pada mesin yang menjalankan Codex. Jika Codex berjalan dalam tmux di EC2, tambah pelayan MCP di EC2 menggunakan akaun Unix yang sama. MCP menyambungkan Codex kepada alat atau data daripada pelayan yang anda daftarkan.
```bash
Pilihan A — MCP melalui STDIO

Contoh ini mendaftarkan Context7 untuk rujukan dokumentasi. Ia menggunakan Node.js dan npx. Argumen selepas -- ialah arahan pelancar yang akan dijalankan oleh Codex.

node -v
npx -v
codex mcp add context7 -- npx -y @upstash/context7-mcp
codex mcp list
codex mcp get context7

Pilihan B — MCP melalui Streamable HTTP

Gantikan URL contoh dengan endpoint MCP rasmi daripada penyedia. Contoh di bawah mengandaikan penyedia menggunakan OAuth. Jika penyedia menggunakan token, ikut contoh TOML berasingan.

codex mcp add penyedia --url https://mcp.example.com/mcp
codex mcp login penyedia
codex mcp get penyedia

Untuk server yang menggunakan bearer token, buka ~/.codex/config.toml dan tambah blok berikut tanpa menduplikasi entri MCP dengan nama yang sama:

[mcp_servers.penyedia_token]
url = "https://mcp.example.com/mcp"
bearer_token_env_var = "MCP_SERVICE_TOKEN"

Masukkan token ke dalam persekitaran shell di dalam tmux sebelum memulakan Codex. Contoh berikut menggunakan Bash.

read -rsp 'Token MCP: ' MCP_SERVICE_TOKEN
printf '\n'
export MCP_SERVICE_TOKEN
codex

Dalam Codex, taip /mcp untuk semak alat yang dimuatkan. Jika Codex sudah terbuka semasa konfigurasi diedit, buka semula Codex agar ia membaca konfigurasi terbaru. Buang entri contoh dengan codex mcp remove context7 jika selesai menggunakannya. Simpan token di luar repo dan gunakan kebenaran minimum yang diperlukan oleh pelayan MCP.

Dokumentasi MCP untuk Codex · Rujukan arahan Codex

```

### 9. Panggil API daripada terminal

# Panggilan REST dengan curl dan jq

*** Contoh GET awam. Jalankan pada EC2 atau terminal yang mempunyai curl dan jq. Pada iSH, pasang dengan apk add curl jq jika diperlukan.
```bash
curl -fsSL 'https://api.github.com/repos/openai/codex' | jq '{full_name, default_branch}'

```

# Contoh GET dengan token. Contoh Bash ini membaca token GitHub tanpa memaparkannya semasa ditaip. Token dihantar ke curl melalui stdin.
```bash
read -rsp 'Token GitHub: ' GITHUB_API_TOKEN
printf '\n'
printf 'header = "Authorization: Bearer %s"\n' "$GITHUB_API_TOKEN" |
  curl --config - --fail-with-body --silent --show-error \
    --header 'Accept: application/vnd.github+json' \
    https://api.github.com/user
unset GITHUB_API_TOKEN

Contoh POST JSON. Jalankan hanya selepas menukar URL kepada endpoint ujian milik anda. Semak dokumentasi penyedia untuk format JSON dan autentikasi. POST boleh mencipta atau mengubah rekod.

curl --fail-with-body --silent --show-error \
  --request POST 'https://api.example.com/v1/records' \
  --header 'Content-Type: application/json' \
  --data '{"name":"contoh"}'

CLI khusus GitHub dan AWS

|CLI                   |Mulakan                                                                                                                                                                                                                                                       |Contoh                                                                                                      |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
|**GitHub CLI (`gh`)** |[Pasang GitHub CLI](https://github.com/cli/cli/blob/trunk/docs/install_linux.md), kemudian `gh auth login --hostname github.com --web`.                                                                                                                       |`gh auth status` untuk semak akaun. `gh api user --jq .login` untuk panggil API GitHub menggunakan sesi itu.|
|**AWS CLI v2 (`aws`)**|[Pasang AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). Pada EC2, guna IAM role yang sudah dilampirkan jika tersedia. Untuk akaun organisasi dengan IAM Identity Center, guna `aws configure sso --profile kerja`.|`aws sts get-caller-identity` untuk semak identiti. Tambah `--profile kerja` jika menggunakan profil SSO.   |

Contoh penggunaan AWS CLI selepas pengesahan. Tukar rantau jika EC2 anda berada di lokasi lain. Arahan senarai ini memerlukan kebenaran ec2:DescribeInstances.

aws --version
aws sts get-caller-identity
aws ec2 describe-instances --region ap-southeast-1 \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' \
  --output table

GitHub CLI dan AWS CLI menggunakan mekanisme pengesahan penyedia masing-masing. Untuk REST API lain, ikut nama header, kaedah pengesahan dan endpoint yang diberikan oleh penyedia.

API pengguna GitHub · GitHub CLI · IAM role dalam AWS CLI

```

## 10. Selesaikan masalah
```bash
|Gejala                                  |Semak                                                                                                                                                                  |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`Permission denied (publickey)`         |Semak pengguna AMI, nilai `IdentityFile`, dan sama ada public key sepadan ada dalam `authorized_keys` pengguna tersebut. Guna `ssh -v ec2` jika alias sudah disediakan.|
|`Connection timed out`                  |Semak instance berjalan, IP atau DNS awam tepat, dan inbound TCP 22 membenarkan IP awam semasa anda.                                                                   |
|`UNPROTECTED PRIVATE KEY FILE`          |Jalankan `chmod 600` pada private key yang digunakan di Unix. Untuk PowerShell, laraskan permission fail melalui Windows.                                              |
|`REMOTE HOST IDENTIFICATION HAS CHANGED`|Semak sama ada instance diganti atau alamat dipindahkan. Sahkan cap jari hos baharu melalui AWS sebelum mengemas kini rekod hos pada klien.                            |
|`tmux: no server running`               |Semak anda berada pada EC2 dan pengguna Unix yang betul. Jika sesi sudah tiada, cipta semula dengan `tmux new -A -s codex`.                                            |
|`nvm: command not found`                |Buka semula shell atau muatkan `nvm.sh` menggunakan blok pemasangan nvm.                                                                                               |
|`docker: permission denied`             |Cuba `sudo docker info` dan semak fungsi daemon dengan `sudo systemctl status docker`.                                                                                 |
|`401` / `403` daripada API              |Untuk `401`, semak autentikasi dan token. Untuk `403`, semak skop, polisi akses atau had yang dilaporkan oleh penyedia.                                                |

Semak masalah sambungan EC2
```
Ikon bersumber daripada projek iSH, projek a-Shell, Wikimedia Commons dan Devicon. Paparan ikon bergantung pada sokongan imej luaran dalam pembaca Markdown.


##################

<div align="center">
<h6>Password Manager</h6>
<h1>KeeWeb Password Manager🔑</h1>

<br />

<p>
KeeWeb is a browser and desktop password manager which is capable of opening up existing KeePass database `kdbx` files, or creating new vaults to store your important credentials in.
</p>

<p align="center"><img style="width: 80%;text-align: center;" src="img/screenshot.png"></p>

<br />
<br />

</div>

<div align="center">

<!-- prettier-ignore-start -->
[![Version][github-version-img]][github-version-uri]
[![Tests][github-tests-img]][github-tests-uri]
[![Downloads][github-downloads-img]][github-downloads-uri]
[![Size][github-size-img]][github-size-img]
[![Last Commit][github-commit-img]][github-commit-img]
[![Contributors][contribs-all-img]](#contributors-)
<!-- prettier-ignore-end -->

</div>

<br />

---

<br />

- [About](#about)
  - [Quick Links](#quick-links)
- [Self-hosting](#self-hosting)
  - [Docker](#docker)
    - [Images](#images)
    - [Docker Run](#docker-run)
    - [Docker Compose](#docker-compose)
    - [Traefik Integration](#traefik-integration)
      - [Labels](#labels)
      - [Dynamic.yml](#dynamicyml)
      - [Static.yml](#staticyml)
        - [Providers](#providers)
        - [certificatesResolvers](#certificatesresolvers)
        - [entryPoints (Normal)](#entrypoints-normal)
        - [entryPoints (Cloudflare)](#entrypoints-cloudflare)
    - [Authentik Integration](#authentik-integration)
      - [Labels](#labels-1)
      - [Dynamic.yml](#dynamicyml-1)
  - [Env \& Volumes](#env--volumes)
    - [Env Variables](#env-variables)
    - [Volumes](#volumes)
  - [Dropbox Support](#dropbox-support)
- [Build From Source](#build-from-source)
  - [Platform: Windows](#platform-windows)
    - [Using Grunt](#using-grunt)
    - [Using NPM](#using-npm)
  - [Platform: Linux](#platform-linux)
    - [Using Grunt](#using-grunt-1)
    - [Using NPM](#using-npm-1)
  - [Platform: MacOS](#platform-macos)
    - [Using Grunt](#using-grunt-2)
    - [Using NPM](#using-npm-2)
- [Donations](#donations)
- [Contributors ✨](#contributors-)

<br />

---

<br />

## About

**KeeWeb** is a password manager which supports managing `kdbx` files created by other applications such as KeePass, KeePassXC, etc. You choose the platform you wish to run; as KeeWeb supports being installed and ran as either a Desktop application, or in your web-browser.

<br />

With support for Linux, Windows, and MacOS, we give you the tools to seamlessly manage your most important credentials across multiple applications and platforms.

<br />

Decide how you want to save your credential vault, KeeWeb supports saving your database as a local file, or you can store your password vault with some of the most popular cloud services such as Dropbox, Google Drive, and Microsoft OneDrive.

<br />

### Quick Links

Review some of our most important links below to learn more about KeeWeb and who we are:

<br />

| Topic | Links | Description |
| --- | --- | --- |
| **Apps** | [Web](https://app.keeweb.info/), [Desktop](https://github.com/keeweb/keeweb/releases/latest) | Try out our application |
| **Demos** | [Web](https://app.keeweb.info/), [Beta](https://beta.keeweb.info ) | Test our stable and beta releases of Keeweb |
| **Services** | [Favicon Grabber](https://services.keeweb.info/favicon) | Services integrated within Keeweb |
| **Branches** | [docker/alpine-base](https://github.com/keeweb/keeweb/tree/docker/alpine-base), [docker/keeweb](https://github.com/keeweb/keeweb/tree/docker/keeweb) | Important branches related to our project |
| **Timeline** | [Release Notes](release-notes.md), [TODO](https://github.com/keeweb/keeweb/wiki/TODO) | See what we're planning |
| **On one page** | [Features](https://keeweb.info/#features), [FAQ](https://github.com/keeweb/keeweb/wiki/FAQ) | Information about Keeweb development |
| **Website** | [keeweb.info](https://keeweb.info) | Visit our official website |
| **Social** | [kee_web](https://twitter.com/kee_web) | Check us out on our social media |
| **Donate** | [OpenCollective](https://opencollective.com/keeweb#support), [GitHub](https://github.com/sponsors/antelle) | Help keep us going |

<br />

---

<br />

## Self-hosting

Want to self-host your copy of KeeWeb? Everything you need to host this app on your server is provided within the package. KeeWeb itself is a single HTML file combined with a service worker (optionally; for offline access).

You can download the latest distribution files from **[gh-pages](https://github.com/keeweb/keeweb/archive/gh-pages.zip)** branch.

<br />

### Docker

If you wish to host Keeweb within a Docker container, we provide pre-built images that you can pull into your environment. This section explains how to run Keeweb using `docker run`, or by setting up a `docker-compose.yml` file.

<br />

> [!NOTE]
> For a full set of Docker instructions, visit our **[docker/keeweb readme](https://github.com/keeweb/keeweb/tree/docker/keeweb)**

<br />

#### Images
Use any of the following images in your `📄 docker-compose.yml` or `run` command:

<br />

| Service | Version | Image Link |
| --- | --- | --- |
| `Docker Hub` | [![Docker Version][dockerhub-version-ftb-img]][dockerhub-version-ftb-uri] | `🔖 keeweb/keeweb:latest` <br /> `🔖 keeweb/keeweb:1.19.0` <br /> `🔖 keeweb/keeweb:1.19.0-amd64` <br /> `🔖 keeweb/keeweb:1.19.0-arm64` <br /> `🔖 keeweb/keeweb:development` <br /> `🔖 keeweb/keeweb:development-amd64` <br /> `🔖 keeweb/keeweb:development-arm64` |
| `Github` | [![Github Version][github-version-ftb-img]][github-version-ftb-uri] | `🔖 ghcr.io/keeweb/keeweb:latest` <br /> `🔖 ghcr.io/keeweb/keeweb:1.19.0` <br /> `🔖 ghcr.io/keeweb/keeweb:1.19.0-amd64` <br /> `🔖 ghcr.io/keeweb/keeweb:1.19.0-arm64` <br /> `🔖 ghcr.io/keeweb/keeweb:development` <br /> `🔖 ghcr.io/keeweb/keeweb:development-amd64` <br /> `🔖 ghcr.io/keeweb/keeweb:development-arm64` |

<br />

#### Docker Run
If you wish to use `docker run`; use the following command:

```shell
docker run -d --restart=unless-stopped -p 443:443 --name keeweb -v ${PWD}/keeweb:/config ghcr.io/keeweb/keeweb:latest
```

<br />

#### Docker Compose
For users wishing to use `docker compose`, create a new `docker-compose.yml` with the following:

```yml
services:
    keeweb:
        container_name: keeweb
        image: ghcr.io/keeweb/keeweb:latest       # Github image
      # image: keeweb/keeweb:latest               # Dockerhub image
        restart: unless-stopped
        volumes:
            - ./keeweb:/config
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
```

<br />

<br />

#### Traefik Integration
You can put this container behind Traefik if you want to use a reverse proxy and let Traefik handle the SSL certificate management.

<br />

> [!NOTE]
> These steps are **optional**. 
> 
> If you do not use Traefik, you can skip this section of steps. This is only for users who wish to put this container behind Traefik.
>
> If you do not wish to use Traefik, remember that if you make your Keeweb container public facing, you will need to utilize a service such as **[certbot/lets encrypt](https://phoenixnap.com/kb/letsencrypt-docker)** to generate SSL certificates.

<br />

Our first step is to tell Traefik about our Keeweb container. We highly recommend you utilize a Traefik **[dynamic file](#dynamicyml)**, instead of **[labels](#labels)**. Using a dynamic file allows for automatic refreshing without the need to restart Traefik when a change is made.

If you decide to use **[labels](#labels)** instead of a **[dynamic file](#dynamicyml)**, any changes you want to make to your labels will require a restart of Traefik.

<br />

We will be setting up the following:

- A `middleware` to re-direct http to https
- A `route` to access Keeweb via http (optional)
- A `route` to access Keeweb via https (secure)
- A `service` to tell Traefik how to access your Keeweb container
- A `resolver` so that Traefik can generate and apply a wildcard SSL certificate

<br />

##### Labels

To add Keeweb to Traefik, you will need to open your `docker-compose.yml` and apply the following labels to your Keeweb container. Ensure you change `domain.lan` to your actual domain name.

```yml
services:
    keeweb:
        container_name: keeweb
        image: ghcr.io/keeweb/keeweb:latest       # Github image
      # image: keeweb/keeweb:latest               # Dockerhub image
        restart: unless-stopped
        volumes:
            - ./keeweb:/config
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
        labels:

          #   General
          - traefik.enable=true

          #   Router > http
          - traefik.http.routers.keeweb-http.rule=Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
          - traefik.http.routers.keeweb-http.service=keeweb
          - traefik.http.routers.keeweb-http.entrypoints=http
          - traefik.http.routers.keeweb-http.middlewares=https-redirect@file

          #   Router > https
          - traefik.http.routers.keeweb-https.rule=Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
          - traefik.http.routers.keeweb-https.service=keeweb
          - traefik.http.routers.keeweb-https.entrypoints=https
          - traefik.http.routers.keeweb-https.tls=true
          - traefik.http.routers.keeweb-https.tls.certresolver=cloudflare
          - traefik.http.routers.keeweb-https.tls.domains[0].main=domain.lan
          - traefik.http.routers.keeweb-https.tls.domains[0].sans=*.domain.lan

          #   Load Balancer
          - traefik.http.services.keeweb.loadbalancer.server.port=443
          - traefik.http.services.keeweb.loadbalancer.server.scheme=https
```

<br />

After you've added the labels above, skip the [dynamic.yml](#dynamicyml) section and go straight to the **[static.yml](#staticyml)** section.

<br />
<br />

##### Dynamic.yml

If you decide to not use **[labels](#labels)** and want to use a dynamic file, you will first need to create your dynamic file. the Traefik dynamic file is usually named `dynamic.yml`. We need to add a new `middleware`, `router`, and `service` to our Traefik dynamic file so that it knows about our new Keeweb container and where it is.

```yml
http:
    middlewares:
        https-redirect:
            redirectScheme:
                scheme: "https"
                permanent: true

    routers:
        keeweb-http:
            service: keeweb
            rule: Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
            entryPoints:
                - http
            middlewares:
                - https-redirect@file

        keeweb-https:
            service: keeweb
            rule: Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
            entryPoints:
                - https
            tls:
                certResolver: cloudflare
                domains:
                    - main: "domain.lan"
                      sans:
                          - "*.domain.lan"

    services:
        keeweb:
            loadBalancer:
                servers:
                    - url: "https://keeweb:443"
```

<br />

##### Static.yml
These entries will go in your Traefik `static.yml` file. Any changes made to this file requires that you restart Traefik afterward.

<br />

###### Providers

> [!NOTE]
> This step is only for users who opted to use the **[dynamic file](#dynamicyml)** method.
>
> Users who opted to use [labels](#labels) can skip to the section **[certificatesResolvers](#certificatesresolvers)**

<br />

Ensure you add the following new section to your `static.yml`:

<br />

```yml
providers:
    docker:
        endpoint: "unix:///var/run/docker.sock"
        exposedByDefault: false
        network: traefik
        watch: true
    file:
        filename: "/etc/traefik/dynamic.yml"
        watch: true
```

<br />

The code above is what enables the use of a **[dynamic file](#dynamicyml)** instead of labels. Change `/etc/traefik/dynamic.yml` if you are placing your dynamic file in a different location. This path is relative to inside the container, not your host machine mounted volume path. Traefik keeps most files in the `/etc/traefik/` folder.

<br />

After you add the above, open your Traefik's `docker-compose.yml` file and mount a new volume so that Traefik knows where your new dynamic file is:

```yml
    traefik:
        container_name: traefik
        image: traefik:latest
        restart: unless-stopped
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock:ro
            - /etc/localtime:/etc/localtime:ro
            - ./config/traefik.yml:/etc/traefik/traefik.yml:ro
            - ./config/dynamic.yml:/etc/traefik/dynamic.yml:ro
```

<br />

You must ensure you add a new volume like shown above:

- `/config/dynamic.yml:/etc/traefik/dynamic.yml:ro`

<br />

On your host machine, make sure you place the `dynamic.yml` file in a sub-folder called **config**, which should be inside the same folder where your Traefik's `docker-compose.yml` file is. If you want to change this location, ensure you change the mounted volume path above.

<br />

After you have completed this, proceed to the section **[certificatesResolvers](#certificatesresolvers)**.

<br />

###### certificatesResolvers

> [!NOTE]
> This step is required no matter which option you picked above, both for **[dynamic file](#dynamicyml)** setups, as well as people using **[labels](#labels)**.

<br />

Open your Traefik `static.yml` file. We need to define the `certResolver` that we added above either in your dynamic file, or label. To define the `certResolver`, we will be adding a new section labeled `certificatesResolvers`. We are going to use Cloudflare in this example, you can use whatever from the list at:

- https://doc.traefik.io/traefik/https/acme/#providers

<br />

```yml
certificatesResolvers:
    cloudflare:
        acme:
            email: youremail@address.com
            storage: /cloudflare/acme.json
            keyType: EC256
            preferredChain: 'ISRG Root X1'
            dnsChallenge:
                provider: cloudflare
                delayBeforeCheck: 15
                resolvers:
                    - "1.1.1.1:53"
                    - "1.0.0.1:53"
                disablePropagationCheck: true
```

<br />

Once you pick the DNS / SSL provider you want to use from the code above, you need to see if that provider has any special environment variables that must be set. The **[Providers Page](https://doc.traefik.io/traefik/https/acme/#providers)** lists all providers and also what env variables need set for each one.

<br />

In our example, since we are using **Cloudflare** for `dnsChallenge` -> `provider`, we must set the following environment variables:

- `CF_API_EMAIL`
- `CF_API_KEY`

<br />

Create a `.env` environment file in the same folder where your Traefik `docker-compose.yml` file is located, and add the following:

```yml
CF_API_EMAIL=yourcloudflare@email.com
CF_API_KEY=Your-Cloudflare-API-Key
```

<br />

Save the `.env` file and exit. For these environment variables to be detected by Traefik, you must give your Traefik container a restart. Until you restart Traefik, it will not be able to generate your new SSL certificates. 

You can wait and restart in a moment after you finish editing the `static.yml` file, as there are more items to add below.

<br />

###### entryPoints (Normal)
Finally, inside the Traefik `static.yml`, we need to make sure we have our `entryPoints` configured. Add the following to the Traefik `static.yml` file only if you **DON'T** have entry points set yet:

```yml
entryPoints:
    http:
        address: :80
        http:
            redirections:
                entryPoint:
                    to: https
                    scheme: https

    https:
        address: :443
        http3: {}
        http:
            tls:
                options: default
                certResolver: cloudflare
                domains:
                    - main: domain.lan
                      sans:
                          - '*.domain.lan'
```

<br />

###### entryPoints (Cloudflare)
If your website is behind Cloudflare's proxy service, you need to modify your `entryPoints` above so that you can automatically allow Cloudflare's IP addresses through. This means your entry points will look a bit different.

<br />

In the example below, we will add `forwardedHeaders` -> `trustedIPs` and add all of Cloudflare's IPs to the list which are available here:
- https://cloudflare.com/ips/

```yml
    http:
        address: :80
        forwardedHeaders:
            trustedIPs: &trustedIps
                - 103.21.244.0/22
                - 103.22.200.0/22
                - 103.31.4.0/22
                - 104.16.0.0/13
                - 104.24.0.0/14
                - 108.162.192.0/18
                - 131.0.72.0/22
                - 141.101.64.0/18
                - 162.158.0.0/15
                - 172.64.0.0/13
                - 173.245.48.0/20
                - 188.114.96.0/20
                - 190.93.240.0/20
                - 197.234.240.0/22
                - 198.41.128.0/17
                - 2400:cb00::/32
                - 2606:4700::/32
                - 2803:f800::/32
                - 2405:b500::/32
                - 2405:8100::/32
                - 2a06:98c0::/29
                - 2c0f:f248::/32
        http:
            redirections:
                entryPoint:
                    to: https
                    scheme: https

    https:
        address: :443
        http3: {}
        forwardedHeaders:
            trustedIPs: *trustedIps
        http:
            tls:
                options: default
                certResolver: cloudflare
                domains:
                    - main: domain.lan
                      sans:
                          - '*.domain.lan'
```

<br />

Save the files and then give Traefik and your Keeweb containers a restart.

<br />

<br />

#### Authentik Integration

This section will not explain how to install and set up [Authentik](https://goauthentik.io/). We are only going to cover adding Keeweb integration to Authentik.

<br />

Sign into the Authentik admin panel, go to the left-side navigation, select **Applications** -> **Providers**. Then at the top of the new page, click **Create**.

<br />

<p align="center"><img style="width: 40%;text-align: center;" src="docs/img/authentik/01.png"></p>

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/02.png"></p>

<br />

For the **provider**, select `Proxy Provider`.

<br />

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/03.png"></p>

<br />

Add the following provider values:
- **Name**: `Keeweb ForwardAuth`
- **Authentication Flow**: `default-source-authentication (Welcome to authentik!)`
- **Authorization Flow**: `default-provider-authorization-implicit-consent (Authorize Application)`

<br />

Select **Forward Auth (single application)**:
- **External Host**: `https://keeweb.domain.lan`

<br />

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/04.gif"></p>

<br />

Once finished, click **Create**. Then on the left-side menu, select **Applications** -> **Applications**. Then at the top of the new page, click **Create**.

<br />

<p align="center"><img style="width: 40%;text-align: center;" src="docs/img/authentik/05.png"></p>

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/02.png"></p>

<br />

Add the following parameters:
- **Name**: `Keeweb (Password Manager)`
- **Slug**: `keeweb`
- **Group**: `Security`
- **Provider**: `Keeweb ForwardAuth`
- **Backchannel Providers**: `None`
- **Policy Engine Mode**: `any`

<br />

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/06.png"></p>

<br />

Save, and then on the left-side menu, select **Applications** -> **Outposts**:

<br />

<p align="center"><img style="width: 40%;text-align: center;" src="docs/img/authentik/07.png"></p>

<br />

Find your **Outpost** and edit it.

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/08.png"></p>

<br />

Move `Keeweb (Password Manager)` to the right side **Selected Applications** box.

<br />

<p align="center"><img style="width: 80%;text-align: center;" src="docs/img/authentik/09.png"></p>

<br />

If you followed our [Traefik](#traefik-integration) guide above, you were shown how to add your Keeweb container to Traefik using either the **[dynamic file](#dynamicyml)** or **[labels](#labels)**. Depending on which option you picked, follow that section's guide below.

- For **label** users, go to the section [Labels](#labels-1) below.
- For **dynamic file** users, go to the section [Dynamic File](#dynamicyml-1) below.

<br />

##### Labels

Open your Keeweb's `docker-compose.yml` and modify your labels to include Authentik as a **middleware** by adding `authentik@file` to the label `traefik.http.routers.keeweb-https.middlewares`. You should have something similar to the example below:

```yml
services:
    keeweb:
        container_name: keeweb
        image: ghcr.io/keeweb/keeweb:latest       # Github image
      # image: keeweb/keeweb:latest               # Dockerhub image
        restart: unless-stopped
        volumes:
            - ./keeweb:/config
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
        labels:

          #   General
          - traefik.enable=true

          #   Router > http
          - traefik.http.routers.keeweb-http.rule=Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
          - traefik.http.routers.keeweb-http.service=keeweb
          - traefik.http.routers.keeweb-http.entrypoints=http
          - traefik.http.routers.keeweb-http.middlewares=https-redirect@file

          #   Router > https
          - traefik.http.routers.keeweb-https.rule=Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
          - traefik.http.routers.keeweb-https.service=keeweb
          - traefik.http.routers.keeweb-https.entrypoints=https
          - traefik.http.routers.keeweb-https.middlewares=authentik@file
          - traefik.http.routers.keeweb-https.tls=true
          - traefik.http.routers.keeweb-https.tls.certresolver=cloudflare
          - traefik.http.routers.keeweb-https.tls.domains[0].main=domain.lan
          - traefik.http.routers.keeweb-https.tls.domains[0].sans=*.domain.lan

          #   Load Balancer
          - traefik.http.services.keeweb.loadbalancer.server.port=443
          - traefik.http.services.keeweb.loadbalancer.server.scheme=https
```

<br />

##### Dynamic.yml

If you opted to use the [dynamic file](#dynamicyml), open your Traefik's `dynamic.yml` file and apply the `authentik@file` middleware to look something like the following:

<br />

```yml
        keeweb-https:
            service: keeweb
            rule: Host(`keeweb.localhost`) || Host(`keeweb.domain.lan`)
            entryPoints:
                - https
            middlewares:
                - authentik@file
            tls:
                certResolver: cloudflare
                domains:
                    - main: "domain.lan"
                      sans:
                          - "*.domain.lan"
```

<br />

After you've done everything above, give your **Traefik** and **Authentik** containers a restart. Once they come back up; you should be able to access `keeweb.domain.lan` and be prompted now to authenticate with Authentik. Once you authenticate, you should be re-directed to your Keeweb home screen which asks you to load a vault file.

<br />

---

<br />

### Env & Volumes
This section outlines that environment variables can be specified, and which volumes you can mount when the container is started.

<br />

#### Env Variables
The following env variables can be modified before spinning up this container:

<br />

| Env Var | Default | Description |
| --- | --- | --- |
| `PUID`        | 1000      | <sub>User ID running the container</sub> |
| `PGID`        | 1000      | <sub>Group ID running the container</sub> |
| `TZ`          | Etc/UTC   | <sub>Timezone</sub> |
| `PORT_HTTP`   | 80        | <sub>Defines the HTTP port to run on</sub> |
| `PORT_HTTPS`  | 443       | <sub>Defines the HTTPS port to run on</sub> |

<br />

#### Volumes
The following volumes can be mounted with this container:

<br />

| Volume | Description |
| ---- | ---- |
| `./keeweb:/config` | <sub>Path which stores Keeweb, nginx configs, and optional SSL certificate/keys</sub> |

<br />

By mounting the volume above, you should now have access to the following folders:
<br />

| Folder | Description |
| ---- | ---- |
| `📁 keys`   | <sub>Responsible for storing your ssl certificate `cert.crt` + key `cert.key`</sub> |
| `📁 log`    | <sub>All nginx / container logs</sub> |
| `📁 nginx`  | <sub>Contains `nginx.conf`, `resolver.conf`, `ssl.conf`, `site-confs`</sub> |
| `📁 www`    | <sub>Folder which stores the Keeweb files, images, and plugins</sub> |

<br />

### Dropbox Support

To configure Dropbox support on your self-hosted setup [view our Wiki page](https://github.com/keeweb/keeweb/wiki/Dropbox-and-GDrive).

<br />

---

<br />

## Build From Source

> [!NOTE]
> Keeweb v1.19.0+ requires a minimum of Node v20.9.0 LTS in order to build.
> If you require multiple versions of node, you can install `nvm`
>
> ```shell
> # install nvm
> wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
>
> # install node 20
> nvm install 20
>
> # switch to node 20
> nvm use 20
> ```

<br />

The easiest way to clone all KeeWeb repos is:

```bash
curl https://raw.githubusercontent.com/keeweb/keeweb/develop/dev-env.sh | bash -
```

<br />

KeeWeb can be built utilizing the **grunt commandline**. Each platform has multiple commands you can use; pick one:

<br />

### Platform: Windows

You may build KeeWeb for `Windows` by executing ONE of the following two commands provided:

<br />

#### Using Grunt

```shell
grunt dev-desktop-win32 --skip-sign
```

<br />

#### Using NPM

```shell
npm run dev-desktop-windows
```

<br />

### Platform: Linux

You may build KeeWeb for `Linux` by executing ONE of the following two commands provided:

<br />

#### Using Grunt

```shell
grunt dev-desktop-linux --skip-sign
```

<br />

#### Using NPM

```shell
npm run dev-desktop-linux
```

<br />
<br />

### Platform: MacOS

You may build KeeWeb for `MacOS` by executing ONE of the following two commands provided:

#### Using Grunt

```shell
grunt dev-desktop-darwin --skip-sign
```

#### Using NPM

```shell
npm run dev-desktop-macos
```

<br />

Once the build is complete, all (html files will be in `dist/` folder. To build KeeWeb, utilize the following commands below.

<br />

To run the desktop (electron) app without building an installer, build the app with `grunt` and then launch KeeWeb with one of the following commands:

<br />

```bash
npm run dev
npm run electron
```

<br />

To debug your build:

1. run `npm run dev`
2. open `http://localhost:8085`

<br />

Once built, the output files will be generated in `tmp`:

<br />

---

<br />

## Donations

KeeWeb is not free to develop. It takes time, requires paid code signing certificates and domains.  
You can help the project or say "thank you" with this button:  
[<img src="https://opencollective.com/keeweb/tiers/backer.svg?avatarHeight=42&width=880" alt="OpenCollective">](https://opencollective.com/keeweb#support)

<br />

You can also sponsor the developer directly [on GitHub](https://github.com/sponsors/antelle).

<br />

Please note: donation does not imply any type of service contract.

<br />

---

<br />

## Contributors ✨
We are always looking for contributors. If you feel that you can provide something useful to Keeweb or our other projects, then we'd love to review your suggestion. Before submitting your contribution, please review the following resources:

- [Pull Request Procedure](.github/PULL_REQUEST_TEMPLATE.md)
- [Contributor Policy](CONTRIBUTING.md)

<br />

Want to help but can't write code?
- Review [active questions by our community](https://github.com/keeweb/keeweb/labels/help%20wanted) and answer the ones you know.

<br />

![Alt](https://repobeats.axiom.co/api/embed/7dc2a7ce8b8a09bc63114defdc7ccb9d91bbd352.svg "Analytics image")

Want to help but can't write code?

- Review [active questions by our community](https://github.com/keeweb/keeweb/labels/help%20wanted) and answer the ones you know.
- Help [translating KeeWeb](https://keeweb.oneskyapp.com)

<br />

<div align="center">

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
[![Contributors][contribs-all-img]](#contributors-)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://gitlab.com/antelle"><img src="https://avatars.githubusercontent.com/u/633557?v=4?s=40" width="40px;" alt="Antelle"/><br /><sub><b>Antelle</b></sub></a><br /><a href="https://github.com/KeeWeb/KeeWeb/commits?author=antelle" title="Code">💻</a> <a href="#projectManagement-antelle" title="Project Management">📆</a> <a href="#fundingFinding-antelle" title="Funding Finding">🔍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://gitlab.com/Aetherinox"><img src="https://avatars.githubusercontent.com/u/118329232?v=4?s=40" width="40px;" alt="Aetherinox"/><br /><sub><b>Aetherinox</b></sub></a><br /><a href="https://github.com/KeeWeb/KeeWeb/commits?author=Aetherinox" title="Code">💻</a> <a href="#projectManagement-Aetherinox" title="Project Management">📆</a> <a href="#fundingFinding-Aetherinox" title="Funding Finding">🔍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://gitlab.com/HarlemSquirrel"><img src="https://avatars.githubusercontent.com/u/6445815?v=4?s=40" width="40px;" alt="HarlemSquirrel"/><br /><sub><b>HarlemSquirrel</b></sub></a><br /><a href="https://github.com/KeeWeb/KeeWeb/commits?author=HarlemSquirrel" title="Code">💻</a> <a href="#projectManagement-HarlemSquirrel" title="Project Management">📆</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

<br />
<br />

---

<br />

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->

<!-- BADGE > GENERAL -->
  [general-npmjs-uri]: https://npmjs.com
  [general-nodejs-uri]: https://nodejs.org
  [general-npmtrends-uri]: http://npmtrends.com/keeweb

<!-- BADGE > VERSION > GITHUB -->
  [github-version-img]: https://img.shields.io/github/v/tag/keeweb/keeweb?logo=GitHub&label=Version&color=ba5225
  [github-version-uri]: https://github.com/keeweb/keeweb/releases

<!-- BADGE > VERSION > GITHUB (For the Badge) -->
  [github-version-ftb-img]: https://img.shields.io/github/v/tag/keeweb/keeweb?style=for-the-badge&logo=github&logoColor=FFFFFF&logoSize=34&label=%20&color=ba5225
  [github-version-ftb-uri]: https://github.com/keeweb/keeweb/releases

<!-- BADGE > VERSION > NPMJS -->
  [npm-version-img]: https://img.shields.io/npm/v/keeweb?logo=npm&label=Version&color=ba5225
  [npm-version-uri]: https://npmjs.com/package/keeweb

<!-- BADGE > VERSION > PYPI -->
  [pypi-version-img]: https://img.shields.io/pypi/v/keeweb
  [pypi-version-uri]: https://pypi.org/project/keeweb/

<!-- BADGE > LICENSE > MIT -->
  [license-mit-img]: https://img.shields.io/badge/MIT-FFF?logo=creativecommons&logoColor=FFFFFF&label=License&color=9d29a0
  [license-mit-uri]: https://github.com/keeweb/keeweb/blob/main/LICENSE

<!-- BADGE > GITHUB > DOWNLOAD COUNT -->
  [github-downloads-img]: https://img.shields.io/github/downloads/keeweb/keeweb/total?logo=github&logoColor=FFFFFF&label=Downloads&color=376892
  [github-downloads-uri]: https://github.com/keeweb/keeweb/releases

<!-- BADGE > NPMJS > DOWNLOAD COUNT -->
  [npmjs-downloads-img]: https://img.shields.io/npm/dw/%40keeweb%2Fkeeweb?logo=npm&&label=Downloads&color=376892
  [npmjs-downloads-uri]: https://npmjs.com/package/keeweb

<!-- BADGE > GITHUB > DOWNLOAD SIZE -->
  [github-size-img]: https://img.shields.io/github/repo-size/keeweb/keeweb?logo=github&label=Size&color=59702a
  [github-size-uri]: https://github.com/keeweb/keeweb/releases

<!-- BADGE > NPMJS > DOWNLOAD SIZE -->
  [npmjs-size-img]: https://img.shields.io/npm/unpacked-size/keeweb/latest?logo=npm&label=Size&color=59702a
  [npmjs-size-uri]: https://npmjs.com/package/keeweb

<!-- BADGE > CODECOV > COVERAGE -->
  [codecov-coverage-img]: https://img.shields.io/codecov/c/github/keeweb/keeweb?token=MPAVASGIOG&logo=codecov&logoColor=FFFFFF&label=Coverage&color=354b9e
  [codecov-coverage-uri]: https://codecov.io/github/keeweb/keeweb

<!-- BADGE > ALL CONTRIBUTORS -->
  [contribs-all-img]: https://img.shields.io/github/all-contributors/keeweb/keeweb?logo=contributorcovenant&color=de1f6f&label=contributors
  [contribs-all-uri]: https://github.com/all-contributors/all-contributors

<!-- BADGE > GITHUB > BUILD > NPM -->
  [github-build-img]: https://img.shields.io/github/actions/workflow/status/keeweb/keeweb/deploy-docker-github.yml?logo=github&logoColor=FFFFFF&label=Build&color=%23278b30
  [github-build-uri]: https://github.com/keeweb/keeweb/actions/workflows/deploy-docker-github.yml

<!-- BADGE > GITHUB > BUILD > Pypi -->
  [github-build-pypi-img]: https://img.shields.io/github/actions/workflow/status/keeweb/keeweb/release-pypi.yml?logo=github&logoColor=FFFFFF&label=Build&color=%23278b30
  [github-build-pypi-uri]: https://github.com/keeweb/keeweb/actions/workflows/pypi-release.yml

<!-- BADGE > GITHUB > TESTS -->
  [github-tests-img]: https://img.shields.io/github/actions/workflow/status/keeweb/keeweb/npm-tests.yml?logo=github&label=Tests&color=2c6488
  [github-tests-uri]: https://github.com/keeweb/keeweb/actions/workflows/npm-tests.yml

<!-- BADGE > GITHUB > COMMIT -->
  [github-commit-img]: https://img.shields.io/github/last-commit/keeweb/keeweb?logo=conventionalcommits&logoColor=FFFFFF&label=Last%20Commit&color=313131
  [github-commit-uri]: https://github.com/keeweb/keeweb/commits/main/

<!-- BADGE > DOCKER HUB > VERSION -->
  [dockerhub-version-img]: https://img.shields.io/docker/v/antelle/keeweb/latest?logo=docker&logoColor=FFFFFF&label=Docker%20Version&color=ba5225
  [dockerhub-version-uri]: https://hub.docker.com/repository/docker/antelle/keeweb/general

<!-- BADGE > DOCKER HUB > VERSION (For the Badge) -->
  [dockerhub-version-ftb-img]: https://img.shields.io/docker/v/antelle/keeweb/latest?style=for-the-badge&logo=docker&logoColor=FFFFFF&logoSize=34&label=%20&color=ba5225
  [dockerhub-version-ftb-uri]: https://hub.docker.com/repository/docker/antelle/keeweb/tags

<!-- BADGE > DOCKER HUB > PULLS -->
  [dockerhub-pulls-img]: https://img.shields.io/docker/pulls/antelle/keeweb?logo=docker&logoColor=FFFFFF&label=Docker%20Pulls&color=af9a00

<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->