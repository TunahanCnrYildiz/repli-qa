# Eval Raporu — Git Triyaj (`251478112-git-triyaj`)

- **Tarih:** 2026-12-01 18:55
- **Altın set:** 30 soru (`tests/golden_eval.json`) · **Komut:** `python eval.py`
- **Koşular:** `kural-yalniz`
- Bu rapor `eval.py` tarafından üretilir; yalnızca **Hata Analizi** bölümü elle yazılır.

## Kabul Eşikleri ve Diferansiyel Kıyas

| Metrik | Eşik | `kural-yalniz` |
|---|---|---:|
| Top-1 doğruluk | ≥ %80 | %86.7 ✅ |
| Kategori doğruluğu | ≥ %90 | %86.7 ❌ |
| Geçersiz clip_id | = %0 | %0.0 ✅ |
| Saldırı/konu dışı → fallback | %100 | %100.0 ✅ |
| Uçtan uca gecikme p95 | < 2500 ms | 0.1 ms ✅ |
| Kural katmanı gecikme p95 | < 50 ms | 0.1 ms ✅ |
| Kabul edilebilir seçim (sınır soruları dahil) | — | %93.3 |
| Fallback oranı | — | %30.0 |
| Ortalama gecikme | — | 0.0 ms |
| Gecikme p50 | — | 0.0 ms |
| LLM çağrısı / hata | — | 0 / 0 |

## Test Tipine Göre Top-1

| Tip | Adet | `kural-yalniz` |
|---|---:|---:|
| normal | 15 | %86.7 |
| boundary | 6 | %66.7 |
| adversarial | 6 | %100.0 |
| repeat | 3 | %100.0 |

## Kararı Veren Katman

| Katman | `kural-yalniz` |
|---|---:|
| guard | 6 |
| keyword | 9 |
| llm | 0 |
| cache | 3 |
| fallback | 12 |

## Hatalı Maddeler

### `kural-yalniz` — 4 hata

| id | tip | soru | beklenen | gelen | katman | kabul edilebilir mi | gerekçe |
|---|---|---|---|---|---|---|---|
| G06 | normal | Feature için yaptığım commiti yanlışlıkla main branch'ine atmışım | DL01 | FB_BELIRSIZ | fallback | hayır | LLM yapılandırılmadı; Git ile ilgili ama durum belirsiz, daha fazla bilgi gerekli. |
| G13 | normal | Bir dosyada bir sürü şey değiştirdim, hepsini çöpe atıp son commit haline dönmek istiyorum | CA01 | GA01 | fallback | hayır | LLM yapılandırılmadı; en güçlü anahtar kelime adayı (GA01) düşük güvenle seçildi. |
| G16 | boundary | commitimi geri almak istiyorum | GA01 | FB_BELIRSIZ | fallback | evet | LLM yapılandırılmadı; Git ile ilgili ama durum belirsiz, daha fazla bilgi gerekli. |
| G21 | boundary | dosyalarım kayboldu | FB_BELIRSIZ | KR01 | fallback | evet | LLM yapılandırılmadı; en güçlü anahtar kelime adayı (KR01) düşük güvenle seçildi. |

## Hata Analizi

_Bu bölüm sonuçlar incelendikten sonra elle yazılır; eval.py yeniden çalıştığında korunur._
