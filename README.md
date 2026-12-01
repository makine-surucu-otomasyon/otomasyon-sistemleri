# Otomasyon Sistemleri

PLC programlama, HMI tasarımı, SCADA kurulumu ve endüstriyel ağ protokolleri hakkında kod örnekleri ve uygulama şablonları.

**Canlı Site:** [makine-surucu-otomasyon.github.io/otomasyon-sistemleri](https://makine-surucu-otomasyon.github.io/otomasyon-sistemleri)

---

## İçindekiler

- [PLC Programlama](#plc-programlama)
- [HMI Tasarımı](#hmi-tasarımı)
- [SCADA Sistemleri](#scada-sistemleri)
- [İletişim Protokolleri](#iletişim-protokolleri)
- [Sensörler ve Aktüatörler](#sensörler-ve-aktüatörler)
- [Proje Örnekleri](#proje-örnekleri)

---

## PLC Programlama

PLC (Programmable Logic Controller), endüstriyel makinelerin ve süreçlerin kontrolünde kullanılan özel bilgisayarlardır.

### Desteklenen Platformlar

| Platform | Yazılım | Dil | Fiyat |
|---|---|---|---|
| Siemens S7-300/400 | STEP 7 | LAD, FBD, STL, SCL | Ücretli |
| Siemens S7-1200/1500 | TIA Portal | LAD, FBD, STL, SCL, GRAPH | Ücretli |
| Allen Bradley | Studio 5000 | LAD, FBD, ST, SFC | Ücretli |
| Mitsubishi FX | GX Works3 | LAD, FBD, ST, IL | Ücretli |
| Omron CP/CJ | CX-Programmer | LAD, ST, SFC | Ücretli |
| Codesys | Codesys V3 | Tüm IEC 61131-3 | Ücretsiz (bazı) |
| OpenPLC | OpenPLC Runtime | LAD, ST, IL | Ücretsiz |

### Ladder Logic Örnek — Motor Start/Stop

```
|----[ ]----[/]----( )-----|
  Start   Stop    Coil(M1)

|----[ ]----------------|
  M1 (self-hold)
```

### Structured Text Örnek — PID Kontrolü

```pascal
PROGRAM PID_Control
VAR
    fSetpoint  : REAL := 100.0;
    fActual    : REAL;
    fOutput    : REAL;
    fError     : REAL;
    fIntegral  : REAL := 0.0;
    Kp         : REAL := 1.5;
    Ki         : REAL := 0.3;
    tCycle     : REAL := 0.1;
END_VAR

fError    := fSetpoint - fActual;
fIntegral := fIntegral + fError * tCycle;
fOutput   := Kp * fError + Ki * fIntegral;

IF fOutput > 100.0 THEN fOutput := 100.0; END_IF;
IF fOutput < 0.0   THEN fOutput := 0.0;   END_IF;
```

---

## HMI Tasarımı

HMI (Human Machine Interface), operatörlerin makineyle etkileşim kurduğu dokunmatik ekran veya panel bilgisayarlardır.

### Popüler HMI Markaları

| Marka | Seri | Ekran | Yazılım |
|---|---|---|---|
| Siemens | SIMATIC KTP | 4–15 inç | WinCC |
| Weintek | MT8000 | 4–21 inç | EasyBuilder Pro |
| Proface | GP4000 | 5–15 inç | GP-Pro EX |
| Delta | DOP-B | 4–15 inç | DOPSoft |
| Kinco | MT4000 | 4–15 inç | Kinco HMIware |

### Tasarım İlkeleri

1. Ana ekran: Makine genel görünümü ve kritik değerler
2. Alarm ekranı: Aktif alarmlar, geçmiş, onay durumu
3. Parametre ekranı: Ayarlar, şifreli erişim
4. Trend ekranı: Gerçek zamanlı ve geçmiş grafikler
5. Bakım ekranı: Çalışma saatleri, bakım planı

---

## SCADA Sistemleri

SCADA (Supervisory Control and Data Acquisition), birden fazla PLC veya RTU'yu izleyip kontrol eden üst seviye sistemdir.

### Popüler SCADA Yazılımları

| Yazılım | Platform | Lisans | Özellik |
|---|---|---|---|
| Wonderware InTouch | Windows | Ücretli | Endüstri standardı |
| Ignition (Inductive) | Çapraz platform | Ücretli | Web tabanlı |
| Zenon | Windows | Ücretli | Enerji sektörü |
| ScadaBR | Web | Ücretsiz | Açık kaynak |
| OpenSCADA | Linux | Ücretsiz | Açık kaynak |
| Node-RED | Çapraz platform | Ücretsiz | IoT/SCADA |

### Python ile Basit SCADA

```python
import pymodbus
from pymodbus.client import ModbusTcpClient
import time

client = ModbusTcpClient('192.168.1.10', port=502)
client.connect()

while True:
    result = client.read_holding_registers(0, 10, slave=1)
    if not result.isError():
        print(f"Register 0: " + str(result.registers[0]))
        print(f"Sicaklik: " + str(result.registers[1] / 10.0) + " C")
    time.sleep(1)

client.close()
```

---

## İletişim Protokolleri

### Endüstriyel Protokol Karşılaştırması

| Protokol | Hız | Mesafe | Kullanım |
|---|---|---|---|
| Modbus RTU | 115.2 kbps | 1200 m | PLC-VFD, sensörler |
| Modbus TCP | 100 Mbps | Ethernet | Fabrika ağı |
| Profibus DP | 12 Mbps | 100 m | Siemens sistemi |
| Profinet | 100 Mbps | Ethernet | Siemens modern |
| EtherNet/IP | 100 Mbps | Ethernet | Allen Bradley |
| CANopen | 1 Mbps | 40 m | Makine içi |
| DeviceNet | 500 kbps | 100 m | Allen Bradley |
| OPC UA | Ethernet | — | IoT, üst sistem |

### Modbus RTU Bağlantısı (Python)

```python
from pymodbus.client import ModbusSerialClient

client = ModbusSerialClient(
    port='COM3',
    baudrate=9600,
    bytesize=8,
    parity='N',
    stopbits=1
)

client.connect()

# VFD frekans oku (register 1)
result = client.read_holding_registers(address=1, count=1, slave=1)
frekans = result.registers[0] / 100.0
print(f"Frekans: {frekans} Hz")

# VFD frekans yaz (5000 = 50.00 Hz)
client.write_register(address=1, value=5000, slave=1)
```

---

## Sensörler ve Aktüatörler

### Sensör Türleri

| Tür | Çalışma Prensibi | Kullanım |
|---|---|---|
| Endüktif | Manyetik alan | Metal algılama, konum |
| Kapasitif | Elektrostatik | Her malzeme algılama |
| Fotoelektrik | Işık kesmesi | Uzun mesafe, sayma |
| Ultrasonik | Ses yansıması | Mesafe, seviye |
| Lazer | Işık noktası | Hassas konum |
| PT100 | Direnç değişimi | Sıcaklık (-200/+850 C) |
| Termokupl | Seebeck etkisi | Yüksek sıcaklık |
| Basınç | Piezo/direnç | Hidrolik, pnömatik |
| Enkoder | Optik/manyetik | Hız, konum, açı |

---

## Proje Örnekleri

### Konveyör Sistemi Kontrolü

```
Sensör1 (Ürün geldi) ─── PLC ─── Motor (Konveyör)
                           |
                      HMI (İzleme)
                           |
                      SCADA (Raporlama)
```

**Temel I/O:**
- DI: Start, Stop, E-stop, Sensör1, Sensör2, Motor termiği
- DO: Motor kontaktör, uyarı lambası, buzzer
- AI: Motor akım trafosu
- AO: VFD frekans referansı

---

## Katkıda Bulunun

Kod örneği veya proje şablonu eklemek için:

1. Repoyu fork'layın
2. `examples/` klasörüne ekleyin
3. Pull request gönderin

---

## İletişim

GitHub: [makine-surucu-otomasyon](https://github.com/makine-surucu-otomasyon)
Site: [makine-surucu-otomasyon.github.io](https://makine-surucu-otomasyon.github.io)

---

Lisans: MIT
