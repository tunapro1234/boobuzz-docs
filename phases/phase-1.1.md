# Faz 1.1 — Dört katman, otonom, rijit cisim sim, mekanizma seam'i

**Dönem:** 16–25 Eylül 2026 · **Dallar:** `dev-phase-1.1`, ardından `dev-phase-1.1-a`
(robot-code, sim-server, docs)

Belgeler:
- Tasarım: [`phase-1.1/design-spec.md`](phase-1.1/design-spec.md) (sonundaki *Revisions* ile)
- İstek akışı ve kataloğu: [`request-flow.md`](phase-1.1/request-flow.md),
  [`request-catalog.md`](phase-1.1/request-catalog.md), teleop haritası:
  [`teleop-map.md`](phase-1.1/teleop-map.md)
- 1.1-a spec paketi: [`phase-1.1-a/specs/`](phase-1.1-a/specs/README.md), donanım profili:
  [`hardware-profile-v0.md`](phase-1.1-a/hardware-profile-v0.md), güncel yapı:
  [`current-architecture.md`](phase-1.1-a/current-architecture.md)
- ADR'ler: [`adr-device-seam-v2.md`](phase-1.1-a/adr-device-seam-v2.md) (proto 2),
  [`adr-analog-seam-v3.md`](phase-1.1-a/adr-analog-seam-v3.md) (proto 3)
- Mimari referans: [`../architecture/architecture.md`](../architecture/architecture.md)

## Ne yapıldı

**1.1 — çekirdek yapı**
- `:core` içinde dört katman: **HAL / Subsystem / Logic / Controller** + `contract` DTO'ları;
  izin verilen import yönleri `DependencyTest` ile mekanik olarak kilitli.
- Tek derleme-zamanı konfigürasyon kaynağı: `RobotConstants.java` (Python aynı dosyayı okur;
  runtime YAML kaldırıldı).
- Subsystem katmanı (`IDrive`, `IShooter`, `IIntake`, `ITurret`; Pedro sürüşü, shooter/intake/
  turret stub'ları) ve iki engine: kablolama-yalnız `direct` ve `cplx1` (`MotionLogic`,
  `TurretLogic`, `ShooterLogic`). Engine değişimi `RobotLoop` sınırında.
- `Intent` yerine `RequestBatch` (stream + request + cancel); `RequestStatus` bir tick gecikmeli.
- `AutoController` + fluent `AutoBuilder`; altı otonom rutin veri olarak: Far Zone 6,
  Goal Side 9, Goal Side 9 Gate (Blue/Red).
- Debug seam'leri: katman sınırlarında `DebugTap`, deterministik bag kaydı ve replay,
  asenkron `SocketController`.
- Sim: tek `PhysicsBackend` arayüzü arkasında **pymunk** (varsayılan), **PyBullet** ve
  kinematik backend; açılı duvar teması; `step.events`; çok robotlu ortak dünya (lockstep).

**1.1-a — mekanizma seam'i**
- Donanım profili: tek shooter (iki motor), tek hood (iki zıt konum servosu), tek turret
  (iki CR servo), tek intake ve tek feeder motoru, dört mecanum motoru.
- **Proto 2** (cihaz seam'i): `motors` (DC + CR) ve `servos` (konum) olmak üzere iki map,
  eksik konum servosu = tut, `reset.proto`/`ready.proto` pazarlığı, `ROBOT_MASS_KG` zorunlu.
- **Proto 3** (analog seam): turret analog sensörü telde; aralık dışı ve sonlu olmayan
  değerler geçerli veri olarak taşınır, HAL tek kod yolunda geçersiz sayar.
- Mekanizma kodu: `PowerIntake`, pulse feeder (350 ms pulse + 100 ms bekleme), iki motorlu
  flywheel, hood eşlemesi, turret; sabit preset ile atış (cplx1).

## Bitti tanımı

- Altı otonom rutin ve `test-line` iki engine ile üç backend'de simde sonuna kadar koşar;
  pinpoint–truth farkı ≤ 0.15 in ve ≤ 0.3°.
- Aynı seed ⇒ aynı süreçte ve ayrı süreçte bit-bit aynı sonuç; bag kaydı replay'de birebir.
- A temel çizgisi: A-drive hedefe .5 in / 1° içinde `DONE`, A-cancel sıfır teker çıkışıyla biter.
- B01 cihaz seam'i robot-code ↔ sim-server iki yönde de aynı sözleşmeyi uygular.

## Sonuç

- **42/42 kabul satırı geçti** (6 rutin + `test-line` × 2 engine × 3 backend); en büyük hata
  Δxy = 0.139 in, |Δh| = 0.229°. İki robotlu lockstep, pymunk/kinematik determinizm ve
  3.001 satırlık bag replay'i birebir.
- Temel çizgi `p11a-baseline-v1`: 127 core + 11 sim Java testi, 93 Python testi yeşil;
  A-drive ve A-cancel kapıları geçti; tekrarlar byte düzeyinde aynı.
- B01 proto 2 seam'i iki yönde **PASS** (pazarlık, iki map, proto 1 uyumluluğu, sıfır
  doldurma, konum tutma/reset, paylaşılan `shooterLeft` rolleri, tüm backend'ler).
- Düzeltmeler: GOTO/PATH sonrası son pozu tutma (A-drive hatası 0.54 in → 0.04 in),
  `SocketController` request'leri bir kez tüketir, hood_left yönü `FORWARD` (çift ters
  çevirme giderildi), flywheel hız okuması kaybında iki motor da 0 güç.

## Açık kalanlar

- Hiçbir sonuç fiziksel robotta doğrulanmadı (Control Hub zamanlaması, Pinpoint ofsetleri,
  mekanizmalar). Etiketler: unit-tested / sim-integrated / Android-built; hardware-validated yok.
- Pymunk sahasında zemin sürtünmesi yok; itilen top duvara kadar hızını korur.
- STUB/kapısız `direct` spin-up'ta zaman aşımı yok.
- Sonraki adımlar (spec 04–10): mesafeye göre atış çözümü, Vision-A/B, menzil sensörü,
  oyun modeli; öğrenme koşusu yok.
