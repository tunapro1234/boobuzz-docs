# CHANGELOG — BOOBUZZ 2026-27

Gün bazlı kayıt. Her günün altında repo bazlı değişiklikler ve commit hash'leri
yazılıdır. En yeni gün üstte. Repolar: `robot-code` (Java), `sim-server` (Python),
`docs` (bu depo).

> **Hash notu.** Aşağıdaki commit hash'leri ve dal adları geliştirme sırasındaki
> çalışma dallarına aittir. Yayınlanan depolar tek bir başlangıç commit'iyle açıldı;
> bu hash'ler orada yer almaz, kayıt ne yapıldığını anlatmak için tutulur.

---

## 2026-09-25 — Analog seam v3, atış kuralları ve spec düzeltmeleri

### docs

- **ADR analog-seam-v3 ek kararı.** Sim, B09 B-fault için arızalı turret sensörünü
  modelleyemiyordu: telde eksik ya da aralık dışı analog değer protokol hatasıydı.
  Artık aralık dışı ve `NaN`/`Infinity` değerler tel üzerinde serbest; HAL bu değeri
  atlar, tüketici geçersiz görür. SimHal ve RealHal aynı core metodunu kullanır.
  Anahtarın hiç gelmemesi, `null` ya da tanımsız anahtar hâlâ protokol hatası: gerçek
  donanım kopuk sensörde bile bir değer döndürdüğü için eksik alan ancak bir bug'dan
  gelebilir. Sim hook'u anahtarı düşürmek yerine `NaN` gönderir.
- **Flywheel hız okuması kaybı.** Başlamış pulse süresini tamamlar, yeni pulse
  başlamaz. Hız okuması yoksa `FlywheelShooter` iki motora da 0 güç verir: kapalı
  döngüde controller sıfırlanır, açık döngü "no speed reading: never drive" kuralıyla
  0'a düşer. Testler: `FlywheelShooterTest.missingOrNonFiniteVelocityZeroesBothAndClearsReady`,
  `openLoopNeverDrivesAgainstMeasuredRotation`.
- **STOP_SHOOTING ve sıcak flywheel (spec 03 B08).** Tamamlanan SHOOT flywheel'i
  dönmeye devam ettirir; RT basılı tutulurken ardışık tek atışlar arasında yeniden
  spin-up olmasın diye. Flywheel'i yalnız STOP_SHOOTING, CANCEL_ALL ya da jam clear
  durdurur. RT bırakıldığında (düşen kenar) STOP_SHOOTING gönderilir; o an pulse
  sürüyorsa önce biter. Auto rutinleri de sonda STOP_SHOOTING gönderir.
- **Turret açılış sınırı (spec 03 B08).** Turret açılışı bir kalibrasyon penceresi
  içinde bitmezse prepare timeout yine de başlar. Sınır `SHOT_TURRET_STARTUP_BOUND_MS`
  = (full-trust + fade-out) × 1000 = 2000 ms; türetilmiş değerdir, kodda literal
  yazılmaz. Hiç başlamayan turret atışı en fazla 2000 + 3000 ms sonra fail eder.
- **CANCEL_ALL:** turret'i kapatır, hood tekrar komutlanmaz ve son konumunda kalır
  (robot-code `597df71`). Direct preset atışları cplx1 kapılarıyla hizalandı
  (`c1756cd`, `c6db9ee`); 100 ms post-pulse bekleme ortak `PulseFeeder`'a taşınıyor.
- **Drive end hold (spec 00).** GOTO/PATH/TURN_TO `DONE` sonrası iki engine de son
  pozu tutar. Pedro `DONE` raporladıktan sonra sürüş durunca robot hedefi ~2.5 in
  geçip kayıyordu. Hold'u yalnız yeni drive request, manual drive, o id'nin cancel'ı,
  CANCEL_ALL ve RESET_POSE bitirir. robot-code `590b98e`; A-drive hatası 0.54 in → 0.04 in.
- **SocketController tek teslim (R4.5).** Manual-drive seviyesi her tick taşınır,
  request/cancel batch başına bir kez tüketilir (yeniden teslim yok). robot-code
  `7174d77`; `SocketAgentIntegrationTest` öncesi 2/10, sonrası 0/10 hata. Port
  yarışı `fd2956b`, `dbad850` ile kapandı.
- **B09 B-collect-feed nectar (54,78) → (54,84).** 18 in robot y=72 hattında y63..81'i
  süpürüyor; (54,78) gövdeyle temas ediyordu. 84, seed 42 ±.1 için marj. Pymunk
  sahasında zemin sürtünmesi yok (sim sınırlaması).
- **Drive zero-power FLOAT (spec 02, hardware-profile-v0).** Pedro'da `Mecanum`
  constructor `setMotorsToFloat` çağırır, `breakFollowing` FLOAT kullanır ve
  `startTeleopDrive` yalnız `useBrakeModeInTeleOp=true` ise BRAKE yapar. Kod FLOAT;
  spec metni buna göre düzeltildi.
- **B05 reset metni (spec 03).** >50 RPM hedef değişimi yalnız hazırlık bayrağını ve
  sayacını sıfırlar; integral ve önceki hata yalnız disable'da sıfırlanır
  (robot-code `393dbc1`). Tuning değişiminde ve sensör kaybında tam reset güvenlik
  eklemesi olarak işaretlendi.
- **hood_left yönü (spec 02 B01, ADR device-seam-v2).** `REVERSE` ile `1-u` pozisyon
  eşlemesi birlikte sol servoyu iki kez ters çeviriyordu. Doğrusu: hood_left `FORWARD`,
  ters çevirme profildeki eşlemede, init'te servo hareketi yok; `initialPos` yalnız
  simülatörün tuttuğu değer (`cb5779c`). Hata simde görünmedi çünkü o anda simde hood'u
  fiziksel açıya çeviren model yoktu. sim-server `77bf256` SDK semantiğini (pozisyon
  clip → REVERSE `1-p`; CR negate → clip) tek yerde topladı ve hatalı profili koşturan
  regresyon testini ekledi (hood 45° yerine 25°'de kalır, profil yüklenirken reddedilir).

---

## 2026-09-17/18 — Faz 1.1-a: spec paketi, donanım profili, proto 2

### docs — `dev-phase-1.1-a`

- Spec paketi v2.2 (`phases/phase-1.1-a/specs/`), donanım profili
  (`hardware-profile-v0.md`) ve ADR device-seam-v2: proto 2 pazarlığı, `motors`/`servos`
  iki map, eksik konum servosu = tut, `ROBOT_MASS_KG` zorunlu, typed record'lar
  (`DcDevice`, `CrServo`, `PosServo`; docs `2a83507`).
- Temel çizgi etiketi `p11a-baseline-v1`: 127 core + 11 sim Java testi, 93 Python
  testi; A-drive/A-cancel kapıları geçti.
- B01 cihaz seam'i robot-code ↔ sim-server iki yönde PASS (Java `constantsHash`
  artık `ROBOT_MASS_KG`'yi de kapsar, robot-code `18b1d62`).

---

## 2026-09-16 — Faz 1.1 açıldı; R3 sözleşmesi ve çift fizik backend'i

Bu bölümdeki commitler gün içindeki `dev-phase-1` tabanından açılan
`dev-phase-1.1` çalışmasını da kapsar.

- Robot kodu ve yorumları `8c23e15`, sim kodu ve testleri `2a6165e` ile
  İngilizceye çevrildi. Faz 1.1 spec metinleri İngilizce.

### robot-code — `dev-phase-1.1`

`dev-phase-1` üzerindeki RobotConstants tabanı `656f166` ile sabitlendi; konfigürasyon
artık YAML değil derleme-zamanı Java sabitleri.

- `89d7277` DTO'ları `contract` paketine taşıdı.
- `1b68195` subsystem katmanını ve Pedro sürüşünü ekledi.
- `6e77340` direct ve subsystem-backed engine seçimini bağladı.
- `3d42b41` subsystem olaylarını simülasyon sınırında serileştirdi.
- `f9bec30` core katman bağımlılık yönünü korudu; `9795f38` stub/direct akışını
  test etti.
- `454e876` gamepad DTO'larını sözleşmeye aldı; `01db267` ve `384fc3f`
  otonom istek akışını genişletip yürüttü.
- `6bb87e5` `AutoController`/fluent builder'ı, `5ad15fd` altı otonom rutinin verisini
  (Far Zone 6, Goal Side 9, Goal Side 9 Gate; Blue/Red), `900dba9` sim ve FTC
  girişlerini ekledi. Altı rutin chassis-only olarak simde koşuyor.
- `9e4b776` Pedro sınırında sonlu motor gücü korumasını ekledi; `87db6cd`
  doğrusal heading yönünü korudu; `2573880` sonlu güç sınır testlerini ekledi.
- `5defadf` R3.1 isim ağacını uyguladı: `IHal`, `IRobotEngine`, `IController`,
  `cplx1`, `direct`, `teleop` ve `opmodes` paket adları.

### sim-server — `dev-phase-1.1`

- `5cc95cf` Python okuyucuyu robot-code'daki `RobotConstants.java` dosyasına
  bağladı; mekanizma YAML'ı artık kaynak değil.
- `461d6a9` backend arayüzü ve kinematik backend'i, `9fe12df` Pymunk rijit
  cisim backend'ini, `cbb0f07` duvar kayması ve determinizm testlerini ekledi.
- `5e02ea9` sim adımlarındaki olayları kaydetti; `d753cd8` viewer uyumunu
  backend seçimine taşıdı.
- `e260e02` deterministik PyBullet backend'ini, `fd364c8` yerel PyBullet GUI
  modunu, `486a8d2` iki backend'i birlikte test etmeyi ekledi; `1f23b37`
  robot kütlesini backend testlerine açtı.
- `9423f12` sanal ortam komutlarını README'ye yazdı.
- `8af8281` tick 147'de 10× encoder uyuşmazlığıyla görünen NaN zincirini, encoder
  entegrasyonunu doğrudan motor teker hızlarına bağlayarak düzeltti. Robot tarafındaki
  `9e4b776` sonlu-güç guard'ı bunun bağımsız güvenlik katmanıdır.

### R3 completion — robot-code `dev-phase-1.1`

- `09f7d71` replaced `Intent` with `RequestBatch`.
- `3dd773f` split the direct request map from `DirectEngine`.
- `3f44c75` added the turret contract and stub.
- `1622a27` added the `cplx1` motion, turret, and shooter logic modules.
- `a4a42a6` added the button map and teleop sequences.
- `f185ce1` moved engine switching to the `RobotLoop` boundary.
- `d4226eb` documented the core architecture in robot-code.

### R4 debug seams — robot-code `dev-phase-1.1`

- `c80e4ff` published HAL, subsystem, and logic seam records from the loop.
- `023c273` added deterministic seam bagging; `ad7307c` moved serialization and
  bag I/O off the loop thread.
- `c1921b4` added deterministic bag replay; `0fead81` added the asynchronous
  feedback/command `SocketController`.
- `33ace3f` added the tap and drive command-line tools and real-robot debugging
  notes.

### R5 review fixes and follow-ups — robot-code `dev-phase-1.1`

- `aca0f19` selected the recorded initial sensor state (later corrected by
  `8329676`, which gives the bag header pose precedence).
- `20f3812` yielded the FTC loop; `4f0b38f` made `RESET_POSE` a consumer path.
- `3775131` aligned SHOOT RPM semantics; `5ef4a18` zeroed stale output on an
  engine handoff; `8c11fb7` quiesced the turret during cancel-all.
- `658c3d4` routed per-request shooter cancellation; `ef039a5` cancelled all
  sequence-owned work on manual takeover; `164619d` made attached requests
  completion barriers.
- `1620e33` fixed axis-aligned velocity interpolation; `2fa9655` forwarded
  switch statuses and rejected malformed switches; `3e7ab31` removed the
  unreachable `ACCEPTED` status; `4e8f5fe` validated path constraints.
- `4151143` added R3 safety integration coverage.
- `5fbc7c1` granted Android network permission; `46bf2ba` added per-client
  bounded tap queues; `826b83e` kept drop metadata out of the three-seam bag.
- `8bf55f7` made socket timeout cancel active work; `68aeace` rejected malformed
  batches without refreshing the watchdog; `99d1551` closed tap/socket threads
  during opmode shutdown.
- `2094bc0` removed APIs newer than Android minSdk 24; `3c52351` added bounded
  feedback queues for socket clients.
- `8329676` fixed replay reset-pose precedence; `7a7cbfb` added seeded,
  bit-equal simulator replay; `ed28303` separated intake ownership from terminal
  status IDs; `8e3fa97` added direct-engine, SDK-shaped cadence, and bag-shutdown
  coverage; `2a649b4` made bag path failures synchronous; `907c31a` replaced
  remaining Java 9 collection factories for minSdk compatibility.

### S3 and simulator follow-ups — sim-server `dev-phase-1.1`

- `6dfabff` added multi-robot contact and determinism tests; `238e91d` added
  viewer robot selection; `76db5f4` added the two-robot convenience runner.
- `b083b92` added `back` and `start` gamepad fields.
- Simulator hardening: non-blocking tap reader and HUD/bag tools (`c8ff50e`,
  `3ef567c`, `49c1330`, `05a367b`), protocol and lockstep validation/timeouts
  (`37d45b7`, `0a348c6`, `e3eee77`), reset epochs (`d9b3320`), strict seam groups
  and tap-drop metadata (`c16b676`, `d81c138`), numeric event and servo validation
  (`f501507`, `f6666b0`), reconnect backoff (`bfa9c29`), and the demo launcher
  (`518bf9c`).

### docs

- `2203d83` Faz 1.1 design spec; `73104b0` R3 isimlendirme/ağaç, `Request` +
  `RequestStream`, logic modülleri ve altı akış diyagramı.
- `d1d009c` S3 ve R4 design-spec revizyonları; `8512985` `protokol.md`'ye
  `back`/`start` alanları.
- `9a9c9c2`, `b3df1ae`, `8a97ddb` mimari PDF hattı (gerçek TeX ile diyagram
  render'ı, Mermaid kaynağı belgede kalır); `979c891` R3 mimari taslağı.
- `0fd851b` teleop haritası, `c67e172` istek kataloğu.
- `fed3467` düz metin mimariyi diyagram öncelikli referansla değiştirdi
  (18 sayfa PDF, 23 diyagram).

---

## 2026-09-15 — Faz 0 kapandı, Faz 1 açıldı; Pedro oturdu, sim fiziği gerçekleşti

Özet: [`phases/phase-1.md`](phases/phase-1.md).

### robot-code (Java)

**Faz 0 kapanışı** — `stable` @ `17c8cc3`
- `17c8cc3` Faz 0: `:core` / `:sim` modül bölünmesi ve C1 sim köprüsü
  - `:core` saf Java, FTC SDK importu build'i kırıyor (guard kanaryayla doğrulandı)
  - 31 test yeşil; `SimMain` gerçek Python sunucusuna karşı 500 adım, aynı seed
    iki koşuda **bit-bit aynı** sonuç
- `567667f` Field-oriented sürüş: stick saha çerçevesinde, dönüşüm L3'te biter
- `c9907c9` `SimMain`: viewer kapanınca temiz çıkış, stack trace yok

**Pedro Pathing 3.0 HAL üstüne**
- `85be43f` HAL Pinpoint verisini Pedro localizer'a bağla
- `15e5721` Pedro drivetrain çıkışını HAL eylemine bağla
- `8a3d030` Pedro follower ve yol motorunu ekle
- `6e129ea` Sim koşucusuna Pedro engine ve yol seçimi ekle
- `67460be` Pedro HAL ve engine davranışlarını test et
- `dd4bd3f` Localizer son HAL durumunu saklasın
- Sonuç: 47/47 test yeşil, SDK guard geçti. Entegrasyon koşusu (port 5556,
  `test-line`, 1000 adım, seed=1): kabul aralığına **68. adımda** (1.36 s) girdi,
  son truth `(120.0030, 71.9562, 0.0001)`; iki koşu bit-bit aynı.
- Pedro 3.0 gerçek imzaları (jar'dan `javap`): `followPath`, `holdPoint`,
  `PathConstraints` **yok**; karşılıkları `follow`, `hold`, `ForesightConfig`.
  `DrivePowers` alan sırası `forward, strafe, turn`.

**Review düzeltmeleri** (diff `c9907c9..dd4bd3f`; bloker yok, 4 önemli + 8 küçük bulgu)
- `ceff098` Heading offsetinde localizer hızını döndür (`setPose` heading
  değişince `twist()` yanlış dönüyordu)
- `0a81e42` Doygun tabanda Pedro güç ölçeğini durdur (`maxScaling`)
- `6ae4e52` Localizer twist dönüşümünü doksan derecede test et
- `9ac5ce8` Pedro 3'te kullanılmayan kütle sabitini sil (`ForesightConfig`'de
  kütle alanı yok)
- `3c115a7` Küçük düzeltmeler (`reset()` heading sarma hatası — `6.282678 rad`
  çıktısının kaynağı — burada kapandı)

**Katman taşıma** ([`phases/phase-1/faz1-katman-plani.md`](phases/phase-1/faz1-katman-plani.md)) — `dev-phase-1`
- `981b8a9` Core modülünü TeamCode altına taşı
- `acd0c1c` SDK guard taramasını sourceSet'lere bağla (guard'ın sessizce ölme
  riski kapatıldı)
- `a516504` Sözleşme ve controller paketlerini ayır
- `3539fe1` L2 motor ve Pedro kodunu logic altına taşı
- `868a50d` Core testlerini katman paketlerine aynala
- `7c8bf60` Drive davranışını subsystem altında birleştir
- `a0edfe1` TeamCode HAL ve OpMode paketlerini ayır
- `2620514` **`RealHal`** ile robot donanımını ortak `:core`'a bağla — robot
  tarafında ilk gerçek HAL implementasyonu
- `e41d59a` Sim fizik parametrelerini robot kaynağına eşitle (`mechanism.yaml`
  `physics:` bloğu)

### sim-server (Python)

**Faz 1 sim sunucusu**
- `f1e1f52` Mimari temizliği: `java_runner` ve `game_sim` ayrıldı
- `ed0515f` Faz 1 kapsam kararı
- `a4856e8` Faz 1: sim sunucusu, mecanum fiziği, üstten saha görünümü
- `4757c1c` Çerçeve kuralı: robot x ileri / y sol (`protokol.md` güncellemesi)
- `8165ba2` Saha orijini köşeye: x,y ∈ [0,144]
- `43c6e73` `ready` mesajı ilk durumu taşıyor

**Saha görseli ve koordinat doğrulaması**
- `1605dda` Saha görünümü: karo ızgarası, duvarlar, eksen okları, periyodik poz logu
- `d3b94d7` BIOBUZZ düzeltmesi + bağlantı beklerken pencere donmuyor
- `bd853e6` Saha arka plan görseli yolu + hizalama parametreleri
- `d35d18f` Panel not satırları panele sığıyor
- `38051f4` BIOBUZZ saha görseli: **90° CW, 141 inç, ortalanmış**
- `8501168` İttifak kenarları görsele uydu: **kırmızı x=0, mavi x=144**

**Kararlılık + klavye**
- `bdd5cee` Klavye → `state.gamepad` yolunu testle bağla
- `f4bea22` SIGTERM/SIGINT ile temiz kapanış
- Doğrulama: `./run_tests.sh` → 44 geçti, 6 atlandı

**Motor elektriği + gerçek mecanum kinematiği + kalibrasyon**
- `0770dd6` Motor elektriğini YAML parametrelerine bağla — batarya voltajı
  (`battery_v: 12.0`), motor zaman sabiti (`motor_tau_s: 0.1`), teker başına
  verimlilik (`efficiency`, hepsi 1.0 — **ölçülmedi**) `physics:` bloğuna taşındı
- `f048c86` Mecanum fiziğini başlangıç kalibrasyonuyla ayarla — en küçük kareler
  kinematiği korunarak yanal hız verimi (`strafe_eff: 0.7346 = 54.09/73.63`);
  sıfır güçte ileri/yanal hızlar `36.17` / `85.98` in/s² ile sıfıra çekiliyor;
  teker devri `73.63 in/s`'den türetildi (`free_rpm: 351.557`, doğrudan RPM ölçümü
  yok). Değerler robotta yeniden ölçülecek; her parametrenin yanında kaynak yorumu var.
- `41c637b` Kalibre fizik davranışlarını testlerle kilitle — ileri/yanal kararlı
  hız, sıfır-güç durma mesafesi, motor gecikmesi, verimlilik ve mecanum
  işaretleri; determinizm programı kayma evresini de kapsıyor

### docs

- `plan.md`: eski Faz 1 (sim) / Faz 2 (C1) / Faz 2.5 (Pedro) **tek Faz 1'e
  katlandı**; Faz 0 "BİTTİ" olarak işaretlendi
- `mimari.md` §0 "Dizin yerleşimi" (üç katman `TeamCode/` içinde)
- `protokol.md`: çerçeve kuralı, saha orijini, `ready` mesajı, `physics:` bloğu
- `phases/phase-1/faz1-katman-plani.md`
- Bu depo kuruldu: `README.md`, `CHANGELOG.md`

---

## 2026-09-14 — Yeni iskelet

### robot-code

- `bcf82ce` FTC SDK 12.0 + Pedro Pathing 3.0 iskeleti
