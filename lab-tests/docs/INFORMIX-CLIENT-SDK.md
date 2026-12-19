# Informix Client SDK — instalare detaliată

Acest document descrie instalarea **IBM Informix Client SDK 4.50.FC12W12**
pentru:

- RHEL 10.x / Fedora x86_64;
- Windows x64.

Este vorba despre **Client SDK**, nu despre serverul Informix IDS și nu despre
pachetul vechi „Informix Connect”.

> Licența IBM se acceptă de către utilizator. Nu distribui arhiva CSDK și nu
> publica un fișier `installer.properties` cu `LICENSE_ACCEPTED=TRUE` dacă nu
> ai acceptat personal licența pentru instalarea respectivă.

## 1. Ce fișier trebuie descărcat

Pentru Linux x86_64:

```text
ibm.csdk.4.50.12.12.Linux.64.x86_64.tar
```

Pentru Windows x64:

```text
IBM Informix Client SDK 4.50.FC12W12 for Windows x64
```

Arhiva Linux este, de obicei, un TAR care conține un al doilea TAR și
instalerul:

```text
ibm.csdk.4.50.12.12.Linux.64.x86_64.tar
ibm.csdk.4.50.12.12.Linux.64.x86_64.tar.cosign.sig
installclientsdk
csdk.properties
README_csdk.txt
```

## 2. Cerințe Linux

### RHEL 10.x

```bash
sudo dnf install -y \
    libaio libnsl openssl \
    java-21-openjdk-headless \
    gnu-free-mono-fonts dejavu-sans-fonts
```

### Fedora

```bash
sudo dnf install -y \
    libaio libnsl ncurses-compat-libs openssl \
    java-21-openjdk-headless libxcrypt-compat \
    gnu-free-mono-fonts dejavu-sans-fonts
```

`libxcrypt-compat` furnizează `libcrypt.so.1`, necesar instalerului pe Fedora
nou. Fără el, instalerul se oprește cu:

```text
One or more prerequisite system libraries are not installed.
Install libcrypt.so.1
```

Pe RHEL, `ncurses-compat-libs` din EPEL poate intra în conflict cu
`ncurses-base` din RHEL 10; nu este obligatoriu pentru CSDK.

## 3. Extrage arhiva

```bash
mkdir -p ~/csdk-install
tar -xf ~/ibm.csdk.4.50.12.12.Linux.64.x86_64.tar -C ~/csdk-install
tar -xf ~/csdk-install/ibm.csdk.4.50.12.12.Linux.64.x86_64.tar \
    -C ~/csdk-install

ls -l ~/csdk-install/installclientsdk
```

## 4. Creează userul OS `informix` înainte de instalare

Instalerul rulează pași de tip:

```text
chown informix:informix ...
```

Dacă userul/grupul nu există, instalarea poate rămâne blocată la acest pas.
Creează-le înainte:

```bash
sudo groupadd -r informix 2>/dev/null || true
sudo useradd -r -g informix -d /opt/ibm/informix \
    -s /bin/bash informix 2>/dev/null || true

id informix
```

## 5. Fișierul de răspuns

Pornește de la fișierul inclus:

```bash
cd ~/csdk-install
cp csdk.properties installer.properties
```

Setează:

```bash
sed -i 's/^LICENSE_ACCEPTED=.*/LICENSE_ACCEPTED=TRUE/' installer.properties
sed -i 's#^USER_INSTALL_DIR=.*#USER_INSTALL_DIR=/opt/ibm/informix#' installer.properties
sed -i 's/^ENCRYPTION_LIBRARY=.*/ENCRYPTION_LIBRARY=OPENSSL/' installer.properties
```

`LICENSE_ACCEPTED=TRUE` înseamnă că **ai citit și ai acceptat licența IBM**.
Nu seta această valoare automat în alt mediu.

## 6. Instalare silențioasă

```bash
cd ~/csdk-install
sudo ./installclientsdk -i silent \
    -f /home/<ssh-user>/csdk-install/installer.properties
```

Dacă installerul nu este în directorul curent, folosește calea completă către
`installclientsdk`.

### Fedora: Java 21 și XSLT

Fedora poate avea Java 25 ca implicit. Instalerul CSDK folosește o extensie
XSLT care este blocată implicit de Java 25:

```text
Use of the extension function 'xalan://...ListReplace' is not allowed
```

Rulează instalerul cu Java 21:

```bash
sudo env \
  JAVA_HOME=/usr/lib/jvm/java-21-openjdk \
  PATH=/usr/lib/jvm/java-21-openjdk/bin:$PATH \
  JAVA_TOOL_OPTIONS="-Djdk.xml.enableExtensionFunctions=true -Djava.awt.headless=true" \
  ./installclientsdk -i silent -f /home/<ssh-user>/csdk-install/installer.properties
```

Dacă instalarea anterioară a eșuat parțial:

```bash
sudo rm -rf /opt/ibm/informix
```

și rulează din nou numai după ce ai verificat că nu există date de configurare
de care ai nevoie în director.

### Mod console

Dacă silent install nu pornește:

```bash
sudo ./installclientsdk -i console
```

Alege directory-ul:

```text
/opt/ibm/informix
```

și acceptă licența în consolă.

## 7. Verificare post-instalare

```bash
test -f /opt/ibm/informix/incl/cli/infxcli.h && echo headers=OK
test -f /opt/ibm/informix/incl/esql/sqlhdr.h && echo esql_headers=OK
test -f /opt/ibm/informix/lib/cli/libifcli.so && echo libifcli=OK
test -f /opt/ibm/informix/lib/cli/libifdmr.so && echo libifdmr=OK
```

Configurează loader-ul:

```bash
sudo tee /etc/ld.so.conf.d/informix.conf >/dev/null <<'EOF'
/opt/ibm/informix/lib
/opt/ibm/informix/lib/cli
/opt/ibm/informix/lib/esql
EOF

sudo ldconfig
ldd /opt/ibm/informix/lib/cli/libifcli.so | grep 'not found' || true
```

Variabile pentru shell:

```bash
export INFORMIXDIR=/opt/ibm/informix
export PATH="$INFORMIXDIR/bin:$PATH"
export LD_LIBRARY_PATH="$INFORMIXDIR/lib:$INFORMIXDIR/lib/cli:$INFORMIXDIR/lib/esql${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

`esql -V` poate afișa o cale internă `/usr/informix/...` dacă wrapper-ul are
un prefix compilat; verificarea header-elor și a bibliotecilor de mai sus este
suficientă pentru compilarea extensiilor.

## 8. Instalare pe Windows x64

1. Descarcă **IBM Informix Client SDK 4.50.FC12W12 for Windows x64**.
2. Rulează instalerul ca Administrator.
3. Alege **Client SDK**, nu serverul IDS.
4. Instalează în:

```text
C:\IBM\Informix_Client_SDK
```

5. Adaugă în `PATH`:

```text
C:\IBM\Informix_Client_SDK\bin
```

6. Verifică:

```powershell
Test-Path 'C:\IBM\Informix_Client_SDK\incl\cli\infxcli.h'
Test-Path 'C:\IBM\Informix_Client_SDK\lib\iclit09b.lib'
Test-Path 'C:\IBM\Informix_Client_SDK\bin\ifcli.dll'
```

7. Setează variabilele:

```powershell
$env:INFORMIXDIR = 'C:\IBM\Informix_Client_SDK'
$env:INFORMIXSERVER = '<server>'
$env:INFORMIXSQLHOSTS = 'C:\IBM\Informix\etc\sqlhosts'
$env:PATH = "$env:INFORMIXDIR\bin;$env:PATH"
```

Pentru compilarea extensiilor Windows este nevoie și de un **PHP devel pack**
potrivit cu versiunea PHP (headers + `php8.lib`) și de Visual Studio C++.

## 9. `sqlhosts`

Clientul are nevoie de o intrare validă:

```text
<server> olsoctcp <host> <service>
```

Exemplu generic:

```text
example_server olsoctcp db.example.invalid 9088
```

Fișierul este indicat prin:

```text
INFORMIXSQLHOSTS
```

Nu folosi numele reale în documentație sau în teste; păstrează-le în
environment-ul local.

## 10. Dezinstalare

Linux:

```bash
sudo /opt/ibm/informix/uninstall/uninstall_clientsdk/uninstallclientsdk
```

Windows:

```text
Apps & features → IBM Informix Client SDK → Uninstall
```

Înainte de dezinstalare, oprește procesele PHP/CSDK care folosesc bibliotecile.

## 11. Probleme frecvente

| Simptom | Cauză / soluție |
|---|---|
| `libcrypt.so.1` lipsește | Fedora: `sudo dnf install libxcrypt-compat` |
| Instalarea se blochează la `chown informix` | Creează userul/grupul `informix` înainte |
| `ListReplace` / XSLT error | Rulează cu Java 21 și `-Djdk.xml.enableExtensionFunctions=true` |
| Lipsește `libifcli.so` | Reia instalarea cu Java 21; verifică `lib/cli` |
| `Cannot find -lifcli` la build | Adaugă `-L$INFORMIXDIR/lib/cli` la `LDFLAGS` |
| `iclit09b.lib` lipsește pe Windows | Nu ai instalat Client SDK complet sau ai ales alt director |
| Clientul nu găsește serverul | Verifică `INFORMIXSERVER`, `INFORMIXSQLHOSTS`, firewall și serviciul IDS |

## 12. Licență și redistribuire

CSDK-ul este produs IBM și nu se redistribuie cu proiectul. Arhiva, installerul
și fișierele de răspuns care acceptă licența rămân locale. Pentru CI/publicare,
descarcă CSDK separat și acceptă licența în mediul tău.
