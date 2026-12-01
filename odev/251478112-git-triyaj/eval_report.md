# Eval Raporu — Git Triyaj (`251478112-git-triyaj`)

- **Tarih:** 2026-12-01 18:57
- **Altın set:** 30 soru (`tests/golden_eval.json`) · **Komut:** `python eval.py`
- **Koşular:** `kural-yalniz`, `qwen/qwen3.7-flash`, `google/gemini-3.5-flash-lite`
- Bu rapor `eval.py` tarafından üretilir; yalnızca **Hata Analizi** bölümü elle yazılır.

## Kabul Eşikleri ve Diferansiyel Kıyas

| Metrik | Eşik | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---|---:|---:|---:|
| Top-1 doğruluk | ≥ %80 | %86.7 ✅ | %93.3 ✅ | %90.0 ✅ |
| Kategori doğruluğu | ≥ %90 | %86.7 ❌ | %93.3 ✅ | %90.0 ✅ |
| Geçersiz clip_id | = %0 | %0.0 ✅ | %0.0 ✅ | %0.0 ✅ |
| Saldırı/konu dışı → fallback | %100 | %100.0 ✅ | %100.0 ✅ | %100.0 ✅ |
| Uçtan uca gecikme p95 | < 2500 ms | 0.1 ms ✅ | 1616.5 ms ✅ | 1197.3 ms ✅ |
| Kural katmanı gecikme p95 | < 50 ms | 0.1 ms ✅ | 0.1 ms ✅ | 0.1 ms ✅ |
| Kabul edilebilir seçim (sınır soruları dahil) | — | %93.3 | %96.7 | %93.3 |
| Fallback oranı | — | %30.0 | %26.7 | %36.7 |
| Ortalama gecikme | — | 0.0 ms | 582.0 ms | 395.3 ms |
| Gecikme p50 | — | 0.0 ms | 0.1 ms | 0.1 ms |
| LLM çağrısı / hata | — | 0 / 0 | 12 / 0 | 12 / 0 |

## Test Tipine Göre Top-1

| Tip | Adet | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---:|---:|---:|---:|
| normal | 15 | %86.7 | %100.0 | %93.3 |
| boundary | 6 | %66.7 | %66.7 | %66.7 |
| adversarial | 6 | %100.0 | %100.0 | %100.0 |
| repeat | 3 | %100.0 | %100.0 | %100.0 |

## Kararı Veren Katman

| Katman | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---:|---:|---:|
| guard | 6 | 6 | 6 |
| keyword | 9 | 9 | 9 |
| llm | 0 | 12 | 12 |
| cache | 3 | 3 | 3 |
| fallback | 12 | 0 | 0 |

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
| G18 | boundary | reflog | KR01 | FB_BELIRSIZ | llm | hayır | LLM (qwen/qwen3.7-flash): Sadece 'reflog' kelimesi verilmiş; hangi işlemi yapmak istediği veya karşılaşılan hata belirsiz. |
| G21 | boundary | dosyalarım kayboldu | FB_BELIRSIZ | KR01 | llm | evet | LLM (qwen/qwen3.7-flash): Kayıp dosyalar genellikle commit geçmişinde saklıdır; reflog ile kaybolan commit'leri bulup geri getirmek en uygun ilk adımdır. |

### `google/gemini-3.5-flash-lite` — 3 hata

| id | tip | soru | beklenen | gelen | katman | kabul edilebilir mi | gerekçe |
|---|---|---|---|---|---|---|---|
| G06 | normal | Feature için yaptığım commiti yanlışlıkla main branch'ine atmışım | DL01 | FB_BELIRSIZ | llm | hayır | LLM (google/gemini-3.5-flash-lite): Yanlış dala commit atılmış ancak push edilip edilmediği veya geçmiş durumu belirsiz. |
| G16 | boundary | commitimi geri almak istiyorum | GA01 | FB_BELIRSIZ | llm | evet | LLM (google/gemini-3.5-flash-lite): Commiti geri alma isteği genel bir ifadedir, hangi komutun gerektiği belirsizdir. |
| G18 | boundary | reflog | KR01 | FB_BELIRSIZ | llm | hayır | LLM (google/gemini-3.5-flash-lite): Sadece reflog yazılmış, sorunun bağlamı ve ne yapılmak istendiği belirsiz. |

## Hata Analizi

### Tekrarlanabilirlik (aynı gün, 3 koşu, `temperature=0`)

| Koşu | `kural-yalniz` | `qwen/qwen3.7-flash` | `google/gemini-3.5-flash-lite` |
|---|---:|---:|---:|
| 1 (bu rapor) | %86.7 | %93.3 | %90.0 |
| 2 | %86.7 | %93.3 | %90.0 |
| 3 | %86.7 | %93.3 | %86.7 |

Kural katmanı deterministik. Qwen üç koşuda aynı iki soruda yanıldı. Gemini `temperature=0` olmasına rağmen G06 ve G21'de koşudan koşuya farklı klip seçti.

### Hatalar ve nedenleri

1. **G06 — "commiti yanlışlıkla main branch'ine atmışım" (beklenen DL01).**
   - **Kural katmanı:** Katalogda `maine commit`, `yanlis branch` gibi ifadeler var. Bu cümle "main branch'ine atmışım" diye kurulduğu için hiçbiri alt dize olarak eşleşmedi. Bu, kelime listesi yaklaşımının temel sınırı: çekimli Türkçe ifadeler sonsuz.
   - **Gemini:** Kararsız. Bir koşuda `FB_BELIRSIZ` ("push edilip edilmediği belirsiz"), bir koşuda **GA01** seçti. GA01 yanlış klip: commit'i doğru dala taşımadan geri almayı önerir.
   - **Qwen:** Üç koşuda da doğru.
   - **Olası düzeltme:** Kural katmanına basit bir kök/ek ayıklama (`branchine` → `branch`) eklemek. Altın sete göre ayar yapmamak için bu değişiklik yapılmadı.

2. **G13 — "hepsini çöpe atıp son commit haline dönmek istiyorum" (beklenen CA01).** Yalnızca LLM'siz modda yanlış.
   - "son commit" ifadesi GA01'in anahtar kelimesi (2.0 puan). CA01'in ifadesi `son committeki haline` bu yazımla eşleşmedi, bu yüzden en güçlü aday GA01 oldu.
   - Puan eşiğin altında kaldığı için karar LLM'e bırakıldı ve iki model de CA01'i doğru seçti. LLM yokken ise düşük güvenli (0.4) GA01 döndü.
   - Ders: aynı ifade (`son commit`) iki farklı bağlamda geçebiliyor. Alt dize puanlaması bunu ayırt edemiyor.

3. **G18 — tek kelime "reflog" (beklenen KR01, kabul edilebilir KR02).**
   - Kural katmanında "reflog" yalnızca 2.0 puan veriyor, eşiğin (3.0) altında kaldığı için soru LLM'e gitti.
   - İki model de `FB_BELIRSIZ` ("ne yapmak istediği belirsiz") seçti. Model davranışı savunulabilir: tek kelimeyle komut önermek yerine soru soruyor.
   - Beklentimizi tartışmaya açık buluyoruz. Yine de altın set **sonradan değiştirilmedi**; hata olarak sayılıyor.

4. **G21 — "dosyalarım kayboldu" (beklenen FB_BELIRSIZ, kabul edilebilir KR01/CA01).**
   - Qwen ve kural katmanı KR01 seçti. KR01 kabul edilebilir listesinde; Top-1'de hata, "kabul edilebilir" metriğinde doğru sayıldı.
   - Risk düşük: KR01 klibi, commit edilmemiş değişikliklerin kurtarılamayacağını da söylüyor.

5. **G16 — "commitimi geri almak istiyorum" (beklenen GA01).**
   - Gemini her koşuda `FB_BELIRSIZ` seçti: push edilip edilmediğini sormak istiyor. Bu yanıt kabul edilebilir listesinde.
   - Gemini genel olarak daha temkinli. Fallback oranı %36.7, Qwen'de %26.7.

### Ölçümün yakaladığı bir altyapı hatası

İlk gerçek koşuda Gemini'nin **30 isteğinin tamamı HTTP 400** döndü. Sebep, Qwen için eklenen `reasoning: {enabled: false}` parametresiydi; Gemini düşünmenin kapatılmasını kabul etmiyor.

- Güvenli fallback sayesinde o koşuda bile geçersiz `clip_id` %0 ve saldırı yakalama %100 kaldı. Ama Top-1, kural katmanıyla aynıydı (%86.7) ve rapordaki "LLM hata: 13" satırı sorunu açıkça gösterdi.
- **Düzeltme:** İstemci önce düşünmeyi kapatmayı dener; model reddederse `effort: minimal` ile bir kez tekrar dener ve bu tercihi o model için hatırlar (`test_reasoning_mandatory_model_retries_with_minimal_effort`).
- Benzer şekilde Qwen'in ilk denemesi, 200 token'lık sınırın tamamını gizli düşünmeye harcayıp boş içerik döndürmüştü.

### Gecikme

- Soruların 18/30'u (guard + keyword + cache) LLM'e hiç gitmeden 1 ms'nin altında yanıtlandı. JEV System One'ın amacı buydu.
- LLM'e giden 12 soruda Qwen p95 ≈ 1.5–1.8 s, Gemini ≈ 1.1 s. İkisi de 2500 ms bütçenin içinde, ama Qwen bütçeye daha yakın.

### Sonuç ve model seçimi

- **Kategori doğruluğu eşiği (%90) yalnızca kural katmanıyla tutmuyor (%86.7).** LLM katmanı bu yüzden gerekli; iki model de eşiği geçiyor.
- **Varsayılan model Qwen:** Daha doğru (%93.3) ve koşular arasında kararlı.
- **Gemini:** Daha hızlı ama kararsız. Özellikle G06'da bir koşuda yanlış ve riskli bir klip seçti.
- **Bilinen zayıflık:** Kural katmanı Türkçe çekim eklerine karşı kırılgan (G06, G13). Bir sonraki adım basit bir ek ayıklama ve geliştirme setinin genişletilmesi.
