---
title: Yeter mi?
source: content/S4-big-numbers/11-estimate-then-compute/05-est4-enough.md
source_hash: "ced6a67a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen kesin cevaba ihtiyacınız olmaz. Paranın, koltuğun ya da zamanın yetip yetmediğini bilmeniz yeter. O zaman bile bile yukarı ya da aşağı yuvarlayabilirsiniz.

## Fazla ve eksik

Kesin cevaptan büyük olan bir tahmin, **fazla tahmin**dir. Kesin cevaptan küçük olan bir tahmin ise **eksik tahmin**dir.

@fig:est4-round-up içindeki resme bakın. $46 \times 25$ işleminin sonucunu tahmin etmek için iki sayıyı da yukarı, 50 ve 30'a yuvarlayabilirsiniz. 46'ya 25'lik dikdörtgen, 50'ye 30'luk dikdörtgenin içine sığar. Bu yüzden $50 \times 30 = 1500$ bir fazla tahmindir. İki sayıyı da aşağı, 40 ve 20'ye de yuvarlayabilirsiniz. 40'a 20'lik dikdörtgen, 46'ya 25'lik dikdörtgenin içine sığar. Bu yüzden $40 \times 20 = 800$ bir eksik tahmindir.

::: figure fig:est4-round-up {fig=s4-est4-round-up width=0.9}
$46 \times 25$ işlemini yuvarlamanın iki yolu. (a) İki sayı da yukarı: 46'ya 25'lik dikdörtgen, 50'ye 30'luk dikdörtgenin içine sığar, bu yüzden 1500 fazla çıkar. (b) İki sayı da aşağı: 40'a 20'lik dikdörtgen, 46'ya 25'lik dikdörtgenin içine sığar, bu yüzden 800 eksik çıkar.
:::

::: proposition prop:est4-up-down (Fazla için yukarı, eksik için aşağı yuvarlayın)
Bir toplamdaki ya da bir çarpımdaki her sayıyı yukarı yuvarlayın. O zaman tahmin bir fazla tahmindir ya da kesindir. Her sayıyı aşağı yuvarlayın. O zaman tahmin bir eksik tahmindir ya da kesindir.
:::

::: proof (Neden işe yarar)
Bir toplamda, yuvarlanmış her sayı yerine geçtiği sayıdan küçük değildir. Bu yüzden yuvarlanmış sayıların toplamı kesin toplamdan küçük değildir. Bir çarpım için @prop:est4-between kuralını kullanın: iki sayı da büyürse çarpım büyür. Aşağı yuvarlamak da aynı biçimde, daha küçük sayılarla işler.
:::

Bir sayıyı yukarı, öbürünü aşağı yuvarladığınızda, örneğin $50 \times 20$ işleminde, tahminin fazla mı eksik mi olduğunu hemen söyleyemezsiniz.

## Yeterli para, yeterli koltuk

@fig:est4-enough içindeki resme bakın. Resim iki soru gösteriyor.

::: figure fig:est4-enough {fig=s4-est4-enough width=0.95}
(a) Tanesi 48 olan 19 bilet $20 \times 50 = 1000$'den az tutar, bu yüzden 1000 yeter. (b) Her birinde 62 çocuk olan 7 sınıfta $7 \times 60 = 420$'den fazla çocuk var, bu yüzden 400 koltuk yetmez.
:::

::: example ex:est4-enough (Yeter mi, yetmez mi)
(a) Bir sınıf bir gösteri için 19 bilet istiyor. Bir bilet 48. Sınıfın 1000'i var. Bu yeter mi? (b) Her birinde 62 çocuk olan 7 sınıf salona geliyor. Salonda 400 koltuk var. Koltuklar yeter mi?

*Cevap.* (a) İki sayıyı da yukarı yuvarlayın: $20 \times 50 = 1000$. Bu bir fazla tahmindir, yani biletler en çok 1000 tutar. Para yeter. Kesin tutar $19 \times 48 = 912$'dir. (b) 62'yi aşağı yuvarlayın: $7 \times 60 = 420$. Bu bir eksik tahmindir, yani en az 420 çocuk vardır. Bu 400'den fazladır, bu yüzden koltuklar yetmez. Kesin sayı $7 \times 62 = 434$'tür.
:::

Yetecek kadarınız olduğunu göstermek için, ihtiyacınız olanın fazla tahminini kullanın. Yetmediğini göstermek için, ihtiyacınız olanın eksik tahminini kullanın.

## İki adım, tek tahmin

Birçok sorunun, S3, Bölüm 11'deki gibi, birden fazla adımı vardır. Her adımı tahmin edip tahminleri bir araya getirebilirsiniz. Yettiğini göstermek için her sayıyı yukarı yuvarlayın.

Bir sınıf gezi planlıyor. Otobüs 1850 tutuyor. 28 çocuk var ve müze bileti 45. Sınıfın 3500'ü var. Bu yeter mi? @fig:est4-trip tutarı gösteriyor.

::: figure fig:est4-trip {fig=s4-est4-trip width=0.85}
Gezinin tutarı. Yukarı yuvarlanınca otobüs 1900, biletler $30 \times 50 = 1500$ eder, yani gezi en çok 3400 tutar. Kesin tutar $1850 + 1260 = 3110$'dur. İki şerit de 3500'den önce biter.
:::

Otobüsü 1900'e yuvarlayın. 28'i 30'a, 45'i 50'ye yuvarlayın, böylece biletler en çok $30 \times 50 = 1500$ tutar. Gezi en çok $1900 + 1500 = 3400$ tutar ve 3400, 3500'den azdır. Demek ki para yeter ve kesin tutara ihtiyacınız olmadı. Kesin tutar $1850 + 28 \times 45 = 1850 + 1260 = 3110$'dur.

Sınıfın yalnızca 3300'ü olsaydı, 3400 fazla tahmini karar vermeye yetmezdi. O zaman daha yakın bir tahmine ya da kesin tutara ihtiyacınız olurdu. Burada kesin tutar 3110, 3300'ün de yettiğini gösterir.

::: pitfall pit:est4-wrong-round (Yanlış yöne yuvarlamak)
Eren, tanesi 43 olan 12 kitap için 500'ün yetip yetmediğini soruyor. 43'ü aşağı, 40'a yuvarlıyor: $12 \times 40 = 480$ ve 480, 500'den azdır. Bu yüzden “yeter” diyor. Ama 480 bir eksik tahmindir, yani tutar 500'den fazla olabilir. Gerçekten de $12 \times 43 = 516$'dır ve 500 yetmez.
:::

::: check chk:est4-enough
1. $30 \times 70 = 2100$, $27 \times 68$ işleminin sonucu için fazla bir tahmin midir, eksik bir tahmin midir?
2. Meyve suyu kutularının tanesi 39. 400, 9 meyve suyu kutusu için yeter mi?
3. Bir otobüste 52 koltuk var. 6 otobüs, 290 çocuk için yeter mi?
:::
