# 0. Installation complète : dépendances, compilation du noyau, image boot, programmes

Ce chapitre rassemble **toutes les commandes**, dans l'ordre, pour refaire l'installation sur un
OnePlus 8T sous Nura (ex-postmarketOS, base Alpine, `apk`). Tout se fait **sur le téléphone**, en
root. La compilation du noyau prend plusieurs heures.

Les chapitres suivants expliquent *pourquoi* chaque étape est nécessaire.

> ⚠️ On écrit dans la partition de démarrage `boot_a`. Faites l'**étape 2 (sauvegardes)** avant
> tout, et gardez une copie sur un PC. Lancez `sync` avant chaque action risquée.

## 1. Dépendances

```sh
# Compilation du noyau
apk add build-base bash bison flex perl patch openssl-dev elfutils-dev pahole \
        linux-headers mtools zstd zstd-dev clang lld llvm rust rust-src rust-bindgen
# Programmes du modem (tqftpserv-sdx55, mhi_efs_sync, diag_reader)
apk add qrtr qrtr-dev
# Utilisation du modem
apk add modemmanager libqmi qmi-utils
# Son et voix
apk add alsa-utils pipewire q6voiced
# Outils de diagnostic DIAG/F3
apk add python3
```

`qrtr` fournit `qrtr-lookup`, `qmi-utils` fournit `qmicli` et `modemmanager` fournit `mmcli`.
Versions utilisées : modemmanager 1.25.95, qmi-utils 1.38.0, qrtr 1.2, q6voiced 0.3.1. Le
noyau a été compilé avec gcc 15.2.

## 2. Sauvegardes avant d'installer

```sh
S=/root/sauvegarde; mkdir -p $S/boot-avant
# Image de la partition de démarrage
dd if=/dev/disk/by-partlabel/boot_a of=$S/boot_a-avant.img bs=1M && sync
cmp $S/boot_a-avant.img /dev/disk/by-partlabel/boot_a && echo IDENTIQUE
sha256sum $S/boot_a-avant.img > $S/boot_a-avant.img.sha256
# Fichiers du noyau actuel
cp -a /boot/vmlinuz /boot/initramfs /boot/boot.img $S/boot-avant/
cp -a /boot/dtbs/qcom/sm8250-oneplus-kebab.dtb $S/boot-avant/
cp -a /usr/share/kernel/postmarketos-qcom-sm8250/kernel.release $S/boot-avant/
# Partitions modem et EFS : PERSONNELLES, ne jamais les publier
for p in modem_a modemst1 modemst2 fsg fsc mdm1m9kefs1 mdm1m9kefs2 mdm1m9kefs3 mdm1m9kefsc mdm1oemnvbktmp mdm_oem_stanvbk mdm_oem_dycnvbk; do
  [ -e /dev/disk/by-partlabel/$p ] && dd if=/dev/disk/by-partlabel/$p of=$S/$p.img bs=1M
done; sync
```

Copiez la sauvegarde sur un PC. Retour arrière depuis le PC, téléphone en fastboot :
`fastboot flash boot_a boot_a-avant.img && fastboot reboot`.

## 3. Sources du noyau et patchs

Base : le noyau de la distribution, tag `sm8250-7.3.0` de
`https://gitlab.nura.eco/soc/qualcomm-sm8250/linux`.

```sh
mkdir -p /root/kebab-build && cd /root/kebab-build
curl -LO https://gitlab.nura.eco/soc/qualcomm-sm8250/linux/-/archive/sm8250-7.3.0/linux-sm8250-7.3.0.tar.gz
sha256sum linux-sm8250-7.3.0.tar.gz   # archive utilisée ici : ffc8eb0aa6207417e576ac82a88e3b7fc3f22aec156b0f0d3c0f366502db82ff
tar xzf linux-sm8250-7.3.0.tar.gz && cd linux-sm8250-7.3.0
P=<chemin du dépôt>/patches/noyau
patch -p1 < $P/kebab-modem-noyau.patch                   # modem : DT, MHI fusion, sahara, wwan
patch -p1 < $P/kebab-voix-noyau.patch                    # q6voice, q6voice-mhi, canal 80, DT voix
patch -p1 < $P/kebab-satellite-noyau.patch               # relais MHI satellite
patch -p1 < $P/kebab-satellite-correctifs-20261221.patch # satellite : tempête d'uevents, status_cb
patch -p1 < $P/kebab-voix-correctifs-20261222.patch      # q6mvm voice_session_name, q6voice-mhi send_mailbox/mhi_vote
```

Ces 5 patchs ont été vérifiés le 30/12/2026 : appliqués dans cet ordre sur l'archive d'origine,
ils redonnent **exactement** les sources compilées.

## 4. Configuration

On part de la configuration du noyau qui tourne, puis on ajoute les options de
[`patches/noyau/kebab.config`](../patches/noyau/kebab.config) :

```sh
zcat /proc/config.gz > .config
./scripts/config --set-str LOCALVERSION "-voix" \
  -m WWAN -e WWAN_DEBUGFS -m MHI_WWAN_CTRL -m MHI_WWAN_MBIM -m MHI_NET \
  -m MHI_BUS_SAHARA_MODEM -m MHI_BUS_SATELLITE \
  -m SND_SOC_QDSP6_Q6VOICE -m SND_SOC_QDSP6_Q6VOICE_DAI -m SND_SOC_QDSP6_Q6VOICE_MHI
make olddefconfig
grep -E 'LOCALVERSION=|MHI_BUS_SAHARA|Q6VOICE_MHI|SATELLITE' .config
```

Ces options doivent déjà être présentes dans la configuration de la distribution :
`QRTR=y`, `QRTR_MHI=m`, `MHI_BUS=m`, `MHI_BUS_PCI_GENERIC=m`, `QCOM_PD_MAPPER=y`, `DEBUG_FS=y`.

`LOCALVERSION` sépare les modules (`/lib/modules/7.3.0-voix`) de ceux de la distribution.
Historiquement, la première version s'appelait `-modem`.

## 5. Compilation

```sh
make -j$(nproc) Image.gz modules dtbs 2>&1 | tee ../build.log
ls -l arch/arm64/boot/Image.gz arch/arm64/boot/dts/qcom/sm8250-oneplus-kebab.dtb
cat include/config/kernel.release          # → 7.3.0-voix
```

## 6. Firmwares

```sh
# Partition modem en lecture seule
mkdir -p /mnt/modemfw && mount -o ro /dev/disk/by-partlabel/modem_a /mnt/modemfw
# Firmware du SDX55 (18 fichiers)
mkdir -p /lib/firmware/sdx55m && cp /mnt/modemfw/image/sdx55m/* /lib/firmware/sdx55m/
# Copies attendues par le DTB
mkdir -p /lib/firmware/postmarketos
for f in adsp cdsp slpi venus; do cp /lib/firmware/qcom/sm8250/OnePlus/kebab/$f.mbn /lib/firmware/postmarketos/; done
```

Le lien `modem_pr` (configs opérateur MCFG) est posé par `tqftpserv-sdx55.service` au démarrage.

## 7. Installation du noyau et création de l'image boot

```sh
sync
make INSTALL_MOD_STRIP=1 modules_install                      # STRIP obligatoire, sinon boot.img trop gros
cp arch/arm64/boot/Image.gz /boot/vmlinuz
cp arch/arm64/boot/dts/qcom/sm8250-oneplus-kebab.dtb /boot/dtbs/qcom/sm8250-oneplus-kebab.dtb
echo 7.3.0-voix > /usr/share/kernel/postmarketos-qcom-sm8250/kernel.release   # sinon mkinitfs prend les anciens modules
sync
mkinitfs 2>&1 | tee ../mkinitfs.log                           # génère l'initramfs, puis boot-deploy reflashe boot_a
grep -E 'Generating for kernel version' ../mkinitfs.log       # → 7.3.0-voix
head -c $(stat -c %s /boot/boot.img) /dev/disk/by-partlabel/boot_a | cmp - /boot/boot.img && echo "boot_a à jour"
```

`mkinitfs` appelle `boot-deploy`, qui construit une image boot Android (header v2, pagesize 4096,
dtb inclus) selon le `deviceinfo` de l'appareil, puis l'écrit dans `boot_a`. Tailles attendues :
initramfs ~14,5 Mo, `boot.img` ~30 Mo. Avec 42 Mo et 55 Mo, c'est que les modules n'ont pas été
« strippés ».

⚠️ Une mise à jour `apk` du paquet noyau de la distribution écrase `vmlinuz` et `kernel.release` :
il faut alors refaire l'étape 7.

Après le redémarrage : `uname -r` doit afficher `7.3.0-voix`, et
`dmesg | grep -iE 'mhi|sahara|q6voice'` doit montrer le modem et la voix.

## 8. Programmes du modem

```sh
cd <chemin du dépôt>/sources-userspace
# Serveur TFTP du modem (tqftpserv patché : instance 3, réessai sur EAGAIN, plafonds)
cd tqftpserv-sdx55
gcc -O2 -DHAVE_ZSTD -o tqftpserv-sdx55 tqftpserv.c translate.c zstd-decompress.c -I. -lqrtr -lzstd
install -Dm755 tqftpserv-sdx55 /usr/bin/tqftpserv-sdx55
cd ../kebab-modem-tools
gcc -O2 -o mhi_efs_sync mhi_efs_sync.c && install -Dm755 mhi_efs_sync /usr/bin/mhi_efs_sync
gcc -O2 -o diag_reader diag_reader.c   && install -Dm755 diag_reader /usr/bin/diag_reader
# pm_service_native : NE PAS installer (suspect de redémarrages brutaux, chapitre 2)
```

On peut aussi construire des paquets avec `abuild` grâce aux `APKBUILD` fournis.

## 9. Scripts, services et règles

```sh
D=<chemin du dépôt>
mkdir -p /root/kebab-modem/voix
cp $D/scripts/modem-up.sh $D/scripts/modem-cycle.sh $D/scripts/data-up.sh /root/kebab-modem/
chmod +x /root/kebab-modem/*.sh
# Aide au démarrage précoce de la voix (tests)
cp $D/scripts/voix/* /root/kebab-modem/voix/
gcc -O2 -o /root/kebab-modem/voix/voix-tot /root/kebab-modem/voix/voix-tot.c -l:libasound.so.2

# udev : ports EFS/QMI ignorés par MM, mhi_hwip0 rattaché, pas de L0s sur le lien du modem
cp $D/systeme/udev/*.rules /etc/udev/rules.d/ && udevadm control --reload

# systemd
cp $D/systeme/systemd/tqftpserv-sdx55.service $D/systeme/systemd/mhi-efs-sync.service \
   $D/systeme/systemd/modem-up.service $D/systeme/systemd/modem-no-suspend.service \
   $D/systeme/systemd/data-up.service /etc/systemd/system/
mkdir -p /etc/systemd/system/tqftpserv-sdx55.service.d
cp $D/systeme/systemd/tqftpserv-sdx55-plafonds.conf /etc/systemd/system/tqftpserv-sdx55.service.d/plafonds.conf
systemctl daemon-reload
systemctl disable --now tqftpserv                 # remplacé par tqftpserv-sdx55
systemctl enable tqftpserv-sdx55 mhi-efs-sync modem-up modem-no-suspend
# data-up reste désactivé (données mobiles à la main : /root/kebab-modem/data-up.sh)

# Voix
cp $D/systeme/modprobe/q6mvm-vsid.conf $D/systeme/modprobe/zz-mhi-satellite-off.conf /etc/modprobe.d/
mkdir -p /usr/share/q6voiced && cp $D/systeme/q6voiced.conf /usr/share/q6voiced/
systemctl enable q6voiced
sync; reboot
```

## 10. Vérifications après le redémarrage

```sh
uname -r                                        # 7.3.0-voix
journalctl -b -u modem-up                       # services nœud 3 : ~41, Mode 'online', SIM ready
qrtr-lookup | awk '$4==3' | wc -l               # ≥ 30
mmcli -L && mmcli -m any | grep -E 'state|access tech|operator'
dmesg | grep -iE 'voice mailbox|voice channel|mailbox configured'
aplay -l | grep -i voice                        # PCM CS-Voice (hw:O8T,14)
```

En cas d'échec : `MODEM_MODES='gsm|umts' /root/kebab-modem/modem-up.sh --cycle` (**une seule
fois**, voir chapitre 5).

## 11. Réglages de mixeur pour un test de voix

```sh
amixer -c O8T cset name='TERT_MI2S_RX Voice Mixer CS-Voice' 1
amixer -c O8T cset name='CS-Voice Capture Mixer VA_CODEC_DMA_TX_0' 1
# + le chemin micro VA DMIC du profil UCM HiFi
```

Pour tester le satellite (fait planter le modem en appel à ce jour, voir chapitre 9) :
```sh
zstd -dc /lib/modules/$(uname -r)/kernel/drivers/bus/mhi/host/mhi_satellite.ko.zst > /tmp/mhi_satellite.ko
insmod /tmp/mhi_satellite.ko
```
