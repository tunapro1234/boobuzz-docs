# Faz 0–1 — İskelet, katmanlar, Pedro ve sim fiziği

**Dönem:** 14–16 Eylül 2026 · **Dal:** `dev-phase-1` (robot-code, sim-server)
Tasarım notu: [`phase-1/faz1-katman-plani.md`](phase-1/faz1-katman-plani.md) ·
Mimari: [`../mimari.md`](../mimari.md) · Protokol: [`../protokol.md`](../protokol.md)

## Ne yapıldı

**Faz 0 — İskelet** (robot-code `17c8cc3`)
- `:core` (saf Java) / `TeamCode` / `:sim` Gradle modülleri. `:core` içinde FTC SDK
  importu build'i kırar (`sdk-guard`, kanaryayla doğrulandı).
- `Hal`, `RobotState`, `RobotAction`, `Controller`, `RobotEngine` arayüzleri; beş satırlık
  tick döngüsü; `NullProbe`.
- Java ↔ Python soket protokolü (lockstep, motor seviyesi) ve ilk sürülebilir engine
  (`C1DriveEngine` + `GamepadController`, field-oriented dönüşüm L3'te).

**Faz 1 — Katmanlar + Pedro + gerçek sim fiziği**
- Katmanlar `TeamCode/` içinde görünür dizinler: `TeamCode/core/` (`hal/`, `contract/`,
  `logic/`, `controller/`) ve `teamcode/hal/` (`RealHal`, `Hardware`), `teamcode/opmode/`.
  SDK guard sourceSet tabanlı. İlk `RealHal` implementasyonu yazıldı.
- **Pedro Pathing 3.0 HAL'in üstünde:** `HalLocalizer` (Pinpoint pozu, çerçeve
  dönüşümü yok) ve `HalDrivetrain` (donanıma yazmaz, `RobotAction` üretir). Böylece aynı
  `:core` bytecode'u simde ve robotta koşar. `Drive.GoTo` → `hold(Pose)`,
  `Drive.FollowPath` → `PathRegistry` + `follow(Path)`; `Drive.Manual` C1 ile bit-bit aynı.
- **Sim fiziği (sim-server):** güç → voltaj → `kS`/`kV` → teker hızı elektriksel motor
  modeli (batarya 12 V, τ = 0.1 s), `pos` + roller açılarından gerçek mecanum ters
  kinematiği, başlangıç kalibrasyonu (`strafe_eff` 0.7346, sıfır güçte yavaşlama
  36.17 / 85.98 in/s²). Teker verimleri 1.0 ve `free_rpm` türetilmiş değer — robotta
  yeniden ölçülecek. Üstten saha görünümü, ittifak kenarları (kırmızı x=0, mavi x=144).

## Bitti tanımı

Katmanlar TeamCode'da kurulu; subsystem/controller mekanizması doğru; Pedro çalışıyor;
dört tekerin motor güçleri elektriksel olarak, mecanum hareketi gerçek kinematikle
simüle ediliyor; kalibrasyon değerleri uygulanmış ya da "varsayılan, ölçülmedi" diye
işaretlenmiş.

## Sonuç

- 47/47 test yeşil, SDK guard geçti.
- `test-line` entegrasyon koşusu (72,72,0) → (120,72,0), dt 20 ms, seed 1: kabul bandına
  **68. adımda (1.36 s)** girdi; son truth `(120.003, 71.956, 0.0001)`. İki koşu
  bit-bit aynı.
- Review düzeltmeleri: `setPose` sonrası `twist()` dönüşü, doygun tabanda `maxScaling`,
  `reset()` heading sarma, kullanılmayan kütle sabiti silindi.

## Açık kalanlar

- Robotta koşmadı; simde ve gerçekte aynı yolu koşturup sapmayı ölçmek robot gelince.
- `test-turn` gerçek bir dönüş yolu değil (Pedro 3.0 sıfır uzunluklu `Line` kabul etmiyor).
- Pedro `Drivetrain` arayüzünde voltaj telafisi girdisi yok; `RobotState.voltage` kullanılmıyor.
- `Drive.GoTo` `constraints` alanı uygulanmıyor. `Drive.Velocity` (kapalı çevrim) yok.
