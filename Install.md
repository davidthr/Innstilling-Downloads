# Innstilling 1.10.20 á nýja vél

Þú þarft nettengingu til að sækja pakka. Þú þarft hvorki GitHub-reikning né aðgangslykil. Notaðu þetta eingöngu fyrir nýja vél. [Uppfæra eldri uppsetningu](Linux.md).

## Proxmox VE á amd64

Opnaðu **Node → Shell** sem root á Proxmox-hýslinum. Skipunin styður Python 3.11 og 3.13 á hýslinum og nýja Debian 12 eða 13 gáma. Hún sækir pakkann, staðfestir undirskriftina og opnar hjálpina. Hún hreinsar tímabundnu möppuna þegar hjálpin lokast.

```bash
(set -eu; umask 077; d=$(mktemp -d); trap 'rm -rf -- "$d"' EXIT; cd "$d"; url=https://github.com/davidthr/Innstilling-Downloads/releases/download/install-v1.10.20/Innstilling-Proxmox.tar.gz; curl -q -fsSL --proto '=https' --max-filesize 8388608 "$url" -o kit; curl -q -fsSL --proto '=https' --max-filesize 8192 "$url.sig" -o kit.sig; echo 'instilling-release ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJGO8jRpehUH3tfl9/2zyi29T6WqKZcXh0EmjDY37xIL' > trusted; ssh-keygen -Y verify -f trusted -I instilling-release -n instilling-release -s kit.sig < kit; echo '24187f459373c0f1ede7c2e60d2d2beecb783153fe2771b7f04ea6ab0922b79c  kit' | sha256sum -c -; tar xzf kit; py=$(/usr/bin/python3 -I -c 'import sys;print(sys.implementation.cache_tag.replace("cpython-","cp"))'); test -f "instilling/$py/proxmox.pyc" || { echo 'Þarf Python 3.11 eða 3.13'; exit 1; }; /usr/bin/python3 -E -s -B "instilling/$py/proxmox.pyc")
```

1. Veldu laust CT-númer, geymslur og Debian-sniðmát. Gámurinn fær tvo örgjörvakjarna, 2 GiB minni og 32 GiB disk.
2. Veldu **Full uppsetning**. Valkosturinn **Aðeins Debian-gámur og netkort** býr til tóman gám án Innstillingar.
3. Veldu eitt sameiginlegt net eða tvö aðskilin net. Full uppsetning notar fastar IPv4-tölur. Stilltu gátt á starfsfólksnetinu og hafðu DNS-nafn og HTTPS-skilríki tilbúin eða notaðu handvirka DNS-staðfestingu hjá Let's Encrypt.
4. Farðu yfir samantektina áður en þú staðfestir með CT-númerinu. SSH lokast í nýja gáminum. Stjórnaðu honum með Proxmox Console. Fylgdu leiðbeiningunum og veldu nýtt stjórnandalykilorð.

## Raspberry Pi með 64 bita stýrikerfi

1. [Sæktu Innstilling-Pi-arm64.img.xz](https://github.com/davidthr/Innstilling-Downloads/releases/download/install-v1.10.20/Innstilling-Pi-arm64.img.xz). Myndin byggir á [Raspberry Pi OS Lite 64-bit, Trixie](https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2026-12-24/). Uppsetningarpakkinn fylgir myndinni.
2. Staðfestu SHA-256 fyrir þjöppuðu skrána með `shasum -a 256 Innstilling-Pi-arm64.img.xz` á Mac eða `Get-FileHash .\Innstilling-Pi-arm64.img.xz` í PowerShell. Gildið á að vera `9196940c5cac07b4fb3ab3989fa8fe2c1d9abbb232e37576c92ca935afa44cd4`.
3. Í Raspberry Pi Imager velurðu **Use custom**, síðan skrána og rétt SD-kort. **Öll gögn á valda kortinu eyðast.** Stilltu notanda og SSH ef Imager býður það, annars lýkurðu frumstillingu með skjá og lyklaborði.
4. Ræstu Pi og tengdu við netið. Keyrðu `sudo instilling-setup`. Lite er án vafra. Opnaðu SSH-göng frá eigin tölvu með `ssh -N -L 8716:127.0.0.1:8716 notandi@vistfang`. Skiptu út notanda og vistfangi. Opnaðu slóðina sem hjálpin birtir í vafra á tölvunni innan 15 mínútna.
5. Veldu netkort, Eos og hlutverk. Fyrir stakan þjón á einu neti velurðu **Sama kort** og **Local HTTPS + QR**. Haltu SSH virku ef þú notar það við uppsetningu. Hafðu valið um undirritaðar uppfærslur virkt. Staðfestu með **JA** í skelinni eftir yfirferð og skannaðu QR-kóðann í appinu.

## Prófun og uppfærslur

Skráðu þig inn sem **admin** og prófaðu **Stillingar → Uppfæra þjón → Leita á GitHub**. Prófaðu endurræsingu, HTTPS og tengingu við appið fyrir sýningu. Geymdu afritunarlykilinn utan þjónsins. Prófanir á pökkunum fóru fram í einangruðum Debian-gámum með hermdum kerfisþjónustum. Raunprófun á Proxmox og Raspberry Pi stendur eftir.

[Undirskriftir og SHA256SUMS](https://github.com/davidthr/Innstilling-Downloads/releases/tag/install-v1.10.20) fylgja báðum skrám. Fingrafar útgáfulykils er `SHA256:/v5G9KbTjSXqVWazf0VZEqmSc/67kuoGOK94RxhIBTg`. Linux-útgáfur eru merktar Pre-release til að halda niðurhali skjáborðsforritsins aðskildu.
