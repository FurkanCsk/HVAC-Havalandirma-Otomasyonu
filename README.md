# 🌬️ HVAC Havalandırma ve Fan Kontrol Otomasyonu (TIA Portal / S7-1200)

Bu proje, Siemens TIA Portal V14 ortamında S7-1200 PLC mantığı kullanılarak geliştirilmiş **termokupl ile sıcaklık ölçümü**, **sıcaklık bölgelerine göre kademeli fan hız kontrolü (0–27648 analog çıkış)**, **durum/uyarı lambaları** ve **çok yüksek sıcaklıkta `Clock_1Hz` destekli alarm** içeren bir HVAC havalandırma otomasyonu uygulamasıdır.

---

## ⚙️ Network Bazlı Sistem Çalışma Açıklamaları ve Ekran Görüntüleri

### Network 1: Ön Hazırlık / Lab Fonksiyon Çağrısı
`%FC9000` (`MHJ-PLC-Lab-Function-S71200`) bloğu çağrılarak simülasyon/donanım laboratuvar ortamı için gerekli temel fonksiyon akışı başlatılır.

![Network 1](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network1.png)

### Network 2: Ortam Sıcaklığını Okuma-1
`Sistem Start (%I0.0)` aktifken `Termokupl Giriş (%IW96)` adresinden okunan ham analog değer `MOVE` komutu ile `%MW10` (`Tag_1`) bellek alanına aktarılır.

![Network 2](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network2.png)

### Network 3: Ortam Sıcaklığını Okuma-2
`Sistem Start (%I0.0)` aktifken `%MW10` (`Tag_1`) içindeki tamsayı (`Int`) değer `CONV (Int to Real)` ile gerçel sayıya (`%MD12` / `Tag_2`) çevrilir, ardından `DIV` komutu ile `10.0`'a bölünerek gerçek sıcaklık değeri (`°C`) `%MD16` (`Ortam Sıcaklığı`) değişkenine yazılır.

![Network 3](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network3.png)

### Network 4: Fan1 ve Fan2 Çalışma (%50 Hızda)
`Sistem Start (%I0.0)` aktif ve `Ortam Sıcaklığı (%MD16)` `<= 20.0°C` iken `Fan1 (%QW30)` ve `Fan2 (%QW32)` çıkışlarına `13824` (%50 hız karşılığı) gönderilir; `Fan3 (%QW34)`, `Fan4 (%QW40)`, `Fan5 (%QW42)` ve `Fan6 (%QW44)` çıkışlarına `0` atanır ve `Düş_Sıc_Lambası (%Q0.0)` yakılır.

![Network 4](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network4.png)

### Network 5: Fan3 ve Fan4 Çalışma (%50 Hızda)
`Sistem Start (%I0.0)` aktif ve `Ortam Sıcaklığı (%MD16)` `20.0°C` ile `30.0°C` aralığındayken (`>= 20.0` ve `<= 30.0`), `Fan1 (%QW30)`, `Fan2 (%QW32)`, `Fan3 (%QW34)` ve `Fan4 (%QW40)` çıkışlarına `13824` (%50 hız) değeri aktarılır; `Fan5 (%QW42)` ve `Fan6 (%QW44)` `0` kalır ve `Nor_Sıc_Lambası (%Q0.1)` aktif edilir.

![Network 5](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network5.png)

### Network 6: Fan5 ve Fan6 Çalışma (%50 Hızda)
`Sistem Start (%I0.0)` aktif ve `Ortam Sıcaklığı (%MD16)` `30.0°C` ile `40.0°C` aralığındayken (`>= 30.0` ve `<= 40.0`), `Fan1 (%QW30)` ile `Fan6 (%QW44)` arasındaki tüm fan çıkışlarına `13824` (%50 hız) değeri gönderilir ve `Yuk_Sıc_Lambası (%Q0.2)` yakılır.

![Network 6](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network6.png)

### Network 7: Bütün Fanlar Maksimum Hızda Çalışma
`Sistem Start (%I0.0)` aktif ve `Ortam Sıcaklığı (%MD16)` `>= 40.0°C` olduğunda tüm fan çıkışlarına (`%QW30` – `%QW44`) tam kapasite karşılığı olan `27648` (%100 hız) değeri gönderilir ve `Çok_Yük_Sıc_Mem1 (%M20.0)` biti aktiflenir.

![Network 7](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network7.png)

### Network 8: Sistemi Durdurma
`Sistem Stop (%I0.1)` aktif olduğunda tüm fan analog çıkışlarına (`%QW30` – `%QW44`) `0` değeri gönderilerek fanlar durdurulur. Paralel dalda ise `Ortam Sıcaklığı (%MD16) >= 40.0°C` ve `Clock_1Hz (%M0.5)` darbesiyle `Çok_Yük_Sıc_Mem2 (%M20.1)` sürülür.

![Network 8](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network8.png)

### Network 9: Çok Yüksek Sıcaklıkta Sistem Kapalıyken Uyarma
`Sistem Start (%I0.0)` ile `Çok_Yük_Sıc_Mem1 (%M20.0)` aktif olduğunda veya sistem kapalıyken (`Sistem Stop (%I0.1)`) `Çok_Yük_Sıc_Mem2 (%M20.1)` tetiklendiğinde `Çok_Yük_Sıc_Lambası (%Q0.3)` sürülerek görsel uyarı sağlanır.

![Network 9](https://github.com/FurkanCsk/HVAC-Havalandirma-Otomasyonu/blob/main/Network9.png)

---

## 🔌 I/O ve Bellek Tablosu

| Sembolik İsim | Adres | Veri Tipi | Açıklama |
| :--- | :--- | :--- | :--- |
| **Sistem Start** | `%I0.0` | `Bool` | Sistemi başlatma girişi |
| **Sistem Stop** | `%I0.1` | `Bool` | Sistemi durdurma girişi |
| **Termokupl Giriş** | `%IW96` | `Int` | Sıcaklık sensörü ham analog girişi |
| **Fan1 – Fan2** | `%QW30`, `%QW32` | `Int` | 1. ve 2. fan analog hız çıkışı (`0–27648`) |
| **Fan3 – Fan4** | `%QW34`, `%QW40` | `Int` | 3. ve 4. fan analog hız çıkışı (`0–27648`) |
| **Fan5 – Fan6** | `%QW42`, `%QW44` | `Int` | 5. ve 6. fan analog hız çıkışı (`0–27648`) |
| **Düş_Sıc_Lambası** | `%Q0.0` | `Bool` | Düşük sıcaklık durum lambası (`<= 20.0°C`) |
| **Nor_Sıc_Lambası** | `%Q0.1` | `Bool` | Normal sıcaklık durum lambası (`20.0°C – 30.0°C`) |
| **Yuk_Sıc_Lambası** | `%Q0.2` | `Bool` | Yüksek sıcaklık durum lambası (`30.0°C – 40.0°C`) |
| **Çok_Yük_Sıc_Lambası** | `%Q0.3` | `Bool` | Çok yüksek sıcaklık uyarı lambası (`>= 40.0°C`) |
| **Ortam Sıcaklığı** | `%MD16` | `Real` | Ölçeklenmiş sıcaklık değeri (`°C`) |
| **Çok_Yük_Sıc_Mem1** | `%M20.0` | `Bool` | Çalışma sırasında yüksek sıcaklık hafıza biti |
| **Çok_Yük_Sıc_Mem2** | `%M20.1` | `Bool` | Durdurma/kapalı durumda yüksek sıcaklık hafıza biti |
| **Clock_1Hz** | `%M0.5` | `Bool` | 1 Hz saat darbesi |

---

## 🛠️ Kullanılan Teknolojiler ve Bloklar
* **Yazılım:** Siemens TIA Portal V14 (S7-1200) & Factory I/O
* **Programlama Dili:** LAD (Ladder Logic)
* **Kullanılan Komutlar:** `MOVE`, `CONV` (`Int to Real`), `DIV`, Karşılaştırma Komutları (`<=`, `>=`)
