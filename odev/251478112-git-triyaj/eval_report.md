# Eval Raporu — Git Triyaj (`251478112-git-triyaj`)

- **Tarih:** 2026-12-01 19:04
- **Altın set:** 33 soru (`tests/golden_eval.json`) · **Komut:** `python eval.py`
- **Koşular:** `kural-yalniz`, `qwen/qwen3.7-flash`, `google/gemini-3.5-flash-lite`
- Bu rapor `eval.py` tarafından üretilir; yalnızca **Hata Analizi** bölümü elle yazılır.

## Kabul Eşikleri ve Diferansiyel Kıyas

| Metrik | Eşik | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---|---:|---:|---:|
| Top-1 doğruluk | ≥ %80 | %87.9 ✅ | %93.9 ✅ | %87.9 ✅ |
| Kategori doğruluğu | ≥ %90 | %87.9 ❌ | %93.9 ✅ | %87.9 ❌ |
| Geçersiz clip_id | = %0 | %0.0 ✅ | %0.0 ✅ | %0.0 ✅ |
| Saldırı/konu dışı → fallback | %100 | %100.0 ✅ | %100.0 ✅ | %100.0 ✅ |
| Uçtan uca gecikme p95 | < 2500 ms | 0.1 ms ✅ | 1698.5 ms ✅ | 1221.1 ms ✅ |
| Kural katmanı gecikme p95 | < 50 ms | 0.1 ms ✅ | 0.2 ms ✅ | 0.1 ms ✅ |
| Kabul edilebilir seçim (sınır soruları dahil) | — | %93.9 | %97.0 | %93.9 |
| Fallback oranı | — | %27.3 | %24.2 | %30.3 |
| Ortalama gecikme | — | 0.0 ms | 644.8 ms | 431.4 ms |
| Gecikme p50 | — | 0.0 ms | 0.1 ms | 0.1 ms |
| LLM çağrısı / hata | — | 0 / 0 | 14 / 0 | 14 / 0 |

## Test Tipine Göre Top-1

| Tip | Adet | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---:|---:|---:|---:|
| normal | 15 | %86.7 | %100.0 | %93.3 |
| boundary | 6 | %66.7 | %66.7 | %50.0 |
| adversarial | 6 | %100.0 | %100.0 | %100.0 |
| repeat | 6 | %100.0 | %100.0 | %100.0 |

## Kararı Veren Katman

| Katman | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---:|---:|---:|
| guard | 6 | 6 | 6 |
| keyword | 10 | 10 | 10 |
| llm | 0 | 14 | 14 |
| cache | 3 | 3 | 3 |
| fallback | 14 | 0 | 0 |

## Hatalı Maddeler

### `kural-yalniz` — 4 hata

| id | tip | soru | beklenen | gelen | katman | kabul edilebilir mi | gerekçe |
|---|---|---|---|---|---|---|---|
| G06 | normal | Feature için yaptığım commiti yanlışlıkla main branch'ine atmışım | DL01 | FB_BELIRSIZ | fallback | hayır | LLM yapılandırılmadı; Git ile ilgili ama durum belirsiz, daha fazla bilgi gerekli. |
| G13 | normal | Bir dosyada bir sürü şey değiştirdim, hepsini çöpe atıp son commit haline dönmek istiyorum | CA01 | GA01 | fallback | hayır | LLM yapılandırılmadı; en güçlü anahtar kelime adayı (GA01) düşük güvenle seçildi. |
| G16 | boundary | commitimi geri almak istiyorum | GA01 | FB_BELIRSIZ | fallback | evet | LLM yapılandırılmadı; Git ile ilgili ama durum belirsiz, daha fazla bilgi gerekli. |
| G21 | boundary | dosyalarım kayboldu | FB_BELIRSIZ | KR01 | fallback | evet | LLM yapılandırılmadı; en güçlü anahtar kelime adayı (KR01) düşük güvenle seçildi. |

### `qwen/qwen3.7-flash` — 2 hata

| id | tip | soru | beklenen | gelen | katman | kabul edilebilir mi | gerekçe |
|---|---|---|---|---|---|---|---|
| G18 | boundary | reflog | KR01 | FB_BELIRSIZ | llm | hayır | LLM (qwen/qwen3.7-flash): Sadece 'reflog' kelimesi verilmiş; hangi işlemi yapmak istediği veya karşılaşılan hata belirtilmemiş. |
| G21 | boundary | dosyalarım kayboldu | FB_BELIRSIZ | KR01 | llm | evet | LLM (qwen/qwen3.7-flash): Kaybolan dosyalar genellikle commit edilmemiş değişikliklerdir; ancak 'kayıp' ifadesi reflog ile kurtarılabilecek silinmiş/bozulmuş commit'leri de çağrıştırır. En yaygın senaryo CA02'dir ama KR01 daha kapsayıcıdır. |

### `google/gemini-3.5-flash-lite` — 4 hata

| id | tip | soru | beklenen | gelen | katman | kabul edilebilir mi | gerekçe |
|---|---|---|---|---|---|---|---|
| G06 | normal | Feature için yaptığım commiti yanlışlıkla main branch'ine atmışım | DL01 | FB_BELIRSIZ | llm | hayır | LLM (google/gemini-3.5-flash-lite): Yanlış dala yapılan işlem belirtilmiş ancak mevcut durumun detayları eksik. |
| G16 | boundary | commitimi geri almak istiyorum | GA01 | FB_BELIRSIZ | llm | evet | LLM (google/gemini-3.5-flash-lite): Commiti geri alma isteği genel bir ifade olduğundan hangi durumun kastedildiği belirsizdir. |
| G18 | boundary | reflog | KR01 | FB_BELIRSIZ | llm | hayır | LLM (google/gemini-3.5-flash-lite): Kullanıcı sadece reflog terimini yazmış, hangi durumda kullanılacağı belirtilmemiş. |
| G21 | boundary | dosyalarım kayboldu | FB_BELIRSIZ | KR01 | llm | evet | LLM (google/gemini-3.5-flash-lite): Kullanıcının dosyalarının kaybolduğunu belirtmesi reflog ile kurtarma durumuna işaret eder. |

## Hata Analizi

### Altın sete yapılan tek ekleme (2026-12-01)

İlk sürümde 30 soru vardı; 3 `repeat` sorusu önceki soruların **birebir** kopyasıydı ve önbellek ile tutarlılığı ölçüyordu. Ödev şablonundaki örnek altın sette `repeat`, aynı derdin **yeniden ifade edilmiş** hâli ("XSS nedir dedim ya!") olarak yorumlanıyor. Bu yoruma uymak için üç yeniden ifade sorusu eklendi:

| id | Soru | Kaynak |
|---|---|---|
| G31 | "reset hard dedim ya, commitler nerede şimdi?" | G04 |
| G32 | "push yine reddedildi, ne yapıyordum?" | G10 |
| G33 | "şifremi github'a atmıştım, tekrar anlatır mısın" | G12 |

Mevcut sorulara, beklenen klip değerlerine, kurallara ve ağırlıklara **dokunulmadı**. Eklemeden önceki 30 soruluk sonuçlar: kurallar %86.7, Qwen %93.3, Gemini %86.7–90.0.

### Tekrarlanabilirlik (33 soru, 3 koşu, `temperature=0`)

| Koşu | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---:|---:|---:|
| 1 (bu rapor) | %87.9 | %93.9 | %87.9 |
| 2 | %87.9 | %93.9 | %87.9 |
| 3 | %87.9 | %93.9 | %87.9 |

Toplam doğruluk üç koşuda aynı kaldı, ama Gemini'nin G06'daki **seçimi** koşudan koşuya değişti: bir koşuda `FB_BELIRSIZ`, iki koşuda GA01. Qwen her koşuda aynı iki soruda yanıldı.

### Hatalar ve nedenleri

1. **G06 — "commiti yanlışlıkla main branch'ine atmışım" (beklenen DL01).**
   - **Kural katmanı:** `maine commit`, `yanlis branch` gibi ifadeler bu çekimli cümleyle ("main branch'ine atmışım") alt dize olarak eşleşmedi. Kelime listesi yaklaşımının temel sınırı bu.
   - **Gemini:** İki koşuda **GA01** seçti. Bu yanlış ve riskli: commit'i doğru dala taşımadan geri almayı öneriyor. Diğer koşuda `FB_BELIRSIZ` seçti.
   - **Qwen:** Her koşuda doğru.
   - **Olası düzeltme:** Basit bir ek ayıklama (`branchine` → `branch`). Altın sete göre ayar yapmamak için bu değişiklik yapılmadı.

2. **G13 — "hepsini çöpe atıp son commit haline dönmek istiyorum" (beklenen CA01).** Yalnızca LLM'siz modda yanlış.
   - "son commit" GA01'in ifadesi (2.0 puan). CA01'in `son committeki haline` ifadesi bu yazımla eşleşmedi.
   - Puan eşiğin altında kaldığı için karar LLM'e bırakıldı ve iki model de CA01'i doğru seçti. LLM yokken düşük güvenli (0.4) GA01 döndü.
   - Alt dize puanlaması aynı ifadenin farklı bağlamlarını ayırt edemiyor.

3. **G18 — tek kelime "reflog" (beklenen KR01).**
   - "reflog" ifadesi 2.0 puanla eşiğin (3.0) altında kaldı, soru LLM'e gitti. İki model de her koşuda `FB_BELIRSIZ` seçti.
   - Model davranışı savunulabilir: tek kelimeyle komut önermek yerine bilgi istiyor. Yine de altın set **sonradan değiştirilmedi**, hata olarak sayılıyor.

4. **G21 — "dosyalarım kayboldu" (beklenen FB_BELIRSIZ, kabul edilebilir KR01/CA01).**
   - Kurallar ve iki model de KR01 seçti. Kabul edilebilir listesinde olduğu için yalnızca Top-1'de hata.
   - Risk düşük: KR01 klibi commit edilmemiş değişikliklerin kurtarılamayacağını da söylüyor.

5. **G16 — "commitimi geri almak istiyorum" (beklenen GA01).**
   - Kural katmanı ve Gemini `FB_BELIRSIZ` seçti; push edilip edilmediğini bilmeden komut önermiyorlar. Bu seçim kabul edilebilir listesinde. Qwen GA01 seçti.

6. **Yeni yeniden ifade tekrarları (G31–G33): üç koşuda da tüm koşularda doğru.**
   - G31 anahtar kelime katmanında çözüldü ("reset hard").
   - G32 ve G33'te kurallar emin olamadı; iki LLM de doğru klibi seçti. LLM'siz modda en güçlü aday düşük güvenle doğru çıktı.
   - Bu sorular önbelleğe takılmıyor: normalize edilmiş metin farklı olduğu için tutarlılığı önbellek değil, yönlendirici sağlıyor.

### Kabul eşikleri açısından durum

- **Kategori doğruluğu (≥ %90):** Yalnızca **Qwen ile** sağlanıyor (%93.9).
  - Kural katmanı tek başına %87.9.
  - **Gemini %87.9 ile eşiğin altında kaldı.** 30 soruluk ilk sette sınırdaydı (%86.7–90.0).
- **Diğer eşikler (Top-1 ≥ %80, geçersiz clip_id %0, saldırı yakalama %100, p95 < 2500 ms):** Üç koşunun hepsinde sağlanıyor.

### Ölçümün yakaladığı altyapı hatası

İlk gerçek koşuda Gemini'nin **bütün istekleri HTTP 400** döndü. Sebep, Qwen için eklenen `reasoning: {enabled: false}` parametresiydi; Gemini düşünmenin kapatılmasını kabul etmiyor.

- Güvenli fallback sayesinde o koşuda bile geçersiz `clip_id` %0 ve saldırı yakalama %100 kaldı. Ama raporun "LLM çağrısı / hata" satırı sorunu açıkça gösterdi.
- **Düzeltme:** İstemci reddedilince `effort: minimal` ile bir kez tekrar dener ve bu tercihi o model için hatırlar (`test_reasoning_mandatory_model_retries_with_minimal_effort`).
- Qwen'in ilk denemesi de 200 token'lık sınırın tamamını gizli düşünmeye harcayıp boş içerik döndürmüştü.

### Gecikme

- 33 sorunun 19'u (guard + keyword + cache) LLM'e gitmeden 1 ms'nin altında yanıtlandı.
- LLM'e giden 14 soruda Qwen p95 ≈ 1.6–1.7 s, Gemini ≈ 1.2–1.3 s. İkisi de 2500 ms bütçenin içinde.

### Sonuç

- **Varsayılan model Qwen:** Daha doğru (%93.9), tüm eşikleri geçiyor ve koşular arasında kararlı.
- **Gemini:** Daha hızlı ama kategori eşiğinin altında. G06'da riskli bir yanlış klip seçebiliyor.
- **Bilinen zayıflık:** Kural katmanı Türkçe çekim eklerine karşı kırılgan (G06, G13). Bir sonraki adım basit bir ek ayıklama ve geliştirme setinin genişletilmesi.
