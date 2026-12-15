# cli-install

**One-line commands to install Wasmer on your system.**

[![Build Status](https://github.com/wasmerio/wasmer-install/workflows/ci/badge.svg?branch=master)](https://github.com/wasmerio/wasmer-install/actions)
[![Packaging status](https://repology.org/badge/tiny-repos/wasmer.svg)](https://repology.org/project/wasmer/versions)

## Packaging status

[![Packaging status](https://repology.org/badge/vertical-allrepos/wasmer.svg)](https://repology.org/project/wasmer/versions)

## Compatibility

- The Shell installer can be used on Windows via the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about).
```bash

*** bash -lc /bin/bash -lc "cat > Panduan-SSH-AWS-EC2-dan-Command-Terminal.md <<'MARKDOWN'

```
<p>
  <img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" alt="Tux, maskot Linux" height="44">
  <img src="https://ish.app/assets/icon.png" alt="Logo iSH Shell" height="44">
  <img src="https://holzschu.github.io/a-Shell_iOS/assets/appstore.png" alt="Logo a-Shell" height="44">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="Logo AWS" height="44">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Logo Git" height="44">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Logo Docker" height="44">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" alt="Logo Node.js" height="44">
</p>

## Panduan SSH AWS EC2 dan command terminal

** Untuk iPhone dan EC2 Ubuntu.Pilih satu aplikasi SSH. Selepas berjaya masuk, arahan Git, Docker, Node.js, Codex, MCP dan API boleh dijalankan dalam sesi SSH yang sama.

```bash
1. [Sediakan AWS EC2](#1-sediakan-aws-ec2)

2. [Sambung dari a-Shell, iSH atau terminal lain](#2-sambung-dari-iphone-atau-komputer)

3. [Daftar public key dan pendekkan arahan SSH](#3-daftar-public-key-dan-pendekkan-arahan-ssh)

4. [Sambung semula Codex dengan tmux](#4-sambung-semula-codex-dengan-tmux)

5. [Editor, file explorer dan pemindahan fail](#5-editor-file-explorer-dan-pemindahan-fail)

6. [Git, Node.js, npm dan npx](#6-git-nodejs-npm-dan-npx)

7. [Docker dan Docker Compose](#7-docker-dan-docker-compose)

8. [Pasang MCP dalam Codex](#8-pasang-mcp-dalam-codex)

9. [Panggil API daripada terminal](#9-panggil-api-daripada-terminal)

10. [Selesaikan masalah](#10-selesaikan-masalah)
```


## 1. Sediakan AWS EC2
```bash

Dalam **AWS Console → EC2 → Instances**, pilih instance anda. Semak **Public IPv4 address** atau **Public IPv4 DNS** dan pastikan instance sedang berjalan. Dalam **Security → Security groups → Inbound rules**, benarkan **SSH, TCP 22** daripada IP awam semasa anda, contohnya melalui pilihan **My IP**. Jika bertukar antara Wi-Fi, data mudah alih atau WARP, semak semula IP sumber.

| Sistem EC2 | Nama pengguna lazim |

| --- | --- |

| Ubuntu | "'`ubuntu` |

| Amazon Linux | `ec2-user` |

| Debian | `admin` |

Gantikan **`EC2_PUBLIC_IP`** di semua contoh dengan IP awam atau DNS sebenar. Jika prompt menunjukkan `ubuntu@ip-172-31-...`, bahagian `ip-172-31-...` biasanya nama hos dalaman AWS. Ambil alamat awam daripada AWS Console untuk sambungan terus dari iPhone. Jika instance tiada alamat awam, gunakan kaedah yang telah disediakan untuk rangkaian peribadi, seperti EC2 Instance Connect Endpoint atau Session Manager.

Pilih cara log masuk:

- **Sudah ada private key `.pem` asal AWS.** Import atau salin fail itu ke aplikasi SSH anda dan sambung terus.

- **Mahu kunci khas setiap aplikasi.** Cipta kunci pada aplikasi berkenaan dan daftar fail `.pub` menggunakan sesi EC2 yang masih terbuka. Jika tiada sesi terbuka, gunakan akses sedia ada seperti EC2 Instance Connect atau Session Manager jika tersedia.

Pada sambungan pertama, SSH mungkin memaparkan cap jari hos. Bandingkan dengan cap jari instance melalui AWS sebelum terima. [Panduan SSH AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) · [Pilihan sambungan EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html)

```

## 2. Sambung dari iPhone atau komputer

### a-Shell pada iPhone

**Jalankan dalam a-Shell pada iPhone.** a-Shell menyimpan kunci dan konfigurasi di `~/Documents/.ssh`. Semak dahulu kandungan folder itu jika pernah mencipta kunci.

```bash

ssh -V

mkdir -p ~/Documents/.ssh

chmod 700 ~/Documents/.ssh

ls -la ~/Documents/.ssh

```

**Pilihan A — cipta kunci a-Shell.** Jika fail bernama sama sudah ada, batalkan dan pilih nama lain. Masukkan passphrase apabila diminta.

```bash

ssh-keygen -t ed25519 -C "iphone-a-shell-ec2" -f ~/Documents/.ssh/ec2_ashell

cat ~/Documents/.ssh/ec2_ashell.pub

```

Salin satu baris bermula dengan `ssh-ed25519`, daftar ikut [langkah 3](#3-daftar-public-key-dan-pendekkan-arahan-ssh), kemudian jalankan:

```bash

ssh -o IdentitiesOnly=yes -i ~/Documents/.ssh/ec2_ashell ubuntu@EC2_PUBLIC_IP

```

**Pilihan B — guna fail `.pem`.** Dalam aplikasi **Files → On My iPhone → a-Shell**, letak fail sebagai `ec2.pem`. Kemudian jalankan:

```bash

mv ~/Documents/ec2.pem ~/Documents/.ssh/ec2.pem

chmod 600 ~/Documents/.ssh/ec2.pem

ssh -o IdentitiesOnly=yes -i ~/Documents/.ssh/ec2.pem ubuntu@EC2_PUBLIC_IP

```

[Dokumentasi a-Shell](https://github.com/holzschu/a-shell) · [Lokasi fail SSH a-Shell](https://github.com/holzschu/a-shell/issues/903)

### iSH Shell pada iPhone

**Jalankan dalam iSH pada iPhone.** iSH menggunakan Alpine Linux. Pasang klien SSH melalui `apk`.

```sh

apk update

apk add openssh-client

ssh -V

mkdir -p ~/.ssh

chmod 700 ~/.ssh

ls -la ~/.ssh

```

**Pilihan A — cipta kunci iSH.** Pilih nama lain jika fail bernama sama sudah ada.

```sh

ssh-keygen -t ed25519 -C "iphone-ish-ec2" -f ~/.ssh/ec2_ish

cat ~/.ssh/ec2_ish.pub

```

Salin satu baris public key, daftar ikut [langkah 3](#3-daftar-public-key-dan-pendekkan-arahan-ssh), kemudian sambung:

```sh

ssh -o IdentitiesOnly=yes -i ~/.ssh/ec2_ish ubuntu@EC2_PUBLIC_IP

```

**Pilihan B — guna fail `.pem`.** Dalam aplikasi Files, salin fail ke lokasi **iSH** pada aras atas sistem fail. Aktifkan lokasi itu di **Browse → … → Edit** jika perlu. Contoh berikut mengandaikan fail kelihatan sebagai `/ec2.pem` dalam iSH.

```sh

ls -l /ec2.pem

mv /ec2.pem ~/.ssh/ec2.pem

chmod 600 ~/.ssh/ec2.pem

ssh -o IdentitiesOnly=yes -i ~/.ssh/ec2.pem ubuntu@EC2_PUBLIC_IP

```

[Wiki iSH](https://github.com/ish-app/ish/wiki/Using-iSH)

### xTerminal, Termius dan Blink Shell pada iPhone

| Aplikasi | Cara sambung |

| --- | --- |

| **xTerminal** | Tambah sambungan SSH. Isi host dengan IP awam atau DNS EC2, port `22`, pengguna `ubuntu`, dan pilih private key yang sepadan. Simpan dan tekan sambung. Nama menu boleh berbeza mengikut versi. |

| **Termius** | Dalam bahagian Keys atau Keychain, import `.pem` atau cipta kunci baharu. Tambah entri dalam Hosts, isi host, port dan pengguna, kemudian pilih kunci tersebut. |

| **Blink Shell** | Taip `config`. Dalam Keys, import atau cipta kunci. Dalam Hosts, simpan hos dengan alias `ec2` dan pilih kunci. Kemudian taip `ssh ec2`. |

Jika cipta kunci baharu dalam aplikasi, eksport **public key** dan ikut [langkah 3](#3-daftar-public-key-dan-pendekkan-arahan-ssh) sebelum sambung. Simpan private key pada peranti atau dalam stor kunci aplikasi. Tampal hanya public key pada EC2.

[xTerminal](https://apps.apple.com/my/app/xterminal-ssh-terminal-shell/id1544728400) · [Termius](https://www.cst.cam.ac.uk/local/sys/ssh/mobile.html) · [Kunci Blink](https://docs.blink.sh/basics/ssh-keys) · [Hos Blink](https://docs.blink.sh/basics/hosts)

### Linux, macOS dan Windows

**Linux Ubuntu/Debian**, jika `ssh` belum ada:

```bash

sudo apt update

sudo apt install openssh-client

```

**Linux atau macOS**, jika fail `ec2.pem` berada dalam folder semasa:

```bash

chmod 600 ./ec2.pem

ssh -o IdentitiesOnly=yes -i ./ec2.pem ubuntu@EC2_PUBLIC_IP

```

**Windows PowerShell**, jika fail berada dalam folder Downloads:

```powershell

ssh -V

ssh -o IdentitiesOnly=yes -i "$env:USERPROFILE'"\\Downloads\\ec2.pem\" ubuntu@EC2_PUBLIC_IP

"'```

Jika Windows tidak kenal arahan `ssh`, pasang **OpenSSH Client** melalui Optional Features. Jika muncul ralat permission pada fail, semak arahan Windows dalam [prasyarat sambungan AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html).

## 3. Daftar public key dan pendekkan arahan SSH

### Tambah kunci pada EC2

**Jalankan dalam terminal yang sudah tersambung ke EC2**, sebagai pengguna yang akan digunakan untuk log masuk, contohnya `ubuntu`. Biarkan sesi itu terbuka sementara menguji sambungan baharu.

```bash

whoami

mkdir -p ~/.ssh

chmod 700 ~/.ssh

touch ~/.ssh/authorized_keys

chmod 600 ~/.ssh/authorized_keys

nano ~/.ssh/authorized_keys

```

Dalam Nano, pergi ke baris kosong di hujung fail. Tampal **satu baris lengkap** daripada fail `.pub`. Kekalkan entri sedia ada. Tekan `Ctrl+O` → Enter → `Ctrl+X`. Jika Nano tiada, gunakan `vi ~/.ssh/authorized_keys`.

Uji daripada tab kedua pada iPhone. Selepas masuk, semak `whoami` dan `hostname`. Daftar public key daripada setiap aplikasi pada barisnya sendiri. Kunci kekal boleh digunakan selagi public key masih dibenarkan pada EC2 dan anda masih mempunyai private key yang sepadan. Sambungan yang terputus tetap perlu dibuka semula.

### Guna alias `ssh ec2`

**Edit fail pada peranti anda**, bukan dalam sesi EC2. Untuk iSH atau Linux/macOS, buka `~/.ssh/config` dengan `vi` atau `nano`. Untuk a-Shell, buka `vim ~/Documents/.ssh/config`. Tambah blok berikut. Jika sudah ada `Host ec2`, kemas kini blok itu.

```sshconfig

Host ec2

    HostName EC2_PUBLIC_IP

    User ubuntu

    Port 22

    IdentityFile ~/.ssh/ec2_ish

    IdentitiesOnly yes

    ServerAliveInterval 30

    ServerAliveCountMax 3

```

Tukar `IdentityFile` mengikut aplikasi. Untuk a-Shell, gunakan `~/Documents/.ssh/ec2_ashell`. Untuk fail AWS, gunakan laluan private key `ec2.pem` yang anda simpan. Di Linux, macOS atau iSH, kemas kini permission dengan `chmod 600 ~/.ssh/config`. Di a-Shell, gunakan `chmod 600 ~/Documents/.ssh/config`.

```bash

ssh ec2

```

Interval tersebut menghantar mesej SSH supaya sambungan boleh mengesan rangkaian yang terputus. Untuk kekalkan kerja apabila sesi SSH terputus, gunakan tmux di EC2.

## 4. Sambung semula Codex dengan tmux

**Selepas masuk EC2 Ubuntu**, pasang tmux dan semak sama ada Codex sudah ada.

```bash

sudo apt update

sudo apt install tmux

codex --version

```

Jika Codex belum dipasang, pasang Node.js ikut [langkah 6](#6-git-nodejs-npm-dan-npx). Kemudian, sebagai pengguna biasa:

```bash

npm install -g @openai/codex

codex login --device-auth

codex login status

```

Ikut pautan dan kod log masuk yang dipaparkan. Jika diminta, aktifkan device code authentication dalam tetapan keselamatan ChatGPT dan cuba lagi.

Masuk ke folder projek. Contoh ini gunakan `~/duitjom` dan mengandaikan folder itu sudah wujud.

```bash

cd ~/duitjom && tmux new -A -s codex

```

Jika tmux memaparkan prompt biasa di dalam sesi itu, jalankan `codex`. Untuk tinggalkan sesi berjalan, tekan **Ctrl+B**, lepaskan, kemudian tekan **D**. Jika iPhone putus talian, masuk SSH semula dan jalankan:

```bash

tmux ls

tmux attach -t codex

```

Jika tmux masih ada tetapi proses Codex sudah ditutup, jalankan `codex resume` untuk pilih sesi terdahulu. tmux melindungi sesi daripada putus SSH. Jika EC2 reboot, buka sesi tmux baharu dan guna `codex resume` apabila sejarah sesi tersedia pada cakera.

[Dokumentasi Codex CLI](https://learn.chatgpt.com/docs/cli/reference) · [Pemasangan Codex](https://github.com/openai/codex) · [Manual tmux](https://man.openbsd.org/tmux)

## 5. Editor, file explorer dan pemindahan fail

**Dalam EC2 Ubuntu**, pasang alat asas yang anda perlukan:

```bash

sudo apt update

sudo apt install nano vim mc tree git curl jq ca-certificates

```

| Command | Kegunaan |

| --- | --- |

| `pwd` | Paparkan lokasi folder semasa. |

| `ls -lah` | Senaraikan fail, termasuk fail tersembunyi, dengan saiz yang mudah dibaca. |

| `cd ~/duitjom` | Masuk folder projek DuitJom jika sudah wujud. |

| `cd ..` | Naik satu aras. |

| `mkdir -p projek-baru` | Cipta folder jika belum ada. |

| `tree -L 2` | Paparkan struktur dua aras. |

| `find . -maxdepth 3 -name '"'package.json'"'` | Cari fail dalam tiga aras dari lokasi semasa. |

| `less README.md` | Baca fail. Tekan `q` untuk keluar. |

| `nano README.md` | Edit fail. Simpan dengan `Ctrl+O`, Enter, kemudian `Ctrl+X`. |

| `vim README.md` | Edit dengan Vim. Tekan `i` untuk menaip, Esc kemudian `:wq` untuk simpan dan keluar. |

| `mc` | Buka Midnight Commander, file explorer dua panel dalam terminal. Anak panah dan Enter untuk navigasi, F10 atau Escape diikuti 0 untuk keluar. |

| `command -v node` | Semak lokasi suatu arahan. |

| `cat /etc/os-release` | Semak jenis Linux dalam sesi semasa. |

**File explorer tempatan.** Dalam a-Shell, taip `pickFolder` untuk pilih folder dalam iOS Files. Untuk edit fail tempatan, guna `vim nama-fail`. Dalam iSH, boleh pasang utiliti tempatan dengan `apk add nano vim mc tree`. Pada komputer, `open .` membuka Finder di macOS dan `explorer.exe .` membuka Explorer di Windows. Pada EC2 tanpa desktop, guna `mc` atau SFTP.

**Pindahkan fail.** Jalankan pada peranti yang mempunyai alias `ssh ec2`. Tukar nama fail dan laluan mengikut projek. Dalam app SSH yang ada pelayar SFTP, anda boleh guna host, pengguna dan kunci yang sama.

```bash

# Muat naik fail tempatan ke folder home pengguna EC2.

scp ./nota.txt ec2:~/nota.txt

# Muat turun README projek ke folder tempatan.

scp ec2:~/duitjom/README.md ./README-ec2.md

# Buka pelayar fail SFTP dalam terminal.

sftp ec2

```

| Dalam prompt `sftp>` | Kegunaan |

| --- | --- |

| `ls` / `cd duitjom` | Lihat atau masuk folder di EC2. |

| `lls` / `lpwd` | Lihat fail atau lokasi folder pada peranti. |

| `get README.md README-ec2.md` | Muat turun ke nama fail tempatan yang diberikan. |

| `put nota.txt` | Muat naik fail tempatan ke folder EC2 semasa. |

| `bye` | Keluar daripada SFTP. |

## 6. Git, Node.js, npm dan npx

### Git pada EC2 Ubuntu

```bash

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

```

Untuk clone repo baharu, salin URL melalui butang **Code** di GitHub. Pilih nama folder yang belum wujud. Untuk repo peribadi, akses GitHub perlu disediakan pada komputer atau EC2 yang menjalankan Git.

```bash

git clone https://github.com/PEMILIK/REPO.git projek-saya

cd projek-saya

```

Contoh buat branch, stage satu fail yang sudah diedit, dan push branch:

```bash

git switch -c kemas-kini-readme

git add README.md

git diff --cached

git commit -m "Kemas kini README"

git push -u origin kemas-kini-readme

```

### Pasang Node.js melalui nvm

**Pada EC2 Ubuntu, sebagai pengguna biasa.** Contoh menggunakan nvm `v0.42.0`. Pasang Node LTS untuk projek baharu. Jika projek ada `.nvmrc` atau menetapkan versi dalam `package.json`, gunakan versi projek.

```bash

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

```

Keluar daripada `less` dengan `q` sebelum sambung. Jika repo ada `.nvmrc`, masuk ke folder repo dan jalankan `nvm install` diikuti `nvm use`.

| Command dalam folder projek | Kegunaan |

| --- | --- |

| `node app.js` | Jalankan fail JavaScript. |

| `npm install` | Pasang dependensi berdasarkan konfigurasi projek. |

| `npm ci` | Pasang daripada `package-lock.json` yang sepadan. Lazim digunakan untuk CI. |

| `npm install lucide-vue-next` | Tambah pakej ikon untuk projek Vue. |

| `npm run` | Senaraikan skrip projek. |

| `npm run dev` | Jalankan skrip pembangunan jika tersedia. |

| `npm run build` | Bina projek jika skrip tersedia. |

| `npm test` | Jalankan skrip ujian jika tersedia. |

| `npm exec -- vite --version` | Semak versi Vite bagi projek yang memasangnya. |

| `npx create-vite@latest projek-demo` | Jalankan alat penjana projek Vite. Ikut pilihan yang dipaparkan. |

Semak nama penerbit sebelum melaksanakan pakej dengan `npx`, terutamanya apabila menggunakan `-y` yang melangkau prompt pemasangan.

[nvm](https://github.com/nvm-sh/nvm) · [Dokumentasi npx](https://docs.npmjs.com/cli/commands/npx/) · [Git](https://git-scm.com/docs)

## 7. Docker dan Docker Compose

**Jalankan pada EC2 Ubuntu.** Jika `sudo docker info` dan `sudo docker compose version` sudah berjaya, terus ke bahagian penggunaan. Arahan pemasangan ini untuk Ubuntu yang belum ada Docker Engine. Untuk pemasangan sedia ada yang menggunakan pakej distro atau menjalankan container, semak panduan migrasi pakej sebelum menukar repositori.

```bash

sudo apt update

sudo apt install ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

docker_ubuntu_suite="$(. /etc/os-release && printf '"'%s' \""'${UBUNTU_CODENAME:-$VERSION_CODENAME}")"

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

```

### Penggunaan harian

| Command pada EC2 | Kegunaan |

| --- | --- |

| `sudo docker ps` | Senarai container yang berjalan. |

| `sudo docker ps -a` | Senarai semua container termasuk yang berhenti. |

| `sudo docker images` | Senarai image tempatan. |

| `sudo docker logs --tail 50 NAMA_CONTAINER` | Baca 50 baris log terakhir container. |

| `sudo docker exec -it NAMA_CONTAINER sh` | Buka shell dalam container yang mempunyai `sh`. |

| `sudo docker compose config --quiet` | Semak sah atau tidak konfigurasi Compose. |

| `sudo docker compose up -d --build` | Bina dan hidupkan perkhidmatan Compose di latar belakang. |

| `sudo docker compose ps` | Semak status perkhidmatan. |

| `sudo docker compose logs --tail 50 -f` | Ikuti log. Tekan `Ctrl+C` untuk keluar daripada paparan log. |

| `sudo docker compose stop` | Hentikan perkhidmatan Compose. |

Jalankan arahan Compose dari folder yang mengandungi `compose.yaml` atau `docker-compose.yml`. Semak port yang akan diterbitkan oleh fail Compose sebelum memulakan perkhidmatan pada EC2 yang boleh dicapai melalui internet.

[Docker Engine untuk Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Rujukan Docker Compose](https://docs.docker.com/reference/cli/docker/compose/)

## 8. Pasang MCP dalam Codex

**Jalankan pada mesin yang menjalankan Codex.** Jika Codex berjalan dalam tmux di EC2, tambah pelayan MCP di EC2 menggunakan akaun Unix yang sama. MCP menyambungkan Codex kepada alat atau data daripada pelayan yang anda daftarkan.

### Pilihan A — MCP melalui STDIO

Contoh ini mendaftarkan Context7 untuk rujukan dokumentasi. Ia menggunakan Node.js dan `npx`. Argumen selepas `--` ialah arahan pelancar yang akan dijalankan oleh Codex.

```bash

node -v

npx -v

codex mcp add context7 -- npx -y @upstash/context7-mcp

codex mcp list

codex mcp get context7

```

### Pilihan B — MCP melalui Streamable HTTP

Gantikan URL contoh dengan **endpoint MCP** rasmi daripada penyedia. Contoh di bawah mengandaikan penyedia menggunakan OAuth. Jika penyedia menggunakan token, ikut contoh TOML berasingan.

```bash

codex mcp add penyedia --url https://mcp.example.com/mcp

codex mcp login penyedia

codex mcp get penyedia

```

Untuk server yang menggunakan bearer token, buka `~/.codex/config.toml` dan tambah blok berikut tanpa menduplikasi entri MCP dengan nama yang sama:

```toml

[mcp_servers.penyedia_token]

url = "https://mcp.example.com/mcp"

bearer_token_env_var = "MCP_SERVICE_TOKEN"

```

Masukkan token ke dalam persekitaran shell **di dalam tmux** sebelum memulakan Codex. Contoh berikut menggunakan Bash.

```bash

read -rsp '"'Token MCP: ' MCP_SERVICE_TOKEN

printf '\\n'

export MCP_SERVICE_TOKEN

codex

"'```

Dalam Codex, taip `/mcp` untuk semak alat yang dimuatkan. Jika Codex sudah terbuka semasa konfigurasi diedit, buka semula Codex agar ia membaca konfigurasi terbaru. Buang entri contoh dengan `codex mcp remove context7` jika selesai menggunakannya. Simpan token di luar repo dan gunakan kebenaran minimum yang diperlukan oleh pelayan MCP.

[Dokumentasi MCP untuk Codex](https://learn.chatgpt.com/docs/extend/mcp) · [Rujukan arahan Codex](https://learn.chatgpt.com/docs/cli/reference)

## 9. Panggil API daripada terminal

### Panggilan REST dengan curl dan jq

**Contoh GET awam.** Jalankan pada EC2 atau terminal yang mempunyai `curl` dan `jq`. Pada iSH, pasang dengan `apk add curl jq` jika diperlukan.

```bash

curl -fsSL '"'https://api.github.com/repos/openai/codex' | jq '{full_name, default_branch}'

"'```

**Contoh GET dengan token.** Contoh Bash ini membaca token GitHub tanpa memaparkannya semasa ditaip. Token dihantar ke curl melalui stdin.

```bash

read -rsp '"'Token GitHub: ' GITHUB_API_TOKEN

printf '\\n'

printf 'header = \"Authorization: Bearer %s\"\\n' \""'$GITHUB_API_TOKEN" |

  curl --config - --fail-with-body --silent --show-error '"\\

    --header 'Accept: application/vnd.github+json' \\

    https://api.github.com/user

unset GITHUB_API_TOKEN

"'```

**Contoh POST JSON.** Jalankan hanya selepas menukar URL kepada endpoint ujian milik anda. Semak dokumentasi penyedia untuk format JSON dan autentikasi. POST boleh mencipta atau mengubah rekod.

```bash

curl --fail-with-body --silent --show-error '"\\

  --request POST 'https://api.example.com/v1/records' \\

  --header 'Content-Type: application/json' \\

  --data '{\"name\":\"contoh\"}'

"'```

### CLI khusus GitHub dan AWS

| CLI | Mulakan | Contoh |

| --- | --- | --- |

| **GitHub CLI (`gh`)** | [Pasang GitHub CLI](https://github.com/cli/cli/blob/trunk/docs/install_linux.md), kemudian `gh auth login --hostname github.com --web`. | `gh auth status` untuk semak akaun. `gh api user --jq .login` untuk panggil API GitHub menggunakan sesi itu. |

| **AWS CLI v2 (`aws`)** | [Pasang AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). Pada EC2, guna IAM role yang sudah dilampirkan jika tersedia. Untuk akaun organisasi dengan IAM Identity Center, guna `aws configure sso --profile kerja`. | `aws sts get-caller-identity` untuk semak identiti. Tambah `--profile kerja` jika menggunakan profil SSO. |

Contoh penggunaan AWS CLI selepas pengesahan. Tukar rantau jika EC2 anda berada di lokasi lain. Arahan senarai ini memerlukan kebenaran `ec2:DescribeInstances`.

```bash

aws --version

aws sts get-caller-identity

aws ec2 describe-instances --region ap-southeast-1 '"\\

  --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' \\

  --output table

"'```

GitHub CLI dan AWS CLI menggunakan mekanisme pengesahan penyedia masing-masing. Untuk REST API lain, ikut nama header, kaedah pengesahan dan endpoint yang diberikan oleh penyedia.

[API pengguna GitHub](https://docs.github.com/en/rest/users/users#get-the-authenticated-user) · [GitHub CLI](https://cli.github.com/manual/gh_auth_login) · [IAM role dalam AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html)

## 10. Selesaikan masalah

| Gejala | Semak |

| --- | --- |

| `Permission denied (publickey)` | Semak pengguna AMI, nilai `IdentityFile`, dan sama ada public key sepadan ada dalam `authorized_keys` pengguna tersebut. Guna `ssh -v ec2` jika alias sudah disediakan. |

| `Connection timed out` | Semak instance berjalan, IP atau DNS awam tepat, dan inbound TCP 22 membenarkan IP awam semasa anda. |

| `UNPROTECTED PRIVATE KEY FILE` | Jalankan `chmod 600` pada private key yang digunakan di Unix. Untuk PowerShell, laraskan permission fail melalui Windows. |

| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Semak sama ada instance diganti atau alamat dipindahkan. Sahkan cap jari hos baharu melalui AWS sebelum mengemas kini rekod hos pada klien. |

| `tmux: no server running` | Semak anda berada pada EC2 dan pengguna Unix yang betul. Jika sesi sudah tiada, cipta semula dengan `tmux new -A -s codex`. |

| `nvm: command not found` | Buka semula shell atau muatkan `nvm.sh` menggunakan blok pemasangan nvm. |

| `docker: permission denied` | Cuba `sudo docker info` dan semak fungsi daemon dengan `sudo systemctl status docker`. |

| `401` / `403` daripada API | Untuk `401`, semak autentikasi dan token. Untuk `403`, semak skop, polisi akses atau had yang dilaporkan oleh penyedia. |

[Semak masalah sambungan EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)

_Ikon bersumber daripada [projek iSH](https://ish.app/), [projek a-Shell](https://holzschu.github.io/a-Shell_iOS/), [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tux.svg) dan [Devicon](https://devicon.dev/). Paparan ikon bergantung pada sokongan imej luaran dalam pembaca Markdown._

MARKDOWN

wc -l -c Panduan-SSH-AWS-EC2-dan-Command-Terminal.md'