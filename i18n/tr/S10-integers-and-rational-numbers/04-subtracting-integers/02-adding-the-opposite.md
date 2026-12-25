---
title: Ters işaretli sayıyı eklemek
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/02-adding-the-opposite.md
source_hash: "9742265f"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Sayı doğrusundaki hareketler küçük sayılarda iyi işler. Peki $-348 - 275$ kaçtır? Sayı doğrusunda birimleri saymak uzun sürer. Bölüm 3'te toplama için hızlı kurallar öğrendiniz. Bu kısımda her çıkarmayı bir toplamaya dönüştüren bir kuralı ispatlayacaksınız. Sonra işi toplama kuralları yapar.

## Aynı noktaya giden iki yol

$3 - 5$ ve $3 + (-5)$ işlemlerine bakın. İlki 5'ten 3'e harekettir. Bu hareket 2 birim sola gider, bu yüzden $3 - 5 = -2$. İkincisi 3'ten başlar ve 5 birim sola gider, $-2$'de biter. @fig:isb-same-move ikisini de gösteriyor. Cevaplar aynıdır.

::: figure fig:isb-same-move {fig=s10-isb-same-move width=1}
(a) $3 - 5$, 5'ten 3'e harekettir, yani $-2$'dir. (b) $3 + (-5)$, 3'ten başlar ve 5 birim sola, $-2$'ye gider. Böylece $3 - 5 = 3 + (-5)$.
:::

Aynı şey başka sayılarla da olur. Tablo birkaç farkı toplamlarla karşılaştırıyor.

| Fark | Toplam | Değer |
| --- | --- | --- |
| $8 - 3$ | $8 + (-3)$ | $5$ |
| $2 - 6$ | $2 + (-6)$ | $-4$ |
| $-1 - 4$ | $-1 + (-4)$ | $-5$ |
| $-7 - (-2)$ | $-7 + 2$ | $-5$ |

Her satırda toplam, eksi işaretinden sonra gelen sayının [[opposite-number|ters işaretli sayısını]] ekler. Bir tablo bir örüntü gösterir ama örüntünün bütün sayılar için sürdüğünü ispatlamaz. İspat şimdi geliyor.

::: theorem thm:isb-add-opposite (Çıkarma, ters işaretli sayıyı eklemektir)
Her $a$ ve $b$ sayısı için
$$a - b = a + (-b).$$
:::

::: proof
Tanıma göre $a - b$, $a$'yı elde etmek için $b$'ye eklediğiniz sayıdır. Bu yüzden $a + (-b)$'nin böyle bir sayı olduğunu, yani $b$ ile $a + (-b)$'nin toplamının $a$ olduğunu göstermeliyiz. Değişme ve birleşme özellikleri sayesinde bir toplamda terimlerin sırasını ve gruplanmasını değiştirebiliriz. Böylece $b + (a + (-b)) = a + (b + (-b))$. Bölüm 3'e göre bir sayı ile ters işaretli sayısının toplamı 0'dır, bu yüzden bu toplam $a + 0 = a$ olur. Ayrıca $b$'den $a$'ya tek bir hareket vardır. Dolayısıyla $b$'ye eklendiğinde $a$ veren tek bir sayı vardır. Bu sayı $a - b$'dir ve aynı zamanda $a + (-b)$'dir.
:::

## Pullarla çıkarma

Aynı kuralı pullar da gösterir. $2 - 5$ farkını bulmak için 2 pozitif pulla başlayın. 5 pozitif pul çıkarmanız gerekir ama yalnızca 2 tane var. Bu yüzden 3 [[zero-pair|sıfır çifti]] ekleyin. Bunların değeri 0'dır, bu yüzden grubun değeri hâlâ 2'dir ama artık grupta 5 pozitif pul vardır. Bunları çıkarın. Geriye 3 negatif pul kalır, yani $2 - 5 = -3$. @fig:isb-take-positive iki adımı gösteriyor.

::: figure fig:isb-take-positive {fig=s10-isb-take-positive width=0.9}
Pullarla $2 - 5$. (a) 2 sayısının 5 pozitif ve 3 negatif pulla gösterimi: üç sıfır çifti eklenmiştir. (b) 5 pozitif pul çıkarılır ve 3 negatif pul kalır. Böylece $2 - 5 = -3$.
:::

5 pozitif pulu çıkardığınızda kalan grup, 5 negatif pul ekleyip sonra 5 sıfır çiftini çıkardığınızda kalan grupla aynıdır. Bu yüzden 5 çıkarmak, $-5$ eklemekle aynı sonucu verir: $2 - 5 = 2 + (-5)$.

::: example ex:isb-add-opp (Ters işaretli sayıyı ekleme)
1. $4 - 9 = 4 + (-9) = -5$.
2. $-6 - 2 = -6 + (-2) = -8$.
3. $-348 - 275 = -348 + (-275) = -623$.
4. $1.5 - 4 = 1.5 + (-4) = -2.5$.
5. $\tfrac{1}{3} - \tfrac{1}{2} = \tfrac{1}{3} + (-\tfrac{1}{2}) = \tfrac{2}{6} + (-\tfrac{3}{6}) = -\tfrac{1}{6}$.
:::

::: example ex:isb-add-opp-non (Örnek olmayan bir durum)
Leo $4 - 9 = -4 + 9 = 5$ yazıyor. İlk sayının işaretini değiştirdi. Oysa kural yalnızca eksi işaretinden sonra gelen sayıyı değiştirir. İlk sayı olduğu gibi kalır. Doğru cevap $4 - 9 = 4 + (-9) = -5$'tir. Kontrol hatayı gösterir: $9 + 5 = 14$ eder, 4 değil; oysa $9 + (-5) = 4$.
:::

## Her fark için bir yöntem

::: example ex:isb-rewrite (Herhangi iki sayıyı çıkarma)
$-15 - 27$ farkını bulun.

Adım 1. Çıkarmayı, ters işaretli sayıyı eklemeye dönüştürün. 27'nin ters işaretli sayısı $-27$'dir, bu yüzden $-15 - 27 = -15 + (-27)$.

Adım 2. İşaretlere bakın. İki sayı da negatiftir, bu yüzden Bölüm 3'teki aynı işaretli sayıları toplama kuralını kullanın.

Adım 3. Mutlak değerleri toplayın: $15 + 27 = 42$.

Adım 4. İşareti koruyun. İki sayı da negatif olduğu için $-15 - 27 = -42$.

Adım 5. Tanımla kontrol edin: $27 + (-42) = -15$. Bu doğrudur.
:::

::: pitfall pit:isb-change-both (Bir değil, iki değişiklik)
Kuralı kullanmak için iki değişiklik yapın. Eksi işareti artı işareti olur, ondan sonra gelen sayının yerine de ters işaretli sayısı yazılır. İlk sayıyı olduğu gibi bırakın. Yalnızca bir değişiklik yaparsanız cevap yanlış olur: $8 - 3$, $8 + 3$ değildir ve $8 - (-3)$ de değildir.
:::

::: check chk:isb-adding-the-opposite
1. Her farkı bir toplam olarak yazın ve sonucu bulun: $3 - 8$, $-5 - 4$ ve $0 - 7$.
2. $2.5 - 6$ ve $-\tfrac{1}{4} - \tfrac{1}{2}$ farklarını bulun.
3. $1 - 4$ işlemini pullarla gösterin. Kaç sıfır çifti eklemeniz gerekir?
4. Mai şöyle diyor: “$a - b = a + (-b)$ kuralı yalnızca $b$ pozitifken geçerlidir.” Dediği doğru mu? İspata bakın.
:::
