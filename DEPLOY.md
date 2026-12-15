# Paano i-online ang Squid System (shareable login link)

## Importante
Ang **GitHub** ay para sa **code/storage** lang. Kapag binuksan ang GitHub link, makikita ang files, **hindi** ang tumatakbong login form.

Para magkaroon ng link na pwede i-share sa instructor at **automatic na magbukas ang login form**, kailangang i-upload ang system sa **web host na may PHP + MySQL**. Susundin natin ang **AlwaysData** (kapareho ng `sabroso.alwaysdata.net` na halimbawa mo).

---

## Step 1 — Gumawa ng AlwaysData account
1. Pumunta sa **https://www.alwaysdata.com/**
2. Mag-**Sign up** (puwede ang free plan).
3. Mag-login sa **https://admin.alwaysdata.com/login/**.

> I-open ang browser tab na binuksan ko na para dito kung nandoon ka pa.

---

## Step 2 — Gumawa ng website (PHP site)
Sa AlwaysData admin:

1. Pumunta sa **Web → Sites → Add a site**
2. Piliin ang type na **PHP**
3. Sa **Address**, isulat ang subdomain mo, halimbawa:
   ```text
   islecatch.alwaysdata.net
   ```
   (Pwede mong palitan ang `islecatch` ng pangalan mo.)
4. **PHP version:** 8.2 o mas bagong available.
5. **Root directory:** halimbawa:
   ```text
   /www/islecatch/
   ```
   Kung wala pa ito, gawin muna sa **Remote access → File manager**.
6. I-save ang site.

---

## Step 3 — Gumawa ng MySQL database
Sa AlwaysData admin:

1. Pumunta sa **Databases → MySQL/MariaDB → Add a database**
2. Halimbawa:
   - Database name: `islecatch_squid`
   - User: `islecatch_db`
   - Password: (gawa ka ng sarili mong malakas na password)
3. Tandaan ang **connection details**. Karaniwang:
   ```text
   Host:     mysql-YOUR-ACCOUNT.alwaysdata.net
   Port:     3306
   User:     islecatch_db
   Password: ********
   Database: islecatch_squid
   ```
   Makikita ang eksaktong values sa **Databases → MySQL**.

---

## Step 4 — I-upload ang files
1. Sa AlwaysData admin, pumunta sa **Remote access → File manager**.
2. Buksan ang root directory ng site mo (`/www/islecatch/`).
3. I-upload ang:
   ```text
   C:\xampp\htdocs\squid_system\squid-system-deploy.zip
   ```
4. **I-extract ito doon sa root directory**.

⚠️ Dapat maging ganito ang itsura sa loob ng site folder:

```text
/www/islecatch/
├── login.php
├── index.php
├── dashboard.php
├── inventory.php
├── menu.php
├── reports.php
├── db.php
├── assets/
├── database/
└── includes/
```

Hindi ito dapat mangyari:

```text
/www/islecatch/squid_system/login.php   ← mali
```

Kung ganun, ilipat ang lahat ng files pataas sa root.

---

## Step 5 — I-import ang database
1. Pumunta sa **https://phpmyadmin.alwaysdata.com/**
2. Mag-login gamit ang DB user/password mula sa Step 3.
3. Piliin ang database mo (`islecatch_squid`).
4. Click ang **Import** tab.
5. Piliin ang file na ito mula sa ZIP:
   ```text
   database/schema.sql
   ```
6. Click **Go / Import**.

Tapos may laman na ang database. Hindi na kailangang patakbuhin ang migration para sa bagong database.

---

## Step 6 — I-edit ang `db.php`
Sa AlwaysData **File manager**, buksan ang `db.php` at i-edit ang lines 20–27:

```php
$use_cloud_db = true;

if ($use_cloud_db) {
    $host     = 'mysql-YOUR-ACCOUNT.alwaysdata.net';
    $user     = 'islecatch_db';
    $password = 'your-db-password';
    $dbname   = 'islecatch_squid';
    $port     = 3306;
}
```

Palitan ang mga placeholder ng **eksaktong values mula sa Step 3**. I-save ang file.

---

## Step 7 — Ang shareable link mo
Buksan ito (pareho ng style ng `sabroso.alwaysdata.net/login`):

```text
https://islecatch.alwaysdata.net/login
```

Gumagana rin ang:

```text
https://islecatch.alwaysdata.net/login.php
https://islecatch.alwaysdata.net/
```

Automatic nitong ipapakita ang **Isle Catch Eatery login form**. I-copy ang link na ito at i-send sa instructor niyo.

> Ang `/login` ay ginawang magandang URL gamit ang `.htaccess` sa root. Huwag burahin ang file na yun.

Kapag nag-register ang unang account, siya ang magiging **Manager**.

---

## Kung may error

| Error | Dahilan | Ayos |
|---|---|---|
| `Database connection failed` | Mali ang host/user/password/dbname sa `db.php` | I-check ulit ang **Databases → MySQL** sa AlwaysData |
| Blank page / 404 | Nasa loob ng subfolder ang files | Ilipat ang lahat sa site root |
| 500 error | PHP version masyadong luma | Piliin ang PHP 8.2+ sa site settings |
| `database/` forbidden | Normal ito | Huwag direktang buksan ang folder; nandito lang ang SQL file |

---

## Tungkol sa GitHub repo
Ang repo mo ay nananatiling para sa **code backup**:

```text
https://github.com/shandymacabenlar-wq/IslecatchFishingNights
```

Kung gusto mo ring Kumpleto ang GitHub, i-upload din doon ang missing folders:

```text
assets/
database/
includes/
```

Pero **hindi ito kailangan** para ma-open ang live login form. Ang live link ay ang AlwaysData link mula sa Step 7.
