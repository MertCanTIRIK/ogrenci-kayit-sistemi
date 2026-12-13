# Öğrenci Kayıt Sistemi

[Türkçe](#türkçe) | [English](#english)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-blue)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

| | | |
|---|---|---|
| ![Ana menü](docs/ekran-goruntuleri/01-ana-menu.png) | ![Öğrenci kaydı](docs/ekran-goruntuleri/02-ogrenci-kayit.png) | ![Öğrenci listesi](docs/ekran-goruntuleri/03-ogrenci-listesi.png) |
| Ana menü | Öğrenci kayıt formu | Kayıtlı öğrenciler |

---

## Türkçe

### Hakkında
Öğrenci bilgilerini kaydetmek, listelemek, düzenlemek ve silmek için yazılmış bir masaüstü uygulamasıdır. Okul veya kurs ön kayıtlarında öğrenci bilgilerini tek yerde toplamak için tasarlanmıştır.

### Özellikler
- Öğrenci kaydı: TC kimlik no, ad, soyad, geldiği okul, adres, telefon, LGS puanı, doğum tarihi
- Öğrenciye fotoğraf ekleme
- En sevdiği ve sevmediği ders, kulüp seçimi ve açıklama alanı
- Kayıtlı öğrencileri fotoğraflarıyla listeleme
- Kayıt düzenleme ve onaylı silme
- Kaydırılabilir, koyu temalı arayüz

### Kullanılan teknolojiler
- **Python 3**
- **Tkinter** (masaüstü arayüz)
- **Pillow** (fotoğraf gösterme)
- **SQLite** (veritabanı)

### Veritabanı
Program ilk açıldığında çalıştığı klasörde `kayitlar.db` dosyasını ve `Ogrenciler` tablosunu kendisi oluşturur. Ayrıca kurulum gerekmez.

| Alan | Açıklama |
|---|---|
| `tc` | TC kimlik no (benzersiz) |
| `ad`, `soyad` | Öğrencinin adı ve soyadı |
| `geldiği_okul`, `adres`, `telefon_numarası` | İletişim ve okul bilgisi |
| `lgs_puan`, `doğum_tarihi` | LGS puanı ve doğum tarihi |
| `foto_yolu` | Seçilen fotoğrafın dosya yolu |
| `sevdigi_ders`, `sevmedigi_ders`, `kulup`, `aciklama` | Ek bilgiler |

> Veritabanı dosyası `.gitignore` ile GitHub'a yüklenmez. Gerçek öğrenci verisini depoya eklemeyin.

### Kurulum
```bash
pip install -r requirements.txt
python sistem_kodu.py
```

### Kendinize uyarlama
- **Alan eklemek:** `_veritabani_olustur` içindeki tabloya sütun ekleyin, `ogrenci_formu_goster` içine aynı alan için bir giriş kutusu ekleyin.
- **Kulüp listesi:** `ogrenci_formu_goster` içindeki `kulup_listesi` listesini kendi kulüplerinizle değiştirin.
- **Veritabanı yeri:** Dosyanın başındaki `DB_PATH` değerini değiştirerek veritabanını başka bir klasörde tutabilirsiniz.
- **Renkler:** Dosyanın başındaki `ARKA_PLAN`, `BUTON_RENK`, `YAZI_RENK` gibi sabitleri değiştirerek temayı değiştirebilirsiniz.

---

## English

### About
A desktop application for registering, listing, editing and deleting student records, designed to keep pre-registration data for a school or course in one place.

### Features
- Student records: national ID, name, previous school, address, phone, LGS (high school entrance exam) score, date of birth
- Student photo
- Favorite and least favorite subject, club selection and notes
- Student list with photos
- Editing and confirmed deletion
- Scrollable dark-themed interface

### Tech stack
Python 3, Tkinter, Pillow and SQLite.

### Database
On first launch the app creates `kayitlar.db` and the `Ogrenciler` table next to the script. No setup is needed. The database file is excluded from Git; do not commit real student data.

### Getting started
```bash
pip install -r requirements.txt
python sistem_kodu.py
```

### Customizing
- Add a column in `_veritabani_olustur` and a matching input in `ogrenci_formu_goster`.
- Replace the `kulup_listesi` list with your own clubs.
- Change the color constants (`ARKA_PLAN`, `BUTON_RENK`, ...) at the top of the file.
- Change `DB_PATH` to store the database elsewhere.

---

**Geliştirici / Developer:** Mert Can Tırık

Tüm hakları saklıdır. Bu depo portföy amacıyla paylaşılmıştır. / All rights reserved. Shared for portfolio purposes.
