# PHP 8.6 — verificare

## Windows

Mediu:

- Windows x64;
- PHP **8.6.0 NTS** (Visual C++ 2026);
- PHP devel pack **8.6.1 NTS VS18 x64**;
- `php_pdo_informix_86.dll` și `ifx_86.dll` compilate din sursele proiectului;
- CSDK 4.50.FC12W12.

### Compilare

Compilarea folosește `pdo_informix/extension/build.bat` și
`ifx_informix/build-ifx.bat`, cu devel pack-ul PHP 8.6:

```bat
cd pdo_informix\extension
build.bat "<php-devel-8.6>" "<csdk>" php_pdo_informix_86.dll

cd ..\..\ifx_informix
build-ifx.bat "<php-devel-8.6>" ifx_86.dll "<csdk>"
```

### Încărcare

```powershell
$php = '<php-8.6>\php.exe'
$pdo = '<project>\pdo_informix\extension\php_pdo_informix_86.dll'
$ifx = '<project>\ifx_informix\ifx_86.dll'

& $php -n -d "extension=$pdo" -d "extension=$ifx" -r @'
printf("PHP=%s\n", PHP_VERSION);
printf("pdo_informix=%s\n", extension_loaded("pdo_informix") ? "yes" : "no");
printf("ifx=%s\n", extension_loaded("ifx") ? "yes" : "no");
printf("ifx_pdo=%s\n", extension_loaded("ifx_pdo") ? "yes" : "no");
printf("ifx_funcs=%d\n", count(get_extension_funcs("ifx") ?: []));
printf("pdo_funcs=%d\n", count(get_extension_funcs("pdo_informix") ?: []));
printf("drivers=%s\n", implode(",", PDO::getAvailableDrivers()));
'@
```

Rezultat:

```text
PHP=8.6.0
pdo_informix=yes
ifx=yes
ifx_pdo=no
ifx_funcs=39
pdo_funcs=0
drivers=informix
```

Output salvat: [`WINDOWS-PHP86-LOAD.txt`](WINDOWS-PHP86-LOAD.txt).

## Linux

Pe RHEL a fost construit un PHP 8.6.1 separat, în `/opt/php86`, fără Remi:

```bash
cd ~/php-8.6.1
./configure --prefix=/opt/php86 --disable-all --enable-cli --enable-pdo \
  --disable-cgi --disable-phpdbg --without-pear
make -j"$(nproc)"
sudo make install
```

Apoi au fost compilate extensiile cu `phpize`/`php-config` din `/opt/php86`:

```bash
export INFORMIXDIR=/opt/ibm/informix
export LD_LIBRARY_PATH="$INFORMIXDIR/lib:$INFORMIXDIR/lib/cli:$INFORMIXDIR/lib/esql"

cd ~/php-informix-extension/pdo_informix/src
/opt/php86/bin/phpize
./configure --with-php-config=/opt/php86/bin/php-config \
  --with-pdo-informix="$INFORMIXDIR"
make -j"$(nproc)"
sudo make install

cd ../../ifx_informix
/opt/php86/bin/phpize
LDFLAGS="-L$INFORMIXDIR/lib/cli -L$INFORMIXDIR/lib/esql" \
  ./configure --with-php-config=/opt/php86/bin/php-config \
  --with-ifx="$INFORMIXDIR"
make -j"$(nproc)"
sudo make install
```

Încărcare:

```bash
/opt/php86/bin/php -n \
  -d extension=pdo_informix \
  -d extension=ifx \
  -r 'printf("PHP=%s pdo=%s ifx=%s funcs=%d drivers=%s\n",
      PHP_VERSION,
      extension_loaded("pdo_informix") ? "yes" : "no",
      extension_loaded("ifx") ? "yes" : "no",
      count(get_extension_funcs("ifx") ?: []),
      implode(",", PDO::getAvailableDrivers()));'
```

Rezultat:

```text
PHP=8.6.1 pdo=yes ifx=yes funcs=39 drivers=informix
```

Output salvat: [`LINUX-PHP86-LOAD.txt`](LINUX-PHP86-LOAD.txt).

## Test all-types

Încărcarea modulelor PHP 8.6 a trecut pe Windows și Linux. Testul complet
`ifx-all-types-run.php` are nevoie de credențiale valide pentru baza de date.

La ultima verificare, serverul IDS a răspuns cu:

```text
SQLCODE=-951 Incorrect password or user ... is not known on the database server
```

Am verificat și perechea folosită anterior (`informix` / `informix`):

- prin PDO, cu `127.0.0.1`, `localhost`, numele Windows și aliasul `lo_ifxc`;
- prin `ifx_connect` direct, cu DSN explicit.

Toate au returnat același `-951`. Prin urmare nu este o problemă de PHP 8.6;
userul sau parola bazei de date s-au schimbat, ori userul nu mai există.

Testul de tabelă trebuie reluat după ce `IFX_TEST_USER` și
`IFX_TEST_PASSWORD` sunt actualizate:

```bash
IFX_TEST_PASSWORD='<password>' \
IFX_TEST_USER='<db-user>' \
php ifx-all-types-run.php
```

Nu există credențiale salvate în teste sau în documentație.
