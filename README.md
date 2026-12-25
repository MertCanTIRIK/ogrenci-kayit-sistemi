# Öğrenci Kayıt Sistemi

[Türkçe](#türkçe) | [English](#english)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-blue)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

![Kısa tanıtım videosu / Short demo](docs/ekran-goruntuleri/tanitim.gif)

| | | |
|---|---|---|
| ![Ana menü](docs/ekran-goruntuleri/01-ana-menu.png) | ![Öğrenci kaydı](docs/ekran-goruntuleri/02-ogrenci-kayit.png) | ![Öğrenci listesi](docs/ekran-goruntuleri/03-ogrenci-listesi.png) |
| Ana menü / Main menu | Kayıt formu / Registration form | Kayıtlı öğrenciler / Student list |

<sub>Görüntülerdeki öğrenciler uydurmadır. / The students in the images are fictional.</sub>

---

## Türkçe

### Bu proje ne işe yarar?
Okul veya kurslarda öğrenci ön kaydı alırken bilgileri kâğıt formlar yerine bilgisayarda toplamak için yazılmış bir masaüstü programıdır. Öğrencinin kimlik, iletişim, okul ve sınav bilgileri fotoğrafıyla birlikte tek yerde durur.

### Nasıl kullanılır?
Program açıldığında dört düğmeli bir ana menü gelir:

| Düğme | Ne yapar? |
|---|---|
| **Öğrenci Kaydet** | Formu doldurup yeni öğrenci ekler |
| **Kayıtlı Öğrencileri Listele** | Bütün öğrencileri fotoğraflarıyla gösterir |
| **Öğrenci Kayıt Düzenle** | Daha önce girilen bilgileri değiştirir |
| **Öğrenci Sil** | Onay sorduktan sonra kaydı siler |

### Özellikler
- TC kimlik no, ad, soyad, geldiği okul, adres, telefon, LGS puanı ve doğum tarihi kaydı
- Öğrenciye fotoğraf ekleme
- En sevdiği ve sevmediği ders, kulüp seçimi ve açıklama alanı
- Aynı TC ile ikinci kez kayıt yapılmasını engelleme
- Silmeden ve değiştirmeden önce onay sorma
- Göz yormayan koyu renkli arayüz

### Kullanılan teknolojiler
| Teknoloji | Ne için kullanıldı? |
|---|---|
| **Python 3** | Programın kendisi |
| **Tkinter** | Pencereler ve formlar |
| **SQLite** | Bilgilerin saklandığı veritabanı |
| **Pillow** | Öğrenci fotoğraflarını gösterme |

### Veritabanı
Ayrı bir veritabanı kurmanız gerekmez. Program ilk açıldığında `kayitlar.db` dosyasını ve içindeki `Ogrenciler` tablosunu kendisi oluşturur. Her satır bir öğrencidir.

| Alan | Açıklama |
|---|---|
| `tc` | TC kimlik no. Her öğrencide farklıdır. |
| `ad`, `soyad` | Öğrencinin adı ve soyadı |
| `geldiği_okul`, `adres`, `telefon_numarası` | Okul ve iletişim bilgisi |
| `lgs_puan`, `doğum_tarihi` | LGS puanı ve doğum tarihi |
| `foto_yolu` | Seçilen fotoğrafın bilgisayardaki yeri |
| `sevdigi_ders`, `sevmedigi_ders`, `kulup`, `aciklama` | Ek bilgiler |

> Fotoğrafın kendisi değil, sadece dosya yolu kaydedilir. Fotoğrafı başka klasöre taşırsanız listede görünmez.
>
> Veritabanı dosyası GitHub'a yüklenmez. Gerçek öğrenci bilgilerini depoya eklemeyin.

### Kurulum
**1. Projeyi indirin.** İki yoldan biri yeterlidir:

- **Kolay yol:** Bu sayfanın üstündeki yeşil **Code** düğmesine basın, **Download ZIP** seçin ve inen dosyayı klasöre çıkarın.
- **Git ile:**
  ```bash
  git clone https://github.com/MertCanTIRIK/ogrenci-kayit-sistemi.git
  cd ogrenci-kayit-sistemi
  ```

**2. Python'u kurun.** [python.org](https://www.python.org/downloads/) adresinden Python 3.10 veya üstünü indirin. Windows'ta kurulum ekranındaki **"Add python.exe to PATH"** kutusunu işaretleyin, yoksa komutlar çalışmaz.

**3. Proje klasöründe bir komut penceresi açın.** Windows'ta klasörün adres çubuğuna `cmd` yazıp Enter'a basmanız yeterli.

**4. Gerekli paketi kurun:**
```bash
pip install -r requirements.txt
```

**5. Çalıştırın:**
```bash
python sistem_kodu.py
```

### Sık karşılaşılan sorunlar
| Sorun | Çözüm |
|---|---|
| "Lütfen tüm alanları doğru doldurun!" | TC, LGS puanı ve doğum tarihi **sadece rakamla** yazılmalıdır. Doğum tarihini noktasız yazın: 2 Temmuz 2011 için `20110702`. |
| "Bu TC ile zaten bir öğrenci kayıtlı!" | Aynı öğrenci daha önce eklenmiş. **Öğrenci Kayıt Düzenle** bölümünü kullanın. |
| `No module named PIL` | 4. adımdaki komutu çalıştırın. |
| Linux'ta `No module named tkinter` | `sudo apt install python3-tk` |

### Kendinize uyarlama
- **Yeni alan:** `_veritabani_olustur` içindeki tabloya sütun, `ogrenci_formu_goster` içindeki forma giriş kutusu ekleyin.
- **Kulüpler:** `ogrenci_formu_goster` içindeki `kulup_listesi`.
- **Veritabanının yeri:** Dosyanın başındaki `DB_PATH`.
- **Renkler:** Dosyanın başındaki `ARKA_PLAN`, `BUTON_RENK` ve `YAZI_RENK`.

---

## English

### What does this project do?
It is a desktop program for collecting student pre-registrations at a school or course on a computer instead of on paper forms. A student's identity, contact, school and exam details are kept in one place together with a photo.

### How do you use it?
The program opens with a main menu of four buttons:

| Button | What it does |
|---|---|
| **Öğrenci Kaydet** (Register student) | Fills in the form and adds a new student |
| **Kayıtlı Öğrencileri Listele** (List students) | Shows all students with their photos |
| **Öğrenci Kayıt Düzenle** (Edit student) | Changes details entered earlier |
| **Öğrenci Sil** (Delete student) | Deletes a record after asking for confirmation |

### Features
- Records national ID, name, previous school, address, phone, LGS (high school entrance exam) score and date of birth
- Student photo
- Favorite and least favorite subject, club selection and notes
- Prevents registering the same national ID twice
- Asks for confirmation before deleting or changing a record
- Dark interface that is easy on the eyes

### Tech stack
| Technology | Used for |
|---|---|
| **Python 3** | The program itself |
| **Tkinter** | Windows and forms |
| **SQLite** | The database |
| **Pillow** | Showing student photos |

### Database
No separate database is needed. On first launch the program creates the `kayitlar.db` file and the `Ogrenciler` (students) table inside it. Each row is one student.

| Field | Description |
|---|---|
| `tc` | National ID, unique for each student |
| `ad`, `soyad` | First and last name |
| `geldiği_okul`, `adres`, `telefon_numarası` | Previous school, address and phone |
| `lgs_puan`, `doğum_tarihi` | LGS score and date of birth |
| `foto_yolu` | Location of the chosen photo on the computer |
| `sevdigi_ders`, `sevmedigi_ders`, `kulup`, `aciklama` | Favorite subject, least favorite subject, club, notes |

> Only the path of the photo is saved, not the photo itself. If you move the photo, it will not appear in the list.
>
> The database file is not uploaded to GitHub. Do not add real student data to the repository.

### Installation
**1. Download the project.** Either way works:

- **Easy way:** press the green **Code** button at the top of this page, choose **Download ZIP** and extract the file.
- **With Git:**
  ```bash
  git clone https://github.com/MertCanTIRIK/ogrenci-kayit-sistemi.git
  cd ogrenci-kayit-sistemi
  ```

**2. Install Python.** Get Python 3.10 or newer from [python.org](https://www.python.org/downloads/). On Windows, tick **"Add python.exe to PATH"** in the installer, otherwise the commands will not work.

**3. Open a command window in the project folder.** On Windows, type `cmd` in the folder's address bar and press Enter.

**4. Install the required package:**
```bash
pip install -r requirements.txt
```

**5. Run it:**
```bash
python sistem_kodu.py
```

### Common problems
| Problem | Solution |
|---|---|
| "Lütfen tüm alanları doğru doldurun!" (fill in all fields correctly) | National ID, LGS score and date of birth accept **digits only**. Write the date without dots, for example `20110702` for 2 July 2011. |
| "Bu TC ile zaten bir öğrenci kayıtlı!" (ID already registered) | The student already exists. Use **Öğrenci Kayıt Düzenle** instead. |
| `No module named PIL` | Run the command in step 4. |
| `No module named tkinter` on Linux | `sudo apt install python3-tk` |

### Customizing
- **New field:** add a column in `_veritabani_olustur` and an input box in `ogrenci_formu_goster`.
- **Clubs:** the `kulup_listesi` list in `ogrenci_formu_goster`.
- **Database location:** `DB_PATH` at the top of the file.
- **Colors:** `ARKA_PLAN`, `BUTON_RENK` and `YAZI_RENK` at the top of the file.

---

**Geliştirici / Developer:** Mert Can Tırık

Tüm hakları saklıdır. Bu depo portföy amacıyla paylaşılmıştır. / All rights reserved. Shared for portfolio purposes.
