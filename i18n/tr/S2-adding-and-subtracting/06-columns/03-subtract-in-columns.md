---
title: Alt alta çıkarma
source: content/S2-adding-and-subtracting/06-columns/03-subtract-in-columns.md
source_hash: "9da3e4d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şenlikte 724 bardak meyve suyu vardı. Bunların 358 tanesi satıldı. Kaç bardak kaldı? $724 - 358$ işlemini bulalım. 358'i 724'ün altına, birlikleri birliklerin altına gelecek şekilde yazın. Sonra @fig:col-sub-steps içindeki gibi sağdan başlayarak her basamağı tek tek çıkarın.

::: figure fig:col-sub-steps {fig=s2-col-sub-steps width=0.85}
$724 - 358$, her seferinde bir basamak. (a) Birlikler: bir onluk bozun, sonra $14 - 8 = 6$. (b) Onluklar: bir yüzlük bozun, sonra $11 - 5 = 6$. (c) Yüzlükler: $6 - 3 = 3$.
:::

Birlikler: 4 birlik var ve 8 çıkarmanız gerekiyor. Bu yetmez, bu yüzden bir onluk bozun. 2 onluğun üstünü çizin ve 1 yazın. 4 birliğin üstünü çizin ve 14 yazın. Şimdi $14 - 8 = 6$.

Onluklar: 1 onluk kaldı ve 5 çıkarmanız gerekiyor. Bu yetmez, bu yüzden bir yüzlük bozun. 7'nin üstünü çizin ve 6 yazın. 1 onluk 11 onluk olur. @fig:col-sub-steps (b) içinde küçük 11, onlar basamağının üstünde duruyor. Şimdi $11 - 5 = 6$.

Yüzlükler: $6 - 3 = 3$. Böylece $724 - 358 = 366$ olur ve 366 bardak kalmıştır.

Bu çıkarma yoluna **alt alta çıkarma** denir. Bu işlemin her adımını Bölüm 5'te yaptınız. Şimdi bütün adımları tek seferde yapabilirsiniz.

::: proposition prop:col-sub-steps (Alt alta çıkarma)
Büyük sayıyı üste, birlikleri birliklerin altına gelecek şekilde yazın. Birliklerden başlayın ve her seferinde bir basamak sola ilerleyin. Her basamakta üstteki rakama bakın. Üstteki rakam çok küçükse solundaki basamaktan bir birim bozun: o rakamın üstünü çizip bir eksiğini yazın, üstteki rakamı da 10 fazlasıyla yazın. Sonra üstteki rakamdan alttaki rakamı çıkarın ve cevabı yazın.
:::

::: proof (Neden işe yarar)
Her basamak kendi basamağından çıkarılır, bu yüzden alttaki sayının bütün parçalarını çıkarmış olursunuz (@prop:brk-place-by-place). Bir bozma, bir basamaktaki bir birimi sağındaki basamağın on birimiyle değiştirir, bu yüzden üstteki sayı değişmez (@prop:brk-break-next-place). Bozmadan sonra üstteki rakam en az 10'dur, alttaki rakam ise en çok 9'dur, bu yüzden adım her zaman işe yarar.
:::

## Toplamla kontrol edin

Bir farkı bir toplamla kontrol edebilirsiniz. $724 - 358 = 366$ ise $366 + 358$ yine 724 vermelidir. Birlikler: $6 + 8 = 14$. 4 yazın ve 1'i elde olarak aktarın. Onluklar: $1 + 6 + 5 = 12$. 2 yazın ve 1'i elde olarak aktarın. Yüzlükler: $1 + 3 + 3 = 7$. Toplam 724 olduğu için 366 cevabı doğrudur. Bölüm 7'de kontrol etmenin daha fazla yolunu öğreneceksiniz.

::: example ex:col-one-break (Bir bozma)
$852 - 317$ kaçtır? Birlikler: 2, 7'den küçüktür, bu yüzden bir onluk bozun: 5 onluk 4 olur, 2 birlik 12 olur. $12 - 7 = 5$. Onluklar: $4 - 1 = 3$. Yüzlükler: $8 - 3 = 5$. Böylece $852 - 317 = 535$ olur. Kontrol: $535 + 317 = 852$.
:::

::: pitfall pit:col-forget-cross (Her bozmadan sonra üstünü çizin)
Kim $852 - 317$ işlemini yapıyor. Bir onluk bozuyor ve 2'nin üstüne 12 yazıyor. Ama 5 onluğun üstünü çizmiyor. Onluklarda $5 - 1 = 4$ çıkarıyor ve 545 buluyor. Kontrol hatayı gösterir: $545 + 317 = 862$ eder, 852 değil. Bir bozma onluklardan bir onluk alır, bu yüzden onlar basamağındaki rakam bir azalmalıdır.
:::

::: check chk:col-sub-steps
1. $645 - 271$ işlemini bulun.
2. $913 - 486$ işlemini bulun.
3. 2\. sorudaki cevabınızı bir toplamla kontrol edin.
:::
