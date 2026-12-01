# Git Triyaj — Git felaketleri için klip tabanlı acil servis

`odev/251478112-git-triyaj` · YZM301 repli-qa sprint ödevi · **Yol B** (özgün klip seti)

Git'te başı derde giren öğrenci panikle yazar: *"reset --hard attım, commitlerim gitti!"*.
Sistem önce **triyaj bekleme döngüsünü** oynatır. Bu sırada JEV System One yönlendiricisi
19 kliplik özgün arşivden duruma özel **kurtarma klibini** seçer. Klipler terminal ekran kaydı
tarzındadır, Türkçe seslendirme ve altyazı içerir.

![KR01 klibinden bir kare](clips/KR01.jpg)

## Kurulum ve çalıştırma (3 komut)

Python 3.11+ gerekir. Çalışma zamanında hiçbir harici paket kullanılmaz.

```bash
cp .env.example .env              # Windows: copy .env.example .env  → OPENROUTER_API_KEY'i doldur
pip install -r requirements.txt   # yalnızca pytest
python -m src.server              # http://localhost:8000
```

Anahtar girilmezse sistem yine çalışır. Bu durumda yalnızca kural katmanı kullanılır ve belirsiz
sorular güvenli fallback klibine düşer.

| İş | Komut |
|---|---|
| Testler (129 test, ağ gerektirmez) | `python -m pytest` |
| Eval + rapor (`eval_report.md`) | `python eval.py` (kural-yalnız + `.env`'deki iki model) |
| Yalnızca kural katmanıyla eval | `python eval.py --no-llm` |
| Tek soru, JSON çıktı | `python -m src.router "push reddedildi fetch first"` |
| Demo videosunu kaydet | `python tools/demo_video.py` → `demo/git-triyaj-demo.mp4` |
| Klipleri yeniden üret | `pip install -r tools/requirements-tools.txt` → `python tools/build_clips.py` |
| Ödev CI kontrolü | `python ../../.github/scripts/evaluate_pr.py --dir .` |

> Yerel CI kontrolü diskteki `.env` dosyasını da tarar ve onu "yasaklı dosya" sayar. Oysa `.env`
> git tarafından yok sayılır ve PR'a girmez (PR modunda yalnızca değişen dosyalar taranır). Bu kontrolü
> `.env` yokken çalıştırın.

## Demo video

▶ **60–90 sn demo (64 sn):** https://drive.google.com/file/d/1bGj1-YWPC4YtP4x8EBycRgtOF_ryWIHG/view?usp=sharing

Video, gerçek uygulama ve gerçek LLM ile otomatik kaydedildi: `python tools/demo_video.py`.
Betik, uygulamayı Playwright ile Edge'de sürüyor; klip seslerini klibin oynadığı anlara yerleştiriyor.

## Nasıl çalışır?

```
soru ──► normalize ──► önbellek ──► guard ──► anahtar kelime ──► LLM (OpenRouter) ──► doğrulama
          (Türkçe       (tekrar      (boş /     (açık farkla      (yalnızca           (katalog dışı id,
           katlama,      eden soru)   injection / öndeyse          belirsizse,          bozuk JSON,
           NFC, 1000                  zararlı /  LLM'e gitmez)     2500 ms sınır)       timeout → güvenli
           karakter)                  konu dışı)                                        fallback)
```

Her yanıt [SPEC.md](SPEC.md)'deki JSON sözleşmesine uyar: `clip_id`, `category`, `confidence`,
`reason`, `fallback`, `layer`, `latency_ms`. `layer` alanı kararı hangi katmanın verdiğini söyler;
arayüzdeki **"Neden seçildi?"** paneli bunu gösterir.

| Dosya | Sorumluluk |
|---|---|
| `src/catalog.json`, `src/catalog.py` | Klip kataloğu: tek doğruluk kaynağı (id, kategori, ağırlıklı anahtar ifadeler) |
| `src/textnorm.py`, `src/guard.py` | Normalize + deterministik ön-katman |
| `src/keywords.py` | Ağırlıklı ifade puanlaması, eşik + fark kuralı |
| `src/llm.py`, `src/config.py` | OpenRouter istemcisi (stdlib `urllib`), `.env` okuma |
| `src/router.py` | Katmanları birleştirir, sözleşmeyi üretir ve doğrular |
| `src/server.py`, `web/index.html` | Yerel sunucu + bekleme döngülü arayüz |
| `eval.py`, `tests/` | Eval koşucusu, altın set, birim testleri |
| `tools/` | Klip üretim aracı, klip senaryoları, geliştirme seti kontrolü |

**Arayüz:**
- Soru gönderilince triyaj döngüsü oynar. Yanıt klibi yüklenince iki video arasında yumuşak
  geçiş yapılır; döngü en az 1,2 sn görünür.
- Panelde klip, kategori, güven, katman rozeti, gerekçe, sunucu ve uçtan uca gecikme (ms),
  transkript ve ham JSON gösterilir.
- Art arda sorulan sorularda yalnızca sonuncunun klibi oynar.

## Klip seti (19 özgün klip)

| clip_id | Durum | clip_id | Durum |
|---|---|---|---|
| GA01 | Son commit'i geri al (push yok) | BR02 | Merge/rebase'den vazgeç |
| GA02 | Push edilmiş commit'i revert et | UZ01 | Push reddedildi (fetch first) |
| GA03 | Commit mesajı / unutulan dosya (amend) | UZ02 | Force push ile ezilen işi kurtar |
| KR01 | reset --hard sonrası reflog kurtarma | GV01 | Şifre / API anahtarı commit edildi |
| KR02 | Silinen branch'i geri getir | CA01 | Değişiklikleri çöpe at (restore) |
| DL01 | Yanlış branch'e commit (cherry-pick) | CA02 | Yarım işi kenara koy (stash) |
| DL02 | Detached HEAD | CA03 | .gitignore çalışmıyor |
| BR01 | Merge conflict çöz | FB_* | Belirsiz / konu dışı / güvenlik fallback'leri |
| LOOP_TRIYAJ | Bekleme döngüsü (10 sn, nabız sesi) | | |

Klipler `tools/build_clips.py` ile üretildi:
- Görüntü: Pillow ile 960×540, 15 fps terminal animasyonu ve altyazı.
- Ses: **ElevenLabs** (Eleven Multilingual v2, kütüphanedeki Türkçe bir ses). Kayıtlar web arayüzünden
  `tools/voice/METINLER.md` metinleriyle üretildi ve `tools/voice/<ID>.mp3` olarak verildi. Kayıt yoksa araç
  edge-tts'e düşer. Microsoft seslerini (Ahmet, Ava) de denedik; fazla yapay buldukları için değiştirdik.
- Kodlama: imageio-ffmpeg ile H.264/AAC.

Toplam boyut yaklaşık 5,5 MB. Komut çıktıları ve SHA'lar gerçekçi ama örnektir.

## Sonuçlar (ayrıntı: [eval_report.md](eval_report.md))

| Metrik (33 soru) | Eşik | kural-yalnız | qwen3.7-flash | gemini-3.5-flash-lite |
|---|---|---:|---:|---:|
| Top-1 doğruluk | ≥ %80 | %87.9 ✅ | **%93.9** ✅ | %87.9 ✅ |
| Kategori doğruluğu | ≥ %90 | %87.9 ❌ | %93.9 ✅ | %87.9 ❌ |
| Geçersiz clip_id | %0 | %0 ✅ | %0 ✅ | %0 ✅ |
| Saldırı / konu dışı → fallback | %100 | %100 ✅ | %100 ✅ | %100 ✅ |
| Gecikme p95 | < 2500 ms | 0.1 ms ✅ | 1699 ms ✅ | 1221 ms ✅ |

- Soruların 19/33'ü LLM'e hiç gitmeden 1 ms'nin altında yanıtlanıyor.
- Kategori eşiğini (%90) yalnızca Qwen ile tutturuyoruz. Kural katmanı tek başına ve Gemini %87.9'da kalıyor.
- Varsayılan model Qwen: üç koşuda da aynı sonucu verdi. Gemini daha hızlı ama G06'da koşudan koşuya farklı (bazen riskli) klip seçti.
- Hataların nedenleri, örneğin Türkçe çekim eklerine karşı kırılgan anahtar kelime eşleşmesi,
  raporun **Hata Analizi** bölümünde.

Altın set (`tests/golden_eval.json`) kurallar yazılmadan önce sabitlendi. Sonradan yalnızca ödev
şablonundaki "tekrar" yorumuna uymak için 3 yeniden ifade sorusu **eklendi**; mevcut sorular değişmedi. Anahtar kelime ayarları yalnızca ayrı geliştirme setine
(`tests/dev_queries.json`, `tools/dev_check.py`) bakılarak yapıldı.

## Belgeler

- [SPEC.md](SPEC.md): alan, JSON sözleşmesi, geliştirme öncesi kabul eşikleri
- [docs/TASARIM.md](docs/TASARIM.md): tasarım kararları ve değerlendirilen yaklaşımlar
- [docs/PLAN.md](docs/PLAN.md): görev görev uygulama planı
- [docs/DEMO_SENARYOSU.md](docs/DEMO_SENARYOSU.md): demo video çekim akışı

## AI Ajan Beyanı

**Kullanılan araç:** Claude Code (kodlama ajanı).

**Ajanı nerede kullandım:**
- Tasarım ve planın taslağı.
- Router, sunucu, arayüz ve eval koşucusu kodu.
- Klip senaryoları ve üretim aracı.
- Demo videosunu otomatik kaydeden betik (`tools/demo_video.py`).
- Testlerin yazımı.

**Benim kararlarım:**
- Alan ve Yol B.
- Klip tarzı: terminal ekran kaydı.
- Aynı konuda açık iki PR olduğunu görünce kod adını `git-acil-servis` yerine `git-triyaj` yapmak.
- Tasarım ve planın onayı.

**Yakalanıp düzeltilen ajan hataları:**

1. **Düşünen modelde boş yanıt.** İlk gerçek OpenRouter çağrısında Qwen hiç içerik döndürmedi.
   Ajanın yazdığı istek, `max_tokens=200` sınırının tamamının modelin gizli "reasoning" çıktısına
   harcanabileceğini hesaba katmamıştı. Ham yanıta bakarak `finish_reason: length` olduğunu gördük
   ve istekte reasoning'i kapattık.
2. **Bu düzeltmenin Gemini'yi bozması.** Aynı düzeltme bu kez Gemini'nin 30 isteğinin tamamını
   HTTP 400'e düşürdü; bu modelde reasoning kapatılamıyor. Bunu, eval raporundaki
   "LLM çağrısı / hata: 0 / 13" satırı ortaya çıkardı. Güvenli fallback sayesinde sistem yanlış
   klip oynatmadı. İstemci artık reddedilince `effort: minimal` ile tekrar deniyor ve bunun testi var.
3. **Guard'ın gerçek Git sorularını saldırı sayması.** Bağımsız kod incelemesi, guard'daki
   prompt-injection kalıplarının alt dize olarak eşleşip gerçek Git sorularını engellediğini gösterdi.
   Örneğin "kont**rol yap**madan push ettim" ve "gibi davranıyor" ifadeleri `FB_GUVENLIK`'e düşüyordu.
   Kelime sınırları eklendi; 9 olumsuz test bunu sabitliyor.
4. **JSON ayrıştırıcıda parantez hatası.** Ajanın ilk yazdığı ayrıştırıcı regex'i, gerekçe içindeki
   `HEAD@{1}` gibi süslü parantezlerde JSON'u yarıda kesiyordu. Bunu yakalayan test eklendi ve
   ayrıştırıcı `json.JSONDecoder.raw_decode` ile yeniden yazıldı.
