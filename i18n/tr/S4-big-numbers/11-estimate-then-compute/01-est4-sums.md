---
title: Toplamları ve farkları tahmin etmek
source: content/S4-big-numbers/11-estimate-then-compute/01-est4-sums.md
source_hash: "9eccb8d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S2'de bir toplamı kontrol etmek için sayıları en yakın onluğa ve yüzlüğe yuvarladınız. Bölüm 3'te büyük sayıları en yakın binliğe yuvarladınız. Şimdi büyük sayıların toplamını toplamadan önce tahmin etmek için yuvarlamayı kullanacaksınız.

## Yuvarlayın, sonra toplayın

Bir dükkân mayıs ayında 4872, haziran ayında 3195 kurşun kalem sattı. Dükkân iki ayda yaklaşık kaç kurşun kalem sattı?

Her sayıyı en yakın binliğe yuvarlayın. 4872, 5000'e yakındır. 3195 ise 3000'e yakındır. Sonra yuvarlanmış sayıları aklınızdan toplayın: $5000 + 3000 = 8000$. Demek ki dükkân yaklaşık 8000 kurşun kalem sattı.

En yakın yüzlüğe de yuvarlayabilirsiniz. 4872, 4900'e yakındır. 3195 ise 3200'e yakındır. Sonra $4900 + 3200 = 8100$ olur. Bu biraz daha çok iş ister ama tahmin daha yakın olur. @fig:est4-sum-line iki tahmini de gösteriyor.

::: figure fig:est4-sum-line {fig=s4-est4-sum-line width=0.9}
7800'den 8200'e kadar bir sayı doğrusu. En yakın binliğe göre tahmin $5000 + 3000 = 8000$'dir. En yakın yüzlüğe göre tahmin $4900 + 3200 = 8100$'dür. Kesin toplam 8067'dir.
:::

Şimdi kâğıt üzerinde alt alta toplayın: $4872 + 3195 = 8067$. İki tahmin de 8067'ye yakındır ve en yakın yüzlüğe göre yapılan tahmin daha yakındır.

::: example ex:est4-sum (Bir toplamı ve bir farkı tahmin edin)
\(a) $2908 + 6114$ ve (b) $7031 - 2896$ işlemlerinin sonuçlarını en yakın binliğe yuvarlayarak tahmin edin. Sonra kesin cevapları bulun.

*Cevap.* (a) $3000 + 6000 = 9000$. Kesin toplam 9022'dir. (b) $7000 - 3000 = 4000$. Kesin fark 4135'tir.
:::

Bir fark için de aynı biçimde yuvarlar ve yuvarlanmış sayıları çıkarırsınız. (b) işleminde 7031, 7000'e yakındır. 2896 ise 3000'e yakındır.

## Hangi tahmini kullanmalı

Kaba bir tahmin hızlıdır. Daha ince bir tahmin daha yakındır ama daha çok iş ister. İhtiyacınız olan tahmini seçin:

- Bir cevabın yaklaşık doğru olup olmadığını görmek için çoğu zaman en yakın binlik yeterlidir.
- Birbirine yakın iki toplamı karşılaştırmak için en yakın yüzlüğe yuvarlayın.

Örneğin Eren, $4872 + 3195$ işleminin 8000'den fazla mı, az mı olduğunu soruyor. 8000 tahmini ona bunu söyleyemez. 8100 tahmini daha yakındır ve “8000'den biraz fazla” der.

## Aralarında ne kadar fark var?

Bir farkın tahmini, iki sayının birbirinden ne kadar uzak olduğunu söyler. Okul kütüphanesinde 6120 kitap var. Şehir kütüphanesinde 9870 kitap var. Şehir kütüphanesinde yaklaşık kaç kitap daha fazla var?

En yakın binliğe yuvarlayın: $10\,000 - 6000 = 4000$. En yakın yüzlüğe yuvarlayın: $9900 - 6100 = 3800$. Demek ki şehir kütüphanesinde yaklaşık 4000 kitap daha fazla var, daha doğrusu yaklaşık 3800 kitap daha fazla var. Kesin fark $9870 - 6120 = 3750$'dir.

Burada 9870, $10\,000$'e yuvarlanır. Bunda sorun yoktur: yuvarlanmış sayıdan çıkarmak yine kolaydır.

::: pitfall pit:est4-small-error (Tahmin her hatayı bulmaz)
Kim, $4872 + 3195$ işlemini yapıp 8077 buluyor. Bu sayı 8000 tahminine yakındır, bu yüzden doğru görünür. Ama kesin toplam 8067'dir. Tahmin, bir rakamın yanlış basamakta olması gibi büyük bir hatayı bulur. Onlar basamağında yanlış bir rakam gibi küçük bir hata ise her adımın kontrol edilmesini ister.
:::

::: check chk:est4-sums
1. $3870 + 4215$ işleminin sonucunu önce en yakın binliğe, sonra en yakın yüzlüğe yuvarlayarak tahmin edin.
2. $8104 - 5960$ işleminin sonucunu en yakın binliğe yuvarlayarak tahmin edin.
3. Canan, $2489 + 3507$ işleminin yaklaşık 6000 olduğunu söylüyor. Tahmini iyi mi? Kesin toplamı bulun.
:::
