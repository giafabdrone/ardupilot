# 🚀 TEFTS Sunum Hazırlık Yol Haritası / TEFTS Presentation Preparation Roadmap

> **TR:** Bu doküman, bir füze sistemine entegre edilecek **Telemetri, Kodlayıcı ve Uçuş Sonlandırma Sistemi (TEFTS)** tasarımı hakkında 20 dakikalık teknik sunum için kapsamlı bir hazırlık rehberidir.
>
> **EN:** This document is a comprehensive preparation guide for a 20-minute technical presentation on the **Telemetry, Encoder and Flight Termination System (TEFTS)** design to be integrated into a missile system.

---

## 📋 İçindekiler / Table of Contents

1. [Genel Bakış / Overview](#1-genel-bakış--overview)
2. [Hafta Hafta Hazırlık Planı / Week-by-Week Preparation Plan](#2-hafta-hafta-hazırlık-planı--week-by-week-preparation-plan)
3. [Sunum Yapısı (20 Dakika) / Presentation Structure (20 Minutes)](#3-sunum-yapısı-20-dakika--presentation-structure-20-minutes)
4. [6 Soru İçin Kontrol Listesi / Checklist for 6 Questions](#4-6-soru-için-kontrol-listesi--checklist-for-6-questions)
5. [SysML Diyagram Listesi / SysML Diagram Checklist](#5-sysml-diyagram-listesi--sysml-diagram-checklist)
6. [Standartlar Özeti / Standards Summary](#6-standartlar-özeti--standards-summary)
7. [Olası Soru-Cevap Hazırlığı / Potential Q&A Preparation](#7-olası-soru-cevap-hazırlığı--potential-qa-preparation)
8. [Yapılacaklar Listesi / Master To-Do List](#8-yapılacaklar-listesi--master-to-do-list)
9. [Varsayımlar Listesi / Assumptions List](#9-varsayımlar-listesi--assumptions-list)
10. [Faydalı Kaynaklar / Useful Resources](#10-faydalı-kaynaklar--useful-resources)

---

## 1. Genel Bakış / Overview

### 🇹🇷 Türkçe

**TEFTS Nedir?**

TEFTS (Telemetry, Encoder and Flight Termination System), bir füze sisteminin uçuş test süreçlerinde kullanılan kritik bir alt sistemdir. Üç temel alt sistemden oluşur:

| Alt Sistem | Görev |
|---|---|
| **Telemetri (Telemetry)** | Uçuş verilerini gerçek zamanlı olarak yer istasyonuna iletir |
| **Kodlayıcı (Encoder)** | Sensör ve dijital arayüzlerden gelen verileri standart telemetri formatına dönüştürür |
| **Uçuş Sonlandırma (FTS)** | Komut üzerine veya güvenlik koşulları sağlandığında füze uçuşunu sonlandırır |

**Sunumun Amacı:** Sistemin mühendislik perspektifinden gereksinimleri, fonksiyonları, arayüzleri ve ilgili standartları ile birlikte kapsamlı biçimde aktarmak.

**Hedef Kitle:** Savunma sanayi mühendisleri, test ve değerlendirme uzmanları, proje yöneticileri.

---

### 🇬🇧 English

**What is TEFTS?**

TEFTS (Telemetry, Encoder and Flight Termination System) is a critical subsystem used in missile system flight testing. It consists of three main subsystems:

| Subsystem | Function |
|---|---|
| **Telemetry** | Transmits flight data to ground station in real-time |
| **Encoder** | Converts data from sensors and digital interfaces into standard telemetry format |
| **Flight Termination System (FTS)** | Terminates missile flight upon command or when safety conditions are met |

**Presentation Purpose:** To comprehensively present the system's requirements, functions, interfaces, and related standards from a systems engineering perspective.

**Target Audience:** Defense industry engineers, test and evaluation specialists, project managers.

---

## 2. Hafta Hafta Hazırlık Planı / Week-by-Week Preparation Plan

### 🇹🇷 Türkçe

```
📅 Toplam Süre: 3 Hafta / Total Duration: 3 Weeks
```

#### 📌 Hafta 1: Araştırma ve Standartları Öğrenme

| Gün | Görev |
|---|---|
| Pazartesi | IRIG-STD 106-04 Part I okuma – Telemetri standartları |
| Salı | IRIG-STD 313-01 okuma – Uçuş Sonlandırma standartları |
| Çarşamba | MIL-STD-704F (Güç), MIL-STD-810H (Çevresel) inceleme |
| Perşembe | MIL-STD-461G (EMC), MIL-STD-331C (ESD), MIL-STD-882E (Güvenlik) |
| Cuma | MIL-HDBK-419A (Topraklama), MIL-STD-1472G (Ergonomi) |
| Hafta Sonu | Notları derleme, anahtar parametreleri çıkarma |

**Hafta 1 Çıktıları:**
- [ ] Her standart için 1 sayfalık özet not
- [ ] Standartlar arası ilişki haritası
- [ ] Sorularda geçen kavramların tanımları listesi

#### 📌 Hafta 2: Teknik İçerik Hazırlama

| Gün | Görev |
|---|---|
| Pazartesi | Gereksinim analizi – fonksiyonel, performans, çevresel, güvenlik |
| Salı | Fonksiyon akışı ve operasyon sırası oluşturma |
| Çarşamba | Dış elektriksel arayüzler ve iç topoloji tasarımı |
| Perşembe | Sensör tipleri araştırma ve seçim gerekçeleri |
| Cuma | SysML diyagramlarının taslak hazırlığı |
| Hafta Sonu | İçerik gözden geçirme ve boşlukları doldurma |

**Hafta 2 Çıktıları:**
- [ ] Gereksinimler tablosu (en az 20 gereksinim)
- [ ] Sistem blok diyagramı
- [ ] Arayüz kontrol dokümanı (ICD) taslağı
- [ ] Sensör listesi ve özellikleri

#### 📌 Hafta 3: Sunum Oluşturma ve Prova

| Gün | Görev |
|---|---|
| Pazartesi | Sunum slaytları hazırlama (iskelet oluşturma) |
| Salı | SysML diyagramlarını tamamlama |
| Çarşamba | Görsel içerik ekleme, tablo ve şekil düzenleme |
| Perşembe | İlk tam prova – süre ölçümü |
| Cuma | Geri bildirime göre revizyon + olası soruların hazırlanması |
| Hafta Sonu | Son prova, notları kontrol etme |

**Hafta 3 Çıktıları:**
- [ ] Tamamlanmış sunum dosyası
- [ ] SysML diyagramları (en az 5 adet)
- [ ] Soru-cevap hazırlık notları
- [ ] Sunum zamanlama tablosu

---

### 🇬🇧 English

#### 📌 Week 1: Research and Learning Standards

| Day | Task |
|---|---|
| Monday | Read IRIG-STD 106-04 Part I – Telemetry standards |
| Tuesday | Read IRIG-STD 313-01 – Flight Termination standards |
| Wednesday | Review MIL-STD-704F (Power), MIL-STD-810H (Environmental) |
| Thursday | MIL-STD-461G (EMC), MIL-STD-331C (ESD), MIL-STD-882E (Safety) |
| Friday | MIL-HDBK-419A (Grounding), MIL-STD-1472G (Ergonomics) |
| Weekend | Compile notes, extract key parameters |

#### 📌 Week 2: Technical Content Preparation

| Day | Task |
|---|---|
| Monday | Requirements analysis – functional, performance, environmental, safety |
| Tuesday | Function flow and operation sequence development |
| Wednesday | External electrical interfaces and internal topology design |
| Thursday | Sensor type research and selection rationale |
| Friday | Preliminary SysML diagram drafting |
| Weekend | Content review and gap filling |

#### 📌 Week 3: Presentation Creation and Rehearsal

| Day | Task |
|---|---|
| Monday | Develop presentation slides (create skeleton) |
| Tuesday | Complete SysML diagrams |
| Wednesday | Add visual content, organize tables and figures |
| Thursday | First full rehearsal – time measurement |
| Friday | Revision based on feedback + prepare for potential questions |
| Weekend | Final rehearsal, check notes |

---

## 3. Sunum Yapısı (20 Dakika) / Presentation Structure (20 Minutes)

### 🇹🇷 Türkçe

| Bölüm | Süre | Ana Noktalar | Slayt Sayısı |
|---|---|---|---|
| **Giriş ve Sistem Tanımı** | 2 dk | TEFTS'in rolü, neden gerekli, kapsam | 2 |
| **Gereksinimler (S1)** | 3 dk | Fonksiyonel, performans, çevresel, güvenlik gereksinimleri | 3 |
| **Fonksiyonlar ve Operasyon (S2)** | 3 dk | İşlev akışı, SysML Activity/Sequence Diagram | 3 |
| **Dış Elektriksel Arayüzler (S3)** | 2 dk | Güç, veri, komut arayüzleri tablosu | 2 |
| **İç Topoloji (S4)** | 3 dk | Blok diyagram, bileşenler arası bağlantı | 3 |
| **Sensör Tipleri (S5)** | 2 dk | Sıcaklık, ivme, gerilim/akım sensörleri, seçim gerekçesi | 2 |
| **Standartlar (S6)** | 3 dk | İlgili standartlar ve kritik parametreler | 3 |
| **Sonuç ve Özet** | 2 dk | Ana mesajlar, açık konular, sonraki adımlar | 2 |
| **TOPLAM** | **20 dk** | | **~20 slayt** |

### 🇬🇧 English

| Section | Duration | Key Points | Slide Count |
|---|---|---|---|
| **Introduction and System Definition** | 2 min | TEFTS role, why needed, scope | 2 |
| **Requirements (Q1)** | 3 min | Functional, performance, environmental, safety requirements | 3 |
| **Functions and Operation (Q2)** | 3 min | Function flow, SysML Activity/Sequence Diagram | 3 |
| **External Electrical Interfaces (Q3)** | 2 min | Power, data, command interface table | 2 |
| **Internal Topology (Q4)** | 3 min | Block diagram, inter-component connections | 3 |
| **Sensor Types (Q5)** | 2 min | Temperature, acceleration, voltage/current sensors | 2 |
| **Standards (Q6)** | 3 min | Relevant standards and critical parameters | 3 |
| **Conclusion and Summary** | 2 min | Key messages, open items, next steps | 2 |
| **TOTAL** | **20 min** | | **~20 slides** |

---

## 4. 6 Soru İçin Kontrol Listesi / Checklist for 6 Questions

---

### ❓ Soru 1 / Question 1: TEFTS'in Kritik Gereksinimleri / Critical Requirements of TEFTS

> **TR:** TEFTS için kritik gereksinimleri tanımlayın.
> **EN:** Define crucial requirements of TEFTS.

#### 🇹🇷 Türkçe Açıklama

TEFTS gereksinimleri 4 kategoride ele alınmalıdır:

**Fonksiyonel Gereksinimler:**
- Encoder, RS-485, RS-232 ve Ethernet digital arayüzlerinden veri toplamalıdır
- Enkoder çıkışı IRIG-106 PCM formatına uygun olmalıdır
- FTS, yer istasyonundan gelen komutları alabilmeli ve uçuşu sonlandırabilmelidir
- Sistem açılışında otomatik BIT (Built-in Test) gerçekleştirmelidir
- Fırlatmadan önce dahili bataryaya geçiş yapmalıdır

**Performans Gereksinimleri:**
- Telemetri veri hızı: ≥ 1 Mbps (varsayım)
- BIT tamamlanma süresi: < 30 saniye
- FTS komut gecikmesi: < 500 ms
- Güç kesintisi sonrası bataryaya geçiş süresi: < 100 ms
- Telemetri menzili: ≥ 50 km (varsayım)

**Çevresel Gereksinimler:**
- Sıcaklık: -40°C ile +85°C arası (MIL-STD-810H)
- Titreşim ve şok dayanımı (MIL-STD-810H Cat. XX)
- Nem ve toz koruması (IP67 veya eşdeğeri)
- İrtifa: deniz seviyesinden > 10.000 m'ye kadar (varsayım)

**Güvenlik Gereksinimleri:**
- FTS yalnızca yetkili ve doğrulanmış komutla aktive olmalıdır
- ARM/SAFE modu olmalıdır
- Tek hata toleransı (Single Fault Tolerance) sağlanmalıdır
- EMI/ESD koruması yapılmalıdır (MIL-STD-461G, MIL-STD-331C)

#### 🇬🇧 English Description

TEFTS requirements should be addressed in 4 categories:

**Functional Requirements:**
- Encoder shall collect data from RS-485, RS-232, and Ethernet digital interfaces
- Encoder output shall comply with IRIG-106 PCM format
- FTS shall receive commands from ground station and terminate flight
- System shall perform automatic BIT (Built-in Test) at power-on
- System shall switch to internal battery before launch

**Performance Requirements:**
- Telemetry data rate: ≥ 1 Mbps (assumption)
- BIT completion time: < 30 seconds
- FTS command latency: < 500 ms
- Battery switchover time after power interruption: < 100 ms
- Telemetry range: ≥ 50 km (assumption)

**Environmental Requirements:**
- Temperature: -40°C to +85°C (MIL-STD-810H)
- Vibration and shock resistance (MIL-STD-810H)
- Humidity and dust protection (IP67 or equivalent)
- Altitude: sea level to > 10,000 m (assumption)

**Safety Requirements:**
- FTS shall only activate upon authorized and verified command
- ARM/SAFE mode shall be implemented
- Single Fault Tolerance shall be ensured
- EMI/ESD protection shall be implemented (MIL-STD-461G, MIL-STD-331C)

#### ✅ Hazırlanacak Materyaller / Materials to Prepare

- [ ] Gereksinimlerin numaralandırılmış tablosu (TEFTS-REQ-001, TEFTS-REQ-002, ...)
- [ ] Her gereksinimin doğrulama yöntemi (Test, Analiz, İnceleme, Demo)
- [ ] Requirements traceability matrix taslağı
- [ ] Numbered requirements table (TEFTS-REQ-001, TEFTS-REQ-002, ...)
- [ ] Verification method for each requirement (Test, Analysis, Inspection, Demo)
- [ ] Draft requirements traceability matrix

---

### ❓ Soru 2 / Question 2: Fonksiyonlar ve Operasyon Sırası / Functions and Operation Sequence

> **TR:** TEFTS'in fonksiyonlarını ve operasyon sırasını tanımlayın. (SysML kullanımı teşvik edilir)
> **EN:** Define the functions and operation sequence of TEFTS. (Use of SysML is encouraged)

#### 🇹🇷 Türkçe Açıklama

**Temel Operasyon Sırası:**

1. **Güç Uygulaması** → Füze güç kaynağından besleme başlar
2. **BIT (Dahili Test)** → Tüm alt sistemler otomatik test edilir
3. **Hazır Durumu** → BIT başarılı ise sistem SAFE modunda bekler
4. **Fırlatma Öncesi** → Dış güç kesilir, dahili bataryaya geçilir (ARM modu)
5. **Uçuş** → Encoder veri toplar, telemetri yayın yapar, FTS komut bekler
6. **Sonlandırma** → Komut gelirse FTS aktive olur, uçuş sonlandırılır

**SysML Aktivite Diyagramı (Mermaid):**

```mermaid
stateDiagram-v2
    [*] --> PowerOn : Power Applied
    PowerOn --> BIT : Initialize
    BIT --> ReadyState : BIT Pass
    BIT --> Fault : BIT Fail
    ReadyState --> Armed : Launch Command / Battery Switch
    Armed --> Flight : Launch
    Flight --> DataCollection : Continuous
    DataCollection --> Transmit : Encode & Transmit
    Transmit --> DataCollection : Loop
    Flight --> TerminationCheck : Continuous
    TerminationCheck --> FlightTermination : FTS Command Received
    TerminationCheck --> SafetyTermination : Safety Criteria Met
    FlightTermination --> [*]
    SafetyTermination --> [*]
    Fault --> [*] : System Shutdown
```

**Fonksiyon Listesi:**

| Fonksiyon ID | Fonksiyon Adı | Açıklama |
|---|---|---|
| F-001 | Power Management | Güç kaynağı seçimi ve yönetimi |
| F-002 | Built-in Test (BIT) | Açılış öz testi |
| F-003 | Data Acquisition | Sensör ve dijital arayüzlerden veri toplama |
| F-004 | Data Encoding | Verilerin PCM formatına çevrilmesi |
| F-005 | Telemetry Transmission | RF ile veri iletimi |
| F-006 | FTS Command Reception | Yer istasyonundan komut alma |
| F-007 | FTS Command Validation | Komut doğrulama (güvenlik) |
| F-008 | Flight Termination | Uçuşu sonlandırma |
| F-009 | Safety Monitoring | Güvenlik sınırlarını izleme |

#### 🇬🇧 English Description

**Basic Operation Sequence:**

1. **Power Application** → Power from missile power source
2. **BIT (Built-in Test)** → All subsystems automatically tested
3. **Ready State** → If BIT successful, system waits in SAFE mode
4. **Pre-launch** → External power cut, switch to internal battery (ARM mode)
5. **Flight** → Encoder collects data, telemetry broadcasts, FTS awaits command
6. **Termination** → If command received, FTS activates, flight terminated

#### ✅ Hazırlanacak Materyaller / Materials to Prepare

- [ ] SysML Activity Diagram (Mermaid veya PlantUML)
- [ ] SysML Sequence Diagram (komut alma ve doğrulama)
- [ ] SysML State Machine Diagram (SAFE/ARM/FLIGHT/TERMINATE durumları)
- [ ] Fonksiyon akış tablosu
- [ ] SysML Activity Diagram (Mermaid or PlantUML)
- [ ] SysML Sequence Diagram (command reception and validation)
- [ ] SysML State Machine Diagram (SAFE/ARM/FLIGHT/TERMINATE states)
- [ ] Function flow table

---

### ❓ Soru 3 / Question 3: Dış Elektriksel Arayüzler / Outer Electrical Interfaces

> **TR:** TEFTS'in dış elektriksel arayüzlerini belirleyin.
> **EN:** Determine outer electrical interfaces of TEFTS.

#### 🇹🇷 Türkçe Açıklama

TEFTS'in dış elektriksel arayüzleri aşağıdaki kategorilerde gruplandırılabilir:

**Güç Arayüzleri:**
| Arayüz | Tip | Gerilim | Açıklama |
|---|---|---|---|
| Primary Power Input | Güç | 28 VDC ±4V | Füze ana güç kaynağı |
| Internal Battery | Güç | 24–28 VDC | Dahili LiPo/NiCd batarya |
| Power Monitor Output | Monitör | Analog | Güç durum sinyali |

**Veri Arayüzleri:**
| Arayüz | Tip | Protokol | Açıklama |
|---|---|---|---|
| Digital Interface 1 | Veri | RS-485 | Uçuş bilgisayarı / sensör veri yolu |
| Digital Interface 2 | Veri | RS-232 | Konfigürasyon ve hata mesajları |
| Digital Interface 3 | Veri | Ethernet | Yüksek hızlı veri kaynakları |
| RF Telemetry Output | RF | L/S Band | Yer istasyonuna veri iletimi |
| FTS Command Input (RF) | RF | UHF | Yer istasyonundan komut alımı |

**Kontrol ve Güvenlik Arayüzleri:**
| Arayüz | Tip | Açıklama |
|---|---|---|
| ARM/SAFE Discrete | Dijital I/O | Dış ARM/SAFE sinyali |
| BIT Status Output | Dijital | Gösterge paneli |
| Umbilical Connector | Çoklu | Fırlatma öncesi test ve programlama |

#### 🇬🇧 English Description

**Power Interfaces:**
| Interface | Type | Voltage | Description |
|---|---|---|---|
| Primary Power Input | Power | 28 VDC ±4V | Missile main power source |
| Internal Battery | Power | 24–28 VDC | Internal LiPo/NiCd battery |
| Power Monitor Output | Monitor | Analog | Power status signal |

**Data Interfaces:**
| Interface | Type | Protocol | Description |
|---|---|---|---|
| Digital Interface 1 | Data | RS-485 | Flight computer / sensor data bus |
| Digital Interface 2 | Data | RS-232 | Configuration and error messages |
| Digital Interface 3 | Data | Ethernet | High-speed data sources |
| RF Telemetry Output | RF | L/S Band | Data transmission to ground station |
| FTS Command Input (RF) | RF | UHF | Command reception from ground station |

#### ✅ Hazırlanacak Materyaller / Materials to Prepare

- [ ] Arayüz Kontrol Dokümanı (ICD) tablosu
- [ ] SysML Block Definition Diagram (BDD)
- [ ] Konektör pin-out şeması (örnek)
- [ ] Interface Control Document (ICD) table
- [ ] SysML Block Definition Diagram (BDD)
- [ ] Sample connector pin-out diagram

---

### ❓ Soru 4 / Question 4: İç Topoloji / Internal Topology

> **TR:** TEFTS'in iç topolojisini sağlayın.
> **EN:** Provide internal topology of TEFTS.

#### 🇹🇷 Türkçe Açıklama

TEFTS iç yapısı şu ana bloklardan oluşur:

```mermaid
graph TD
    PWR[Power Management Unit\nGüç Yönetim Birimi] --> ENC[Encoder Unit\nKodlayıcı Birimi]
    PWR --> FTS[Flight Termination Unit\nUçuş Sonlandırma Birimi]
    PWR --> TEL[Telemetry Transmitter\nTelemetri Vericisi]
    PWR --> SAF[Safety & Control Logic\nGüvenlik ve Kontrol Mantığı]

    EXT_PWR[External Power\nDış Güç 28VDC] --> PWR
    BATT[Internal Battery\nDahili Batarya] --> PWR

    RS485[RS-485 Interface] --> ENC
    RS232[RS-232 Interface] --> ENC
    ETH[Ethernet Interface] --> ENC
    SENS[Analog Sensors\nAnalog Sensörler] --> ENC

    ENC --> PCM[PCM Formatter\nPCM Biçimlendirici]
    PCM --> TEL
    TEL --> ANT_TEL[Telemetry Antenna\nTelemetri Anteni]

    ANT_FTS[FTS Receive Antenna\nFTS Alma Anteni] --> FTS_RCV[FTS Receiver\nFTS Alıcısı]
    FTS_RCV --> FTS
    FTS --> FTS_ACT[FTS Actuator/Destruct\nSonlandırma Mekanizması]

    SAF --> FTS
    SAF --> ENC

    BIT[BIT Controller\nBIT Kontrolcüsü] --> ENC
    BIT --> FTS
    BIT --> TEL
    BIT --> PWR
```

**Ana Bileşenler:**

| Bileşen | Görev |
|---|---|
| Power Management Unit | Güç kaynağı seçimi, regülasyon, güç izleme |
| Encoder Unit | A/D dönüşüm, dijital arayüz yönetimi, veri birleştirme |
| PCM Formatter | IRIG-106 uyumlu PCM veri çerçevesi oluşturma |
| Telemetry Transmitter | RF modülasyon ve iletim |
| FTS Receiver | Komut alımı ve deşifre |
| Flight Termination Unit | Komut doğrulama ve sonlandırma |
| Safety & Control Logic | Güvenlik izleme ve mantık |
| BIT Controller | Otomatik test yönetimi |
| Internal Battery | Yedek güç kaynağı |

#### 🇬🇧 English Description

**Main Components:**

| Component | Function |
|---|---|
| Power Management Unit | Power source selection, regulation, power monitoring |
| Encoder Unit | A/D conversion, digital interface management, data aggregation |
| PCM Formatter | IRIG-106 compliant PCM data frame generation |
| Telemetry Transmitter | RF modulation and transmission |
| FTS Receiver | Command reception and decryption |
| Flight Termination Unit | Command validation and termination |
| Safety & Control Logic | Safety monitoring and logic |
| BIT Controller | Automatic test management |
| Internal Battery | Backup power source |

#### ✅ Hazırlanacak Materyaller / Materials to Prepare

- [ ] SysML Internal Block Diagram (IBD)
- [ ] Güç dağıtım şeması (Power Distribution Diagram)
- [ ] Sinyal akış diyagramı
- [ ] Bileşen listesi ve açıklamaları
- [ ] SysML Internal Block Diagram (IBD)
- [ ] Power Distribution Diagram
- [ ] Signal flow diagram
- [ ] Component list and descriptions

---

### ❓ Soru 5 / Question 5: Olası Sensör Tipleri / Possible Sensor Types

> **TR:** Olası sensör tiplerini sağlayın.
> **EN:** Provide possible sensor types.

#### 🇹🇷 Türkçe Açıklama

TEFTS'e entegre edilebilecek sensör tipleri:

| Sensör Tipi | Fiziksel Büyüklük | Aralık / Doğruluk | Arayüz | Kullanım Amacı |
|---|---|---|---|---|
| **Termokupl / PT100** | Sıcaklık | -200°C ~ +1200°C | Analog | Motor, güç kaynağı, batarya sıcaklığı |
| **Piezoelektrik İvmeölçer** | Şok/Titreşim | ±2000g, 0–10 kHz | Analog/IEPE | Yapısal yük, fırlatma şoku |
| **MEMS İvmeölçer** | İvme | ±50g, < 500 Hz | Analog/SPI | Uçuş dinamikleri |
| **Strain Gauge** | Gerinim | µε çözünürlüğü | Analog | Yapısal bütünlük izleme |
| **Gerilim Sensörü** | Voltaj | 0–100V | Analog | Güç kaynağı izleme |
| **Akım Sensörü (Hall Effect)** | Akım | 0–50A | Analog | Güç tüketimi izleme |
| **Basınç Sensörü** | Statik/Dinamik Basınç | 0–100 bar | Analog | Yakıt basıncı, itme |
| **Gyroscope (MEMS)** | Açısal hız | ±2000°/s | SPI/RS-485 | Dönüş hızı |
| **Magnetometre** | Manyetik alan | ±8 Gauss | I²C/RS-485 | Başlık açısı |
| **GPS/GNSS Alıcısı** | Konum/Hız | < 2m CEP | RS-232/Ethernet | Uçuş yolu izleme |

**Sensör Seçim Kriterleri:**
- Askeri sınıf (Military grade) sertifikası
- Yüksek şok/titreşim toleransı (MIL-STD-810H)
- Geniş sıcaklık aralığı
- Küçük boyut ve düşük ağırlık (Size, Weight and Power - SWaP)

#### 🇬🇧 English Description

| Sensor Type | Physical Quantity | Range / Accuracy | Interface | Purpose |
|---|---|---|---|---|
| **Thermocouple / PT100** | Temperature | -200°C ~ +1200°C | Analog | Motor, power source, battery temperature |
| **Piezoelectric Accelerometer** | Shock/Vibration | ±2000g, 0–10 kHz | Analog/IEPE | Structural load, launch shock |
| **MEMS Accelerometer** | Acceleration | ±50g, < 500 Hz | Analog/SPI | Flight dynamics |
| **Strain Gauge** | Strain | µε resolution | Analog | Structural integrity monitoring |
| **Voltage Sensor** | Voltage | 0–100V | Analog | Power source monitoring |
| **Current Sensor (Hall Effect)** | Current | 0–50A | Analog | Power consumption monitoring |
| **Pressure Sensor** | Static/Dynamic Pressure | 0–100 bar | Analog | Fuel pressure, thrust |
| **Gyroscope (MEMS)** | Angular Rate | ±2000°/s | SPI/RS-485 | Rotation rate |
| **Magnetometer** | Magnetic Field | ±8 Gauss | I²C/RS-485 | Heading angle |
| **GPS/GNSS Receiver** | Position/Velocity | < 2m CEP | RS-232/Ethernet | Flight path tracking |

#### ✅ Hazırlanacak Materyaller / Materials to Prepare

- [ ] Sensör türleri ve özellikleri tablosu
- [ ] Sensör konumları (füze kesit diyagramı üzerinde)
- [ ] Sinyal koşullandırma (signal conditioning) gereksinimleri
- [ ] Sensor types and specifications table
- [ ] Sensor locations (on missile cross-section diagram)
- [ ] Signal conditioning requirements

---

### ❓ Soru 6 / Question 6: İlgili Standartlar / Relevant Standards

> **TR:** TEFTS tasarımında göz önünde bulundurulması gereken standartları belirleyin.
> **EN:** Determine the necessary standards to be considered in TEFTS design.

*(Detaylı standart özeti için bkz. Bölüm 6 / For detailed standards summary see Section 6)*

#### ✅ Hazırlanacak Materyaller / Materials to Prepare

- [ ] Standartlar tablosu (her standart için kısa özet)
- [ ] Standartlar arası ilişki diyagramı
- [ ] TEFTS'e özgü kritik parametreler listesi
- [ ] Standards table (brief summary for each standard)
- [ ] Standards relationship diagram
- [ ] TEFTS-specific critical parameters list

---

## 5. SysML Diyagram Listesi / SysML Diagram Checklist

### 🇹🇷 Türkçe

| Diyagram Tipi | Açıklama | Hangi Soruyu Cevaplar | Durum |
|---|---|---|---|
| **Use Case Diagram** | TEFTS'in aktörleri ve kullanım senaryoları | S1, S2 | - [ ] |
| **Block Definition Diagram (BDD)** | TEFTS bileşenleri ve özellikleri | S3, S4 | - [ ] |
| **Internal Block Diagram (IBD)** | İç bileşenler arası bağlantılar | S4 | - [ ] |
| **State Machine Diagram** | SAFE/ARM/FLIGHT/TERMINATE durumları | S2 | - [ ] |
| **Activity Diagram** | Operasyon sırası ve karar noktaları | S2 | - [ ] |
| **Sequence Diagram** | FTS komut alımı ve doğrulaması | S2, S3 | - [ ] |
| **Requirement Diagram** | Gereksinimler ve bileşenlere izlenebilirlik | S1 | - [ ] |

### 🇬🇧 English

| Diagram Type | Description | Which Question Addressed | Status |
|---|---|---|---|
| **Use Case Diagram** | TEFTS actors and use scenarios | Q1, Q2 | - [ ] |
| **Block Definition Diagram (BDD)** | TEFTS components and properties | Q3, Q4 | - [ ] |
| **Internal Block Diagram (IBD)** | Internal component connections | Q4 | - [ ] |
| **State Machine Diagram** | SAFE/ARM/FLIGHT/TERMINATE states | Q2 | - [ ] |
| **Activity Diagram** | Operation sequence and decision points | Q2 | - [ ] |
| **Sequence Diagram** | FTS command reception and validation | Q2, Q3 | - [ ] |
| **Requirement Diagram** | Requirements and traceability to components | Q1 | - [ ] |

### 📐 Örnek SysML Use Case Diyagramı (Mermaid) / Sample SysML Use Case Diagram

```mermaid
graph LR
    subgraph Actors["Aktörler / Actors"]
        GS[Ground Station\nYer İstasyonu]
        MIS[Missile System\nFüze Sistemi]
        OP[Operator\nOperatör]
    end

    subgraph TEFTS_UC["TEFTS Use Cases"]
        UC1(Power On & BIT\nAçılış ve BIT)
        UC2(Collect Sensor Data\nSensör Verisi Topla)
        UC3(Encode & Transmit\nKodla ve İlet)
        UC4(Receive FTS Command\nFTS Komutu Al)
        UC5(Validate Command\nKomutu Doğrula)
        UC6(Terminate Flight\nUçuşu Sonlandır)
        UC7(Monitor Safety\nGüvenlik İzle)
        UC8(Switch to Battery\nBataryaya Geç)
    end

    MIS --> UC1
    MIS --> UC2
    MIS --> UC8
    UC2 --> UC3
    GS --> UC4
    UC4 --> UC5
    UC5 --> UC6
    UC7 --> UC6
    OP --> GS
```

### 📐 Örnek State Machine Diyagramı / Sample State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> PowerOff : Initial
    PowerOff --> BIT_Running : Power On

    BIT_Running --> SAFE_Mode : BIT Pass
    BIT_Running --> Fault_State : BIT Fail

    SAFE_Mode --> Armed : ARM Command + Battery Switch
    SAFE_Mode --> SAFE_Mode : Monitoring

    Armed --> Flight_Active : Launch Detected
    Armed --> SAFE_Mode : SAFE Command

    Flight_Active --> Telemetry_Active : Data Collection
    Telemetry_Active --> Telemetry_Active : Continuous Loop

    Flight_Active --> FTS_Pending : FTS Command Received
    FTS_Pending --> FTS_Validation : Validate Command
    FTS_Validation --> TERMINATED : Valid
    FTS_Validation --> Flight_Active : Invalid

    Flight_Active --> TERMINATED : Safety Limit Exceeded

    Fault_State --> [*] : Shutdown
    TERMINATED --> [*] : Mission End
```

---

## 6. Standartlar Özeti / Standards Summary

### 📌 IRIG-STD 106-04 Part I — Telemetri / Telemetry

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | PCM telemetri veri formatları ve protokolleri | PCM telemetry data formats and protocols |
| **Kritik Parametreler** | Çerçeve yapısı, senkronizasyon kelimesi, veri hızları | Frame structure, sync word, data rates |
| **TEFTS'e Etkisi** | Encoder çıkış formatı bu standarda uygun olmalıdır | Encoder output format must comply with this standard |
| **Bölümler** | Part I: PCM Standards; Part II: Range Telemetry | Part I: PCM Standards; Part II: Range Telemetry |

---

### 📌 IRIG-STD 313-01 — Uçuş Sonlandırma / Flight Termination

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Uçuş sonlandırma sistemleri için standartlar ve güvenlik gereksinimleri | Standards and safety requirements for flight termination systems |
| **Kritik Parametreler** | Komut doğrulama, gecikme toleransları, güvenlik kilitleri | Command validation, delay tolerances, safety interlocks |
| **TEFTS'e Etkisi** | FTS alıcı ve aktüatör tasarımını doğrudan etkiler | Directly affects FTS receiver and actuator design |

---

### 📌 MIL-STD-704F — Güç Kalitesi / Power Quality

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Uçak/hava araçları güç karakteristikleri | Aircraft/airborne power characteristics |
| **Kritik Parametreler** | DC güç: 28V ±4V, geçici durum toleransları | DC power: 28V ±4V, transient tolerances |
| **TEFTS'e Etkisi** | Güç giriş devreleri bu standarda göre tasarlanmalıdır | Power input circuits must be designed per this standard |
| **Önemli Detaylar** | Normal, acil ve arıza güç koşulları tanımlanmıştır | Normal, emergency, and abnormal power conditions defined |

---

### 📌 MIL-STD-810H — Çevresel Testler / Environmental Testing

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Askeri ekipman çevresel dayanıklılık test yöntemleri | Environmental durability test methods for military equipment |
| **Kritik Parametreler** | Şok (Yöntem 516), Titreşim (Yöntem 514), Sıcaklık (Yöntem 501/502) | Shock (Method 516), Vibration (Method 514), Temperature (Method 501/502) |
| **TEFTS'e Etkisi** | Tüm bileşenler bu testleri geçebilecek şekilde tasarlanmalıdır | All components must be designed to pass these tests |
| **Önemli Detaylar** | Fırlatma şoku 1000g'yi aşabilir | Launch shock may exceed 1000g |

---

### 📌 MIL-STD-461G — EMC (Elektromanyetik Uyumluluk / Electromagnetic Compatibility)

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Elektromanyetik emisyon ve bağışıklık gereksinimleri | Electromagnetic emission and immunity requirements |
| **Kritik Parametreler** | RE102 (RF emisyon), CE102 (iletilen emisyon), RS103 (RF bağışıklık) | RE102 (RF emissions), CE102 (conducted emissions), RS103 (RF immunity) |
| **TEFTS'e Etkisi** | Telemetri verici ve FTS alıcısının birbirine müdahalesini önler | Prevents telemetry transmitter and FTS receiver interference |
| **Önemli Detaylar** | Shielding, filtreleme ve topraklama tasarımını etkiler | Affects shielding, filtering, and grounding design |

---

### 📌 MIL-STD-331C — ESD (Mühimmat için Elektrostatik Deşarj / Electrostatic Discharge for Ammunition)

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Mühimmatlarda elektrostatik kaynaklı kazaları önleme | Preventing electrostatic-induced accidents in ammunition |
| **Kritik Parametreler** | ESD hassasiyeti, arındırma gereksinimleri | ESD sensitivity, bonding requirements |
| **TEFTS'e Etkisi** | FTS ateşleme devresi ESD'ye karşı korunmalıdır | FTS firing circuit must be protected against ESD |
| **Önemli Detaylar** | Füze taşıma ve kurulum prosedürlerini etkiler | Affects missile handling and installation procedures |

---

### 📌 MIL-STD-882E — Sistem Güvenliği / System Safety

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Askeri sistemlerde güvenlik tasarımı ve risk analizi | Safety design and risk analysis in military systems |
| **Kritik Parametreler** | Tehlike analizi, risk matrisi, güvenlik kriterleri | Hazard analysis, risk matrix, safety criteria |
| **TEFTS'e Etkisi** | FTS güvenlik kilitleri ve hata analizi (FMEA/FTA) için gereklidir | Required for FTS safety interlocks and failure analysis (FMEA/FTA) |
| **Önemli Detaylar** | Tasarım genelinde sistematik tehlike yönetimi sağlar | Provides systematic hazard management throughout design |

---

### 📌 MIL-HDBK-419A — Topraklama ve Bağlama / Grounding and Bonding

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | Askeri sistemlerde topraklama ve elektriksel bağlama | Grounding and electrical bonding in military systems |
| **Kritik Parametreler** | Bağlama direnci < 2.5 mΩ, topraklama yıldız konfigürasyonu | Bonding resistance < 2.5 mΩ, grounding star configuration |
| **TEFTS'e Etkisi** | EMI azaltma ve ESD koruması için kritiktir | Critical for EMI reduction and ESD protection |
| **Önemli Detaylar** | Farklı topraklama stratejileri (single-point, multi-point) tanımlar | Defines different grounding strategies (single-point, multi-point) |

---

### 📌 MIL-STD-1472G — Ergonomi / Human Factors Engineering

| | Türkçe | English |
|---|---|---|
| **Ne İçin** | İnsan faktörü tasarımı gereksinimleri | Human factors design requirements |
| **Kritik Parametreler** | Gösterge boyutları, kontrol mesafeleri, etiketleme | Indicator sizes, control spacing, labeling |
| **TEFTS'e Etkisi** | Zemin test ekipmanı ve kurulum arayüzlerini etkiler | Affects ground test equipment and installation interfaces |
| **Önemli Detaylar** | Konektör tipleri, renk kodlaması, uyarı etiketleri | Connector types, color coding, warning labels |

---

## 7. Olası Soru-Cevap Hazırlığı / Potential Q&A Preparation

### 🎤 Olası Sorular ve Cevap İpuçları / Potential Questions and Answer Tips

| # | Soru (TR) / Question (EN) | Cevap İpucu / Answer Hint |
|---|---|---|
| 1 | **Neden bu batarya tipini seçtiniz?** / Why did you choose this battery type? | LiPo: yüksek enerji yoğunluğu + hafiflik. Dezavantaj: şarj yönetimi. NiCd: düşük enerji ama -40°C performansı. Seçim gerekçesini SWaP ile destekle. |
| 2 | **FTS'nin tek hata toleransı nasıl sağlanır?** / How is single fault tolerance achieved in FTS? | Çift alıcı, çift komut kanalı, watchdog timer, voter logic. IRIG-313-01 gereksinimi. |
| 3 | **Telemetri veri hızı nasıl belirlendi?** / How was telemetry data rate determined? | Sensör sayısı × örnekleme hızı × bit derinliği. PCM çerçeve analizi. Şerit genişliği sınırları. |
| 4 | **EMC testleri nelerdir?** / What are EMC tests? | MIL-STD-461G: RE102, RS103, CE102, CS114. Test laboratuvarı gereksinimleri. |
| 5 | **Güç geçişi sırasında kesinti olursa ne olur?** / What happens if there's a power interruption during switchover? | < 100ms geçiş süresi. Kritik veriler RAM'de korunur. BIT yeniden çalışmaz, devam eder. Watchdog aktiftir. |
| 6 | **ARM modu nasıl aktive edilir?** / How is ARM mode activated? | Şifreli komut + fiziksel anahtar (2-factor). Yer istasyonu onayı gerekli. Zaman kilidi. |
| 7 | **Telemetri frekans bandı nasıl seçildi?** / How was the telemetry frequency band selected? | L/S band: standart test aralığı. IRIG frekans tahsisi. İzin gereksinimleri. |
| 8 | **Sensör kalibrasyonu nasıl yapılır?** / How is sensor calibration performed? | Fırlatma öncesi zemin kalibrasyonu. Sıcaklık kompanzasyonu. Referans sinyal enjeksiyonu. |
| 9 | **FTS'nin yanlışlıkla aktive edilmesi nasıl önlenir?** / How is accidental FTS activation prevented? | Çift komut doğrulaması, ARM/SAFE kilit, komut imzalama, gecikme mantığı. |
| 10 | **Şok ve titreşim için nasıl test edilir?** / How is shock and vibration testing performed? | MIL-STD-810H Yöntem 514/516. Fırlatma profili simülasyonu. Sinüs ve rastgele titreşim. |
| 11 | **Dahili bataryanın kapasitesi nasıl belirlendi?** / How was internal battery capacity determined? | Güç bütçesi × uçuş süresi × güvenlik faktörü (1.5x). Varsayım: uçuş süresi 30-60 dakika. |
| 12 | **PCM çerçeve yapısı nedir?** / What is PCM frame structure? | Senkronizasyon kelimesi + veri kanalları + alt çerçeveler. IRIG-106 Bölüm 2. |
| 13 | **Topraklama stratejiniz nedir?** / What is your grounding strategy? | Tek nokta topraklama (single-point ground) hassas analog devreler için. Yüksek frekanslı devreler için çok noktalı. MIL-HDBK-419A. |
| 14 | **Sistemin ağırlığı ne kadar?** / What is the system weight? | Varsayım: < 2 kg (geliştirme sürecinde optimize edilecek). SWaP optimizasyonu kritik. |
| 15 | **Sıcaklık yönetimi nasıl yapılır?** / How is thermal management handled? | Pasif soğutma (ısı emici + iletim). Aktif soğutma gerekip gerekmediği güç bütçesine bağlı. |
| 16 | **Veri güvenliği (siber güvenlik) nasıl sağlanır?** / How is data security (cybersecurity) ensured? | Şifreli komut kanalı (AES-256 veya benzer). TEMPEST gereksinimleri. RF link koruması. |
| 17 | **Hangi AI aracını kullandınız ve ne sordunuz?** / Which AI tool did you use and what did you ask? | *(Kişisel not: Soruların hangilerini AI'ya sorduğunuzu ve cevapları nasıl değerlendirdiğinizi hazırlayın)* |
| 18 | **Gereksinim doğrulama yönteminiz nedir?** / What is your requirements verification method? | Test, Analiz, İnceleme, Demonstrasyon. Verification matrix. |
| 19 | **FTS mekanizması (aktüatör) nedir?** / What is the FTS mechanism (actuator)? | Patlayıcı devre / kesici mekanizma. Güvenlik kilidi zorunludur. |
| 20 | **Yapay zeka önerileri hakkındaki yorumunuz nedir?** / What is your comment on AI suggestions? | AI hızlı taslak çıkarır ancak doğrulama gerektirir. Standart referansları kontrol edilmeli. Mühendislik muhakemesi gerekli. |

---

## 8. Yapılacaklar Listesi / Master To-Do List

### 🇹🇷 Araştırma / Research

- [ ] IRIG-STD 106-04 Part I indir ve oku
- [ ] IRIG-STD 313-01 indir ve oku
- [ ] MIL-STD-704F indir ve oku
- [ ] MIL-STD-810H indir ve oku
- [ ] MIL-STD-461G indir ve oku
- [ ] MIL-STD-331C indir ve oku
- [ ] MIL-STD-882E indir ve oku
- [ ] MIL-HDBK-419A indir ve oku
- [ ] MIL-STD-1472G indir ve oku
- [ ] Her standart için 1 sayfalık özet not hazırla

### 🇬🇧 Research

- [ ] Download and read IRIG-STD 106-04 Part I
- [ ] Download and read IRIG-STD 313-01
- [ ] Download and read MIL-STD-704F
- [ ] Download and read MIL-STD-810H
- [ ] Download and read MIL-STD-461G
- [ ] Download and read MIL-STD-331C
- [ ] Download and read MIL-STD-882E
- [ ] Download and read MIL-HDBK-419A
- [ ] Download and read MIL-STD-1472G
- [ ] Prepare 1-page summary notes for each standard

### 🖊️ Teknik İçerik / Technical Content

- [ ] Gereksinimler tablosunu oluştur (min. 20 gereksinim)
- [ ] Fonksiyon akış şeması hazırla
- [ ] Dış arayüzler tablosunu oluştur
- [ ] İç topoloji blok diyagramını çiz
- [ ] Sensör listesi ve özelliklerini hazırla
- [ ] SysML Use Case Diagram çiz
- [ ] SysML BDD (Block Definition Diagram) çiz
- [ ] SysML IBD (Internal Block Diagram) çiz
- [ ] SysML State Machine Diagram çiz
- [ ] SysML Activity Diagram çiz
- [ ] SysML Sequence Diagram çiz

### 📊 Sunum / Presentation

- [ ] Sunum iskeletini oluştur (~20 slayt)
- [ ] Giriş slaytı hazırla
- [ ] Gereksinimler slaytlarını hazırla
- [ ] Fonksiyon slaytlarını hazırla
- [ ] Arayüzler slaytını hazırla
- [ ] İç topoloji slaytını hazırla
- [ ] Sensörler slaytını hazırla
- [ ] Standartlar slaytlarını hazırla
- [ ] Sonuç slaytını hazırla
- [ ] Soru-cevap hazırlık notları hazırla
- [ ] AI kullanımı notlarını hazırla

### 🎤 Prova / Rehearsal

- [ ] İlk prova yap (süreyi ölç)
- [ ] Notları düzenle
- [ ] İkinci prova yap (20 dakika = hedef)
- [ ] Son revizyonları tamamla

---

## 9. Varsayımlar Listesi / Assumptions List

### 🇹🇷 Türkçe

Sunumda belirtilmesi gereken varsayımlar (kabul edilen ama doğrulanmamış bilgiler):

| # | Varsayım | Gerekçe |
|---|---|---|
| 1 | Füze tipi: hava-yüzey, kısa menzil (~30 km) | Belirtilmemiş, tipik test füzesi varsayımı |
| 2 | Güç kaynağı: 28 VDC (MIL-STD-704F uyumlu) | Standart hava aracı DC güç gerilimi |
| 3 | Uçuş süresi: 30–60 dakika | Batarya kapasitesi hesabı için |
| 4 | Telemetri frekansı: L/S band (1435–1535 MHz veya 2200–2395 MHz) | IRIG frekans tahsis tablosu |
| 5 | Menzil: ≤ 50 km | Yer istasyonu anten kazancı |
| 6 | Çalışma irtifası: 0–10.000 m | Çevresel test seviyesi |
| 7 | Sıcaklık aralığı: -40°C ile +85°C | MIL-STD-810H askeri standart |
| 8 | Maksimum şok: 1000g (fırlatma anı) | Tipik füze fırlatma değeri |
| 9 | Maksimum titreşim: 20g RMS | Roket motoruna yakınlık |
| 10 | Sistem ağırlığı: < 2 kg | SWaP kısıtı varsayımı |
| 11 | FTS aktüatörü: patlayıcı devre (explosive squib) | Standart uygulama |
| 12 | Encoder veri hızı: 1 Mbps PCM | IRIG-106 tipik değeri |
| 13 | Dahili batarya tipi: LiPo veya NiCd | Sıcaklık aralığı ve SWaP dengesi |
| 14 | Boyutlar: füze gövde çapına uyumlu (<10 cm çap) | Platform uyumluluğu |
| 15 | Harici GNSS anten: füze gövdesine monte | Yer istasyonu ve güzergah takibi |

### 🇬🇧 English

| # | Assumption | Rationale |
|---|---|---|
| 1 | Missile type: air-to-surface, short range (~30 km) | Unspecified; typical test missile assumption |
| 2 | Power source: 28 VDC (MIL-STD-704F compliant) | Standard aircraft DC power voltage |
| 3 | Flight duration: 30–60 minutes | For battery capacity calculation |
| 4 | Telemetry frequency: L/S band (1435–1535 MHz or 2200–2395 MHz) | IRIG frequency allocation table |
| 5 | Range: ≤ 50 km | Ground station antenna gain |
| 6 | Operating altitude: 0–10,000 m | Environmental test level |
| 7 | Temperature range: -40°C to +85°C | MIL-STD-810H military standard |
| 8 | Maximum shock: 1000g (at launch) | Typical missile launch value |
| 9 | Maximum vibration: 20g RMS | Proximity to rocket motor |
| 10 | System weight: < 2 kg | SWaP constraint assumption |
| 11 | FTS actuator: explosive squib | Standard implementation |
| 12 | Encoder data rate: 1 Mbps PCM | IRIG-106 typical value |
| 13 | Internal battery type: LiPo or NiCd | Temperature range and SWaP balance |
| 14 | Dimensions: compatible with missile body (<10 cm diameter) | Platform compatibility |
| 15 | External GNSS antenna: mounted on missile body | Ground station and trajectory tracking |

---

## 10. Faydalı Kaynaklar / Useful Resources

### 📚 Standart Dokümanları / Standard Documents

| Standart | Kaynak |
|---|---|
| IRIG Standards | [irig.org](https://www.irig.org) veya DTIC (Defense Technical Information Center) |
| MIL-STD Standartları | [everyspec.com](https://www.everyspec.com) — ücretsiz askeri standartlar |
| MIL-STD Resmi | [quicksearch.dla.mil](https://quicksearch.dla.mil) |
| NATO STANAG | [nato.int/cps/en/natolive/standardization.htm](https://www.nato.int) |

### 🛠️ SysML Araçları / SysML Tools

| Araç | Açıklama | Fiyat |
|---|---|---|
| **PlantUML** | Kod tabanlı diyagram aracı (VSCode eklentisi var) | Ücretsiz |
| **Mermaid** | GitHub markdown'da render edilir | Ücretsiz |
| **Cameo Systems Modeler** | Profesyonel SysML IDE (No Magic / Dassault) | Ücretli (akademik lisans var) |
| **Papyrus (Eclipse)** | Açık kaynak UML/SysML aracı | Ücretsiz |
| **draw.io / diagrams.net** | Genel diyagram aracı (SysML şablonları var) | Ücretsiz |
| **Lucidchart** | Bulut tabanlı diyagram | Freemium |

### 📖 Referans Kitaplar / Reference Books

| Kitap | Yazar | Konu |
|---|---|---|
| *Systems Engineering Handbook* | INCOSE | Sistem mühendisliği metodolojisi |
| *A Practical Guide to SysML* | Friedenthal, Moore, Steiner | SysML dili |
| *Space Mission Analysis and Design* | Wertz, Larson | Uzay/hava sistemleri mühendisliği |
| *Missile Design and System Engineering* | Fleeman | Füze sistemi tasarımı |
| *Electronic Systems Design* | Ganssle | Gömülü sistemler |

### 🌐 Web Siteleri / Websites

| Site | İçerik |
|---|---|
| [nasa.gov/seh](https://www.nasa.gov/seh) | NASA Sistem Mühendisliği El Kitabı (ücretsiz) |
| [incose.org](https://www.incose.org) | INCOSE kaynakları |
| [everyspec.com](https://www.everyspec.com) | Ücretsiz askeri standartlar |
| [telemetry.org](https://www.telemetry.org) | ITC (International Telemetering Conference) |
| [jsss.net](https://www.jsss.net) | Journal of Sensors and Sensor Systems |

### 💡 Sunum Araçları / Presentation Tools

| Araç | Özellik |
|---|---|
| **Microsoft PowerPoint** | Standart sunum aracı |
| **reveal.js** | Kod tabanlı HTML sunum (Markdown destekler) |
| **Google Slides** | Bulut tabanlı, paylaşım kolaylığı |
| **LaTeX Beamer** | Akademik/teknik sunumlar için |

---

## 📝 Son Notlar / Final Notes

### 🇹🇷 Türkçe

> **Yapay Zeka Kullanımı Hakkında:**
> Bu sunum hazırlanırken yapay zeka araçları (örn. ChatGPT, Copilot) kullanılmıştır. Sunumda aşağıdakileri açıklamanız önerilir:
> - Hangi sorular AI'ya soruldu?
> - AI yanıtlarında hangi kısımlar doğrulandı, hangilerinde şüphe duyuldu?
> - Mühendislik muhakemesi ile AI önerilerinin nasıl birleştirildiği?
>
> Bu şeffaflık, sunumunuzun güvenilirliğini artırır.

### 🇬🇧 English

> **On AI Tool Usage:**
> During the preparation of this presentation, AI tools (e.g., ChatGPT, Copilot) were used. It is recommended to clarify the following in your presentation:
> - Which questions were asked to AI?
> - Which parts of AI responses were verified, and which were questioned?
> - How engineering judgment was combined with AI suggestions?
>
> This transparency increases the credibility of your presentation.

---

*Bu doküman bir GitHub Copilot yardımı ile oluşturulmuştur. / This document was created with GitHub Copilot assistance.*

*Son güncelleme / Last updated: 2026-04-10*
