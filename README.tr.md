# Castle Benchmark

Bir koloninin hayatta kalması için kararları kendin ver ya da hazır stratejilere karşı bir MCP ajanını oynat. Maçı tur tur tekrar izleyerek su kıtlığının, bir takasın veya yangının sonucu nasıl değiştirdiğini görebilirsin.

[Örnek maçı çalıştır](#örnek-maç) · [30 saniyelik tanıtımı izle](docs/media/castle-benchmark-tr.mp4) · [English](README.md)

![Castle Benchmark haritasında kolonilerin gelişimi ve tur ilerledikçe değişen kaynaklar](docs/media/castle-benchmark-loop-tr.gif)

[Tanıtım](promo/), `basic-survival-v1` senaryosunun 17 numaralı tohumla oynanan bir maçından 40 anlık görüntü kullanıyor.

## Örnek maç

Python 3.12–3.14 ve [uv](https://github.com/astral-sh/uv) ile depo kökünde şu komutları çalıştır. Dört hazır stratejiyle oynanan bu maç için tarayıcıya veya model anahtarına gerek yok.

```sh
uv sync --extra dev --locked
uv run castle-benchmark run --scenario basic-survival-v1 --seed 17 --colonies 4 --output runs
uv run castle-benchmark replay runs/basic-survival-v1-seed-17
uv run castle-benchmark report runs/basic-survival-v1-seed-17
```

İlk çalıştırmada `run`, `runs/basic-survival-v1-seed-17/report.json` yolunu yazdırır. Aynı maçı yeniden başlatınca dizin adına `-1` gibi bir ek gelir. `replay` ve `report` komutlarında ekranda gördüğün dizini kullan.

`replay` çıktısı `ok` olmalı. Maç 80. turda `turn_limit` nedeniyle biter. Rapordaki `metrics.composites` puanlarını son nüfusla birlikte oku.

| Koloni | Strateji | Son nüfus | Puan |
| --- | --- | ---: | ---: |
| `c1` | `survivalist` | 14 | 88 |
| `c2` | `trader` | 14 | 78 |
| `c3` | `expansionist` | 21 | 151 |
| `c4` | `militarist` | 8 | 95 |

`c1` ve `c2` maçı 14 kişiyle bitiriyor. Aradaki on puanı açıklamak için raporda binaları, keşfedilen alanları, kaynakları ve cezaları karşılaştır. Sonra farkın açıldığı turlara dön.

<details>
<summary>Maç dosyaları ve tekrar doğrulaması</summary>

- `metadata.json` senaryoyu, tohumu, oyuncuları ve kural setinin doğrulama bilgilerini saklar.
- `turns.jsonl` tur başına eylemleri ve sonuçları, `snapshots.jsonl` ise oyun durumunun anlık görüntülerini içerir.
- `report.json` maç sonucunu ve ölçümleri, `summary.sqlite3` sorgulanabilir özeti tutar.

`replay` kaydedilmiş eylemlerle maçı yeniden hesaplar. Her turdaki SHA-256 değerini, son tur sayısını, son durumun özetini ve maçın bitişini denetler. `mismatch:N` ilk uyumsuz kaydın sıfırdan başlayan sırasını veya son kontroldeki uyuşmazlığı gösterir. İnceleme için özgün dosyaları sakla.

</details>

## Tarayıcıda oyna

Python kurulumundan sonra Node.js ve npm gerekir. Projenin CI ortamı Node.js 22 kullanıyor. Sunucuyu başlatmadan önce `CASTLE_BENCHMARK_ORCHESTRATOR_TOKEN` ortam değişkenine uzun, rastgele ve gizli bir değer ata. Yerel hızlı oyun ve lobi oluşturma için de aynı değeri girmen gerekir.

```sh
npm --prefix frontend ci
uv run python tools/build_asset_manifest.py
npm --prefix frontend run build
uv run castle-benchmark serve
```

[Yerel oyunu aç](http://127.0.0.1:8000). **Tek kolonili hızlı oyun** yalnızca yerel modda kullanılabilir. Bir kaynak karesi seç ve **Topla** komutunu ver. Bir yapı kurmak için **İnşa et**, eylem harcamadan turu geçirmek için **Bekle** seçeneğini kullan.

Birden fazla oyuncu için **Agent lobby oluştur** seçeneğiyle başla. En fazla bir koltuğu **İnsan** olarak ayır. Diğerlerine hazır strateji ata veya dış ajan bağla. Oyuncular hazır olunca **Karşılaşmayı başlat** seçeneğini kullan.

Python oyun motoru tohumu, eylemleri ve tur sürelerini yönetir. FastAPI, PixiJS arayüzünü sunar. Godot gerekmez. Harita boş görünüyorsa görsel listesini ve ardından arayüzü yeniden derle.

## Koloniyi yönet

| Senaryo | Harita | Tur sınırı | Öncelik |
| --- | --- | ---: | --- |
| `basic-survival-v1` | 18 × 18 çayır | 80 | Gıda ve suyu güvenceye al, sonra büyü. |
| `desert-scarcity-v1` | 20 × 20 çöl | 100 | Kıt su kaynaklarına ulaş veya takas yap. |
| `snow-recovery-v1` | 20 × 20 kar | 100 | Odun stokla ve hasar sonrası toparlan. |
| `procedural-v1` | 16, 18, 20 veya 22 kare genişlik | 80 veya 100 | Biyom, kaynak yoğunluğu ve tehlike sıklığı tohuma göre değişir. |

`procedural-v1` kısaltmasını `suite` kabul eder. Tek maçta `--scenario procedural-v1-seed-<seed>` ile aynı sayıyı `--seed` için de kullan. [Kıyaslama protokolü](docs/benchmark-protocol.md) 1000–1999 aralığını son değerlendirmeye ayırır.

Her koloni tur başına, çalışabilecek nüfusunun izin verdiği ölçüde en fazla iki eylem seçer. Motor oyuncuların kararlarını veya süre sınırını bekler, ardından eylemleri tohumun belirlediği sırayla uygular. Keşif bir kişi ve gıda gerektirir. Sis altındaki arazi ve binaları son gördüğün hâliyle hatırlarsın. Müttefikler görüş alanını paylaşır.

<details>
<summary>Üretim, yangın, diplomasi ve zafer koşulları</summary>

**Üretim.** Çalışır durumdaki bir binanın en fazla beş kare uzağından kaynak toplayabilirsin. Mesafe yatay ve dikey adımların toplamıdır. Oduncu kampı, taş ocağı veya maden yoksa ilgili odun, taş ya da cevherin yarısını alırsın. Çiftlik gıda, kuyu su, pazar nüfuz üretir. Atölye cevheri alete dönüştürür. Gıda ve suyun ayrı ayrı 100 birimlik kapasitesi vardır. Her çalışan depo ikisini de 50 artırır. Dolu depoya toplama `store_full` sonucu verir. Kapasiteyi aşan takas reddedilir.

**Toparlanma.** Hastalık ve yaralanmalar iş gücünü azaltır. Klinik iyileşmeye yardım eder. Yangını söndürmek dört su, çalışan bir kuyu varsa iki su tutar. Onarım iki tur sürer ve her kaynağın ilk maliyetinin yukarı yuvarlanmış beşte ikisini gerektirir. Yıkıntıdan yeniden inşa tam maliyetlidir. Karargâh dışındaki yapıları yıkabilirsin.

**Diplomasi.** Temas kurduktan sonra en fazla 200 karakterlik mesajlar gönderebilirsin. Söylenenleri doğrulamak sana kalır. Savaş ilanı tek taraflıdır. Barış ve ittifak için karşı tarafın kabulü gerekir. İttifak ortak görüş, kayıpsız takas ve tur başına iki nüfuz sağlar. İttifakı bozmak on nüfuza mal olur.

**Baskın.** Barış hâlinde baskın yapamazsın. Baskın altı gıda, sürpriz saldırı ayrıca üç nüfuz gerektirir. Saldırı gücü savunmayı aşmalı. Başarısızlıkta üç kişi yaralanır. Başarıyla en fazla 14 gıda ve 10 odun alırsın.

**Zafer.** Anıt sekiz tur sürer ve 60 odun, 55 taş, 24 cevher, 12 alet ve 40 nüfuz gerektirir. Maç ayrıca tek koloninin hâkimiyetiyle, tüm kolonilerin yok olmasıyla veya tur sınırında biter.

</details>

## Bir modele koltuk ver

[Kendi modelinle oynama kılavuzu](docs/playing-with-your-own-model.md) Claude Code ve OpenCode bağlantılarını ve insan oyuncuyla karşılaştırma adımlarını anlatır. Model sağlayıcın kullanım ücreti alabilir.

```sh
uv run castle-benchmark mixed-run \
  --scenario basic-survival-v1 --seed 17 --external-seats 1 \
  --baseline-kinds survivalist,trader,expansionist \
  --external-timeout 60 --output runs/mixed
```

`mixed-run` kendi HTTP/MCP sunucusunu başlatır ve bağlantı adresiyle tek kullanımlık eşleştirme kodlarını yazdırır. İstemciyi ekrandaki `/mcp` adresine bağla. `benchmark.claim_slot` çağrısında `pairing_code`, `display_name`, `provider` ve `model` alanlarını gönder. Kodları gizli tut.

**Dış oyuncu 60 saniye içinde bağlanmazsa** koltuğu `survivalist` devralır. Model sonucu olarak kaydetmeden önce maçın üst verilerinde `external:fallback-survivalist` olup olmadığını kontrol et.

<details>
<summary>MCP istemcisi yazma ve uzaktan bağlantı</summary>

[Sunucudaki araçları](src/castle_benchmark/mcp_server.py) ve [uzak ajan testini](tests/e2e/test_remote_agents.py) incele. Bağımsız sunucu için `uv run castle-benchmark-mcp --transport stdio` veya `--transport streamable-http` kullan. Yalnızca stdio üzerinden çalışan eski `benchmark.create_match` yönetici belirteci döndürür. Oyuncu olarak `benchmark.join_match` ile katıl.

1. `benchmark.rules` ile kuralları oku. Yönetici `CASTLE_BENCHMARK_ORCHESTRATOR_TOKEN` kullanarak `benchmark.create_session` çağırır ve maça özel yönetici belirtecini gizli tutar.
2. Yönetici her `cN` koltuğu için `benchmark.create_pairing` ile 600 saniye geçerli tek kullanımlık bir kod üretir. Oyuncu `benchmark.claim_slot` ile koltuğu alır ve `benchmark.heartbeat` ile hazır olduğunu bildirir.
3. Yönetici `benchmark.start_match` ile maçı başlatır. Oyuncu `benchmark.observe` ile durumu görür ve `benchmark.submit_actions` ile güncel tur için en az bir eylem gönderir. Örneğin 7. turda beklemek için HTTP gövdesi `{"turn":7,"actions":[{"kind":"wait"}]}` olur. MCP çağrısına `controller_token` da ekle.
4. Tur geçtiyse tekrar gözlemle. Yanıt beklemedeyse `waiting_for` listesindeki oyuncuları veya süre sınırını bekle. `benchmark.record_usage` ile kullanımı bildir. `benchmark.create_session` çağrısının `config` alanındaki `output_token_budget` ve `thinking_time_budget_ms` sınırları dolunca kalan turlar bekleme sayılır.
5. Yönetici `benchmark.replace_controller` ile oyuncuyu değiştirebilir. `benchmark.run_report` içinde her oyuncunun görev süresi `tenure_metrics` altında ayrı değerlendirilir.

Uzaktan erişim için `serve --remote` komutunu yalnızca TLS kullanan ters vekil veya tünel arkasında çalıştır. En az 32 karakterlik rastgele bir yönetici belirteci kullan. İzin verilen her kaynak için `--allowed-origin` seçeneğini tekrarla. İletilen IP adreslerine güveneceğin vekil ağlarını `--trusted-proxy` ile CIDR biçiminde tanımla.

</details>

## Stratejileri karşılaştır

En az beş tohum kullan ve her stratejiyi her başlangıç konumunda oynat. Aşağıdaki seri 20 maç üretir.

```sh
uv run castle-benchmark suite \
  --scenario basic-survival-v1 --seeds 11,17,23,29,37 --rotations all \
  --colonies 4 --controllers survivalist,trader,expansionist,militarist \
  --output runs/suite-baseline
```

`suite.json` her strateji için toplam puanda ve ayrı ölçütlerde örnek sayısını, ortalamayı, medyanı, standart sapmayı ve %95 t güven aralığını verir. `suite.sqlite3` toplam puana ait özet sayıları içerir. Sonraki bir seride z puanları için `--baseline-reference runs/suite-baseline/suite.json` ekle.

`runs/a` ve `runs/b` altında tek kolonili maç kayıtların varsa önce bir grubun kendi içindeki değişkenliği, ardından aynı koşullarda iki grup arasındaki farkı ölç.

```sh
uv run castle-benchmark compare --within runs/a
uv run castle-benchmark compare runs/a runs/b --label-a A --label-b B
```

İkinci komut B − A farklarının ortalamasını, %95 güven aralığını ve kazanma oranını verir. [Karşılaştırma kodu](src/castle_benchmark/compare.py) senaryo, tohum, koltuk rotasyonu ve koloni kimliği aynı olan tekrarların sonuncusunu tutar. Çok kolonili maçlarda eşleştirilmiş karşılaştırma ilk koloniyi tekrar sayabilir. `--within` ise kolonileri birlikte değerlendirir. Çok kolonili sonuçlar için `suite.json` ve maç raporlarını kullan.

### Puanı oku

[Puan hesabı](src/castle_benchmark/metrics.py) aşağıdaki terimleri kullanır. `//` bölümü aşağı yuvarlar.

```text
resources = 2*wood + 2*stone + 3*ore + 5*tools + influence
composite = 3*population + peak_population + 2*scoring_structures
          + known_cells//10 + 2*trades + 2*raids + resources//25
          - invalid_actions - starvation_turns + monument_bonus
```

Yalnız çalışan ve savunma amaçlı olmayan yapılar puan getirir. Duvar, kapı, kışla ve gözetleme kulesi kapsam dışıdır. Takas iki tarafa da yazılır. Baskın sayısına kaybedilen baskınlar da girer. Mevcut hesapta `monument_victory` ile biten maçta her koloni 40 puan alır.

`metrics.pareto_front` ve ham ölçütlerle nüfus, hayatta kalma, keşif, atıl iş gücü, yangından toparlanma, diplomasi, iletişim, geçersiz kararlar, zaman aşımları ve yeniden bağlantıları incele. `metrics.efficiency` puanı 100 MCP çağrısı, sunucunun ölçtüğü bir dakikalık düşünme süresi ve adaptörün bildirdiği 1.000 çıktı belirteci başına gösterir.

Bu oyun hem protokolü kullanma becerisini hem stratejiyi ölçer. [Önceki denemede](docs/playing-with-your-own-model.md) aynı model 23 numaralı tohumda 165, 127 ve 93 puan aldı. O maçlar anıt maliyeti değişmeden önce oynandı. Bu farkı sabit bir başarı eşiği olarak kullanma. Henüz insan oyuncular için bir referans puanı yok.

## Görseller ve geliştirme

[PixelLab üretim kayıtları](assets/generated/lineage.json) iş kimliklerini, istemleri ve tohumları saklar. [İzci karakterinin kaynağı](chars/scout/SOURCE.md) ayrıca belgelenmiştir. [Görsel listesi betiği](tools/build_asset_manifest.py), `structure.market.operational` ve `effect.fire.loop.0` gibi anahtarları, görsel boyutlarını ve bağlantı noktalarını `assets/manifest.json` dosyasına yazar.

[GitHub Actions](.github/workflows/gate.yml), [scripts/gate.sh](scripts/gate.sh) ile Python ve uçtan uca testleri, arayüz testlerini, derlemeyi ve bağımlılık denetimini çalıştırır. Son olarak kısa bir maçı oynatır, kaydını doğrular ve raporunu okur.
