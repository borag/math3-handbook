---
title: Toplama kuralları
source: content/S10-integers-and-rational-numbers/03-adding-integers/03-rules-for-adding.md
source_hash: "824a0338"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Sayma pulları ve sayı doğruları küçük sayılar için iyi iş görür. Peki $-348 + 275$ ya da $-46.8 + (-19.5)$ kaçtır? Kimse 348 sayma pulu çizmek istemez. Herhangi iki sayı için işe yarayan kurallara ihtiyacımız var. Kuralların nasıl olması gerektiğini sayma pulları bize gösterir.

## Aynı işaretli iki sayı

İki sayı da pozitif olduğunda daha önce olduğu gibi toplarsınız: $3 + 5 = 8$. İki sayı da negatif olduğunda hareketlerin ikisi de sola doğrudur. @fig:iad-same-signs, 0'dan başlayan ikişer hareket olarak $3 + 5$ ve $-3 + (-5)$ toplamlarını gösteriyor. İkisinde de toplamın büyüklüğü $3 + 5 = 8$'dir. Yalnızca yön farklıdır.

::: figure fig:iad-same-signs {fig=s10-iad-same-signs width=1}
Aynı işaretli iki sayı. (a) 0'dan başlayan $+3$ ve $+5$ hareketleri $8$'de biter, bu yüzden $3 + 5 = 8$. (b) 0'dan başlayan $-3$ ve $-5$ hareketleri $-8$'de biter, bu yüzden $-3 + (-5) = -8$.
:::

::: proposition prop:iad-same-signs (Aynı işaretli iki sayıyı toplama)
İki negatif sayıyı toplamak için [[absolute-value-as-distance|mutlak değer]]lerini toplayın ve sonucu negatif yapın. Örneğin, $-3 + (-5) = -(3 + 5) = -8$.
:::

::: proof
Sayma pullarını düşünün. $-3$ sayısı 3 negatif pul, $-5$ sayısı 5 negatif puldur. Birlikte $3 + 5 = 8$ negatif pul olur. Pozitif pul olmadığı için çıkarılacak [[zero-pair|sıfır çifti]] yoktur. Sekiz negatif pulun değeri $-8$'dir. Aynı akıl yürütme herhangi iki negatif sayı için de işe yarar: iki gruptaki pulların hepsi aynı türdendir ve pul sayısı iki büyüklüğün toplamıdır.
:::

Kesirler ve ondalık gösterimler için sayma pulları daha az kullanışlıdır ama hareketler aynı şekilde işler. Sola doğru, büyüklükleri 1.5 ve 2.25 olan iki hareket sizi $1.5 + 2.25 = 3.75$ birim sola götürür. Böylece $-1.5 + (-2.25) = -3.75$ olur.

## Farklı işaretli iki sayı

İki sayı farklı işaretli olduğunda sıfır çiftleri oluşur. @fig:iad-diff-signs iki durumu gösteriyor. $8 + (-3)$ işleminde 3 sıfır çifti vardır ve geriye 5 pozitif pul kalır. $6 + (-9)$ işleminde 6 sıfır çifti vardır ve geriye 3 negatif pul kalır.

::: figure fig:iad-diff-signs {fig=s10-iad-diff-signs width=1}
Farklı işaretli iki sayı. (a) $8 + (-3)$: üç sıfır çifti ve geriye kalan 5 pozitif pul var, bu yüzden toplam 5'tir. (b) $6 + (-9)$: altı sıfır çifti ve geriye kalan 3 negatif pul var, bu yüzden toplam $-3$'tür.
:::

::: proposition prop:iad-different-signs (Farklı işaretli iki sayıyı toplama)
Pozitif bir sayıyla negatif bir sayıyı toplamak için küçük mutlak değeri büyük olandan çıkarın. Toplam, mutlak değeri büyük olan sayının işaretini alır. İki mutlak değer eşitse toplam 0'dır.
:::

::: proof
İki sayıyı sayma pullarıyla gösterin: bir grup pozitif pul ve bir grup negatif pul. Küçük gruptaki her pul, büyük gruptaki bir pulla bir sıfır çifti oluşturur. Böylece sıfır çiftlerinin sayısı küçük mutlak değere eşittir. Geriye kalan pulların hepsi büyük gruptan gelir, bu yüzden onun türündendir. Bu pulların sayısı, büyük mutlak değerden küçük mutlak değerin çıkarılmasıyla bulunur. İki mutlak değer eşitse her pul bir sıfır çiftindedir ve toplam 0'dır.
:::

::: example ex:iad-rules (Kuralları kullanmak)
1. $-7 + 4$: farklı işaretler. $7 - 4 = 3$ ve mutlak değeri daha büyük olan $-7$'dir, bu yüzden toplam $-3$'tür.
2. $8 + (-3)$: farklı işaretler. $8 - 3 = 5$ ve mutlak değeri daha büyük olan $8$'dir, bu yüzden toplam $5$'tir.
3. $-348 + 275$: farklı işaretler. $348 - 275 = 73$ ve mutlak değeri daha büyük olan $-348$'dir, bu yüzden toplam $-73$'tür.
4. $-46.8 + (-19.5)$: aynı işaretler. $46.8 + 19.5 = 66.3$, bu yüzden toplam $-66.3$'tür.
5. $\tfrac{2}{3} + (-\tfrac{1}{4})$: farklı işaretler. $\tfrac{2}{3} - \tfrac{1}{4} = \tfrac{8}{12} - \tfrac{3}{12} = \tfrac{5}{12}$ ve mutlak değeri daha büyük olan $\tfrac{2}{3}$'dir, bu yüzden toplam $\tfrac{5}{12}$'tir.
:::

::: example ex:iad-rules-non (Örnek olmayan bir durum)
Leo, $-7 + 4 = -11$ yazar. Mutlak değerleri, aynı işaretli iki sayıda olduğu gibi topladı. Ama $-7$ ile $4$ farklı işaretlidir, bu yüzden dört sıfır çifti birbirini götürür. Kısa bir kontrol hatayı gösterir: @prop:iad-direction gereğince pozitif bir sayı eklemek daha büyük bir sayı vermelidir ve $-11$, $-7$'den küçüktür.
:::

## Herhangi iki sayı için bir yöntem

Bu iki kural birlikte tek bir yöntem verir.

::: example ex:iad-method (Herhangi iki sayıyı toplama)
$-15 + 23$ toplamını bulun.

Adım 1. İşaretlere bakın. Bir sayı negatif, biri pozitiftir; bu yüzden farklı işaretler için kuralı kullanın.

Adım 2. Mutlak değerleri bulun. $\lvert -15 \rvert = 15$ ve $\lvert 23 \rvert = 23$.

Adım 3. Küçük mutlak değeri büyük olandan çıkarın. $23 - 15 = 8$.

Adım 4. Sonuca, mutlak değeri büyük olan sayının işaretini verin. Bu sayı pozitif olan $23$'tür. Böylece $-15 + 23 = 8$.

Adım 5. Bir hareketle kontrol edin. $-15$'ten sağa doğru 23 birimlik bir hareket, 15 birim sonra 0'ı geçer ve 8 birim daha ilerler. 8'de biter.
:::

::: pitfall pit:iad-sign-larger (Daha büyük mutlak değerin işareti)
Farklı işaretli iki sayının toplamında sonucun işareti, mutlak değeri büyük olan sayının işaretidir. İlk sayının işareti değildir, daha büyük sayının işareti de değildir. $-15 + 23$ toplamında ilk sayı negatiftir ama toplam pozitiftir.
:::

::: check chk:iad-rules-for-adding
1. $-9 + (-6)$, $-9 + 6$, $9 + (-6)$ ve $-6 + 9$ toplamlarını bulun.
2. $-125 + 80$ ve $-3.6 + (-4.5)$ toplamlarını bulun.
3. $-\tfrac{3}{4} + \tfrac{1}{2}$ toplamını bulun.
4. Mai şöyle diyor: “İki negatif sayının toplamı her zaman negatiftir, iki pozitif sayının toplamı her zaman pozitiftir.” Haklı mı? Pozitif bir sayıyla negatif bir sayının toplamı hakkında ne söyleyebilirsiniz?
:::
