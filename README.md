# BOOBUZZ — Zağanos #25577, 2026-27 robot yazılımı dokümanları

FTC takımı **Zağanos #25577**'nin 2026-27 **BIOBUZZ** sezonu robot yazılımının teknik
dokümanları: plan, mimari, sim köprüsü protokolü, tasarım kararları (ADR), faz
spec'leri ve değişiklik kaydı.

Bu depo kod içermez; kaynak kodun tek gerçeği robot code repository'dir (`robot-code`:
Java, FTC SDK + `:core` + `:sim`) ve sim sunucusu (`sim-server`: Python fizik + görselleştirme).

Yazım dili Türkçe; faz spec'leri, ADR'ler ve mimari referans İngilizcedir.

## İçerik

| Dosya | Ne işe yarar |
|---|---|
| [`plan.md`](plan.md) | Faz 0 → Faz 6 yol haritası, engine (C1–C5) ve balistik (B1–B4) merdivenleri. |
| [`mimari.md`](mimari.md) | Katmanlar (L1 HAL / L2 logic / L3 controller), anayasa kuralları, sözleşmeler, ilk tasarım kararları. |
| [`architecture/architecture.md`](architecture/architecture.md) | Faz 1.1 mimari referansı (diyagramlı; `build.sh` ile PDF). `variant-A/B/C` aynı içeriğin farklı düzenleri. |
| [`protokol.md`](protokol.md) | Java ↔ Python sim köprüsü (L1 seam), `RobotConstants` sözleşmesi, çerçeve kuralı, proto 1/2. |
| [`CHANGELOG.md`](CHANGELOG.md) | Gün bazlı, repo bazlı değişiklik kaydı (commit hash'li). |
| [`phases/phase-1.md`](phases/phase-1.md) | Faz 0–1 özeti: iskelet, katmanlar, Pedro, sim fiziği. |
| [`phases/phase-1.1.md`](phases/phase-1.1.md) | Faz 1.1 özeti: dört katman, otonom, rijit cisim sim, mekanizma seam'i. |
| `phases/phase-1/` | Faz 1 katman yerleşimi ve Gradle tasarım notu. |
| `phases/phase-1.1/` | Faz 1.1 tasarım spec'i, istek akışı/kataloğu, teleop haritası. |
| `phases/phase-1.1-a/` | Spec paketi (`specs/`), donanım profili, ADR'ler, güncel yapı. |

İlk kez okuyan için sıra: bu dosya → `plan.md` → `mimari.md` →
`architecture/architecture.md` → `protokol.md` → faz özetleri.

## Temel ilkeler

- **Her faz sürülebilir bir robotla biter.** Bir özellik, altındaki katman çalışmadan yazılmaz.
- **Aynı bytecode simde ve robotta.** `:core` saf Java'dır; sim ile robot arasındaki tek fark L1 (HAL).
- **Engine'ler takılıp çıkarılabilir.** Bozulan katmandan bir önceki engine'e dönmek tek satırdır.
- **İddia değil kanıt.** Sonuçlar test/komut çıktısıyla kaydedilir; ölçülmeyen değer "ölçülmedi" diye işaretlenir.

## Depo düzeni

- Ana dal `stable`; çalışma dalları gerektiğinde `dev-*` olarak açılır ve işi bitince
  `stable`'a birleşir.
- Kod depoları ayrı: robot code repository (`robot-code`) ve `sim-server`.
- `architecture/` altındaki PDF/SVG dosyaları `architecture.md` içindeki Mermaid
  kaynaklarından üretilir (`architecture/build.sh`; pandoc + mermaid-cli gerekir).
