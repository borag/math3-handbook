---
title: Negatif bir sayıyı çıkarmak
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/03-subtracting-a-negative.md
source_hash: "dbed8f3c"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Açılıştaki soruya dönelim. Sabah hava $-3$ °C, öğleden sonra ise 5 °C. Artış $5 - (-3)$'tür. Mai termometrede 8 derece saydı. Şimdi @sec:adding-the-opposite içindeki kural bize nedenini açıklıyor: $5 - (-3) = 5 + 3 = 8$.

## Negatif bir sayının ters işaretli sayısı

$-3$'ü çıkarmak için $-3$'ün ters işaretli sayısını ekleyin. Bölüm 2'ye göre $-3$'ün ters işaretli sayısı 3'tür. Demek ki $-3$'ü çıkarmak, 3 eklemekle aynıdır.

::: proposition prop:isb-minus-negative (Negatif bir sayıyı çıkarmak)
Her $a$ ve $b$ sayısı için
$$a - (-b) = a + b.$$
:::

::: proof
@thm:isb-add-opposite içinde $b$ yerine $-b$ koyun. Teorem $a - (-b) = a + (-(-b))$ eşitliğini verir. Bölüm 2'ye göre $b$'nin ters işaretli sayısının ters işaretli sayısı yine $b$'dir. Böylece $a - (-b) = a + b$.
:::

Bir örüntü kuralı destekler. Tabloda çıkardığımız sayı her satırda 1 azalır. Bu yüzden fark her satırda 1 artar. Örüntü 0'ı geçince de sürer ve $5 - (-3) = 8$ verir. İspat, örüntünün doğru olduğunu gösterir.

| Fark | Değer |
| --- | --- |
| $5 - 2$ | $3$ |
| $5 - 1$ | $4$ |
| $5 - 0$ | $5$ |
| $5 - (-1)$ | $6$ |
| $5 - (-2)$ | $7$ |
| $5 - (-3)$ | $8$ |

## Bir borcu silmek

Pullar üçüncü bir bakış açısı sunar. $2 - (-3)$ farkını bulmak için 3 negatif pul çıkarmanız gerekir. @fig:isb-take-negative içindeki gibi 2 pozitif pulla başlayın ve 3 sıfır çifti ekleyin. Sonra 3 negatif pulu çıkarın. Geriye 5 pozitif pul kalır, böylece $2 - (-3) = 5$.

::: figure fig:isb-take-negative {fig=s10-isb-take-negative width=0.9}
$2 - (-3)$ işleminin pullarla gösterimi. (a) 2 sayısının 5 pozitif ve 3 negatif pulla gösterimi. (b) 3 negatif pul çıkarılır ve 5 pozitif pul kalır. Böylece $2 - (-3) = 5$.
:::

@fig:isb-take-negative ve @fig:isb-take-positive içindeki gruplar başlangıçta aynıdır. Pozitif pulları çıkardığınızda değer azalır. Negatif pulları çıkardığınızda değer artar. Para da aynı hikâyeyi anlatır. Negatif bir pulu 1 liralık bir borç olarak düşünün. 3 liralık bir borç silinirse 3 lira daha zengin olursunuz.

::: example ex:isb-minus-negative (Negatif sayıları çıkarmak)
1. $5 - (-2) = 5 + 2 = 7$.
2. $-7 - (-3) = -7 + 3 = -4$.
3. $-3 - (-8) = -3 + 8 = 5$.
4. $0 - (-6) = 0 + 6 = 6$.
5. $-2.5 - (-1.5) = -2.5 + 1.5 = -1$.
:::

::: example ex:isb-minus-non (Örnek olmayan bir durum)
Leo $-3 - 5 = 2$ yazıyor ve şöyle diyor: “İki eksi bir artı eder.” Ama $-3 - 5$ ifadesinde yalnızca bir çıkarma vardır. İlk eksi işareti $-3$ negatif sayısının işaretidir ve “negatif üç” diye okunur. İkinci eksi işareti “eksi” diye okunur. Burada negatif bir sayı çıkarılmıyor. Kurala göre $-3 - 5 = -3 + (-5) = -8$. Sayı doğrusunda 5'ten $-3$'e hareket 8 birim sola gider.
:::

## Birden çok toplama ve çıkarma işlemi

Çıkarma işleminin değişme özelliği yoktur: $8 - 3 = 5$, ama $3 - 8 = -5$. Birleşme özelliği de yoktur: $(10 - 4) - 3 = 3$, ama $10 - (4 - 3) = 9$. Bu yüzden bir çıkarmada sırayı ya da gruplamayı değiştirmeyin. Ama önce her çıkarmayı toplamaya dönüştürebilirsiniz. O zaman elinizde bir toplam olur ve toplama işleminin özellikleri yeniden geçerli olur.

::: example ex:isb-long (Uzun bir hesaplama)
$7 - 12 - (-3) + (-5) - (-9)$ işleminin sonucunu bulun.

Adım 1. Her çıkarmayı, ters işaretli sayıyı eklemeye dönüştürün: $7 + (-12) + 3 + (-5) + 9$.

Adım 2. Pozitif sayıları toplayın: $7 + 3 + 9 = 19$.

Adım 3. Negatif sayıları toplayın: $-12 + (-5) = -17$.

Adım 4. İki sonucu toplayın: $19 + (-17) = 2$.

Adım 5. Soldan sağa kontrol edin: $7 - 12 = -5$, sonra $-5 - (-3) = -2$, sonra $-2 + (-5) = -7$, sonra $-7 - (-9) = 2$. İki cevap aynı.
:::

::: pitfall pit:isb-minus-five (Her işareti sesli okuyun)
$-3 - 5$ ve $-3 - 6$ işlemlerinin cevapları $-8$ ve $-9$'dur. Bunlar 2, $-2$, 3 ya da $-3$ değildir. İşaretleri sesli okuyun: “negatif üç eksi beş”. Yalnızca negatif bir sayıyı çıkarmak toplamaya dönüşür: $5 - (-3) = 5 + 3$. Bir eksi işareti ifadenin başındaysa sayıya aittir.
:::

::: check chk:isb-subtracting-a-negative
1. $4 - (-6)$, $-4 - (-6)$ ve $-4 - 6$ farklarını bulun.
2. $-3 - 6$ ve $-3 - (-6)$ farklarını bulun.
3. Gece yarısı hava $-8$ °C, öğlen ise 3 °C. Sıcaklık kaç derece yükseldi? Artışı bir fark olarak yazın.
4. $10 - 4 - (-2) - 9$ işleminin sonucunu bulun.
:::
