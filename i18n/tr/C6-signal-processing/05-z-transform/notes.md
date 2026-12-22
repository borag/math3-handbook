---
title: "Notlar"
source: content/C6-signal-processing/05-z-transform/notes.md
source_hash: "00810ef5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fejér'in 1916 tarihli makalesi, Kısım 5.6'daki teoremin negatif olmayan trigonometrik toplamlar için verdiklerini toplar [@fejer1916]. Fejér, bir çarpanın varlığı dışında, cebiri 1910'dan beri bildiğini ve ispatın F. Riesz'e ait olduğunu yazar. Riesz'in kendi makalesi aynı ciltte onu izler ve teoremi gerçek kısmı pozitif olan kuvvet serilerine uygular [@riesz1916].

Schur, birim diskte $1$ ile sınırlı olan kuvvet serilerini inceledi [@schur1917b]. Algoritması, @exr:ztrf-schur-algorithm alıştırmasındaki gibi, her adımda seriden tek bir sayı alır. A. Cohn'un 1922 tarihli makalesi, bir denklemin bir çember içindeki köklerinin sayısı üzerinedir [@cohn1922].

Butterworth'un 1930 tarihli makalesi altı sayfadır [@butterworth1930]. $y = x^4$ ile $1 + y^{2m}$'yi, $y$'ye göre ikinci dereceden çarpanlara ayırır ve her biri için yükseltecin bir katını, katların arasında bir elektron tüpüyle, kurar. Bu, Kısım 5.8'deki bölümlerin düşüncesidir.

## Buradan nereye

Bölüm 7, dalgacıkları kurmak için @thm:ztrf-fejer-riesz teoremini kullanır.

## Başka kitaplar

[@oppenheimschafer2010, Bölüm 3, 5, 6 ve 7] bu bölümü mühendisler için ele alır.

Mathlib'de [@mathlib2026] geometrik seri `hasSum_geometric_of_norm_lt_one` olarak, iki serinin çarpımı `tsum_mul_tsum_eq_tsum_sum_antidiagonal_of_summable_norm` olarak vardır. Kutuplar `MeromorphicAt` ve `meromorphicOrderAt` içindedir. Orada ne @thm:ztrf-schur-cohn teoremini ne de @thm:ztrf-fejer-riesz teoremini bulduk. Bu bölüm için bir Lean modülü `Math3/C6/Ch05ZTransform.lean` olurdu.
