# 🚀 TEFTS Sunum Hazırlık Yol Haritası — 1 Haftalık Yoğun Plan
# 🚀 TEFTS Presentation Preparation Roadmap — 1-Week Intensive Plan

> **TR:** Bu doküman, TEFTS (Telemetri, Enkoder ve Uçuş Sonlandırma Sistemi) sunumuna 1 haftada hazırlanmak için kapsamlı, adım adım bir rehberdir.
>
> **EN:** This document is a comprehensive, step-by-step guide to prepare a TEFTS (Telemetry, Encoder and Flight Termination System) presentation in one week.

---

## 📋 İçindekiler / Table of Contents

1. [Genel Bakış / Overview](#-bölüm-1-genel-bakış--overview)
2. [7 Günlük Detaylı Plan / 7-Day Detailed Plan](#-bölüm-2-7-günlük-detaylı-plan--7-day-detailed-plan)
3. [Sunum Yapısı / Presentation Structure](#-bölüm-3-sunum-yapısı---dakika-dakika--presentation-structure---minute-by-minute)
4. [Her Soru İçin Kontrol Listesi / Checklist per Question](#-bölüm-4-her-soru-için-kontrol-listesi--checklist-per-question)
5. [Olası Soru-Cevap Hazırlığı / Q&A Preparation](#-bölüm-5-olası-soru-cevap-hazırlığı--qa-preparation)
6. [Kritik Varsayımlar / Critical Assumptions](#-bölüm-6-kritik-varsayımlar--critical-assumptions)
7. [Hızlı Referans Kartı / Quick Reference Card](#-bölüm-7-hızlı-referans-kartı--quick-reference-card)
8. [Faydalı Kaynaklar / Resources](#-bölüm-8-faydalı-kaynaklar--resources)
9. [AI Kullanım Beyanı Şablonu / AI Usage Declaration Template](#-bölüm-9-ai-kullanım-beyanı-şablonu--ai-usage-declaration-template)

---

## 📌 Bölüm 1: Genel Bakış / Overview

### TEFTS Nedir? / What is TEFTS?

| TR | EN |
|---|---|
| **TEFTS** — Telemetri, Enkoder ve Uçuş Sonlandırma Sistemi | **TEFTS** — Telemetry, Encoder and Flight Termination System |
| Füzeye entegre edilen, uçuş test amaçlı bir alt sistemdir. | An onboard subsystem integrated into the missile for flight test purposes. |
| Uçuş verilerini toplar, kodlar ve yer istasyonuna iletir. | Collects, encodes and transmits flight data to the ground station. |
| Gerektiğinde güvenli uçuş sonlandırması gerçekleştirir. | Performs safe flight termination when commanded. |
| IRIG-STD 106-04 Part I ve IRIG-STD 313-01 standartlarına uygun çalışır. | Operates in accordance with IRIG-STD 106-04 Part I and IRIG-STD 313-01 standards. |

### 1 Haftalık Yoğun Hazırlık Planının Amacı / Purpose of the 1-Week Intensive Plan

| TR | EN |
|---|---|
| 7 günde sunuma tam hazırlık | Be fully presentation-ready in 7 days |
| Her gün 4–6 saat çalışmayla sistematik ilerleme | Systematic progress with 4–6 hours of work per day |
| Teknik içerik + slayt + prova süreçlerini paralel yürütme | Running technical content, slides and rehearsal processes in parallel |
| Soru-cevap dahil güvenli bir sunum yapmak | Deliver a confident presentation including Q&A |

### ⏱️ Önerilen Günlük Çalışma Süresi / Recommended Daily Work Duration

> **TR:** Günde ortalama **4–6 saat** yoğunlaşılmış çalışma önerilir. Sabah saatleri teknik araştırma, öğleden sonra üretim (diyagram, slayt), akşam revizyon için ayrılabilir.
>
> **EN:** An average of **4–6 hours** of focused work per day is recommended. Mornings can be reserved for technical research, afternoons for production (diagrams, slides), and evenings for revision.

---

## 📅 Bölüm 2: 7 Günlük Detaylı Plan / 7-Day Detailed Plan

---

### 🔵 GÜN 1 (Cuma) — Araştırma ve Temel Anlayış / DAY 1 (Friday) — Research & Fundamentals

**Tema / Theme:** 🔍 Temeli Oluştur / Build the Foundation

**⏱️ Tahmini Süre / Estimated Duration:** 5–6 saat / hours

#### Görevler / Tasks

- [ ] TEFTS konseptini anla: telemetri, enkoder ve FTS'nin birbiriyle ilişkisini kavra / Understand TEFTS concept: grasp the relationship between telemetry, encoder and FTS
- [ ] IRIG-STD 106-04 Part I hakkında araştırma yap — PCM telemetri çerçeve formatları, modülasyon (SOQPSK, PCM/FM), bit hızları / Research IRIG-STD 106-04 Part I — PCM telemetry frame formats, modulation (SOQPSK, PCM/FM), bit rates
- [ ] IRIG-STD 313-01 hakkında araştırma yap — FTS güvenlik gereksinimleri, komut formatları, aktüatör tetikleme / Research IRIG-STD 313-01 — FTS safety requirements, command formats, actuator triggering
- [ ] Füze sistemleri temel prensiplerini araştır — güç dağıtımı, mekanik kısıtlar, çevresel koşullar / Research missile system fundamentals — power distribution, mechanical constraints, environmental conditions
- [ ] Not alma ve anahtar kavramları listele (BITE, PCM, SOQPSK, FTS, ARM, SAFE durumları) / Take notes and list key concepts (BITE, PCM, SOQPSK, FTS, ARM, SAFE states)
- [ ] Varsa benzer açık kaynak TEFTS dokümanlarını incele / Review any similar open-source TEFTS documents if available

#### ✅ Günün Çıktıları / Day's Outputs

- El yazısı veya dijital not defteri (anahtar kavramlar) / Handwritten or digital notepad (key concepts)
- IRIG-STD 106-04 ve 313-01 hakkında özet sayfa / Summary page on IRIG-STD 106-04 and 313-01
- Sunumda kullanılacak teknik terimler listesi / List of technical terms to use in the presentation

---

### 🟢 GÜN 2 (Cumartesi) — Gereksinimler ve Fonksiyonlar / DAY 2 (Saturday) — Requirements & Functions

**Tema / Theme:** 📐 Gereksinimleri Tanımla / Define Requirements

**⏱️ Tahmini Süre / Estimated Duration:** 5–6 saat / hours

#### Görevler / Tasks

- [ ] **Soru 1:** Kritik TEFTS gereksinimlerini tanımla / **Question 1:** Define crucial TEFTS requirements
  - [ ] Fonksiyonel gereksinimler (telemetri yayını, self-test, batarya geçişi, FTS tetikleme) / Functional requirements (telemetry broadcast, self-test, battery switchover, FTS triggering)
  - [ ] Performans gereksinimleri (bit hızı ≥1 Mbps, FTS yanıt süresi <100 ms, güç geçiş süresi <1 ms) / Performance requirements (bit rate ≥1 Mbps, FTS response time <100 ms, power switchover <1 ms)
  - [ ] Çevresel gereksinimler (titreşim, şok, sıcaklık, yüksek irtifa) / Environmental requirements (vibration, shock, temperature, high altitude)
  - [ ] Güvenlik gereksinimleri (tek hata toleransı, ARM/SAFE kilitleme, piroteknik güvenlik) / Safety requirements (single fault tolerance, ARM/SAFE interlocks, pyrotechnic safety)
  - [ ] Arayüz gereksinimleri (güç, RF, veri, mekanik) / Interface requirements (power, RF, data, mechanical)
- [ ] **Soru 2:** Fonksiyonları ve operasyon sırasını belirle / **Question 2:** Define functions and operation sequence
  - [ ] Açılış → BITE → Hazır durumu → Operasyon → FTS Event akışını yaz / Write startup → BITE → Ready state → Operation → FTS Event flow
  - [ ] Her fonksiyon için kısa tanım yaz / Write brief description for each function
- [ ] Varsayımlar listesi oluştur / Create assumptions list
  - [ ] Füze güç kaynağı 28V DC varsayımı / Missile power source 28V DC assumption
  - [ ] Ortam sıcaklığı -40°C / +85°C operasyon aralığı / Ambient temperature -40°C / +85°C operating range
  - [ ] RF mesafesi >50 km / RF range >50 km

#### ✅ Günün Çıktıları / Day's Outputs

- Gereksinimler tablosu (fonksiyonel, performans, çevresel, güvenlik) / Requirements table (functional, performance, environmental, safety)
- Operasyon sırası metin diyagramı / Operation sequence text diagram
- Varsayımlar listesi / Assumptions list

---

### 🟡 GÜN 3 (Pazar) — SysML Diyagramları / DAY 3 (Sunday) — SysML Diagrams

**Tema / Theme:** 📊 Görselleştir / Visualize

**⏱️ Tahmini Süre / Estimated Duration:** 6 saat / hours

#### Görevler / Tasks

- [ ] PlantUML veya Mermaid aracını öğren (30 dk) / Learn PlantUML or Mermaid tool (30 min)
- [ ] **Use Case Diagram** oluştur (Operatör, Yer İstasyonu, TEFTS, Füze) / Create **Use Case Diagram** (Operator, Ground Station, TEFTS, Missile)
- [ ] **State Machine Diagram** oluştur / Create **State Machine Diagram**
  - Durumlar: POWER_OFF → SELF_TEST → STANDBY → ARMED → TRANSMITTING → FTS_TRIGGERED → SAFE
- [ ] **Block Definition Diagram (BDD)** oluştur / Create **Block Definition Diagram (BDD)**
  - Bloklar: TEFTS, Telemetri Alt Sistemi, Enkoder, FTS Alt Sistemi, Güç Alt Sistemi
- [ ] **Activity Diagram** oluştur (self-test akışı, FTS tetikleme akışı) / Create **Activity Diagram** (self-test flow, FTS triggering flow)
- [ ] **Sequence Diagram** oluştur (FTS komutu alma senaryosu) / Create **Sequence Diagram** (FTS command reception scenario)
- [ ] Diyagramları PNG/SVG olarak dışa aktar / Export diagrams as PNG/SVG

#### 📊 Örnek Mermaid — State Machine / Sample Mermaid — State Machine

```mermaid
stateDiagram-v2
    [*] --> POWER_OFF
    POWER_OFF --> SELF_TEST : Power Applied (28V DC)
    SELF_TEST --> STANDBY : BITE Pass
    SELF_TEST --> FAULT : BITE Fail
    STANDBY --> ARMED : ARM Command Received
    ARMED --> TRANSMITTING : Launch Confirmed
    TRANSMITTING --> FTS_TRIGGERED : Destruct Command
    TRANSMITTING --> TRANSMITTING : Normal Operation
    FTS_TRIGGERED --> SAFE : Termination Complete
    FAULT --> [*] : Maintenance Required
```

#### 📊 Örnek Mermaid — Use Case / Sample Mermaid — Use Case

```mermaid
graph TD
    Operator((Operator))
    GS((Ground Station))
    TEFTS[TEFTS System]
    Missile((Missile))

    Operator -->|ARM / SAFE commands| GS
    GS -->|Uplink Commands| TEFTS
    TEFTS -->|PCM Telemetry Downlink| GS
    TEFTS -->|Sensor Data Collection| Missile
    TEFTS -->|Pyrotechnic Firing| Missile
    TEFTS -->|BITE Status| Operator
```

#### 📊 Örnek Mermaid — Sequence Diagram (FTS Event) / Sample Sequence Diagram

```mermaid
sequenceDiagram
    participant Op as Operator
    participant GS as Ground Station
    participant TEFTS as TEFTS System
    participant Missile as Missile/FTS

    Op->>GS: Issue Destruct Command
    GS->>GS: Encode & Authenticate Command
    GS->>TEFTS: Transmit FTS Command (UHF Uplink)
    TEFTS->>TEFTS: Decode & Verify Command (<100ms)
    TEFTS->>TEFTS: Check ARM State
    TEFTS->>Missile: Fire Pyrotechnic Initiators
    Missile-->>TEFTS: Termination Confirmed
    TEFTS-->>GS: Status Downlink
```

#### ✅ Günün Çıktıları / Day's Outputs

- En az 4 SysML diyagramı (PNG/SVG veya kod) / At least 4 SysML diagrams (PNG/SVG or code)
- Sunuma hazır diyagram dosyaları / Presentation-ready diagram files

---

### 🟠 GÜN 4 (Pazartesi) — Arayüzler ve Topoloji / DAY 4 (Monday) — Interfaces & Topology

**Tema / Theme:** 🔌 Bağlantıları Tanımla / Define Connections

**⏱️ Tahmini Süre / Estimated Duration:** 4–5 saat / hours

#### Görevler / Tasks

- [ ] **Soru 3:** Dış elektriksel arayüzleri belirle ve şema çiz / **Question 3:** Determine outer electrical interfaces and draw schematic
  - [ ] Güç arayüzü — Füze 28V DC / 5V DC güç hattı / Power interface — Missile 28V DC / 5V DC power bus
  - [ ] RF arayüzü — Telemetri (S-band 2200–2395 MHz) downlink anteni / RF interface — Telemetry (S-band 2200–2395 MHz) downlink antenna
  - [ ] RF arayüzü — FTS Komut (UHF 400–450 MHz) uplink anteni / RF interface — FTS Command (UHF 400–450 MHz) uplink antenna
  - [ ] Veri arayüzleri — RS-485, RS-232, Ethernet (sensörlerden enkodere) / Data interfaces — RS-485, RS-232, Ethernet (from sensors to encoder)
  - [ ] Mekanik arayüz — Montaj noktaları, titreşim yalıtımı / Mechanical interface — Mounting points, vibration isolation
  - [ ] Konektör tablosu hazırla (J1, J2, J3…) / Prepare connector table (J1, J2, J3…)
- [ ] **Soru 4:** İç topolojiyi oluştur / **Question 4:** Provide internal topology
  - [ ] Güç yönetim birimi (PMU) tasarımı — DC/DC konvertörler, batarya şarj devresi / Design power management unit (PMU) — DC/DC converters, battery charge circuit
  - [ ] Enkoder modülü — PCM veri çerçeveleme, senkronizasyon / Encoder module — PCM data framing, synchronization
  - [ ] Telemetri Vericisi (TM TX) — RF ön uç, modülatör / Telemetry Transmitter (TM TX) — RF front end, modulator
  - [ ] FTS Alıcısı (FTS RX) — RF alıcı, komut dekoderi, güvenlik mantığı / FTS Receiver (FTS RX) — RF receiver, command decoder, safety logic
  - [ ] BITE modülü — Tüm alt sistemler için iç durum izleme / BITE module — Internal status monitoring for all subsystems
- [ ] IBD (Internal Block Diagram) oluştur / Create IBD (Internal Block Diagram)

#### 📊 Örnek Mermaid — İç Topoloji / Sample Mermaid — Internal Topology

```mermaid
graph LR
    subgraph TEFTS_BOX["TEFTS System"]
        PMU["Power Management Unit\nDC/DC Converter\nBattery Switch"]
        ENC["Encoder\nPCM Framing\nRS485/RS232/ETH"]
        TX["TM Transmitter\nS-band\n2200-2395 MHz"]
        FTSRX["FTS Receiver\nUHF 400-450 MHz\nCommand Decoder"]
        BITE["BITE Module\nSelf-Test Logic"]
        SAFETY["Safety Logic\nARM/SAFE Interlock"]
    end

    MISSILE_PWR["Missile Power\n28V DC"] --> PMU
    BATT["Internal Battery\nLi-Ion"] --> PMU
    PMU --> ENC
    PMU --> TX
    PMU --> FTSRX
    PMU --> BITE

    RS485["RS-485 Sensors"] --> ENC
    RS232["RS-232 Sensors"] --> ENC
    ETH["Ethernet Sensors"] --> ENC
    ANALOG["Analog Sensors\n(Temp, Vib, Strain…)"] --> ENC

    ENC --> TX
    TX --> TM_ANT["TM Antenna\nS-band"]

    CMD_ANT["FTS Cmd Antenna\nUHF"] --> FTSRX
    FTSRX --> SAFETY
    SAFETY --> PYRO["Pyrotechnic\nInitiators"]

    BITE --> ENC
    BITE --> FTSRX
```

#### ✅ Günün Çıktıları / Day's Outputs

- Dış arayüzler tablosu ve şeması / External interfaces table and schematic
- İç topoloji diyagramı / Internal topology diagram
- Konektör tablosu (J1–J6) / Connector table (J1–J6)

---

### 🔴 GÜN 5 (Salı) — Sensörler ve Standartlar / DAY 5 (Tuesday) — Sensors & Standards

**Tema / Theme:** 📡 Ölçüm ve Uyum / Measurement & Compliance

**⏱️ Tahmini Süre / Estimated Duration:** 5–6 saat / hours

#### Görevler / Tasks

##### Soru 5 — Sensörler / Question 5 — Sensors

- [ ] Sensör tiplerini araştır ve tablo oluştur / Research sensor types and create table
  - [ ] Sıcaklık sensörleri: RTD (Pt100/Pt1000), termokupllar (tip J/K/T), NTC/PTC termistörler / Temperature sensors: RTDs (Pt100/Pt1000), thermocouples (type J/K/T), NTC/PTC thermistors
  - [ ] Şok/ivme sensörleri: piezoelektrik ivmeölçerler (yüksek g kapasiteli ≥2000g), MEMS ivmeölçerler / Shock/acceleration sensors: piezoelectric accelerometers (high-g ≥2000g), MEMS accelerometers
  - [ ] Titreşim sensörleri: piezoelektrik ivmeölçer, IEPE sensörler / Vibration sensors: piezoelectric accelerometer, IEPE sensors
  - [ ] Strain gauge: folyo tipi strain gauge köprüsü (Wheatstone bridge), FBG (fiber optik) / Strain gauge: foil-type strain gauge bridge (Wheatstone bridge), FBG (fiber optic)
  - [ ] Voltaj sensörleri: diferansiyel voltaj bölücüler, izole ADC girişleri / Voltage sensors: differential voltage dividers, isolated ADC inputs
  - [ ] Akım sensörleri: Hall-effect sensörler, shunt dirençler / Current sensors: Hall-effect sensors, shunt resistors
  - [ ] Basınç sensörleri: MEMS piezorezistif basınç sensörleri (statik ve pitot) / Pressure sensors: MEMS piezoresistive pressure sensors (static and pitot)
  - [ ] Açısal oran / jiroskop: MEMS jiroskop, FOG (fiber optik jiroskop) / Angular rate / gyroscope: MEMS gyroscope, FOG (fiber optic gyroscope)
  - [ ] Manyetometre: 3 eksenli Hall-effect sensör / Magnetometer: 3-axis Hall-effect sensor
- [ ] Her sensör için örnekleme hızı, sinyal aralığı ve arayüz bilgisini ekle / Add sampling rate, signal range and interface info for each sensor

##### Soru 6 — Standartlar / Question 6 — Standards

- [ ] **MIL-STD-704F** — Güç Kalitesi / Power Quality
  - [ ] 28V DC nominal, ±4V tolerans, geçici koşullar / 28V DC nominal, ±4V tolerance, transient conditions
  - [ ] AC güç frekansı ve voltaj gereksinimleri (eğer uygulanabilirse) / AC power frequency and voltage requirements (if applicable)
- [ ] **MIL-STD-810H** — Çevresel Testler / Environmental Testing
  - [ ] Method 501.7 Yüksek Sıcaklık / Method 501.7 High Temperature
  - [ ] Method 502.7 Düşük Sıcaklık / Method 502.7 Low Temperature
  - [ ] Method 514.8 Titreşim (uçuş profili) / Method 514.8 Vibration (flight profile)
  - [ ] Method 516.8 Şok (pnömatik şok, terminal şok) / Method 516.8 Shock (pyroshock, terminal shock)
  - [ ] Method 520.4 Sıcaklık–Yükseklik (Açık Deniz Seviyesi) / Method 520.4 Temperature–Altitude
- [ ] **MIL-STD-461G** — Elektromanyetik Uyumluluk / Electromagnetic Compatibility
  - [ ] CE101/CE102: İletilen emisyon (güç hatları) / CE101/CE102: Conducted emissions (power lines)
  - [ ] RE101/RE102: Yayılan emisyon (manyetik ve elektrik alan) / RE101/RE102: Radiated emissions (magnetic and electric field)
  - [ ] CS101/CS106/CS114: İletilen duyarlılık / CS101/CS106/CS114: Conducted susceptibility
  - [ ] RS101/RS103: Yayılan duyarlılık / RS101/RS103: Radiated susceptibility
- [ ] **MIL-STD-331C** — Elektrostatik Deşarj (ESD) ve Piroteknik Güvenlik / Electrostatic Discharge and Pyrotechnic Safety
  - [ ] EBW (patlayıcı köprü tel) devre güvenliği / EBW (exploding bridgewire) circuit safety
  - [ ] ESD hassas devre koruması / ESD sensitive circuit protection
  - [ ] Piroteknik cihaz gürültü marjı / Pyrotechnic device noise margin
- [ ] **MIL-STD-882E** — Sistem Güvenliği / System Safety
  - [ ] Tehlike analizi (PHL, SHA, SSHA, O&SHA) / Hazard analysis (PHL, SHA, SSHA, O&SHA)
  - [ ] Hata ağacı analizi (FTA) / Fault tree analysis (FTA)
  - [ ] Hata modu ve etki analizi (FMEA) / Failure mode and effects analysis (FMEA)
  - [ ] Tekil arıza toleransı (FTS için zorunlu) / Single fault tolerance (mandatory for FTS)
- [ ] **MIL-HDBK-419A** — Topraklama ve Bağlama / Grounding and Bonding
  - [ ] Güvenlik topraklaması vs. sinyal topraklaması ayrımı / Safety ground vs. signal ground separation
  - [ ] Sinyal referans yapısı / Signal reference structure
  - [ ] Bağlama direnci <2,5 mΩ (piroteknik devreler için) / Bonding resistance <2.5 mΩ (for pyrotechnic circuits)
- [ ] **MIL-STD-1472G** — Ergonomi ve İnsan Mühendisliği / Ergonomics and Human Engineering
  - [ ] Kontrol paneli tasarımı, etiketleme, renk kodlama / Control panel design, labeling, color coding
  - [ ] Güvenlik kilit mekanizmaları (güvenlik işlevi için) / Safety interlock mechanisms (for safety function)
  - [ ] Alarm ve gösterge gereksinimleri / Alarm and indicator requirements

#### ✅ Günün Çıktıları / Day's Outputs

- Sensörler tablosu (tip, aralık, arayüz, örnekleme hızı) / Sensors table (type, range, interface, sampling rate)
- Standartlar özet sayfası / Standards summary page
- Her standart için 3–5 madde anahtar bilgi / 3–5 bullet key info per standard

---

### 🟣 GÜN 6 (Çarşamba) — Sunum Oluşturma / DAY 6 (Wednesday) — Build Presentation

**Tema / Theme:** 🎨 Slayt Yap / Create Slides

**⏱️ Tahmini Süre / Estimated Duration:** 6 saat / hours

#### Görevler / Tasks

- [ ] PowerPoint / Google Slides / Keynote aç / Open PowerPoint / Google Slides / Keynote
- [ ] Slayt yapısını planla (20 dk, ~20 slayt) / Plan slide structure (20 min, ~20 slides)
  - [ ] Kapak slaydı (başlık, ad, tarih) / Title slide (title, name, date)
  - [ ] Ajanda / Agenda
  - [ ] TEFTS tanımı ve kapsam / TEFTS definition and scope
  - [ ] Soru 1: Gereksinimler / Question 1: Requirements
  - [ ] Soru 2: Fonksiyonlar ve SysML / Question 2: Functions and SysML
  - [ ] Soru 3: Dış Arayüzler / Question 3: External Interfaces
  - [ ] Soru 4: İç Topoloji / Question 4: Internal Topology
  - [ ] Soru 5: Sensörler / Question 5: Sensors
  - [ ] Soru 6: Standartlar (her standart için 1 slayt) / Question 6: Standards (1 slide per standard)
  - [ ] Varsayımlar / Assumptions
  - [ ] Sonuç ve Özet / Conclusion and Summary
  - [ ] AI Kullanım Beyanı / AI Usage Declaration
  - [ ] Sorular / Questions
- [ ] SysML diyagramlarını slaytlara yerleştir / Insert SysML diagrams into slides
- [ ] Tablolar ve şemaları ekle / Add tables and schematics
- [ ] Tasarımı düzenle (renkler, fontlar, tutarlılık, boşluklar) / Adjust design (colors, fonts, consistency, spacing)
- [ ] Konuşma notlarını her slayt için yaz (en az 3–5 cümle/slayt) / Write speaker notes for each slide (at least 3–5 sentences/slide)
- [ ] Slayt numaraları ve bölüm başlıkları ekle / Add slide numbers and section headers
- [ ] Dışa aktar: PDF yedek kopya oluştur / Export: create PDF backup copy

#### ✅ Günün Çıktıları / Day's Outputs

- Tamamlanmış sunum dosyası (.pptx veya .key) / Completed presentation file (.pptx or .key)
- PDF yedek kopya / PDF backup copy
- Konuşma notları tamamlanmış / Speaker notes completed

---

### ⚫ GÜN 7 (Perşembe) — Prova ve Son Kontrol / DAY 7 (Thursday) — Rehearsal & Final Check

**Tema / Theme:** 🎤 Son Hazırlık / Final Preparation

**⏱️ Tahmini Süre / Estimated Duration:** 5–6 saat / hours

#### Görevler / Tasks

- [ ] **İlk prova** — tekniği anlat, süreyi tut (tam 20 dk) / **First rehearsal** — explain the technique, track time (exactly 20 min)
- [ ] Olası soruları gözden geçir ve cevap hazırla (aşağıdaki 20 soru listesini incele) / Review possible questions and prepare answers (see the 20-question list below)
- [ ] **İkinci prova** — tercihen bir arkadaşa veya kameraya sun / **Second rehearsal** — preferably present to a friend or to camera
- [ ] Süre dağılımını optimize et / Optimize time distribution
  - [ ] Her bölüm için belirlenen süreyi tut (bkz. Bölüm 3) / Stick to the allocated time per section (see Section 3)
- [ ] Slaytlarda son düzeltmeler / Final corrections to slides
  - [ ] Yazım hatalarını kontrol et / Check for spelling errors
  - [ ] Diyagram kalitesini kontrol et (yüksek çözünürlük) / Check diagram quality (high resolution)
  - [ ] Tüm kaynak atıflarının doğruluğunu kontrol et (standart numaraları) / Verify all citations (standard numbers)
- [ ] Teknik terimleri ve standart numaralarını ezberle / Memorize technical terms and standard numbers
  - [ ] IRIG-STD 106-04, IRIG-STD 313-01, MIL-STD-704F, MIL-STD-810H, MIL-STD-461G, MIL-STD-331C, MIL-STD-882E, MIL-HDBK-419A, MIL-STD-1472G
- [ ] Yedek kopyaları hazırla / Prepare backup copies
  - [ ] USB belleğe kopyala / Copy to USB drive
  - [ ] Bulut servisine yükle (Google Drive, OneDrive) / Upload to cloud service (Google Drive, OneDrive)
  - [ ] E-posta ile kendine gönder / Send to yourself via email
- [ ] **AI Kullanım Beyanı** sayfasını tamamla / Complete **AI Usage Declaration** page
  - [ ] Hangi soruları sordun? / What questions did you ask?
  - [ ] Hangi sırayla sordun? / In what order did you ask them?
  - [ ] AI cevaplarına kendi mühendislik yorumların neler? / What are your own engineering comments on the AI answers?
  - [ ] Nerelerde AI'dan farklı düşünüyorsun? / Where do you disagree with the AI?

#### ✅ Günün Çıktıları / Day's Outputs

- Prova tamamlandı, süre 20 dk içinde / Rehearsal completed, time within 20 min
- Son sunum dosyası hazır / Final presentation file ready
- USB + bulut yedekleri hazır / USB + cloud backups ready
- AI kullanım beyanı hazır / AI usage declaration ready

---

## 🎯 Bölüm 3: Sunum Yapısı — Dakika Dakika / Presentation Structure — Minute by Minute

| Dakika / Minute | Süre / Duration | Konu (TR) | Topic (EN) | Slayt # |
|:---:|:---:|---|---|:---:|
| 0:00–1:30 | 1.5 dk | Giriş, TEFTS tanımı, kapsam | Introduction, TEFTS definition, scope | 1–2 |
| 1:30–4:00 | 2.5 dk | Kritik gereksinimler (fonksiyonel, performans, çevresel, güvenlik) | Crucial requirements (functional, performance, environmental, safety) | 3–5 |
| 4:00–7:00 | 3 dk | Fonksiyonlar, operasyon sırası + SysML diyagramları | Functions, operation sequence + SysML diagrams | 6–9 |
| 7:00–9:30 | 2.5 dk | Dış elektriksel arayüzler, konektör tablosu | Outer electrical interfaces, connector table | 10–11 |
| 9:30–12:00 | 2.5 dk | İç topoloji, blok diyagramı | Internal topology, block diagram | 12–13 |
| 12:00–14:00 | 2 dk | Sensör tipleri tablosu | Sensor types table | 14–15 |
| 14:00–18:00 | 4 dk | Standartlar (MIL-STD kümesi) | Standards (MIL-STD set) | 16–19 |
| 18:00–19:30 | 1.5 dk | Varsayımlar ve sonuç | Assumptions & conclusion | 20 |
| 19:30–20:00 | 0.5 dk | Kapanış, soru davet | Closing, Q&A invitation | 21 |

---

## ✅ Bölüm 4: Her Soru İçin Kontrol Listesi / Checklist per Question

### Soru 1 — Kritik Gereksinimler / Question 1 — Critical Requirements

- [ ] En az 15 gereksinim tanımlandı / At least 15 requirements defined
- [ ] Her gereksinim için kaynak standart referansı / Source standard reference per requirement
- [ ] Gereksinimler kategorize edildi (Fonksiyonel / Performans / Çevresel / Güvenlik / Arayüz) / Requirements categorized
- [ ] Tablo formatında sunuma eklendi / Added to presentation in table format
- [ ] Ölçülebilir metrikler eklendi (örn. "< 100 ms", "≥ 1 Mbps") / Measurable metrics added (e.g., "< 100 ms", "≥ 1 Mbps")

### Soru 2 — Fonksiyonlar ve Operasyon Sırası / Question 2 — Functions & Operation Sequence

- [ ] En az 8 fonksiyon listelendi / At least 8 functions listed
- [ ] SysML State Machine diyagramı oluşturuldu / SysML State Machine diagram created
- [ ] Operasyon sırası akış diyagramı oluşturuldu / Operation sequence flow diagram created
- [ ] BITE prosedürü ayrıntılandırıldı / BITE procedure detailed
- [ ] ARM/SAFE geçiş koşulları açıklandı / ARM/SAFE transition conditions explained

### Soru 3 — Dış Elektriksel Arayüzler / Question 3 — Outer Electrical Interfaces

- [ ] Güç arayüzü (28V DC, gerekli voltajlar) tanımlandı / Power interface (28V DC, required voltages) defined
- [ ] Telemetri RF arayüzü (S-band, frekans, anten tipi) tanımlandı / Telemetry RF interface (S-band, frequency, antenna type) defined
- [ ] FTS komut alıcı RF arayüzü (UHF, frekans, anten tipi) tanımlandı / FTS command uplink RF interface (UHF, frequency, antenna type) defined
- [ ] Dijital veri arayüzleri (RS-485, RS-232, Ethernet) listelendi / Digital data interfaces listed
- [ ] Analog sensör arayüzleri listelendi / Analog sensor interfaces listed
- [ ] Konektör tablosu hazırlandı (J1–J6 minimum) / Connector table prepared (J1–J6 minimum)
- [ ] Arayüz şeması çizildi / Interface schematic drawn

### Soru 4 — İç Topoloji / Question 4 — Internal Topology

- [ ] En az 5 iç fonksiyonel blok tanımlandı / At least 5 internal functional blocks defined
- [ ] PMU tasarımı açıklandı (DC/DC, batarya geçişi) / PMU design explained (DC/DC, battery switchover)
- [ ] Enkoder mimarisi açıklandı / Encoder architecture explained
- [ ] Telemetri verici zinciri açıklandı / Telemetry transmitter chain explained
- [ ] FTS alıcı zinciri ve güvenlik mantığı açıklandı / FTS receiver chain and safety logic explained
- [ ] IBD diyagramı oluşturuldu / IBD diagram created
- [ ] Güç dağıtım mimarisi gösterildi / Power distribution architecture shown

### Soru 5 — Sensör Tipleri / Question 5 — Sensor Types

- [ ] En az 7 farklı sensör kategorisi listelendi / At least 7 different sensor categories listed
- [ ] Her sensör için: tip, ölçüm aralığı, hassasiyet, arayüz tipi / Per sensor: type, measurement range, sensitivity, interface type
- [ ] Örnekleme hızları belirtildi / Sampling rates specified
- [ ] Sensör kondisyonlama gereksinimleri kısaca açıklandı / Sensor conditioning requirements briefly explained
- [ ] Tablo formatında sunuma eklendi / Added to presentation in table format

### Soru 6 — Standartlar / Question 6 — Standards

- [ ] 7 standart (MIL-STD + MIL-HDBK) araştırıldı / 7 standards (MIL-STD + MIL-HDBK) researched
- [ ] Her standart için en az 3 anahtar özellik listelendi / At least 3 key features per standard listed
- [ ] Standartların TEFTS tasarımına nasıl uygulandığı açıklandı / How standards apply to TEFTS design explained
- [ ] Standartlar özet tablosu oluşturuldu / Standards summary table created
- [ ] Kritik sayısal değerler vurgulandı (örn. 28V ±4V, <2.5 mΩ) / Critical numerical values highlighted

---

## ❓ Bölüm 5: Olası Soru-Cevap Hazırlığı / Q&A Preparation

### 20+ Olası Soru ve Cevap İpuçları / 20+ Possible Questions and Answer Tips

| # | Soru (TR) / Question (EN) | Cevap İpucu / Answer Tip |
|:---:|---|---|
| 1 | **Neden Li-Ion batarya tercih edildi?** / Why did you choose Li-Ion battery? | Yüksek enerji yoğunluğu (200–250 Wh/kg), düşük özdeşarj, geniş sıcaklık aralığı. / High energy density (200–250 Wh/kg), low self-discharge, wide temperature range. |
| 2 | **FTS'nin tek hata toleransı nasıl sağlanır?** / How is FTS single fault tolerance achieved? | Çift alıcı (redundant receiver), çift komut deşifresi, pyrotechnic devre çifti. MIL-STD-882E gereksinimi. / Dual receiver, dual command decoding, paired pyrotechnic circuits. MIL-STD-882E requirement. |
| 3 | **Telemetri bandı neden S-band?** / Why S-band for telemetry? | IRIG-STD 106-04, frekans yönetimi, atmosferik kaybın düşük olması, anten boyutu konforu. / IRIG-STD 106-04 compliance, spectrum management, low atmospheric loss, antenna size convenience. |
| 4 | **Güç geçişinde kesinti olursa ne olur?** / What if there is a power interruption during switchover? | PMU'daki kapasitör bankalı geçiş devresi <1 ms geçişi garanti eder, bootloader uçucu olmayan hafızadan çalışır. / Capacitor-banked switchover circuit in PMU guarantees <1 ms transition, bootloader operates from non-volatile memory. |
| 5 | **IRIG-106'ya göre hangi modülasyon kullanılır?** / Which modulation per IRIG-106? | SOQPSK-TG (Shaped Offset QPSK Trellis-Gated) veya PCM/FM; IRIG-106 Chapter 2 uyumlu. / SOQPSK-TG or PCM/FM; IRIG-106 Chapter 2 compliant. |
| 6 | **EMC testlerinin kapsamı nedir?** / What is the scope of EMC testing? | MIL-STD-461G: CE101/102 iletilen emisyon, RE101/102 yayılan emisyon, CS114 iletilen duyarlılık, RS103 yayılan duyarlılık. / CE101/102 conducted emission, RE101/102 radiated emission, CS114 conducted susceptibility, RS103 radiated susceptibility. |
| 7 | **Piroteknik güvenlik nasıl sağlanır?** / How is pyrotechnic safety ensured? | MIL-STD-331C: ESD korumalı devreler, çift komut (ARM+FIRE), gürültü marjı >1 A, şaşırtmaca atışı koruması. / ESD-protected circuits, dual command (ARM+FIRE), noise margin >1 A, stray current protection. |
| 8 | **Sensör örnekleme hızı nasıl belirlendi?** / How was sensor sampling rate determined? | Shannon-Nyquist teoremi: ilgilenilen frekansın en az 2 katı. Titreşim için 20 kSps, sıcaklık için 10 Sps. / Shannon-Nyquist theorem: at least 2× frequency of interest. 20 kSps for vibration, 10 Sps for temperature. |
| 9 | **BITE başarısız olursa ne olur?** / What happens if BITE fails? | TEFTS hata durumuna geçer, yer istasyonu uyarılır, FTS ARM kilitlenir, operasyon başlamaz. / TEFTS enters fault state, ground station alerted, FTS ARM locked, operation does not begin. |
| 10 | **RS-485 neden tercih edildi?** / Why was RS-485 preferred? | Diferansiyel sinyal, yüksek gürültü bağışıklığı, uzun mesafe (1200 m), çok noktalı bus (32 cihaz), endüstriyel ortam uyumu. / Differential signal, high noise immunity, long distance (1200 m), multipoint bus (32 devices), industrial environment compatibility. |
| 11 | **Batarya kapasitesi nasıl hesaplandı?** / How was battery capacity calculated? | Toplam güç tüketimi × uçuş süresi + %20 marj. Örn. 20W × 30 dk + %20 = 8 Wh minimum. / Total power consumption × flight duration + 20% margin. E.g., 20W × 30 min + 20% = 8 Wh minimum. |
| 12 | **MIL-STD-882E FMEA gereksinimi nedir?** / What is the MIL-STD-882E FMEA requirement? | Her alt sistemin hata modu ve kritiklik analizi (FMECA), tehlike risk matrisine göre önleme tedbirleri. / FMECA for each subsystem, hazard risk matrix-based mitigation measures. |
| 13 | **Anten yerleşimi nasıl belirlenir?** / How is antenna placement determined? | RF görüş hattı, fuze gövde etkileşimi, çapraz kutuplaşma azaltımı, arka lobu yönetimi. / RF line of sight, fuselage body interaction, cross-polarization reduction, back lobe management. |
| 14 | **Titreşim testleri hangi standartta?** / Which standard for vibration testing? | MIL-STD-810H Method 514.8 — uçuş profili titreşimi, 20–2000 Hz, ASD g²/Hz tablosu. / Method 514.8 — flight profile vibration, 20–2000 Hz, ASD g²/Hz table. |
| 15 | **FTS komut kanalı şifreli mi?** / Is the FTS command channel encrypted? | IRIG-313-01 belirli güvenlik protokollerine atıfta bulunur; uygulamaya göre frekans çevirmeli ve kimlik doğrulama kodlu olabilir. / IRIG-313-01 references security protocols; may include frequency hopping and authentication codes per implementation. |
| 16 | **Topraklama stratejisi nedir?** / What is the grounding strategy? | MIL-HDBK-419A: sinyal dönüş akımları için tek nokta topraklama, güvenlik topraklaması için çok nokta, piroteknik devrelerde bağlama direnci <2,5 mΩ. / Single-point grounding for signal return currents, multipoint for safety ground, bonding resistance <2.5 mΩ for pyrotechnic circuits. |
| 17 | **TEFTS ağırlık kısıtı var mı?** / Is there a weight constraint for TEFTS? | Varsayım: füze ağırlık bütçesine göre <2 kg hedeflendi. Kesin değer sistem entegrasyonundan gelir. / Assumption: <2 kg targeted per missile weight budget. Exact value comes from system integration. |
| 18 | **Veri çerçeve hızı nasıl belirlendi?** / How was the data frame rate determined? | Tüm sensörlerin örnekleme hızları toplanarak, PCM çerçeve kapasitesi ve RF bit hızı hesaplandı. / All sensor sampling rates summed, PCM frame capacity and RF bit rate calculated. |
| 19 | **FTS ve telemetri antenleri aynı olabilir mi?** / Can FTS and telemetry share the same antenna? | Frekans bantları farklı (S-band TM vs. UHF FTS), bu nedenle diplekser olmadan aynı anten kullanılamaz. Ayrı anten önerilir. / Different frequency bands (S-band TM vs. UHF FTS), so shared antenna requires diplexer. Separate antennas recommended. |
| 20 | **Ergonomi standardı neden eklendi?** / Why was the ergonomics standard included? | MIL-STD-1472G, yer kontrol ekipmanları ve güvenlik kilit mekanizmaları tasarımını kapsar — operatör hatasını önlemek için kritik. / MIL-STD-1472G covers ground control equipment and safety interlock design — critical to prevent operator error. |
| 21 | **PCM formatının avantajı nedir?** / What is the advantage of PCM format? | Sayısal gürültü bağışıklığı, çerçeve senkronizasyonu, çoklu veri kanallarının tek akışta birleştirilmesi (multiplexing). / Digital noise immunity, frame synchronization, multiplexing of multiple data channels into a single stream. |
| 22 | **Uçuş sonlandırma ne zaman engellenir?** / When is flight termination inhibited? | Füze fırlatma rampasında iken (kritik geçiş fazı) FTS ARM yapılmaz; belirli yükseklik ve mesafe şartları sağlanmadan ARM verilmez. / FTS is not ARMed while missile is on launch rail (critical transition phase); ARM not given without certain altitude and range conditions. |

---

## 📌 Bölüm 6: Kritik Varsayımlar / Critical Assumptions

> **TR:** Sunumda mutlaka belirtilmesi gereken varsayımlar — bu varsayımları slayta ekle ve sözlü olarak da açıkla.
>
> **EN:** Assumptions that must be stated in the presentation — add these to a slide and explain them verbally.

| # | Varsayım (TR) | Assumption (EN) |
|:---:|---|---|
| 1 | Füze güç kaynağı 28V DC, ±4V toleranslı | Missile power supply is 28V DC with ±4V tolerance |
| 2 | Operasyon sıcaklık aralığı -40°C ile +85°C arasında | Operating temperature range is -40°C to +85°C |
| 3 | Maksimum uçuş süresi 30 dakika | Maximum flight duration is 30 minutes |
| 4 | Yer istasyonu–füze RF mesafesi maksimum 50 km | Ground station–missile RF range maximum 50 km |
| 5 | Füze, TEFTS'e yaklaşık 5A × 28V = 140W güç sağlar | Missile provides approximately 5A × 28V = 140W to TEFTS |
| 6 | TEFTS mekanik boyutları füze uyum bölmesiyle sınırlıdır | TEFTS mechanical dimensions are limited by missile avionics bay |
| 7 | İç batarya, tam şarjlı olarak fırlatma öncesi kontrol edilir | Internal battery is checked at full charge before launch |
| 8 | FTS tetikleme süresi 100 ms'den az olmalı | FTS triggering time must be less than 100 ms |
| 9 | Telemetri bit hızı minimum 1 Mbps gereklidir | Telemetry bit rate minimum 1 Mbps required |
| 10 | Dijital arayüzler: RS-485 (@ 1 Mbps), RS-232 (@ 115200 bps), Ethernet (100 Mbps) | Digital interfaces: RS-485 (@ 1 Mbps), RS-232 (@ 115200 bps), Ethernet (100 Mbps) |
| 11 | Piroteknik başlatıcılar EBW (Exploding Bridgewire) tipidir | Pyrotechnic initiators are EBW (Exploding Bridgewire) type |
| 12 | TEFTS, füze içindeki diğer elektroniklerden elektromanyetik açıdan izole edilmiştir | TEFTS is electromagnetically isolated from other avionics within the missile |

---

## 🗂️ Bölüm 7: Hızlı Referans Kartı / Quick Reference Card

### 📋 Standart Numaraları ve Tek Satırlık Açıklamalar / Standard Numbers and One-Line Descriptions

| Standart / Standard | Konu / Topic | Anahtar Gereksinim / Key Requirement |
|---|---|---|
| **IRIG-STD 106-04 Part I** | PCM Telemetri | PCM çerçeve formatı, SOQPSK-TG modülasyonu |
| **IRIG-STD 313-01** | Uçuş Sonlandırma | FTS komut protokolü, güvenlik kilitleme |
| **MIL-STD-704F** | Güç Kalitesi | 28V DC ±4V tolerans, geçici koşullar |
| **MIL-STD-810H** | Çevresel Testler | Titreşim, şok, sıcaklık, yükseklik testleri |
| **MIL-STD-461G** | EMC | CE/RE emisyonlar, CS/RS duyarlılıklar |
| **MIL-STD-331C** | ESD & Piroteknik | ESD koruması, piroteknik gürültü marjı |
| **MIL-STD-882E** | Sistem Güvenliği | FMEA, FTA, tek hata toleransı |
| **MIL-HDBK-419A** | Topraklama & Bağlama | Bağlama direnci <2.5 mΩ, sinyal topraklaması |
| **MIL-STD-1472G** | Ergonomi | Kontrol paneli tasarımı, güvenlik kilitleri |

### ⚡ Anahtar Teknik Değerler / Key Technical Values

| Parametre / Parameter | Değer / Value |
|---|---|
| Güç Kaynağı / Power Supply | 28V DC (±4V) |
| İç Batarya / Internal Battery | Li-Ion, 8–20 Wh (tasarıma göre / design-dependent) |
| Telemetri Frekansı / Telemetry Frequency | S-band 2200–2395 MHz |
| FTS Komut Frekansı / FTS Command Frequency | UHF 400–450 MHz |
| Modülasyon / Modulation | SOQPSK-TG veya PCM/FM |
| Bit Hızı / Bit Rate | ≥ 1 Mbps |
| FTS Yanıt Süresi / FTS Response Time | < 100 ms |
| Güç Geçiş Süresi / Power Switchover Time | < 1 ms |
| Operasyon Sıcaklığı / Operating Temperature | -40°C to +85°C |
| Piroteknik Gürültü Marjı / Pyrotechnic Noise Margin | > 1 A |
| Bağlama Direnci / Bonding Resistance | < 2.5 mΩ |
| Titreşim Aralığı / Vibration Range | 20–2000 Hz |
| RF Menzili / RF Range | ≥ 50 km |

### 📖 Kritik Kısaltmalar Sözlüğü / Critical Abbreviations Glossary

| Kısaltma / Abbreviation | Açıklama (TR) | Description (EN) |
|---|---|---|
| **TEFTS** | Telemetri, Enkoder ve Uçuş Sonlandırma Sistemi | Telemetry, Encoder and Flight Termination System |
| **BITE** | Dahili Test Ekipmanı | Built-In Test Equipment |
| **FTS** | Uçuş Sonlandırma Sistemi | Flight Termination System |
| **PCM** | Darbe Kod Modülasyonu | Pulse Code Modulation |
| **SOQPSK** | Şekilli Ofset QPSK | Shaped Offset Quadrature Phase Shift Keying |
| **EMC** | Elektromanyetik Uyumluluk | Electromagnetic Compatibility |
| **ESD** | Elektrostatik Deşarj | Electrostatic Discharge |
| **PMU** | Güç Yönetim Birimi | Power Management Unit |
| **BDD** | Blok Tanım Diyagramı | Block Definition Diagram |
| **IBD** | İç Blok Diyagramı | Internal Block Diagram |
| **EBW** | Patlayıcı Köprü Teli | Exploding Bridgewire |
| **IRIG** | Menziller Arası Enstrümantasyon Grubu | Inter-Range Instrumentation Group |
| **SysML** | Sistemler Modelleme Dili | Systems Modeling Language |
| **FMEA** | Hata Modu ve Etki Analizi | Failure Mode and Effects Analysis |
| **FTA** | Hata Ağacı Analizi | Fault Tree Analysis |
| **PHL** | Ön Tehlike Listesi | Preliminary Hazard List |
| **SHA** | Sistem Tehlike Analizi | System Hazard Analysis |
| **SSHA** | Alt Sistem Tehlike Analizi | Sub-System Hazard Analysis |
| **FOG** | Fiber Optik Jiroskop | Fiber Optic Gyroscope |
| **IEPE** | Entegre Elektronik Piezoelektrik | Integrated Electronics Piezoelectric |
| **TM TX** | Telemetri Vericisi | Telemetry Transmitter |
| **FTS RX** | FTS Alıcısı | FTS Receiver |
| **ARM** | Ateşleme Hazır Durumu | Arming State (ready to fire) |
| **SAFE** | Güvenli (Devre Dışı) Durumu | Safe (disarmed) State |
| **SFTS** | Güvenli Uçuş Sonlandırma Sistemi | Safe Flight Termination System |
| **ASD** | İvme Spektral Yoğunluğu | Acceleration Spectral Density |

---

## 🔗 Bölüm 8: Faydalı Kaynaklar / Resources

### 🛠️ Diyagram Araçları / Diagram Tools

| Araç / Tool | Bağlantı / Link | Notlar / Notes |
|---|---|---|
| **PlantUML Online Editor** | https://www.plantuml.com/plantuml/uml/ | UML/SysML diyagramları için, sunucu tabanlı / For UML/SysML diagrams, server-based |
| **Mermaid Live Editor** | https://mermaid.live/ | Markdown'da çalışan diyagramlar / Diagrams that work in Markdown |
| **Draw.io / diagrams.net** | https://app.diagrams.net/ | Profesyonel blok diyagramları için / For professional block diagrams |
| **Lucidchart** | https://www.lucidchart.com/ | Online işbirlikli diyagram aracı / Online collaborative diagram tool |
| **Creately** | https://creately.com/ | SysML şablonları mevcut / SysML templates available |

### 📚 Standart Referans Kaynakları / Standard Reference Sources

| Standart / Standard | Kaynak / Source |
|---|---|
| IRIG-STD 106-04 | https://www.irig.org (veya DTIC üzerinden) |
| IRIG-STD 313-01 | https://www.irig.org |
| MIL-STD serisi | https://quicksearch.dla.mil |
| MIL-HDBK serisi | https://quicksearch.dla.mil |
| NATO STANAG | https://nso.nato.int |

### 📖 SysML Öğrenme Kaynakları / SysML Learning Resources

| Kaynak / Resource | Açıklama / Description |
|---|---|
| "A Practical Guide to SysML" — Friedenthal et al. | Kapsamlı SysML referans kitabı / Comprehensive SysML reference book |
| Object Management Group (OMG) SysML Spec | https://www.omg.org/spec/SysML |
| SysML Distilled — Lenny Delligatti | Hızlı SysML giriş kitabı / Quick SysML introduction book |
| Sparx Systems Enterprise Architect | SysML destekli modelleme aracı / SysML-enabled modeling tool |

### 🎓 Sunum İpuçları / Presentation Tips

- [ ] 20 dakika = 1 dakika/slayt hedefi (toplamda ~20 slayt) / 20 minutes = 1 min/slide target (~20 slides total)
- [ ] Her slayta tek ana mesaj koy / Put one main message per slide
- [ ] Sayısal değerleri büyük punto ile vurgula / Highlight numerical values in large font
- [ ] Diyagramları çok küçük koyma — yeni slayta taşı / Don't make diagrams too small — move to new slide
- [ ] Konuşma notlarını hazırla ama ezberden okuma / Prepare speaker notes but don't read from memory
- [ ] İlk 30 saniyeyi güçlü bir şekilde başlat / Start the first 30 seconds strongly

---

## 🤖 Bölüm 9: AI Kullanım Beyanı Şablonu / AI Usage Declaration Template

> **TR:** Sunum sonunda veya giriş slaydında bu beyanı paylaş. Jüri/dinleyici kitlesi AI kullanımını takdir eder, ancak kendi mühendislik yorumlarını bekliyorlar.
>
> **EN:** Share this declaration at the end of the presentation or on an intro slide. Jury/audience appreciates AI use, but they expect your own engineering judgment.

---

### Şablon / Template

**Başlık / Title:** AI Kullanım Beyanı / AI Usage Declaration

---

#### 1. Hangi Soruları Sordunuz? / What Questions Did You Ask?

```
[ ] TEFTS sistem gereksinimlerini nasıl tanımlamalıyım?
[ ] IRIG-STD 106-04'ün PCM telemetri için temel gereksinimleri neler?
[ ] IRIG-STD 313-01 FTS güvenlik protokolleri neler?
[ ] Bir füze platformu için tipik analog sensörler nelerdir?
[ ] MIL-STD-704F güç kalitesi gereksinimleri nedir?
[ ] MIL-STD-810H çevresel test yöntemleri nelerdir?
[ ] MIL-STD-461G EMC test gereksinimleri nelerdir?
[ ] MIL-STD-882E sistem güvenliği gereksinimleri nelerdir?
[ ] SysML blok diyagramını nasıl oluştururum?
[ ] 20 dakikalık teknik sunum için önerilen yapı nedir?
```

---

#### 2. Hangi Sırayla Sordunuz? / In What Order Did You Ask?

```
1. Genel sistem tanımı ve kapsam
2. Teknik gereksinimler (fonksiyonel → performans → çevresel)
3. Standart araştırması (her standart ayrı ayrı)
4. SysML diyagram oluşturma rehberi
5. Sensör tipleri ve ölçüm parametreleri
6. Sunum yapısı ve zamanlama
```

---

#### 3. AI Cevaplarına Mühendislik Yorumlarınız / Your Engineering Comments on AI Answers

> **Lütfen bu bölümü kendiniz doldurun. Örnekler:**
> **Please fill in this section yourself. Examples:**

```
- AI, S-band frekans aralığını 2200-2395 MHz olarak verdi. Ben bunu 
  IRIG-STD 106-04 ile doğruladım — doğru.
  
- AI, FTS yanıt süresini <100 ms olarak belirtti. Bu muhafazakâr 
  bir değer; operasyonel sistemlerde <50 ms tercih edilir.
  
- AI tek hata toleransı için çift alıcı önerdi. Bu IRIG-313-01 ile
  uyumlu, ancak pratik uygulamada maliyeti ciddi artırır.
  
- AI'nın sensör listesi kapsamlıydı, ancak MEMS vs. piezoelektrik 
  seçiminde ortam sıcaklığı faktörünü atlattı — ben bunu ekledim.
```

---

#### 4. AI'dan Farklı Düşündüğünüz Noktalar / Where You Disagree with AI

> **Lütfen bu bölümü kendiniz doldurun. Örnekler:**
> **Please fill in this section yourself. Examples:**

```
- AI, batarya tipi olarak Li-Ion önerdi. Ben Li-Ion'un thermal 
  runaway riskini göz önünde bulundurarak, bu uygulamada 
  Li-Po veya askeri sınıf LiSO2 bataryaların daha güvenli 
  olabileceğini düşünüyorum.
  
- AI, topraklama için tek nokta topraklamayı tavsiye etti. 
  Benim deneyimim yüksek frekanslı devrelerde çok nokta 
  topraklamanın daha etkili olduğu yönünde.
```

---

## 📊 Özet Tablo / Summary Table

| Gün / Day | Tarih / Date | Tema / Theme | Süre / Duration | Ana Çıktı / Main Output |
|:---:|:---:|---|:---:|---|
| 1 | Cuma / Friday | Araştırma / Research | 5–6 saat | Notlar, özet sayfalar / Notes, summary pages |
| 2 | Cumartesi / Saturday | Gereksinimler / Requirements | 5–6 saat | Gereksinim tablosu / Requirements table |
| 3 | Pazar / Sunday | SysML Diyagramları | 6 saat | 4–5 diyagram dosyası |
| 4 | Pazartesi / Monday | Arayüzler & Topoloji | 4–5 saat | Konektör tablosu, IBD |
| 5 | Salı / Tuesday | Sensörler & Standartlar | 5–6 saat | Sensör tablosu, standart özeti |
| 6 | Çarşamba / Wednesday | Sunum Oluşturma / Slides | 6 saat | Tamamlanmış .pptx |
| 7 | Perşembe / Thursday | Prova / Rehearsal | 5–6 saat | Hazır sunum + yedekler |
| **TOPLAM** | | | **36–41 saat** | **Sunum Hazır! 🎉** |

---

> 📌 **Son Not / Final Note:**
>
> **TR:** Bu plan yoğun ama uygulanabilir. Her gün odaklanılmış çalışma ile sunum gününe güvenle girebilirsiniz. Başarılar! 🚀
>
> **EN:** This plan is intensive but achievable. With focused daily work, you can enter presentation day with confidence. Good luck! 🚀

---

*Bu doküman, TEFTS sunum hazırlığı için oluşturulmuş bir yol haritasıdır. / This document is a roadmap created for TEFTS presentation preparation.*

*Son güncelleme / Last updated: 2026-04-10*
