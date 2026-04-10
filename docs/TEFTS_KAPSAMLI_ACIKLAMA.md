# 🚀 TEFTS Kapsamlı Açıklama Dökümanı
# 🚀 TEFTS Comprehensive Explanation Document

> **Hazırlayan / Prepared by:** Elektrik-Elektronik Mühendisi 20 Dakikalık Sunum  
> **Hazırlayan / Prepared by:** Electrical-Electronics Engineer 20-Minute Presentation  
> **Konu / Subject:** Telemetry, Encoder and Flight Termination System (TEFTS)  
> **Standart Uyumluluk / Standard Compliance:** IRIG-STD 106-04, IRIG-STD 313-01, MIL-STD-704F, MIL-STD-461G, MIL-STD-810H

---

## 📋 İçindekiler / Table of Contents

1. [TEFTS Nedir? / What is TEFTS?](#bölüm-1-tefts-nedir--what-is-tefts)
2. [6 Sorunun Detaylı Açıklaması / Detailed Explanation of All 6 Questions](#bölüm-2-6-sorunun-detaylı-açıklaması--detailed-explanation-of-all-6-questions)
3. [Temel Kavramlar Sözlüğü / Glossary](#bölüm-3-temel-kavramlar-sözlüğü--glossary)
4. [Olası Soru-Cevap / Q&A Preparation](#bölüm-4-olası-soru-cevap--qa-preparation)
5. [Varsayımlar ve Gerekçeleri / Assumptions & Justifications](#bölüm-5-varsayımlar-ve-gerekçeleri--assumptions--justifications)
6. [Hızlı Referans Kartları / Quick Reference Cards](#bölüm-6-hızlı-referans-kartları--quick-reference-cards)

---

## BÖLÜM 1: TEFTS Nedir? / What is TEFTS?

### 🎯 Temel Tanım / Basic Definition

**TR:** TEFTS (Telemetry, Encoder and Flight Termination System), füze uçuş testleri sırasında kritik uçuş verilerini toplamak, kodlamak, yer istasyonuna iletmek ve gerektiğinde uçuşu güvenli şekilde sonlandırmak için tasarlanmış entegre bir aviyonik sistemdir.

**EN:** TEFTS (Telemetry, Encoder and Flight Termination System) is an integrated avionics system designed to collect critical flight data during missile flight tests, encode and transmit it to a ground station, and safely terminate the flight when commanded.

---

### 🔍 Neden TEFTS Gereklidir? / Why is TEFTS Necessary?

**TR:**
Füze uçuş testleri son derece pahalı ve tehlikeli operasyonlardır. Uçuş sırasında:
- Füzenin iç durumu (sıcaklık, titreşim, baskı, ivme) gerçek zamanlı izlenmelidir.
- Tasarım doğrulaması için veri kaydedilmelidir.
- Test alanı dışına çıkılması veya kontrol kaybı durumunda uçuş **anında sonlandırılabilmelidir**.
- Tüm bunlar, personel ve tesis güvenliğini sağlamak için zorunludur.

**EN:**
Missile flight tests are extremely expensive and dangerous operations. During flight:
- The internal state of the missile (temperature, vibration, pressure, acceleration) must be monitored in real time.
- Data must be recorded for design validation.
- In case of range violation or loss of control, the flight must be **immediately terminatable**.
- All of this is mandatory to ensure personnel and facility safety.

---

### 🏗️ TEFTS'in 3 Ana Alt Sistemi / 3 Main Subsystems of TEFTS

#### 1️⃣ Telemetri (Telemetry)

**TR:**
- **Ne yapar?** Encoder'dan aldığı işlenmiş dijital veriyi RF (radyo frekansı) sinyaline dönüştürür ve yer istasyonuna yayınlar.
- **Neden gerekli?** Füze havadayken içindeki sensörlere fiziksel erişim yoktur; tek bilgi kanalı telemetridir.
- **Nasıl çalışır?**
  1. Encoder'dan PCM (Pulse Code Modulation) bitstream alır.
  2. RF modülatöründe (SOQPSK veya PCM/FM) S-band RF sinyaline dönüştürür.
  3. Güç yükselteci ile 2–10 W RF çıkışı üretir.
  4. Omnidirektif veya yönlü anten ile yer istasyonuna yayın yapar.
  5. Tipik frekans bandı: **S-band (2200–2290 MHz)** — IRIG-106 telemetri tahsisi.

**EN:**
- **What does it do?** Converts processed digital data from the Encoder into an RF signal and broadcasts it to the ground station.
- **Why is it necessary?** There is no physical access to sensors inside the missile during flight; telemetry is the sole information channel.
- **How does it work?**
  1. Receives PCM bitstream from the Encoder.
  2. Converts to S-band RF signal via modulator (SOQPSK or PCM/FM).
  3. Produces 2–10 W RF output through a power amplifier.
  4. Broadcasts to ground station via omnidirectional or directional antenna.
  5. Typical frequency band: **S-band (2200–2290 MHz)** — IRIG-106 telemetry allocation.

---

#### 2️⃣ Encoder (Kodlayıcı)

**TR:**
- **Ne yapar?** Farklı türlerdeki sensörlerden ve dijital arayüzlerden veri toplar, bu verileri IRIG-106 uyumlu PCM çerçevesine paketler.
- **Nasıl çalışır?**
  1. **Analog kanallar:** Sıcaklık, titreşim, basınç, gerilim sensörlerinden analog sinyal alır → ADC ile dijitale çevirir.
  2. **Dijital kanallar:** RS-485, RS-232 ve Ethernet üzerinden dijital veri alır.
  3. FPGA/DSP'de tüm veriler bir PCM çerçevesine senkronize edilir.
  4. IRIG-106 çerçeve formatına göre başlık, veri ve senkronizasyon kelimeleri eklenir.
  5. Bitstream telemetri vericisine gönderilir.

**EN:**
- **What does it do?** Collects data from various types of sensors and digital interfaces, packages this data into IRIG-106 compliant PCM frames.
- **How does it work?**
  1. **Analog channels:** Receives analog signals from temperature, vibration, pressure, voltage sensors → Converts to digital via ADC.
  2. **Digital channels:** Receives digital data via RS-485, RS-232, and Ethernet.
  3. All data is synchronized into a PCM frame in the FPGA/DSP.
  4. Header, data, and synchronization words are added per IRIG-106 frame format.
  5. Bitstream is sent to the telemetry transmitter.

---

#### 3️⃣ Flight Termination System — FTS (Uçuş Sonlandırma Sistemi)

**TR:**
- **Neden gerekli?** Füze test alanı sınırlarını aşarsa, kontrolsüz uçarsa veya güvenlik ihlali oluşursa, can ve mülk kaybını önlemek için uçuşun **saniyeler içinde** sonlandırılması gerekir.
- **Nasıl çalışır?**
  1. UHF bandında (300–400 MHz, IRIG-313 uyumlu) yer istasyonu komut alıcısı sürekli dinler.
  2. Güvenli arm komutu alındığında sistem "armed" (silah hazır) durumuna geçer.
  3. Termination (sonlandırma) komutu alındığında güvenlik mantığı doğrulama yapar.
  4. Doğrulama geçerse piroteknik ateşleme devresi tetiklenir.
  5. Yakıt tankına veya uçuş kontrol yüzeylerine pyrotechnic initiator (ateşleyici) bağlanır → Uçuş sona erer.
- **Güvenlik önlemleri:**
  - **Arm/Disarm protokolü:** Yanlışlıkla ateşlemeyi önler.
  - **Dual command validation:** İki ayrı komutun doğrulanması gerekir.
  - **Safety timer:** Fırlatmadan önce belirli süre FTS kilitli kalır.
  - **ESD koruması:** Piroteknik devrelerde elektrostatik boşalma koruması zorunludur.

**EN:**
- **Why is it necessary?** If the missile exceeds test range boundaries, flies uncontrolled, or creates a safety violation, the flight must be terminated **within seconds** to prevent loss of life and property.
- **How does it work?**
  1. Command receiver listens continuously in UHF band (300–400 MHz, IRIG-313 compliant).
  2. When a safe arm command is received, the system enters "armed" state.
  3. When a termination command is received, the safety logic performs validation.
  4. If validation passes, the pyrotechnic firing circuit is triggered.
  5. A pyrotechnic initiator is connected to the fuel tank or flight control surfaces → Flight ends.
- **Safety measures:**
  - **Arm/Disarm protocol:** Prevents accidental firing.
  - **Dual command validation:** Two separate commands must be verified.
  - **Safety timer:** FTS remains locked for a defined period before launch.
  - **ESD protection:** Electrostatic discharge protection is mandatory for pyrotechnic circuits.

---

### ✈️ Hava Platformu ile Uyumluluk / Aerial Platform Compatibility

**TR:**
"Hava platformu ile uyumluluk", TEFTS'in taşıyıcı uçak ile mekanik, elektriksel ve elektromanyetik açıdan entegre olabilmesi demektir:
- **Güç:** Taşıyıcı uçağın 28V DC otobüsünden (MIL-STD-704F) besleme alabilmeli.
- **Mekanik:** Füzeye montaj, titreşim/şok izolasyonu, ağırlık/boyut sınırlamaları.
- **EMI:** Uçak radyo sistemleriyle etkileşim yaratmamalı (MIL-STD-461G).
- **Umbilikal:** Fırlatma öncesi yer/uçak üzerinden test ve programlama yapılabilmeli.
- **MIL-STD-1760:** Uçak-silah mağaza yönetim arayüzü standardına uyum.

**EN:**
"Aerial platform compatibility" means TEFTS can integrate mechanically, electrically, and electromagnetically with the carrier aircraft:
- **Power:** Must receive power from carrier aircraft's 28V DC bus (MIL-STD-704F).
- **Mechanical:** Mounting to missile, vibration/shock isolation, weight/size constraints.
- **EMI:** Must not interfere with aircraft radio systems (MIL-STD-461G).
- **Umbilical:** Testing and programming must be possible via ground/aircraft before launch.
- **MIL-STD-1760:** Compliance with aircraft-to-store management interface standard.

---

### 🛫 Uçuş Testi Sırasında TEFTS'in Rolü / Role of TEFTS During Flight Test

```
[AÇILIŞ]──►[ÖZ-TEST]──►[FIRLATMA ÖNCESİ]──►[FIRLATMA]──►[UÇUŞ]──►[SONLANDIRMA/İNİŞ]
[POWER-ON]──►[SELF-TEST]──►[PRE-LAUNCH]──►[LAUNCH]──►[FLIGHT]──►[TERMINATION/LANDING]
     │              │              │              │          │              │
  Batarya       BITE testi     Umbilikal       Güç          Sürekli       Pyro
  geçişi        tüm sistem     bağlantısı      geçişi      telemetri      ateşleme
  Battery       BITE test      Umbilical       Power       Continuous     Pyro
  switch        all systems    connected       switch      telemetry      firing
```

---

## BÖLÜM 2: 6 Sorunun Detaylı Açıklaması / Detailed Explanation of All 6 Questions

---

## ❓ SORU 1: Kritik Gereksinimler / Crucial Requirements

### 📌 Fonksiyonel Gereksinimler / Functional Requirements

#### FR-01: Otomatik Öz-Test (BITE — Built-In Test Equipment)

**TR:**
BITE, sistem açıldığında otomatik olarak çalışan bir iç test mekanizmasıdır. Herhangi bir dış test ekipmanı gerektirmeksizin sistemin işlevselliğini doğrular.

**BITE'ın Kapsadığı Testler:**
- ✅ Güç kaynağı voltaj/akım doğrulaması
- ✅ Telemetri verici RF çıkış gücü ve frekans kontrolü
- ✅ ADC dönüşüm doğruluğu (referans voltaj ölçümü)
- ✅ Dijital arayüz (RS-485/RS-232/Ethernet) link testi
- ✅ FTS komut alıcısı sinyal seviyesi kontrolü
- ✅ Piroteknik devre devamlılık testi (ateşlemeden, empedans ölçümü ile)
- ✅ Dahili batarya voltaj ve kapasitesi
- ✅ Çerçeve senkronizasyonu doğrulaması

**Neden Önemli?**
Fırlatma öncesi sistemin hazır olduğunu otomatik olarak doğrular. İnsan hatasını minimize eder. Arıza tespiti için FMEA tabanlıdır.

**EN:**
BITE is an internal test mechanism that automatically activates when the system powers on. It verifies system functionality without requiring any external test equipment.

**Tests Covered by BITE:**
- ✅ Power supply voltage/current validation
- ✅ Telemetry transmitter RF output power and frequency check
- ✅ ADC conversion accuracy (reference voltage measurement)
- ✅ Digital interface (RS-485/RS-232/Ethernet) link test
- ✅ FTS command receiver signal level check
- ✅ Pyrotechnic circuit continuity test (without firing, via impedance measurement)
- ✅ Internal battery voltage and capacity
- ✅ Frame synchronization validation

**Why Important?**
Automatically verifies system readiness before launch. Minimizes human error. FMEA-based for fault detection.

---

#### FR-02: RS-485, RS-232 ve Ethernet Veri Toplama / RS-485, RS-232 and Ethernet Data Collection

| Özellik / Feature | RS-232 | RS-485 | Ethernet |
|---|---|---|---|
| Topoloji / Topology | Point-to-point | Multi-drop (32 cihaz) | Star/Bus/Ring |
| Hız / Speed | 115.2 kbps (max) | 10 Mbps (kısa mesafe) | 10/100/1000 Mbps |
| Mesafe / Distance | 15 m (max) | 1200 m (max) | 100 m (Cat5e) |
| Sürücü / Driver | Single-ended | Differential | IEEE 802.3 |
| Kullanım / Usage | Basit sensör, debug | Çok noktalı sensör ağı | Aviyonik bilgisayar |
| EMI Dayanımı | Düşük / Low | Yüksek / High | Orta / Medium |

**TR:** Füze sisteminde RS-232 genellikle yedek/debug amacıyla, RS-485 dağıtık sensör düğümleri için (diferansiyel sinyal EMI'a karşı dayanıklıdır), Ethernet ise ana aviyonik bilgisayar ile yüksek hızlı veri transferi için kullanılır.

**EN:** In a missile system, RS-232 is typically used for backup/debug purposes, RS-485 for distributed sensor nodes (differential signaling is EMI resistant), and Ethernet for high-speed data transfer with the main avionics computer.

---

#### FR-03: Analog Sensör Okuma / Analog Sensor Reading

**TR:**
ADC (Analog-to-Digital Converter) analog sensör sinyallerini dijital sayılara çevirir.

**Temel ADC Parametreleri:**
- **Çözünürlük (Resolution):** 16-bit → 65,536 seviye → ±10V aralığında 0.305 mV hassasiyet
- **Örnekleme Hızı:** Nyquist teoremi → Maksimum sinyal frekansının en az 2 katı. Titreşim sensörü için 10 kHz sinyal → en az 25 kHz örnekleme (güvenli marj ile)
- **Sinyal Koşullandırma:**
  - Termoküpl için CJC (Cold Junction Compensation) ve fark amplifikatörü
  - Strain gauge için Wheatstone köprüsü ve enstrümantasyon amplifikatörü
  - Anti-aliasing filtresi (düşük geçiren, Nyquist frekansının altında)
  - Galvanik izolasyon (topraklama döngüsü kırma)

**EN:**
ADC (Analog-to-Digital Converter) converts analog sensor signals to digital numbers.

**Key ADC Parameters:**
- **Resolution:** 16-bit → 65,536 levels → 0.305 mV sensitivity over ±10V range
- **Sampling Rate:** Nyquist theorem → At least 2x the maximum signal frequency. For a 10 kHz vibration signal → at least 25 kHz sampling (with safety margin)
- **Signal Conditioning:**
  - CJC (Cold Junction Compensation) and differential amplifier for thermocouples
  - Wheatstone bridge and instrumentation amplifier for strain gauges
  - Anti-aliasing filter (low-pass, below Nyquist frequency)
  - Galvanic isolation (ground loop breaking)

---

#### FR-04: IRIG-106 Uyumlu Telemetri / IRIG-106 Compliant Telemetry

**TR:**
IRIG-106 (Inter-Range Instrumentation Group Standard 106), uçuş test telemetrisi için kapsamlı bir standarttır.

**PCM (Pulse Code Modulation) Çerçeveleme:**
```
[Sync Kelimesi (16-bit)] [Alt Çerçeve ID] [CH1] [CH2] ... [CHn] [Sync Kelimesi]
[Sync Word (16-bit)]     [Subframe ID]    [CH1] [CH2] ... [CHn] [Sync Word]
```

**Önemli Parametreler:**
- **Çerçeve Senkronizasyonu:** 16-bit senkronizasyon kelimesi (0xEB90 veya 0xFE6B4E)
- **Kanal atama:** Her sensör sabit bir zaman dilimi alır (TDM — Time Division Multiplexing)
- **Modülasyon:** PCM/FM veya SOQPSK-TG (IRIG-106 Ch. 4 ve 9)
- **Frekans bandı:** S-band 2200–2290 MHz (telemetri için ayrılmış)
- **Veri hızı:** 1 Mbps ile 20 Mbps arasında (sistem karmaşıklığına bağlı)

**EN:**
IRIG-106 (Inter-Range Instrumentation Group Standard 106) is a comprehensive standard for flight test telemetry.

**PCM Frame Structure:**
```
[Sync Word (16-bit)] [Subframe ID] [CH1] [CH2] ... [CHn] [Sync Word]
```

**Key Parameters:**
- **Frame Synchronization:** 16-bit sync word (0xEB90 or 0xFE6B4E)
- **Channel allocation:** Each sensor gets a fixed time slot (TDM — Time Division Multiplexing)
- **Modulation:** PCM/FM or SOQPSK-TG (IRIG-106 Ch. 4 and 9)
- **Frequency band:** S-band 2200–2290 MHz (allocated for telemetry)
- **Data rate:** Between 1 Mbps and 20 Mbps (depending on system complexity)

---

#### FR-05: FTS Yer İstasyonu Komut Yürütme / FTS Ground Station Command Execution

**TR: Komut Zinciri:**
```
Yer Operatörü → Komut Konsolu → UHF Verici → RF Yayın →
→ Füze UHF Alıcı → Komut Çözücü → Güvenlik Mantığı → Pyro Ateşleyici
Ground Operator → Command Console → UHF Transmitter → RF Broadcast →
→ Missile UHF Receiver → Command Decoder → Safety Logic → Pyro Initiator
```

**IRIG-313 Komut Doğrulama Adımları:**
1. Komut alındı (RF sinyal seviyesi kontrol edilir)
2. Komut formatı doğrulandı (bit pattern, CRC)
3. Sistem "armed" durumunda mı? (Arm komutu daha önce alındı mı?)
4. Safety timer süresi geçti mi?
5. Tüm doğrulamalar OK → Pyrotechnic initiator ateşlenir

**EN: Command Chain:**
1. Command received (RF signal level verified)
2. Command format validated (bit pattern, CRC)
3. Is system in "armed" state? (Was arm command previously received?)
4. Has safety timer period elapsed?
5. All validations OK → Pyrotechnic initiator fired

---

#### FR-06: IRIG-313 Uyumluluk / IRIG-313 Compliance

**TR:**
IRIG-313-01, Uçuş Sonlandırma Sistemleri için komut protokolü ve güvenlik gereksinimlerini tanımlar:
- **Komut kodlama:** Tone-coded veya dijital modülasyon
- **Arm/Disarm çifti:** Sonlandırma komutu yalnızca arm sonrası geçerli
- **Dual komut:** İki farklı, sıralı komutun alınması gerekir
- **Sinyal seviyesi:** Belirli minimum sinyal seviyesinin altında komut yürütülmez

**EN:**
IRIG-313-01 defines command protocols and safety requirements for Flight Termination Systems:
- **Command encoding:** Tone-coded or digital modulation
- **Arm/Disarm pair:** Termination command valid only after arming
- **Dual command:** Two different, sequential commands must be received
- **Signal level:** Commands not executed below a defined minimum signal level

---

#### FR-07: Güç Geçişi / Power Transition

**TR:**
Fırlatma öncesinde füze, taşıyıcı uçağın 28V DC otobüsünden beslenir. Fırlatma anında bu bağlantı (umbilikal) kesilir. TEFTS'in dahili bataryaya **kesintisiz (hot-swap)** geçiş yapması zorunludur.

**Hot-Swap Mekanizması:**
1. Batarya şarj durumu %100 → Sisteme paralel bağlı ama yük taşımıyor
2. Umbilikal kesilmesi algılandı → PMU (Güç Yönetim Birimi) < 1 ms içinde anahtarlama yapar
3. Kapasitör bankası (holdup capacitor) geçiş sırasında voltaj sapmasını emer
4. Batarya tam yükü üstlenir, sistem kesintisiz çalışmaya devam eder

**EN:**
Before launch, the missile is powered from the carrier aircraft's 28V DC bus. At launch, this connection (umbilical) is severed. TEFTS must perform a **seamless (hot-swap)** transition to internal battery.

**Hot-Swap Mechanism:**
1. Battery charge state 100% → Connected in parallel to system but carrying no load
2. Umbilical disconnection detected → PMU (Power Management Unit) switches in < 1 ms
3. Hold-up capacitor bank absorbs voltage deviation during transition
4. Battery fully takes over load, system continues uninterrupted operation

---

#### FR-08: Güvenlik Önlemleri / Safety Measures

**TR:**

| Güvenlik Mekanizması | Açıklama | Neden? |
|---|---|---|
| **Arm/Disarm** | İki aşamalı FTS aktivasyonu | Tek komutla yanlışlıkla ateşlemeyi önler |
| **Safety Timer** | Fırlatmadan X saniye sonra FTS etkin | Taşıyıcı uçağı korur |
| **Dual Command Validation** | İki ayrı komut gerekli | Parazit sinyale karşı koruma |
| **Minimum Signal Level** | RF seviyesi eşik altıysa komut yok | Zayıf/yanlış sinyal ateşlemez |
| **ESD Inhibit** | Pyro devre ESD korumalı | Statik elektrik ateşlemez |
| **Continuity Check** | Pyro devre empedansı ölçülür | Kısa/açık devre tespiti |
| **Inhibit Logic** | Belirli koşullarda FTS devre dışı | Füze belirli konumdaysa ateşleme yok |

**EN:**

| Safety Mechanism | Description | Why? |
|---|---|---|
| **Arm/Disarm** | Two-stage FTS activation | Prevents accidental firing with single command |
| **Safety Timer** | FTS active X seconds after launch | Protects carrier aircraft |
| **Dual Command Validation** | Two separate commands required | Protection against spurious signals |
| **Minimum Signal Level** | No command below RF level threshold | Weak/false signal won't fire |
| **ESD Inhibit** | Pyro circuit ESD protected | Static electricity won't fire |
| **Continuity Check** | Pyro circuit impedance measured | Short/open circuit detection |
| **Inhibit Logic** | FTS disabled in specific conditions | No firing while missile in certain position |

---

### 📊 Performans Gereksinimleri / Performance Requirements

#### Telemetri Veri Hızı Hesabı / Telemetry Data Rate Calculation

**TR: Neden 1 Mbps?**

```
Hesaplama Örneği / Calculation Example:

Analog Kanallar (64 kanal × 16-bit × 1000 Hz = 1,024,000 bit/s = ~1 Mbps)
Analog Channels (64 ch × 16-bit × 1000 Hz = 1,024,000 bit/s = ~1 Mbps)

Digital Kanallar (RS-485, RS-232, Ethernet) + Overhead (senkronizasyon, ID)
Digital Channels (RS-485, RS-232, Ethernet) + Overhead (sync, ID)

Toplam / Total: ~2-5 Mbps önerilir (güvenli marjla / with safety margin)
```

#### FTS Yanıt Süresi / FTS Response Time

**TR: Neden < 100 ms?**
- Ses hızındaki bir füze 100 ms'de ~34 m yol alır.
- Test alanı sınırına yaklaşıldığında 100 ms kritik bir tampon sağlar.
- Piroteknik ateşleme sonrası mekanik yıkım ~200-500 ms sürer.
- Toplam güvenlik penceresi: komut anından uçuşun sona ermesine ~300-600 ms.

**EN: Why < 100 ms?**
- A missile at the speed of sound travels ~34 m in 100 ms.
- When approaching test range boundaries, 100 ms provides a critical buffer.
- Mechanical destruction after pyrotechnic firing takes ~200-500 ms.
- Total safety window: ~300-600 ms from command to flight end.

---

### 🌡️ Çevresel Gereksinimler / Environmental Requirements

| Parametre | Değer | Gerekçe |
|---|---|---|
| Sıcaklık / Temperature | -40°C ila +71°C | MIL-STD-810H, askeri hava ortamı / military air environment |
| Şok / Shock | 40g, 11 ms, yarım sinüs / half-sine | Fırlatma ani ivmelenmesi / launch sudden acceleration |
| Titreşim / Vibration | 7.7 Grms, 20–2000 Hz, random | Motor titreşimi / engine vibration |
| İrtifa / Altitude | 0–15,000 m | Tipik taktik füze profili / typical tactical missile profile |
| Nem / Humidity | %95 RH, 40°C | Depolama ve operasyonel koşullar / storage and operational conditions |
| Su geçirmezlik / Waterproofing | IP54 minimum | Hava koşulları / weather conditions |

---

### 🔒 Güvenilirlik ve Emniyet / Reliability and Safety

#### Tek Hata Toleransı / Single Fault Tolerance

**TR:**
Tek hata toleransı, sistemdeki herhangi bir **tek** bileşen arızalandığında sistemin işlevini sürdürebilmesi demektir.

**Örnek:** FTS komut alıcısı (kritik güvenlik sistemi)
- Yedekli (redundant) iki alıcı — biri ana, biri yedek
- Ana alıcı arızasında yedek otomatik devralır
- Bu "hot standby" redundancy'dir

**Redundancy Tipleri:**

| Tip | Açıklama | Avantaj | Dezavantaj |
|---|---|---|---|
| **Hot Standby** | İkisi de çalışıyor, biri devralmaya hazır | Anlık geçiş | Yüksek güç tüketimi |
| **Cold Standby** | Yedek kapalı, arızada açılır | Düşük güç | Geçiş süresi var |
| **TMR (Triple Modular Redundancy)** | 3 birim, 2/3 oylama | En yüksek güvenilirlik | 3x ağırlık/maliyet |

**EN:**
Single fault tolerance means the system can continue to function when any **single** component fails.

**Example:** FTS command receiver (critical safety system)
- Two redundant receivers — one primary, one backup
- Backup automatically takes over on primary failure
- This is "hot standby" redundancy

#### FMEA/FMECA

**TR:**
- **FMEA (Failure Mode and Effects Analysis):** Her bileşen için olası arıza modlarını, etkilerini ve tespit yöntemlerini tablolar.
- **FMECA:** FMEA + kritiklik analizi (olasılık × etki = risk öncelik numarası/RPN).

**EN:**
- **FMEA:** Tables possible failure modes, effects, and detection methods for each component.
- **FMECA:** FMEA + criticality analysis (probability × impact = Risk Priority Number/RPN).

---

## ❓ SORU 2: Fonksiyonlar ve Operasyon Sırası / Functions & Operation Sequence

### 🔧 5 Ana Fonksiyon / 5 Main Functions

| # | Fonksiyon TR | Function EN | Alt Sistem |
|---|---|---|---|
| F1 | Güç yönetimi ve geçiş | Power management and transition | PMU |
| F2 | Öz-test ve hazırlık | Self-test and readiness | BITE |
| F3 | Veri toplama ve kodlama | Data acquisition and encoding | Encoder |
| F4 | Telemetri yayını | Telemetry broadcast | TX |
| F5 | Uçuş sonlandırma yürütme | Flight termination execution | FTS |

---

### 🔄 Operasyon Fazları / Operation Phases

#### FAZ 0: Açılış / PHASE 0: Power-On

**TR:**
- 28V DC umbilikal güç uygulanır
- PMU voltaj regulasyonu başlar (28V → 5V, 3.3V, ±15V)
- BITE tüm alt sistemleri test eder
- Test sonucu yer istasyonuna raporlanır
- Sistem "READY" durumuna geçer

**EN:**
- 28V DC umbilical power applied
- PMU voltage regulation starts (28V → 5V, 3.3V, ±15V)
- BITE tests all subsystems
- Test result reported to ground station
- System transitions to "READY" state

#### FAZ 1: Fırlatma Öncesi / PHASE 1: Pre-Launch

**TR:**
- Tüm sensörler ölçüm yapıyor ve veri aktarılıyor
- Telemetri aktif, yer istasyonu sinyali alıyor
- FTS safety timer yüklü, disarmed durumda
- Umbilikal bağlantı devrede

**EN:**
- All sensors measuring, data being transmitted
- Telemetry active, ground station receiving signal
- FTS safety timer loaded, in disarmed state
- Umbilical connection active

#### FAZ 2: Fırlatma Anı / PHASE 2: Launch Moment

**TR:**
- Umbilikal kesilir
- PMU < 1 ms içinde bataryaya geçer
- Safety timer başlar (örn: 5 saniye)
- Tüm sistem batarya gücüyle çalışır

**EN:**
- Umbilical severed
- PMU switches to battery in < 1 ms
- Safety timer starts (e.g.: 5 seconds)
- Entire system runs on battery power

#### FAZ 3: Uçuş / PHASE 3: Flight

**TR:**
- Encoder sürekli veri toplar (sensörler, dijital arayüzler)
- Telemetri sürekli yayın yapar
- FTS arm komutu alınmayı bekler
- Safety timer dolunca FTS armed durumuna geçebilir
- Yer istasyonu veriyi izler, gerekirse termination komutu gönderir

**EN:**
- Encoder continuously collects data (sensors, digital interfaces)
- Telemetry continuously broadcasting
- FTS awaiting arm command
- After safety timer expires, FTS can transition to armed state
- Ground station monitors data, sends termination command if needed

#### FAZ 4: Sonlandırma / PHASE 4: Termination

**TR:**
- Arm komutu alındı → Sistem armed
- Termination komutu alındı → Güvenlik mantığı doğruladı
- Pyrotechnic initiator ateşlendi
- Uçuş sona erdi
- Son telemetri verisi gönderildi

**EN:**
- Arm command received → System armed
- Termination command received → Safety logic validated
- Pyrotechnic initiator fired
- Flight ended
- Final telemetry data transmitted

---

### 📊 SysML Diyagramları / SysML Diagrams

#### Use Case Diagram (Kullanım Durumu)

```mermaid
graph TD
    A[🧑 Yer Operatörü\nGround Operator] --> B[UC1: Sistem Kontrolü\nSystem Monitoring]
    A --> C[UC2: FTS Arm Komutu\nFTS Arm Command]
    A --> D[UC3: FTS Termination Komutu\nFTS Termination Command]
    E[🚀 Füze Sistemi\nMissile System] --> F[UC4: Sensör Verisi Sağlama\nProvide Sensor Data]
    F --> G[UC5: Veri Kodlama\nData Encoding]
    G --> B
    H[⚡ Güç Kaynağı\nPower Source] --> I[UC6: Güç Sağlama\nProvide Power]
    I --> G
```

#### State Machine (Durum Makinesi)

```mermaid
stateDiagram-v2
    [*] --> POWER_OFF
    POWER_OFF --> SELF_TEST : Power Applied / Güç Uygulandı
    SELF_TEST --> READY : BITE Pass / BITE Geçti
    SELF_TEST --> FAULT : BITE Fail / BITE Başarısız
    READY --> PRE_LAUNCH : Umbilical Connected / Umbilikal Bağlandı
    PRE_LAUNCH --> FLIGHT : Launch / Fırlatma
    FLIGHT --> ARMED : Arm Command / Arm Komutu
    ARMED --> TERMINATION : Terminate Command / Sonlandırma Komutu
    TERMINATION --> [*] : Pyro Fired / Pyro Ateşlendi
    FLIGHT --> LANDING : Normal End / Normal Bitiş
    LANDING --> [*]
    FAULT --> [*] : Manual Reset / Manuel Reset
```

#### Activity Diagram (Aktivite Diyagramı)

```mermaid
flowchart TD
    A([Başlangıç / Start]) --> B[Güç Uygula\nApply Power]
    B --> C[BITE Çalıştır\nRun BITE]
    C --> D{BITE\nGeçti mi?\nPassed?}
    D -->|Hayır/No| E[Hata Raporu\nFault Report]
    D -->|Evet/Yes| F[Veri Toplama Başlat\nStart Data Acquisition]
    F --> G[Telemetri Yayını\nTelemetry Broadcast]
    G --> H{Fırlatma?\nLaunch?}
    H -->|Hayır/No| G
    H -->|Evet/Yes| I[Batarya Geçişi\nBattery Transition]
    I --> J[Safety Timer Başlat\nStart Safety Timer]
    J --> K{Timer\nBitti mi?\nExpired?}
    K -->|Hayır/No| G
    K -->|Evet/Yes| L{Arm\nKomutu?\nCommand?}
    L -->|Hayır/No| G
    L -->|Evet/Yes| M[FTS Armed]
    M --> N{Termination\nKomutu?\nCommand?}
    N -->|Hayır/No| G
    N -->|Evet/Yes| O[Güvenlik Doğrulama\nSafety Validation]
    O --> P[Pyro Ateşle\nFire Pyro]
    P --> Q([Bitiş / End])
    E --> Q
```

#### Sequence Diagram (Sıralama Diyagramı)

```mermaid
sequenceDiagram
    participant GS as Yer İst./Ground Station
    participant FTS as FTS Alıcı/Receiver
    participant ENC as Encoder
    participant TX as Telemetri TX

    GS->>ENC: Güç Uygula / Apply Power
    ENC->>ENC: BITE Çalıştır / Run BITE
    ENC-->>GS: BITE Sonucu / BITE Result (via TX)
    loop Uçuş / Flight
        ENC->>ENC: Sensör Veri Toplama / Sensor Data Acquisition
        ENC->>TX: PCM Frame
        TX-->>GS: RF Telemetri / RF Telemetry
    end
    GS->>FTS: ARM Komutu / ARM Command (UHF)
    FTS->>FTS: Komut Doğrula / Validate Command
    FTS-->>GS: ARM OK (via TX)
    GS->>FTS: TERMINATE Komutu / TERMINATE Command (UHF)
    FTS->>FTS: Güvenlik Mantığı / Safety Logic
    FTS->>FTS: PYRO ATEŞLE / FIRE PYRO
    TX-->>GS: Son Veri / Last Data
```

---

## ❓ SORU 3: Dış Elektriksel Arayüzler / Outer Electrical Interfaces

### 🔌 Konektör Tablosu / Connector Table

#### J1: Güç Girişi / Power Input (28V DC)

| Özellik | Değer |
|---|---|
| Kullanım | 28V DC güç beslemesi (MIL-STD-704F) |
| Konektör Tipi | MIL-DTL-38999 Series III, 4 pin |
| Sinyal | +28V, GND, +28V_RTN, Shield |
| Koruma | TVS diode, EMI filtre, reverse polarity protection |
| Not | Hot-swap destekli / Hot-swap capable |

#### J2: RS-485 / RS-232 Dijital Haberleşme / Digital Communication

| Özellik | Değer |
|---|---|
| Kullanım | Sensör ve aviyonik dijital arayüz |
| Konektör Tipi | MIL-DTL-38999, 15-26 pin |
| Sinyal | RS-485 diferansiyel çifti, RS-232 TX/RX/GND |
| Koruma | TVS diode, common mode choke, 120Ω sonlandırma |

#### J3: Ethernet

| Özellik | Değer |
|---|---|
| Kullanım | Aviyonik bilgisayar ile yüksek hızlı veri |
| Konektör Tipi | M12 D-kod 8-pin (askeri Ethernet) |
| Sinyal | 100BASE-TX, 4 çift diferansiyel |
| Koruma | Galvanik izolasyon, EMI filtre |

#### J4: Analog Sensörler / Analog Sensors (Çok Kanallı / Multi-Channel)

| Özellik | Değer |
|---|---|
| Kullanım | Sıcaklık, şok, titreşim, gerilim, akım sensörleri |
| Konektör Tipi | MIL-DTL-38999 Series III, 51+ pin |
| Sinyal | 0-10V, ±10V, 4-20 mA, mV/V (bridge) |
| Koruma | Her kanal: TVS, EMI filtre, galvanik izolasyon |
| Kanal Sayısı | 32-64 kanal tipik |

#### J5: RF Telemetri TX Çıkışı / RF Telemetry TX Output (S-band)

| Özellik | Değer |
|---|---|
| Kullanım | S-band telemetri RF çıkışı |
| Konektör Tipi | TNC veya SMA (kofaksiyel, 50Ω) |
| Sinyal | 2200-2290 MHz, 2-10W |
| Koruma | RF filtre, isolatör, VSWR koruması |

#### J6: RF FTS Komut Alıcı / RF FTS Command Receiver (UHF)

| Özellik | Değer |
|---|---|
| Kullanım | IRIG-313 uyumlu FTS komut alımı |
| Konektör Tipi | TNC veya BNC (koaksiyel, 50Ω) |
| Sinyal | 300-400 MHz UHF |
| Koruma | RF limiter, bandpass filtre |

#### J7: Piroteknik/Eyleyici Çıkışı / Pyrotechnic/Actuator Output

| Özellik | Değer |
|---|---|
| Kullanım | Pyrotechnic initiator ateşleme çıkışı |
| Konektör Tipi | MIL-DTL-38999 özel, ESD korumalı, 10 pin |
| Sinyal | 28V firing pulse, continuity check |
| Koruma | **MIL-STD-331C**: 25 kV HBM ESD, kısa devre koruma |
| Güvenlik | Ateşleme devresine 3 kez seri güvenlik kilidi |

#### J8: Test / Durum Göstergesi / Test / Status Indicator

| Özellik | Değer |
|---|---|
| Kullanım | BITE sonucu, durum LED'leri, debug port |
| Konektör Tipi | D-Sub 15 veya MIL-DTL-38999, 15 pin |
| Sinyal | UART debug, discrete status outputs, LED sürücüler |

#### J9: Umbilikal (Fırlatma Öncesi Yer Desteği) / Umbilical (Pre-Launch Ground Support)

**TR: Umbilikal Nedir?**
Fırlatma öncesi füze ile yer/uçak arasındaki geçici bağlantı kablodur. Fırlatma anında mekanik olarak ayrılır (pyrotechnic connector veya breakaway connector). Görevleri:
- Dış güç beslemesi (28V DC)
- Programlama ve konfigürasyon
- Test ve kalibrasyon
- Güvenlik kilidi (FTS umbilical ile kilitli)

**EN: What is Umbilical?**
The temporary connection cable between the missile and ground/aircraft before launch. Mechanically separates at launch moment (pyrotechnic or breakaway connector). Functions:
- External power supply (28V DC)
- Programming and configuration
- Testing and calibration
- Safety interlock (FTS locked with umbilical connected)

| Özellik | Değer |
|---|---|
| Konektör Tipi | MIL-DTL-38999 breakaway (ayrılabilir) |
| Pin Sayısı | 25-50 pin |
| Sinyal | 28V güç, RS-232 debug, safety interlock, discrete kontrol |
| Güvenlik | Umbilical bağlıyken FTS inhibit aktif |

#### Topraklama Noktası / Ground Point

| Özellik | Değer |
|---|---|
| Konektör Tipi | M6 civata terminali |
| Gereksinim | MIL-B-5087B: bağlama direnci < 2.5 mΩ |
| Not | Yapısal topraklama + sinyal topraklama ayrı |

---

## ❓ SORU 4: İç Topoloji / Internal Topology

### 🏛️ Blok Diyagramı / Block Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         TEFTS                                    │
│                                                                   │
│  J1 ──► ┌──────────────┐  ┌─────────────┐  ┌────────────────┐  │
│  28V DC  │     PMU      │  │  Encoder /  │  │  Telemetri     │ ──► J5 RF TX
│  J9 ──► │  Power Mgmt  │  │  Data Acq.  │  │  Transmitter   │  │
│  Umbil.  │    Unit      │  │  (FPGA/DSP) │  │  (S-band)      │  │
│          └──────┬───────┘  └──────┬──────┘  └────────────────┘  │
│                 │                 │                               │
│          ┌──────┴──────┐         │  ◄─── J2 RS-485/RS-232       │
│          │  Dahili     │         │  ◄─── J3 Ethernet            │
│          │  Batarya    │         │  ◄─── J4 Analog Sensörler    │
│          │  (Li-Ion)   │         │                               │
│          └─────────────┘         │                               │
│                                   │                               │
│  J6 ──► ┌──────────────┐         │                               │
│  UHF     │     FTS      │         │                               │
│          │  Command     │         │                               │
│          │  Receiver +  │         │                               │
│          │  Safety      │         │                               │
│          │  Logic       │         │                               │
│          └──────┬───────┘         │                               │
│                 │                 │                               │
│          ┌──────▼───────┐         │                               │
│          │  Pyrotechnic │         │                               │
│          │  Driver      │──────────────────────────────► J7      │
│          └─────────────┘                                          │
│                                                                   │
│  J8: Test/Status ◄─── Tüm/All subsystems                        │
└─────────────────────────────────────────────────────────────────┘
```

---

### ⚡ Güç Yönetim Birimi (PMU) / Power Management Unit

**TR:**
- **DC-DC Dönüştürücüler:** 28V'dan 5V, 3.3V, ±15V üretir (her alt sisteme izole edilmiş)
- **Güç Geçiş Devresi:** Umbilikal güç / dahili batarya seçimi
  - MOSFET anahtarlama (yüksek verimlilik)
  - Holdup kapasitörleri (geçiş sırasında stabilite)
- **Batarya Yönetimi:** Şarj kontrolü, derin deşarj koruması, sıcaklık izleme
- **Koruma Devreleri:**
  - Ters polarite koruması (P-channel MOSFET veya diode)
  - Aşırı voltaj koruması (TVS + fuse)
  - Aşırı akım koruması (eFuse veya PTC)
  - Kısa devre koruması

**EN:**
- **DC-DC Converters:** Generates 5V, 3.3V, ±15V from 28V (isolated for each subsystem)
- **Power Transition Circuit:** Umbilical power / internal battery selection
  - MOSFET switching (high efficiency)
  - Holdup capacitors (stability during transition)
- **Battery Management:** Charge control, deep discharge protection, temperature monitoring
- **Protection Circuits:** Reverse polarity, overvoltage, overcurrent, short circuit protection

---

### 🔋 Dahili Batarya / Internal Battery

**TR: Neden Li-Ion?**
- **Yüksek enerji yoğunluğu:** 150-250 Wh/kg → Ağırlık kritik füze tasarımında önemli
- **Düşük iç direnç:** Yüksek deşarj akımı kapasitesi
- **Geniş sıcaklık aralığı:** -20°C ila +60°C (askeri sınıf)
- **Şarj edilebilir:** Her test için yeniden hazır

**Kapasite Hesabı:**
```
Toplam güç tüketimi = 50W (tipik)
Uçuş süresi = 10 dakika = 1/6 saat
Kapasitesi = 50W × (1/6 h) × 1.5 (marj) = 12.5 Wh

Hücre voltajı = 3.7V
Kapasitesi (Ah) = 12.5 Wh / 3.7V ≈ 3.4 Ah → 4 Ah seçilir

Total power = 50W (typical), Flight time = 10 min = 1/6 h
Capacity = 50W × (1/6 h) × 1.5 (margin) = 12.5 Wh
Cell voltage = 3.7V → Capacity = 12.5/3.7 ≈ 3.4 Ah → Select 4 Ah
```

**BMS (Battery Management System):**
- Hücre dengeleme (cell balancing)
- Aşırı şarj koruması (> 4.2V/hücre)
- Aşırı deşarj koruması (< 3.0V/hücre)
- Sıcaklık koruması
- Durum monitöring (SOC, SOH)

**EN:**
- **Why Li-Ion?** High energy density (150-250 Wh/kg), critical for weight-constrained missile design; high discharge current capability; wide temperature range; rechargeable for multiple tests.

---

### 🖥️ Encoder / Veri Toplama / Encoder / Data Acquisition

**TR:**
- **ADC Kartı:**
  - 32-64 analog kanal
  - 16-bit çözünürlük
  - 25 kSps/kanal örnekleme hızı
  - Multiplexed giriş (MUX)
  - Her kanal için anti-aliasing filtresi (aktif düşük geçiren)
  - Sinyal koşullandırma (enstrümantasyon amplifikatörü, CJC)
- **Dijital Arayüz Kartı:**
  - RS-485 transceiver (çoklu)
  - RS-232 transceiver
  - Ethernet PHY (100BASE-TX)
  - Protokol dönüşümü
- **FPGA/DSP İşlemci:**
  - Tüm veri kanallarını senkronize eder
  - IRIG-106 PCM çerçevesi oluşturur
  - BITE sınama algoritmalarını çalıştırır
  - Gerçek zamanlı işleme garantisi (FPGA deterministik)
  - İç haberleşme: LVDS, SPI, I2C

**EN:**
- **ADC Card:** 32-64 analog channels, 16-bit resolution, 25 kSps/channel, active anti-aliasing filter per channel, instrumentation amplifiers, CJC
- **Digital Interface Card:** RS-485/RS-232 transceivers, Ethernet PHY, protocol conversion
- **FPGA/DSP Processor:** Synchronizes all data channels, generates IRIG-106 PCM frame, runs BITE algorithms, real-time deterministic processing

---

### 📡 Telemetri Vericisi / Telemetry Transmitter

**TR:**
- **Modülatör Tipleri:**
  - **PCM/FM:** Geleneksel, basit, geniş bant → Eski sistemlerle uyumlu
  - **SOQPSK-TG:** Modern, bant etkin → IRIG-106 Ch. 9 önerilen
  - **FQPSK-B:** Alternatif, yüksek verimlilik
- **RF Güç Yükselteci (PA):** 2–10 W, verimlilik ~40-50%, ısı yönetimi kritik
- **Anten:** Stub veya blade anten, omnidirektif (360° kapsam)
- **Frekans:** S-band, 2200–2290 MHz

**EN:**
- **Modulator Types:** PCM/FM (traditional, compatible), SOQPSK-TG (modern, bandwidth efficient, IRIG-106 Ch. 9 recommended), FQPSK-B (alternative)
- **RF Power Amplifier:** 2–10 W, ~40-50% efficiency, thermal management critical
- **Antenna:** Stub or blade, omnidirectional coverage
- **Frequency:** S-band, 2200–2290 MHz

---

### 💥 FTS İç Bileşenleri / FTS Internal Components

**TR:**
- **UHF Komut Alıcısı:** 300-400 MHz, yüksek hassasiyetli, IRIG-313 uyumlu
- **Komut Çözücü:** Tone dekoderı veya dijital sinyal işlemcisi
- **Güvenlik Mantığı (Detaylı):**
  ```
  IF (signal_level > threshold) AND
     (command_format == valid) AND
     (system_state == ARMED) AND
     (safety_timer == expired) AND
     (inhibit_conditions == false)
  THEN
     fire_pyrotechnic()
  ```
- **Piroteknik Sürücü:**
  - Sabit akım sürücüsü (örn: 1A, 28V)
  - Ateşleme öncesi devamlılık testi
  - Çift MOSFET anahtarı (seri, fail-safe)
  - Ateşleme kapasitörü (enerji depolama)

**EN:**
- **UHF Command Receiver:** 300-400 MHz, high sensitivity, IRIG-313 compliant
- **Command Decoder:** Tone decoder or digital signal processor
- **Safety Logic:** Multi-condition validation (signal level, format, armed state, timer, inhibit)
- **Pyrotechnic Driver:** Constant current driver, continuity test, dual MOSFET switch, firing capacitor

---

## ❓ SORU 5: Olası Sensör Tipleri / Possible Sensor Types

### 🌡️ Sıcaklık Sensörleri / Temperature Sensors

#### Termoküpl (K, T Tipi) / Thermocouple (K, T Type)

| Özellik | K Tipi | T Tipi |
|---|---|---|
| Aralık / Range | -200°C ila +1260°C | -250°C ila +400°C |
| Hassasiyet / Sensitivity | ~41 μV/°C | ~43 μV/°C |
| Arayüz / Interface | Analog, mV | Analog, mV |
| Malzeme | Cr-Al / Ni-Al | Cu / CuNi |

**Çalışma Prensibi (Seebeck Etkisi):**
İki farklı metal birleşim noktalarında sıcaklık farkı, elektromotorik kuvvet (EMF) üretir.

**Sinyal Koşullandırma:**
- CJC (Cold Junction Compensation): Referans nokta sıcaklığı ölçülmeli
- Enstrümantasyon amplifikatörü: mV seviyesini 0-5V'a çıkarır
- Anti-aliasing filtresi

**Neden Füzede?** Yüksek sıcaklık ortamlarında (motor egzozu, aerodinamik ısınma) güvenilir ölçüm.

---

#### RTD (Pt100) / Resistance Temperature Detector

| Özellik | Değer |
|---|---|
| Aralık / Range | -200°C ila +850°C |
| Hassasiyet / Sensitivity | 0.385 Ω/°C (Pt100 için) |
| Doğruluk / Accuracy | ±0.1°C (Class A) |
| Arayüz / Interface | 4-kablo bağlantı (Wheatstone köprüsü) |

**Çalışma Prensibi:**
Platin direnç sıcaklıkla değişir. Pt100 → 0°C'de 100Ω.

---

#### Termistör (NTC) / Thermistor (NTC)

| Özellik | Değer |
|---|---|
| Aralık / Range | -50°C ila +150°C |
| Hassasiyet / Sensitivity | Yüksek (doğrusal değil) |
| Arayüz / Interface | Analog (gerilim bölücü) |

---

### 📳 Titreşim ve Şok Sensörleri / Vibration and Shock Sensors

#### Piezoelektrik İvmeölçer (Şok) / Piezoelectric Accelerometer (Shock)

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Piezoelektrik kristal yük üretir |
| Aralık / Range | ±5000 g (yüksek şok) |
| Frekans Bandı | DC - 10 kHz |
| Arayüz | Yük amplifikatörü gerektirir (Charge Amplifier) |

---

#### IEPE/ICP İvmeölçer (Titreşim) / IEPE/ICP Accelerometer (Vibration)

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Piezoelektrik + dahili yük amp |
| Aralık / Range | ±50-500 g |
| Frekans Bandı | 0.5 Hz - 20 kHz |
| Arayüz | 2-kablo ICP (sabit akım beslemeli) |
| Avantaj | Kablo kapasitansına duyarsız |

---

#### MEMS İvmeölçer / MEMS Accelerometer

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Kapasitif veya piezoresistif |
| Aralık / Range | ±2g ila ±200g |
| Arayüz | SPI, I2C (dijital) veya analog |
| Avantaj | Küçük boyut, düşük güç, DC cevabı |

---

### 🔧 Mekanik Sensörler / Mechanical Sensors

#### Strain Gauge (Folyo Tipi) / Strain Gauge (Foil Type)

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Direncin deformasyonla değişimi |
| Gage Factor | ~2 (metal folyo) |
| Aralık | Mikrostrain (με) |
| Arayüz | Wheatstone köprüsü + enstrümantasyon amp |
| Konfigürasyon | Quarter, Half, Full Bridge |

**Wheatstone Köprüsü:**
```
         +Vex
          │
    R1────┼────R2
    │          │
    ├──── Vo ──┤
    │          │
    R3────┼────R4(SG)
          │
         -Vex / GND
```

---

#### LVDT / RVDT (Konum/Açı Sensörü) / Position/Angle Sensor

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Elektromanyetik indüksiyon |
| LVDT | Lineer konum, mm hassasiyet |
| RVDT | Açısal konum, derece hassasiyet |
| Arayüz | AC besleme, diferansiyel AC çıkış |
| Avantaj | Temassız, yüksek güvenilirlik |
| Kullanım | Kanat açısı, kontrol yüzeyi pozisyonu |

---

### ⚡ Elektriksel Sensörler / Electrical Sensors

#### Gerilim Bölücü / Voltage Divider

| Özellik | Değer |
|---|---|
| Prensip | Oran bölmesi ile voltaj ölçümü |
| Aralık | 28V DC monitöring |
| Arayüz | 0-5V analog çıkış |

#### Hall Etkili Akım Sensörü / Hall Effect Current Sensor

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Hall etkisi, manyetik alan → voltaj |
| Aralık | ±5A ila ±500A |
| Avantaj | Galvanik izolasyon, geniş bant |
| Arayüz | ±5V veya 4-20 mA analog çıkış |

#### Şönt Direnç (Akım) / Shunt Resistor (Current)

| Özellik | Değer |
|---|---|
| Prensip | V = I × R_shunt, Ohm Kanunu |
| Doğruluk | Yüksek (±0.1%) |
| Arayüz | mV analog çıkış, diferansiyel amplifikatör |

---

### 🌬️ Basınç Sensörleri / Pressure Sensors

#### Piezorezistif Basınç Sensörü / Piezoresistive Pressure Sensor

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Stres altında silikon direnç değişimi |
| Aralık | 0-1000 bar |
| Arayüz | 4-20 mA veya 0-10V |
| Kullanım | Motor basıncı, hava basıncı |

#### Pitot Tüpü Basınç Sensörü / Pitot Tube Pressure Sensor

| Özellik | Değer |
|---|---|
| Prensip | Durma basıncı - statik basınç = dinamik basınç → hız |
| Arayüz | Diferansiyel basınç ölçer |
| Hesaplama | v = √(2ΔP/ρ) |

---

### 🔄 Jiroskop / Gyroscope

#### MEMS Jiroskop / MEMS Gyroscope

| Özellik | Değer |
|---|---|
| Çalışma Prensibi | Coriolis kuvveti ile açısal hız ölçümü |
| Aralık | ±300 dps ila ±2000 dps |
| Arayüz | SPI, I2C (dijital) |
| Kullanım | Uçuş dinamikleri, yön tespiti |

---

## ❓ SORU 6: İlgili Standartlar / Applicable Standards

### ⚡ Güç Kalitesi / Power Quality

#### MIL-STD-704F: Aircraft Electric Power Characteristics

**TR:**
Askeri hava araçlarındaki elektrik gücünün voltaj, frekans ve kalite karakteristiklerini tanımlar.

**Kritik Gereksinimler:**
- **Normal 28V DC:** 22-29V
- **Anormal 28V DC:** 20-32V (kısa süreli)
- **Transient:** +40V / 50 ms (pozitif spike), -3V / 50 ms (negatif)
- **Güç Kesintisi Toleransı:** 50 ms'ye kadar kesinti tolere edilmeli
- **Ripple:** Max 1.5V tepe-tepe

**TEFTS'e Etkisi:**
PMU, bu transient'leri emer. Holdup kapasitörleri 50 ms kesinti için gerekli. TVS diodları spike koruması sağlar.

---

### 📡 Haberleşme / Communication

#### IRIG-STD 106-04 Part I: Telemetry Standards

**TR: PCM Veri Formatları ve Çerçeveleme:**

```
Çerçeve Yapısı / Frame Structure:
[FS Word 16-bit] [Ch1 16-bit] [Ch2 16-bit] ... [Chn 16-bit]
FS Word = 0xFE6B4E48 (Class I) veya / or 0xEB90 (Class II)

Alt Çerçeve / Subframe Structure:
Ana Çerçeve = N × Alt Çerçeve
Main Frame = N × Subframes (yavaş örneklenen kanallar için / for slow channels)
```

**RF Bant Tahsisi:**
- S-band: 2200-2290 MHz (telemetri için ayrılmış)
- L-band: 1435-1535 MHz (alternatif)
- C-band: 5400-5900 MHz (uydu)

**Modülasyon Tipleri:**
- **PCM/FM:** Geleneksel, geniş bant, gürültüye dayanıklı
- **SOQPSK-TG:** Bant etkin, modern, IRIG önerilen
- **FQPSK-B:** Spektral etkinlik

---

#### IRIG-STD 313-01: Flight Termination Standards

**TR:**
- **Komut Kodlama:** Tone-coded (Tri-tone, Dual-tone) veya dijital
- **Arm/Disarm:** Sonlandırma için önce arm komutu zorunlu
- **Güvenlik:** Yanlışlıkla ateşleme olasılığı < 10^-6/yıl
- **Dual command:** İki bağımsız ve birbiri ardına gelen komut gerekli

---

### 🔌 Elektromanyetik Etkiler / Electromagnetic Effects

#### MIL-STD-461G: EMI/EMC

**TR: Test Kategorileri:**

| Test Kodu | İsim | Ne Ölçer? |
|---|---|---|
| **CE101** | Conducted Emissions, Power Leads | Güç hattı iletim emisyonu |
| **CE102** | Conducted Emissions, Power Leads | 10 kHz - 10 MHz güç hattı |
| **RE101** | Radiated Emissions, Magnetic | Manyetik alan emisyonu |
| **RE102** | Radiated Emissions, Electric | Elektrik alan emisyonu (10 kHz - 18 GHz) |
| **CS101** | Conducted Susceptibility, Power Leads | Güç hattından parazit duyarlılığı |
| **CS114** | Conducted Susceptibility, Bulk Current | Toplu akım enjeksiyon testi |
| **RS103** | Radiated Susceptibility, Electric | Radyatif elektrik alan duyarlılığı |

**TEFTS'e Etkisi:**
- Telemetri vericisi RE102'yi etkileyebilir → Filtreleme ve ekranlama
- Piroteknik devreler CS114'e duyarlı → Galvanik izolasyon
- FTS alıcısı RS103'e karşı korumalı → BPF ve limiter

---

### ⚡ Elektrostatik Etkiler / Electrostatic Effects

#### MIL-STD-331C: ESD for Munitions

**TR:**
- Piroteknik ve mühimmat devrelerinde ESD koruması
- **25 kV HBM (Human Body Model) dayanımı**
- Deşarj yolları: TVS, transorb, snubber devresi
- Conductive shielding gereksinimi

#### MIL-STD-1576: ESD Protection for Ordnance

**TR:**
- Uzay mühimmatı ve piroteknik sistemleri için
- TEFTS pyro sürücü kartı bu standardı karşılamalıdır
- ESD yönetim prosedürleri (personel, ekipman)

---

### 🌡️ Çevresel / Environmental

#### MIL-STD-810H: Environmental Test Methods

| Metot / Method | Test | Ne Simüle Eder? |
|---|---|---|
| **500.6** | Düşük Basınç / Low Pressure | Yüksek irtifa, seyreltilmiş hava |
| **501.7** | Yüksek Sıcaklık / High Temp | +71°C operasyonel sıcaklık |
| **502.7** | Düşük Sıcaklık / Low Temp | -40°C depolama/operasyon |
| **507.6** | Nem / Humidity | %95 RH, yoğunlaşma |
| **514.8** | Titreşim / Vibration | Random vibration (7.7 Grms) |
| **516.8** | Şok / Shock | Fırlatma şoku (40g, 11ms) |

**TR: Her Test Neyi Simüle Eder?**
- **Method 500.6:** 15,000 m irtifada 12 kPa'ya düşen atmosfer basıncı, ark ve korona etkisini test eder
- **Method 514.8:** Motor çalışması sırasında yapısal titreşim yorulmasını simüle eder
- **Method 516.8:** Fırlatma anındaki ani ivmelenme şokunu simüle eder

---

### 🔧 Ergonomi / Ergonomics

#### MIL-STD-1472G: Human Engineering

**TR: Önemli Gereksinimler:**
- **Konektör Keying:** Her konektör farklı keying → Yanlış takma fiziksel olarak imkansız
- **Etiketleme:** J1, J2... etiketleri + fonksiyon açıklaması
- **Renk kodlama:** Kritik konnektörler kırmızı
- **Bakım erişimi:** Standart araçlarla kritik parçalara kolayca ulaşılabilir
- **El aletleri:** Standart el aletleriyle bakım yapılabilmeli

---

### 🔗 Topraklama ve Bağlama / Grounding and Bonding

#### MIL-HDBK-419A: Grounding, Bonding, Shielding

**TR: Topraklama Stratejileri:**

| Strateji | Kullanım | Avantaj |
|---|---|---|
| **Tek Nokta (Single-Point)** | Düşük frekans (<1 MHz) analog | Toprak döngüsü yok |
| **Çok Nokta (Multi-Point)** | Yüksek frekans RF | Parazitik endüktans azaltır |
| **Hibrit** | Karma sistemler | Her ikisinin avantajı |

**RF Topraklama:** Ground plane empedansını minimize et
**Ekranlama:** Koaksiyel kablo ekranı her iki uçtan da bağlanmalı (RF için)

#### MIL-B-5087B: Bonding, Electrical and Lightning

**TR:**
- **Bağlama Direnci:** < 2.5 mΩ (metal-metal yüzeyler arası)
- **Yıldırım Koruması:** Metal-metal bağ düşük empedanslı yol sağlar
- Test yöntemi: 4 kablo mikro-ohmmetre

---

### 📋 Ek Standartlar / Additional Standards

#### MIL-STD-882E: System Safety

**TR:**
- **Tehlike Analizi (Hazard Analysis):** FMEA, FTA (Fault Tree Analysis)
- **Risk Değerlendirmesi:** Olasılık × Şiddet matriksi
- **Risk Azaltma:** Tasarım değişikliği, koruyu, prosedür
- **Safety Categories:** Catastrophic, Critical, Marginal, Negligible

#### MIL-STD-1760: Stores Management Interface

**TR:**
- Uçak ile silah mağaza yönetim sistemi arayüzü
- TEFTS'in taşıyıcı uçakla haberleşmesinde kullanılabilir
- Güç, veri ve kontrol sinyalleri standardize eder

---

## BÖLÜM 3: Temel Kavramlar Sözlüğü / Glossary

| Terim | Açıklama TR | Description EN |
|---|---|---|
| **BITE** | Dahili Test Ekipmanı — sistem kendini test eder | Built-In Test Equipment — system tests itself |
| **PCM** | Darbe Kodu Modülasyonu — analog sinyalin dijital kodlanması | Pulse Code Modulation — digital encoding of analog signals |
| **FTS** | Uçuş Sonlandırma Sistemi | Flight Termination System |
| **ADC** | Analog-Dijital Dönüştürücü | Analog-to-Digital Converter |
| **FPGA** | Saha Programlanabilir Kapı Dizisi — yeniden programlanabilir dijital devre | Field Programmable Gate Array — reprogrammable digital circuit |
| **DSP** | Dijital Sinyal İşlemcisi | Digital Signal Processor |
| **EMI** | Elektromanyetik Girişim | Electromagnetic Interference |
| **EMC** | Elektromanyetik Uyumluluk | Electromagnetic Compatibility |
| **ESD** | Elektrostatik Deşarj | Electrostatic Discharge |
| **FMEA** | Arıza Modu ve Etkileri Analizi | Failure Mode and Effects Analysis |
| **FMECA** | FMEA + Kritiklik Analizi | FMEA + Criticality Analysis |
| **Nyquist Teoremi** | Örnekleme frekansı ≥ 2 × max sinyal frekansı | Sampling frequency ≥ 2 × max signal frequency |
| **Anti-aliasing filtresi** | Nyquist frekansının üzerini kesen alçak geçiren filtre | Low-pass filter cutting above Nyquist frequency |
| **Wheatstone Köprüsü** | Strain gauge ölçümünde diferansiyel devre | Differential circuit used in strain gauge measurement |
| **Hot-swap** | Kesintisiz güç geçişi | Seamless power transition without interruption |
| **Redundancy** | Yedeklilik — kritik bileşeni çoğaltma | Duplication of critical components |
| **Hot Standby** | Yedek çalışıyor, anında devralır | Backup running, takes over instantly |
| **Cold Standby** | Yedek kapalı, arızada açılır | Backup off, activates on failure |
| **TMR** | Üçlü Modüler Yedeklilik, 2/3 oylama | Triple Modular Redundancy, 2/3 voting |
| **Arm/Disarm** | FTS ateşleme kilidi açma/kapama | FTS firing lock enable/disable |
| **Safety Interlock** | Güvenlik kilidi — koşul sağlanmadan devam yok | Safety lock — cannot proceed without condition |
| **Pyrotechnic initiator** | Piroteknik ateşleyici | Pyrotechnic igniter device |
| **Umbilical connector** | Fırlatmada ayrılan geçici bağlantı konektörü | Temporary connector that separates at launch |
| **S-band** | 2-4 GHz RF bandı (telemetri için) | 2-4 GHz RF band (for telemetry) |
| **UHF** | 300 MHz - 3 GHz ultrayüksek frekans (FTS için) | 300 MHz - 3 GHz ultra-high frequency (for FTS) |
| **L-band** | 1-2 GHz RF bandı | 1-2 GHz RF band |
| **SOQPSK** | Staggered Offset QPSK — bant etkin modülasyon | Staggered Offset QPSK — bandwidth efficient modulation |
| **PCM/FM** | PCM verinin FM ile modulasyonu | Modulation of PCM data using FM |
| **FQPSK** | Feher's QPSK — spektral etkin | Feher's QPSK — spectrally efficient |
| **BMS** | Batarya Yönetim Sistemi | Battery Management System |
| **LVDS** | Düşük Voltajlı Diferansiyel Sinyal | Low Voltage Differential Signaling |
| **SPI** | Seri Çevre Birimi Arayüzü | Serial Peripheral Interface |
| **I2C** | Entegre Devreler Arası Bus | Inter-Integrated Circuit bus |
| **TVS Diode** | Transient Voltaj Bastırıcı | Transient Voltage Suppressor diode |
| **Charge amplifier** | Yük amplifikatörü — piezoelektrik sensör için | Charge amplifier for piezoelectric sensors |
| **IEPE/ICP** | Dahili çevrim elektroniği olan piezoelektrik sensör | Piezoelectric sensor with internal conversion electronics |
| **CJC** | Soğuk Kavşak Kompanzasyonu (termoküpl için) | Cold Junction Compensation (for thermocouple) |
| **PSD** | Güç Spektral Yoğunluğu — titreşim analizi | Power Spectral Density — vibration analysis |
| **Half-sine shock pulse** | Yarım sinüs şok profili | Half-sinusoid shock pulse profile |
| **MIL-DTL-38999** | Askeri konektör standardı (circular) | Military connector standard (circular) |
| **HBM** | İnsan Vücut Modeli — ESD testi | Human Body Model — ESD test model |
| **PMU** | Güç Yönetim Birimi | Power Management Unit |
| **TDM** | Zaman Bölmeli Çoğullama | Time Division Multiplexing |
| **VSWR** | Voltaj Durma Dalgası Oranı (anten uyumsuzluğu) | Voltage Standing Wave Ratio (antenna mismatch) |
| **BPF** | Bant Geçiren Filtre | Band-Pass Filter |
| **LNA** | Düşük Gürültülü Yükseltici | Low Noise Amplifier |
| **SOC** | Şarj Durumu (batarya) | State of Charge (battery) |
| **SOH** | Sağlık Durumu (batarya) | State of Health (battery) |
| **RPN** | Risk Öncelik Numarası (FMEA) | Risk Priority Number (FMEA) |
| **CRC** | Döngüsel Artıklık Kontrolü (veri doğrulama) | Cyclic Redundancy Check (data validation) |
| **DC-DC** | Doğru Akım-Doğru Akım dönüştürücü | Direct Current to Direct Current converter |
| **EMF** | Elektromotor Kuvvet | Electromotive Force |
| **RTD** | Direnç Sıcaklık Dedektörü | Resistance Temperature Detector |
| **NTC** | Negatif Sıcaklık Katsayısı (termistör) | Negative Temperature Coefficient (thermistor) |

---

## BÖLÜM 4: Olası Soru-Cevap / Q&A Preparation

### ❓ S1: Neden Li-Ion Batarya? / Why Li-Ion Battery?

**Kısa Cevap:** Li-Ion bataryalar en yüksek enerji yoğunluğuna (150-250 Wh/kg) sahip şarj edilebilir batarya teknolojisidir. Ağırlık kritik füze uygulamalarında bu avantaj belirleyicidir.

**Detaylı:** Li-Ion tercih nedenleri: (1) 150-250 Wh/kg enerji yoğunluğu (Li-primer ve NiMH'den 2-3x fazla), (2) Düşük iç direnç ile yüksek anlık deşarj akımı, (3) Geniş sıcaklık aralığı (-20°C ila +60°C askeri sınıf), (4) Her test öncesi şarj edilebilir olması, (5) Mevcut BMS teknolojisi ile güvenli kullanım.

---

### ❓ S2: FTS Tek Hata Toleransı Nasıl Sağlanıyor? / How is FTS Fault Tolerant?

**Kısa Cevap:** FTS komut alıcısı ve güvenlik mantığı çift redundant yapıda tasarlanır. Ana birim arızalanırsa yedek anında devralır (hot standby).

**Detaylı:** FTS için en kritik güvenlik gereksinimi, yanlışlıkla ateşlememe (EN: no inadvertent firing) ve komut alındığında ateşleyebilmektir. Bu çelişik gereksinimleri karşılamak için: (1) Çift alıcı — hot standby, (2) Çift komut doğrulama mantığı, (3) Her iki mantık da onaylamazsa ateşleme yok, (4) FMEA ile her arıza modu analiz edilmiştir.

---

### ❓ S3: Telemetri Bandı Neden S-band? / Why S-band for Telemetry?

**Kısa Cevap:** S-band (2200-2290 MHz), IRIG-106 tarafından spesifik olarak uçuş testi telemetrisi için tahsis edilmiş bir bandtır.

**Detaylı:** (1) Uluslararası frekans koordinasyonu kolaylığı, (2) Atmosferik zayıflama düşük (yağmur etkisi L-band'dan az), (3) Anten boyutu makul (~6 cm yarım dalga), (4) Mevcut yer istasyonu ekipmanı (uygun maliyetli), (5) Diğer sistemlerle (GPS, Wi-Fi) minimum girişim.

---

### ❓ S4: Güç Geçişinde Kesinti Olursa Ne Olur? / What if Power Interruption During Transition?

**Kısa Cevap:** PMU tasarımında holdup kapasitörleri 50 ms'ye kadar güç kesintisini maskeler. MIL-STD-704F gereği bu süre tolere edilmelidir.

**Detaylı:** Hot-swap mekanizması: (1) Batarya şarjlı ve paralel bağlı bekliyor, (2) Umbilikal kesilmesi < 1 ms algılanıyor (akım sensörü ile), (3) MOSFET anahtarı < 1 ms içinde bataryayı devreye alıyor, (4) Holdup kapasitörleri geçiş sırasındaki voltaj sapmasını (< 50 mV) emerler, (5) Sistem herhangi bir kayıp yaşamadan çalışmaya devam eder.

---

### ❓ S5: IRIG-106 Hangi Modülasyon? / Which Modulation per IRIG-106?

**Kısa Cevap:** IRIG-106, PCM/FM ve SOQPSK-TG modülasyonlarını tanımlar. Modern sistemlerde SOQPSK-TG önerilmektedir.

**Detaylı:** (1) PCM/FM: Geleneksel yöntem, analog FM modülasyonu, geniş bant gereksinimi, eski yer istasyonlarıyla uyumlu, (2) SOQPSK-TG: Bant etkin, PCM/FM'den ~3x daha az bant genişliği gerektirir, modern sistemlerde tercih edilir, IRIG-106 Ch. 9 tarafından önerilir, (3) FQPSK-B: Alternatif, benzer performans.

---

### ❓ S6: EMC Testlerinin Kapsamı? / EMC Test Scope?

**Kısa Cevap:** MIL-STD-461G kapsamında CE101, CE102 (iletim emisyon), RE101, RE102 (radyasyon emisyon), CS101, CS114 (iletim duyarlılık), RS103 (radyasyon duyarlılık) testleri yapılır.

**Detaylı:** Her test farklı bir senaryoyu kapsar: RE102 telemetri vericisinin diğer sistemlere parazit yapıp yapmadığını test eder (2 GHz'e kadar); CS114 piroteknik devrelerin kablo üzerinden gelen EMI'a karşı direncini test eder (en kritik güvenlik testi); RS103 FTS komut alıcısının güçlü RF alanlarında yanlış komut yürütmeyeceğini test eder.

---

### ❓ S7: Piroteknik Güvenlik Nasıl Sağlanır? / How is Pyrotechnic Safety Ensured?

**Kısa Cevap:** ESD koruması (25 kV HBM), çift MOSFET seri anahtar, arm/disarm koşulu ve devamlılık testi ile.

**Detaylı:** MIL-STD-331C gereği: (1) Tüm pyro devreleri 25 kV ESD'ye dayanıklı, (2) Ateşleme devresi üzerinde 3 seri güvenlik elemanı (umbilical kilidi + arm kilidi + komut kilidi), (3) Devamlılık testi her açılışta empedans ölçer (sıfır veya açık devre ateşlemeyi engeller), (4) Enerji depolama kapasitörü yalnızca arm sonrası şarj edilir.

---

### ❓ S8: Sensör Örnekleme Hızı? / Sensor Sampling Rate?

**Kısa Cevap:** Her sensörün bant genişliği Nyquist teoremi ile belirlenir. Titreşim sensörleri için 10 kHz sinyaller → 25 kSps örnekleme.

**Detaylı:** Nyquist: fs ≥ 2 × fmax. Pratikte güvenlik marjı için fs = 2.5-3 × fmax kullanılır: Sıcaklık (10 Hz bant genişliği) → 100 Sps; Gerilim/akım (100 Hz) → 500 Sps; Titreşim (10 kHz) → 25 kSps; Şok (100 kHz) → 250 kSps. ADC tasarımında her kanala anti-aliasing filtresi zorunludur.

---

### ❓ S9: Veri Hızı Nasıl Hesaplandı? / How Was Data Rate Calculated?

**Kısa Cevap:** Kanal sayısı × bit çözünürlüğü × örnekleme hızı toplamı + overhead.

**Hesaplama:**
```
64 analog kanal × 16-bit × 1000 Hz = 1,024,000 bit/s
16 yüksek hızlı kanal × 16-bit × 25,000 Hz = 6,400,000 bit/s
Dijital arayüzler (RS-485, Ethernet) = ~500,000 bit/s
PCM overhead (sync, ID, frame) = ~10% = ~780,000 bit/s
Toplam ≈ 8.7 Mbps → 10 Mbps seçilir (standart hız)
```

---

### ❓ S10: Neden FPGA? / Why FPGA?

**Kısa Cevap:** FPGA deterministik zamanlama, yüksek paralel işlem kapasitesi ve gerçek zamanlı PCM çerçeve oluşturma için idealdir.

**Detaylı:** (1) Deterministik: Her kanal tam olarak aynı gecikme ile işlenir — senkronizasyon kritik, (2) Paralel: 64 ADC kanalı aynı anda okunabilir, (3) Programlanabilir: PCM formatı değiştirilebilir, (4) Hız: 200-400 MHz çalışma frekansı, (5) BITE mantığı da FPGA'da çalışabilir, (6) DSP ile kombinasyon: DSP filtre/FFT, FPGA I/O yönetimi.

---

### ❓ S11: Strain Gauge Köprü Tipi? / Strain Gauge Bridge Type?

**Kısa Cevap:** Füzede genellikle tam köprü (full bridge) konfigürasyonu kullanılır. Sıcaklık kompanzasyonu ve ortak mod gürültü reddi sağlar.

**Detaylı:** Dört konfigürasyon: (1) Quarter bridge: 1 aktif SG, 3 tamamlayıcı direnç — en basit, düşük hassasiyet, (2) Half bridge: 2 aktif SG — orta hassasiyet, (3) Full bridge: 4 aktif SG — en yüksek hassasiyet, ±4× kazanç, sıcaklık otomatik kompanze, füze uygulaması için tercih. Çıkış: birkaç mV/V (genellikle 2 mV/V) → enstrümantasyon amp ile yükseltilir.

---

### ❓ S12: Umbilikal Neden Gerekli? / Why is Umbilical Necessary?

**Kısa Cevap:** Fırlatma öncesi bataryayı şarjsız tutmak, sistem konfigürasyonu ve testi için gerekli dış bağlantı sağlamak amacıyla.

**Detaylı:** (1) Harici güç: İç batarya kapasitesi korunur, (2) Konfigürasyon: Uçuş profili, frekans ayarları programlanır, (3) Test: BITE sonuçları, RF seviyesi yer istasyonundan izlenir, (4) Güvenlik kilidi: Umbilikal bağlıyken FTS fiziksel olarak kilitlidir, (5) Yükselticisiz sistem: Fırlatma anına kadar güç kaynağı kesintisizdir.

---

### ❓ S13: Topraklama Stratejisi? / Grounding Strategy?

**Kısa Cevap:** Analog ve güç devreleri için tek nokta topraklama; RF ve yüksek frekans dijital için çok nokta topraklama. Hibrit strateji.

**Detaylı:** MIL-HDBK-419A gereği: (1) Analog GND ve dijital GND ayrılır — tek birleşme noktası (star point), (2) RF ground plane: Her bileşen altında devamlı yer düzlemi, (3) Şase bağlama: MIL-B-5087B gereği < 2.5 mΩ, (4) Kablo ekranları: Her iki uçtan bağlama RF için, bir uçtan bağlama alçak frekans için, (5) Topraklama döngüsünden kaçınma: İzole güç kaynakları.

---

### ❓ S14: Safety Timer Süresi? / Safety Timer Duration?

**Kısa Cevap:** Tipik olarak 5-10 saniye. Taşıyıcı uçağın güvenli mesafeye ulaşması için yeterli süre.

**Detaylı:** Safety timer hesabı: (1) Taşıyıcı F-16 ~ 500 knot = 257 m/s, (2) 5 saniyede: 1285 m mesafe, (3) Piroteknik imha yarıçapı: ~100-200 m, (4) 5 saniye yeterli güvenlik mesafesi sağlar, (5) IRIG-313 minimum süre gereksinimi de gözetilmeli, (6) Aşırı uzun süre: FTS devreye giremeden füze menzil dışına çıkabilir.

---

### ❓ S15: Batarya Ömrü Hesabı? / Battery Life Calculation?

**Kısa Cevap:** Toplam enerji tüketimi (Wh) / batarya kapasitesi (Wh) = kullanım süresi.

**Hesaplama:**
```
Encoder: 5W, Telemetri TX: 20W (2W RF + 8W ısı kaybı + devre)
FTS: 3W, PMU dahili: 2W, Diğer: 5W
Toplam: ~35-50W

Uçuş süresi: 10 dk = 0.167 saat
Enerji = 50W × 0.167h = 8.35 Wh
Marj (1.5x): 12.5 Wh
Batarya: 3.7V × 4Ah = 14.8 Wh → Yeterli ✓
```

---

### ❓ S16: RF Çıkış Gücü Neden 2-10W? / Why 2-10W RF Output?

**Kısa Cevap:** Link bütçesi hesabından gelir. 15 km menzil, S-band kayıpları ve minimum alıcı hassasiyeti için bu güç yeterlidir.

**Link Bütçesi:**
```
TX Gücü: +37 dBm (5W)
TX Anten Kazancı: 0 dBi (omnidirektif)
Serbest Uzay Kayıpları (15 km, 2.25 GHz): -135 dB
Atmosferik Kayıp: -2 dB
RX Anten Kazancı: +20 dBi (yönlü yer istasyonu)
RX Gücü: 37 + 0 - 135 - 2 + 20 = -80 dBm
Minimum alıcı hassasiyeti: -95 dBm → 15 dB marj → Yeterli ✓
```

---

### ❓ S17: Şok Dayanımı Nasıl Sağlanır? / How is Shock Resistance Achieved?

**Kısa Cevap:** Titreşim izolasyon montajı (grommet), yapısal pekiştirme ve MIL-STD-810H Method 516.8 testleri ile doğrulama.

**Detaylı:** (1) İzolasyon montajı: Silikon veya metal mesh grommetler 20-40 dB zayıflama sağlar, (2) PCB tasarımı: Yüksek şok bileşenler (konnektör, ağır komponent) desteklenir, (3) Yapıştırma: Kritik bileşenler epoksi ile sabitlenir, (4) Test: 40g, 11 ms, yarım sinüs, 3 eksen × 2 yön = 6 şok darbesi.

---

### ❓ S18: Dual Komut Doğrulama? / Dual Command Validation?

**Kısa Cevap:** IRIG-313 gereği iki ayrı komut sinyali (arm + terminate) belirli zaman penceresinde alınmalıdır.

**Detaylı:** Güvenlik mantığı: (1) ARM komutu alındı ve doğrulandı, (2) Sistem ARM state'e geçti (safety timer sonrası), (3) TERMINATE komutu alındı (ARM'dan sonra, belirli süre içinde), (4) Her iki komutun format ve sinyal seviyesi kontrol edildi, (5) Tüm koşullar sağlandı → Ateşleme. Eğer ARM olmadan TERMINATE gelirse → Yok sayılır.

---

### ❓ S19: Veri Kaybı Olursa Ne Olur? / What if Data Loss?

**Kısa Cevap:** Telemetri veri kaybı uçuşu durdurmaz, ancak test sonuçlarının analizi kısıtlanır. Kritik güvenlik verisi (FTS) ayrı kanalda korunur.

**Detaylı:** (1) Telemetri PDR (Packet Delivery Rate) izlenir, (2) RF link bütçesi marjı kayıpları minimize eder, (3) Yer istasyonu anteni izleme yapar (tracking), (4) Kritik FTS kanalı düşük frekanslı, ayrı bant — kayıp riski daha az, (5) Kayıp durumunda yer güvenlik görevlisi (RSO) manuel müdahale kararı verir.

---

### ❓ S20: Tasarımda En Kritik Risk? / Most Critical Design Risk?

**Kısa Cevap:** FTS'in yanlışlıkla ateşlemesi (inadvertent firing) en yüksek öncelikli risk. Catastrophic seviye FMEA riski.

**Detaylı:** Kritik riskler ve önlemler: (1) **Inadvertent FTS:** Çoklu kilitleme mekanizmaları, ESD koruması, dual command doğrulama, (2) **Güç geçiş arızası:** Hot-swap, holdup kapasitörleri, BITE testi, (3) **Telemetri kaybı:** RF link bütçesi, anten çeşitliliği, güç marjı, (4) **EMI etkisi:** MIL-STD-461G uyumu, galvanik izolasyon, (5) **Sıcaklık aşımı:** Termal analiz, ısı dağıtıcı, seçilmiş bileşen sıcaklık notu.

---

## BÖLÜM 5: Varsayımlar ve Gerekçeleri / Assumptions & Justifications

| # | Varsayım TR | Assumption EN | Gerekçe TR | Justification EN |
|---|---|---|---|---|
| 1 | Füze tipi: Hava-yer güdümlü | Air-to-ground guided missile | Problem "hava platformuna entegre" diyor | Problem states "integrated to aerial platform" |
| 2 | Güç: 28V DC | Power: 28V DC | MIL-STD-704F askeri hava platformları standardı | MIL-STD-704F military aircraft power standard |
| 3 | Uçuş süresi: 2-10 dk | Flight time: 2-10 min | Tipik taktik güdümlü füze profili | Typical tactical guided missile profile |
| 4 | Telemetri bandı: S-band | Telemetry band: S-band | IRIG-106 tahsisli band (2200-2290 MHz) | IRIG-106 allocated band (2200-2290 MHz) |
| 5 | FTS komutu: UHF | FTS command: UHF | IRIG-313 uyumlu uzun menzil komut bandı | IRIG-313 compliant long-range command band |
| 6 | Sonlandırma yöntemi: Piroteknik | Termination: Pyrotechnic | En yaygın ve güvenilir uçuş sonlandırma yöntemi | Most common and reliable flight termination method |
| 7 | Çevre standardı: MIL-STD-810H | Environmental: MIL-STD-810H | Askeri füze ortamı için en kapsamlı standart | Most comprehensive standard for military missile environment |
| 8 | Telemetri hızı: ~5-10 Mbps | Telemetry rate: ~5-10 Mbps | 64 analog kanal + dijital arayüzler hesabı | 64 analog channels + digital interfaces calculation |
| 9 | Batarya: Li-Ion, 15-20 Wh | Battery: Li-Ion, 15-20 Wh | 50W × 10 dk × marj hesabından | From 50W × 10 min × margin calculation |
| 10 | Analog kanal sayısı: 32-64 | Analog channels: 32-64 | Tipik füze test sensör paketi | Typical missile test sensor suite |

---

## BÖLÜM 6: Hızlı Referans Kartları / Quick Reference Cards

### 📋 Standartlar Özet Tablosu / Standards Summary Table

| Standart | Başlık | TEFTS'e Etkisi |
|---|---|---|
| **MIL-STD-704F** | Aircraft Electric Power | 28V DC güç kalitesi gereksinimleri |
| **IRIG-STD 106-04** | Telemetry Standards | PCM formatı, S-band, SOQPSK modülasyon |
| **IRIG-STD 313-01** | Flight Termination Standards | Arm/disarm protokolü, dual command |
| **MIL-STD-461G** | EMI/EMC | CE/RE emisyon ve CS/RS duyarlılık testleri |
| **MIL-STD-331C** | ESD for Munitions | Pyro devre ESD koruması 25 kV HBM |
| **MIL-STD-1576** | ESD for Ordnance | Ek pyro ESD gereksinimleri |
| **MIL-STD-810H** | Environmental Tests | Sıcaklık, titreşim, şok, irtifa testleri |
| **MIL-STD-1472G** | Human Engineering | Konektör keying, etiketleme, erişim |
| **MIL-HDBK-419A** | Grounding & Bonding | Topraklama stratejisi, ekranlama |
| **MIL-B-5087B** | Electrical Bonding | Bağlama direnci < 2.5 mΩ |
| **MIL-STD-882E** | System Safety | FMEA, FTA, risk matrisi |
| **MIL-STD-1760** | Stores Interface | Uçak-mağaza arayüzü |

---

### 🔢 Anahtar Teknik Değerler / Key Technical Values

| Parametre | Değer | Kaynak |
|---|---|---|
| Güç beslemesi | 28V DC | MIL-STD-704F |
| Normal voltaj aralığı | 22-29V | MIL-STD-704F |
| Transient voltaj | +40V / 50 ms | MIL-STD-704F |
| Sıcaklık aralığı | -40°C ila +71°C | MIL-STD-810H |
| Titreşim | 7.7 Grms, 20-2000 Hz | MIL-STD-810H |
| Şok | 40g, 11 ms, yarım sinüs | MIL-STD-810H |
| Telemetri frekansı | 2200-2290 MHz (S-band) | IRIG-106 |
| FTS frekansı | 300-400 MHz (UHF) | IRIG-313 |
| RF çıkış gücü | 2-10 W | Link bütçesi |
| Veri hızı | 5-10 Mbps | Kanal sayısı × fs × bit |
| FTS yanıt süresi | < 100 ms | Güvenlik analizi |
| ADC çözünürlüğü | 16-bit | Hassasiyet gereksinimi |
| ESD dayanımı (pyro) | 25 kV HBM | MIL-STD-331C |
| Bağlama direnci | < 2.5 mΩ | MIL-B-5087B |
| Batarya tipi | Li-Ion | Enerji yoğunluğu |
| Güç geçiş süresi | < 1 ms | Hot-swap gereksinimi |
| BITE testi süresi | < 30 saniye | Operasyonel gereksinim |

---

### 🔌 Konektör Listesi Özeti / Connector Summary

| Konektör | Fonksiyon | Tip | Pin |
|---|---|---|---|
| J1 | 28V DC Güç | MIL-DTL-38999 | 4 |
| J2 | RS-485/RS-232 | MIL-DTL-38999 | 15 |
| J3 | Ethernet | M12 D-kod | 8 |
| J4 | Analog Sensörler | MIL-DTL-38999 | 51+ |
| J5 | RF TX (S-band) | TNC / SMA | koaks |
| J6 | RF FTS (UHF) | TNC / BNC | koaks |
| J7 | Pyrotechnic | MIL-DTL-38999 ESD | 10 |
| J8 | Test/Status | D-Sub 15 | 15 |
| J9 | Umbilikal | MIL-DTL-38999 breakaway | 25-50 |
| GND | Topraklama | M6 civata | — |

---

### 🔤 Kısaltmalar Tablosu / Abbreviations Table

| Kısaltma | Açılım TR | Açılım EN |
|---|---|---|
| TEFTS | Telemetri, Enkoder ve Uçuş Sonlandırma Sistemi | Telemetry, Encoder and Flight Termination System |
| BITE | Dahili Test Ekipmanı | Built-In Test Equipment |
| PCM | Darbe Kodu Modülasyonu | Pulse Code Modulation |
| FTS | Uçuş Sonlandırma Sistemi | Flight Termination System |
| ADC | Analog-Dijital Dönüştürücü | Analog-to-Digital Converter |
| FPGA | Saha Programlanabilir Kapı Dizisi | Field Programmable Gate Array |
| EMI | Elektromanyetik Girişim | Electromagnetic Interference |
| EMC | Elektromanyetik Uyumluluk | Electromagnetic Compatibility |
| ESD | Elektrostatik Deşarj | Electrostatic Discharge |
| PMU | Güç Yönetim Birimi | Power Management Unit |
| BMS | Batarya Yönetim Sistemi | Battery Management System |
| IRIG | Menzil Araçları Grubu | Inter-Range Instrumentation Group |
| MIL-STD | Askeri Standart | Military Standard |
| FMEA | Arıza Modu ve Etkileri Analizi | Failure Mode and Effects Analysis |
| PSD | Güç Spektral Yoğunluğu | Power Spectral Density |
| CJC | Soğuk Kavşak Kompanzasyonu | Cold Junction Compensation |
| TDM | Zaman Bölmeli Çoğullama | Time Division Multiplexing |
| VSWR | Voltaj Durma Dalgası Oranı | Voltage Standing Wave Ratio |
| TVS | Transient Voltaj Bastırıcı | Transient Voltage Suppressor |
| LVDS | Düşük Voltajlı Diferansiyel Sinyal | Low Voltage Differential Signaling |
| SOQPSK | — | Staggered Offset Quadrature Phase-Shift Keying |
| TMR | Üçlü Modüler Yedeklilik | Triple Modular Redundancy |
| RSO | Menzil Güvenlik Subayı | Range Safety Officer |
| HBM | İnsan Vücut Modeli | Human Body Model |
| IEPE | Dahili Elektronikli Piezoelektrik | Integrated Electronics Piezoelectric |
| ICP | Entegre Devre Piezoelektrik | Integrated Circuit Piezoelectric |
| RTD | Direnç Sıcaklık Dedektörü | Resistance Temperature Detector |
| NTC | Negatif Sıcaklık Katsayısı | Negative Temperature Coefficient |
| LVDT | Doğrusal Değişken Diferansiyel Transformatör | Linear Variable Differential Transformer |
| RVDT | Döner Değişken Diferansiyel Transformatör | Rotary Variable Differential Transformer |
| MEMS | Mikro Elektro-Mekanik Sistemler | Micro-Electro-Mechanical Systems |
| BPF | Bant Geçiren Filtre | Band-Pass Filter |
| LNA | Düşük Gürültülü Yükseltici | Low Noise Amplifier |
| SOC | Şarj Durumu | State of Charge |
| SOH | Sağlık Durumu | State of Health |
| CRC | Döngüsel Artıklık Kontrolü | Cyclic Redundancy Check |
| RPN | Risk Öncelik Numarası | Risk Priority Number |
| FTA | Hata Ağacı Analizi | Fault Tree Analysis |

---

## 📝 Sunum İpuçları / Presentation Tips

### ⏱️ 20 Dakika Sunum Planı / 20-Minute Presentation Plan

```
Dakika 0-2:   Giriş — TEFTS nedir, neden gerekli?
Dakika 2-4:   Kritik Gereksinimler (tablo formatında)
Dakika 4-6:   Fonksiyonlar ve Operasyon Sırası (State Machine diyagramı)
Dakika 6-8:   Dış Elektriksel Arayüzler (konektör tablosu)
Dakika 8-11:  İç Topoloji (blok diyagram)
Dakika 11-13: Olası Sensör Tipleri (kategori tablosu)
Dakika 13-17: İlgili Standartlar (özet tablo)
Dakika 17-19: Varsayımlar ve Gerekçeler
Dakika 19-20: Özet ve Sonuç

Minute 0-2:   Introduction — What is TEFTS, why needed?
Minute 2-4:   Critical Requirements (table format)
Minute 4-6:   Functions and Operation Sequence (State Machine diagram)
Minute 6-8:   Outer Electrical Interfaces (connector table)
Minute 8-11:  Internal Topology (block diagram)
Minute 11-13: Possible Sensor Types (category table)
Minute 13-17: Applicable Standards (summary table)
Minute 17-19: Assumptions and Justifications
Minute 19-20: Summary and Conclusion
```

### 💡 Önemli Mesajlar / Key Messages

1. **TEFTS güvenlik-kritik bir sistemdir** — her tasarım kararı güvenlik odaklı
2. **Standart uyumluluk zorunludur** — IRIG-106, IRIG-313, MIL-STD-461G, MIL-STD-810H
3. **Yedeklilik ve tek hata toleransı** — özellikle FTS için
4. **Güç geçişi kesintisiz olmalıdır** — hot-swap mekanizması kritik
5. **EMI/ESD yönetimi** — piroteknik devreler özellikle hassas

---

*Bu döküman, TEFTS sunum hazırlığı için kapsamlı bir referans kaynağıdır.*  
*This document is a comprehensive reference source for TEFTS presentation preparation.*

---

**Son Güncelleme / Last Updated:** 2024  
**Versiyon / Version:** 1.0  
**Hazırlayan / Prepared for:** Elektrik-Elektronik Mühendisi Sunum Hazırlığı / EE Engineer Presentation Preparation
