# Uppfæra Innstillingu á Raspberry Pi og Proxmox CT

Frá 1.10.20 sækir þjónninn sjálfur undirritaða pakka án GitHub-reiknings. Veldu **Stillingar → Uppfæra þjón → Leita á GitHub** og staðfestu uppsetningu utan sýningartíma. Linux hefur eigin útgáfurás. GitHub merkir hana „Pre-release“ til að halda skjáborðsniðurhali aðskildu.

## Einu sinni fyrir eldri þjón

Þetta er uppfærsla fyrir núverandi Debian-uppsetningu með systemd og /opt/ljosastillir/release_manifest.py. Taktu afrit fyrst. Þjónustan endurræsist og þú þarft að skrá þig inn í Innstillingu aftur. Notaðu sömu Python-aukaversjón og þjónustan notar. Við uppfærslu stýrikerfis yfir í nýja Python-aukaversjón þarf samsvarandi pakka áður en þjónustan ræsist.

Opnaðu root-skel inni í gámnum eða á Pi með `sudo -i`. Þú þarft curl, openssh-client og tar. Ef enginn traustur útgáfulykill er til staðar skaltu staðfesta fingrafarið hjá útgefanda eftir annarri leið áður en þú setur hann upp. Fingrafarið er `SHA256:/v5G9KbTjSXqVWazf0VZEqmSc/67kuoGOK94RxhIBTg`.

```bash
(
set -eu
umask 077
test -f /opt/ljosastillir/release_manifest.py
abi=$(/usr/bin/python3 -I -c 'import sys; print(sys.implementation.cache_tag.replace("cpython-", "cp"))')
case "$abi" in
  cp311|cp312|cp313) ;;
  *) echo 'Þarf CPython 3.11, 3.12 eða 3.13'; exit 1 ;;
esac
d=$(mktemp -d)
trap 'rm -rf -- "$d"' EXIT
cd "$d"
key=/etc/instilling-updates/allowed_signers
if [ ! -e "$key" ]; then
  install -d -m700 /etc/instilling-updates
  echo 'instilling-release ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJGO8jRpehUH3tfl9/2zyi29T6WqKZcXh0EmjDY37xIL' > "$key"
fi
url=https://github.com/davidthr/Innstilling-Downloads/releases/download/linux-v1.10.20/Innstilling-Linux-$abi.tar.gz
curl -q -fsSL --proto '=https' --max-filesize 16777216 "$url" -o update.tar.gz
curl -q -fsSL --proto '=https' --max-filesize 8192 "$url.sig" -o update.sig
ssh-keygen -Y verify -f "$key" -I instilling-release -n instilling-release -s update.sig < update.tar.gz
/usr/bin/python3 -I -B /opt/ljosastillir/release_manifest.py update.tar.gz
tar xzf update.tar.gz --strip-components=1
test -f "$abi"
grep -Fx "VERSION = '1.10.20'" server/runtime_files.py
/usr/bin/python3 -B update.py
)
```

Staðfestu með **UPPFÆRA** þegar spurt er. Ef vefuppfærslur voru óvirkar keyrirðu síðan `bash /opt/ljosastillir/setup-updates.sh`. Prófaðu leitina í vefviðmótinu. Ef eldri GitHub-lykill var aðeins fyrir þennan þjón má afturkalla hann eftir að flutningur hefur verið staðfestur.
