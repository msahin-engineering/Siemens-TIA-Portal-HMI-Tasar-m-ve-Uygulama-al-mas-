
# Siemens TIA Portal V18 – HMI Tasarım ve Uygulama Çalışması

## 📌 Proje Hakkında

Bu proje, Siemens TIA Portal V18 ve WinCC ortamında HMI (Human Machine Interface) tasarımı ve uygulamaları konusunda pratik kazanmak amacıyla hazırlanmıştır.

Örnek uygulama olarak bir termik santralin Ünite 1 sistemleri ele alınmış; türbin, güç trafosu, kazan ve elektrofiltre için ayrı HMI izleme ekranları oluşturulmuştur.

Çalışmanın temel amacı, endüstriyel otomasyon sistemlerinde kullanılan operatör panellerinin tasarımını öğrenmek, HMI ekranları arasında geçiş işlemlerini uygulamak ve tag yönetimi konusunda deneyim kazanmaktır.

## 🛠️ Kullanılan Yazılımlar ve Donanım Konfigürasyonu

- Siemens TIA Portal V18
- SIMATIC WinCC
- Siemens S7-1200 – CPU 1214C DC/DC/DC
- SIMATIC HMI KTP700 Basic PN
- WinCC RT Simulator

## 🎯 Çalışmanın Kapsamı

Bu uygulamada aşağıdaki konular üzerinde çalışılmıştır:

- HMI ana ekran tasarımı
- Birden fazla HMI ekranı oluşturma
- Ekranlar arası geçiş ve navigasyon
- HMI tag tanımlamaları
- Dahili HMI değişkenlerinin kullanımı
- Text List oluşturma ve değer eşleştirme
- Açılır liste üzerinden ekran seçimi
- Butonlar aracılığıyla ekran değiştirme
- Sayısal gösterge alanlarının tasarlanması
- WinCC Runtime ortamında ekranların simülasyonu

## 🖥️ Uygulama Görselleri

### 1. HMI Ekran İsim Listesi

HMI ekranlarının seçilmesi için kullanılan Text List yapısı oluşturulmuştur. Her ekran belirli bir sayısal değerle eşleştirilmiştir.

![HMI Ekran İsim Listesi](01_HMI_Ekran_Isim_Listesi.png)

### 2. HMI Tag Tanımlamaları

HMI içerisinde ekran seçimi ve navigasyon işlemlerinde kullanılmak üzere dahili tag değişkenleri tanımlanmıştır.

![HMI Tag Tanımlamaları](02_HMI_Tag_Tanimlamalari.png)

### 3. Termik Santral Ana Ekranı

Termik santral uygulaması için ana operatör ekranı tasarlanmıştır.

Bu ekrandan türbin, trafo, kazan ve elektrofiltre sayfalarına geçiş yapılabilmektedir.

![Termik Santral Ana Ekranı](03_Termik_Santral_Ana_Ekran.png)

### 4. Türbin İzleme Ekranı

Türbin sistemi için örnek bir HMI izleme ekranı hazırlanmıştır.

Ekranda aşağıdaki proses parametreleri için sayısal gösterge alanları bulunmaktadır:

- Basınç miktarı
- Sıcaklık miktarı
- Devir sayısı
- Üretilen güç

![Türbin Kontrol Ekranı](04_Turbin_Kontrol_Ekrani.png)

### 5. Güç Trafosu İzleme Ekranı

Güç trafosuna ait temel parametrelerin görüntülenebilmesi amacıyla ayrı bir HMI ekranı oluşturulmuştur.

Ekranda bulunan parametreler:

- Yağ sıcaklığı
- Yağ seviyesi
- Giriş gerilimi
- Çıkış gerilimi

![Trafo İzleme Ekranı](05_Trafo_Izleme_Ekrani.png)

### 6. Kazan İzleme Ekranı

Termik santral kazan sistemi için proses parametrelerinin gösterildiği bir HMI ekranı tasarlanmıştır.

Ekranda bulunan parametreler:

- Ekonomizer su sıcaklığı
- Dom su seviyesi
- Kızdırıcı buhar basıncı

![Kazan Kontrol Ekranı](06_Kazan_Kontrol_Ekrani.png)

### 7. Kazan Ekranı – Alternatif Görünüm

Kazan izleme ekranının WinCC Runtime ortamındaki alternatif görünümü.

![Kazan Alternatif Ekranı](07_Kazan_Kontrol_Ekrani_Alternatif.png)

### 8. Elektrofiltre İzleme Ekranı

Elektrofiltre sistemi için baca gazı parametrelerinin görüntülendiği örnek bir HMI ekranı oluşturulmuştur.

Ekranda bulunan parametreler:

- Baca gazı NOx miktarı
- Baca gazı SO2 miktarı
- Baca gazı sıcaklığı

![Elektrofiltre İzleme Ekranı](08_Elektrofiltre_Izleme_Ekrani.png)

### 9. Açılır Liste ile Ekran Seçimi

HMI ana sayfasına açılır liste (Drop-down List) eklenerek ekranların listeden seçilebilmesi sağlanmıştır.

Bu çalışma kapsamında Text List ve dahili HMI tag yapılarının kullanımı üzerinde pratik yapılmıştır.

![Ana Ekran Seçim Listesi](09_Ana_Ekran_Secim_Listesi.png)

## ⚙️ HMI Navigasyon Yapısı

Uygulamada operatörün farklı ekranlar arasında geçiş yapabilmesi için navigasyon elemanları kullanılmıştır.

- Ana ekrandaki butonlarla ilgili sistem ekranına geçiş
- Alt ekranlardan ana sayfaya dönüş
- İleri ve geri navigasyon butonları
- Açılır liste üzerinden ekran seçimi
- Text List ve HMI tag ilişkilendirmesi

Bu yapı sayesinde çok sayfalı HMI projelerinde kullanılan temel ekran yönetimi işlemleri uygulanmıştır.

## 📂 Proje Dosyası

Siemens TIA Portal V18 proje arşivi:

`HMI'LARA SIRALI EKRAN EKLEME.zap18`

Proje dosyası TIA Portal V18 ortamında açılarak incelenebilir.

## 📚 Kazanılan Deneyimler

Bu çalışma sayesinde aşağıdaki konularda uygulama deneyimi kazanılması hedeflenmiştir:

- Siemens WinCC HMI geliştirme ortamının kullanılması
- Operatör paneli ekranlarının oluşturulması
- HMI nesnelerinin yapılandırılması
- Text List ve tag ilişkisinin anlaşılması
- Çok sayfalı HMI navigasyonunun tasarlanması
- Endüstriyel proses parametrelerinin HMI üzerinde gösterilmesi
- Runtime simülasyonu ile arayüzlerin test edilmesi

## 📝 Not

Bu proje, endüstriyel otomasyon ve HMI programlama alanında kendimi geliştirmek amacıyla hazırlanmış bir eğitim ve pratik çalışmasıdır.

Termik santral, uygulama senaryosu olarak kullanılmıştır. Görsellerdeki proses değerleri örnek gösterge alanlarıdır. Proje, gerçek bir termik santralin aktif kontrol sistemi olarak sunulmamaktadır.

Çalışmanın odağında Siemens TIA Portal ve WinCC kullanılarak HMI tasarım becerilerinin geliştirilmesi bulunmaktadır.

---

**Geliştirme Ortamı:** Siemens TIA Portal V18 / WinCC

**Proje Türü:** HMI Tasarım ve Uygulama Çalışması

**Alan:** Elektrik-Elektronik Mühendisliği / Endüstriyel Otomasyon
