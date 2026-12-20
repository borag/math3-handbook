---
title: Sıfır çiftleri
source: content/S10-integers-and-rational-numbers/03-adding-integers/02-zero-pairs.md
source_hash: "46d667e7"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Leo, bir torba pulla bir oyun oynuyor. Üzerinde artı bulunan dolu bir pul 1 puan, üzerinde eksi bulunan beyaz bir pul $-1$ puan değerindedir. Torbadan 3 artı pulu ve 3 eksi pulu çıkarıyor. Puanı kaçtır? Her artı pulu bir eksi pulunu götürdüğü için puanı 0 olur. Bu tür pullar, sayı doğrusu olmadan toplama yapmanın ikinci bir yolunu sunar.

## İşaretli pullar

@fig:iad-zero-pair iki tür pulu gösteriyor. Pozitif bir pul 1, negatif bir pul $-1$ değerindedir. Bir pul grubunun değeri, bütün pullarının değerlerinin toplamıdır. Bir pozitif pul ve bir negatif pul birlikte $1 + (-1)$ değerindedir. Sayı doğrusunda bu, 1'den başlayıp 1 birim sola gitmektir ve hareket 0'da biter.

::: figure fig:iad-zero-pair {fig=s10-iad-zero-pair width=0.95}
(a) Pozitif bir pul 1, negatif bir pul $-1$ değerindedir. (b) Her türden bir pul, 0 değerinde bir sıfır çifti oluşturur. (c) Üç sıfır çiftinin değeri de 0'dır.
:::

::: definition def:iad-zero-pair (Sıfır çifti) {lean="none: a school model for the sum of a number and its opposite; the proposition below states the rule"}
Bir pozitif pul ve bir negatif pul birlikte bir **sıfır çifti** oluşturur. Bir sıfır çiftinin değeri 0'dır.
:::

Her sıfır çiftinin değeri 0 olduğundan, kaç tane sıfır çifti olursa olsun toplam değerleri de 0'dır. Bu, yalnızca pullar için değil, sayılar için de doğrudur. Bir sayı ile ters işaretli sayısı birbirini götürür.

::: proposition prop:iad-opposites-cancel (Bir sayı ile ters işaretli sayısının toplamı)
Her $a$ sayısı için
$$a + (-a) = 0.$$
:::

::: proof
$a$ pozitifse $a$'dan başlayın ve $\lvert -a \rvert = a$ birim sola ilerleyin. Bu, tam olarak $a$'dan 0'a olan uzaklıktır, bu yüzden hareket 0'da biter. $a$ negatifse $-a$ pozitiftir. 0'ın $\lvert a \rvert$ birim solunda bulunan $a$'dan başlayın ve $\lvert a \rvert$ birim sağa ilerleyin. Hareket 0'da biter. $a = 0$ ise $0 + 0 = 0$ olur.
:::

Böylece $5 + (-5) = 0$, $-2.5 + 2.5 = 0$ ve $-\tfrac{1}{3} + \tfrac{1}{3} = 0$ olur. Pullarla düşünürsek 5 pozitif pul ve 5 negatif pul 5 sıfır çifti oluşturur ve bunların toplam değeri 0'dır.

::: example ex:iad-zero-pair-non (Örnek olmayan bir durum)
İki negatif pul bir sıfır çifti değildir. Değerleri $-1 + (-1) = -2$'dir. Bir sıfır çifti için her türden bir pul gerekir. Aynı şekilde $-5 + (-5)$, 0 değildir: $-10$'dur.
:::

## Aynı değeri göstermenin birçok yolu

Bir pul grubu aynı sayıyı birçok yolla gösterebilir. @fig:iad-same-value, değeri 2 olan üç grubu gösteriyor. İlk grupta 2 pozitif pul var. İkincisinde 3 pozitif ve 1 negatif pul var: bir sıfır çifti ve geriye kalan 2 pozitif pul. Üçüncüsünde 5 pozitif ve 3 negatif pul var: üç sıfır çifti ve geriye kalan 2 pozitif pul.

::: figure fig:iad-same-value {fig=s10-iad-same-value width=1}
Her birinin değeri 2 olan üç pul grubu. (a) 2 pozitif pul. (b) 3 pozitif ve 1 negatif pul. (c) 5 pozitif ve 3 negatif pul. Kesik çizgili halkalar sıfır çiftlerini gösteriyor.
:::

::: proposition prop:iad-add-zero-pairs (Sıfır çiftleri değeri değiştirmez)
Bir pul grubuna sıfır çiftleri eklerseniz ya da gruptan sıfır çiftleri çıkarırsanız grubun değeri aynı kalır.
:::

::: proof
Bir grubun değeri, bütün pullarının toplamıdır. Bir sıfır çiftinin değeri 0'dır. Gruba bir sıfır çifti koymak değere 0 ekler, gruptan bir sıfır çifti çıkarmak ise değerden 0 çıkarır. @prop:iad-direction gereğince, 0 eklemek bir sayıyı değiştirmez. Böylece değer aynı kalır.
:::

Bir grubun değerini bulmak için bütün sıfır çiftlerini çıkarın. Geriye kalan pulların hepsi aynı türdendir ve onları sayabilirsiniz.

## Pullarla toplama

İki sayıyı pullarla toplamak için her sayıyı bir grupla gösterin, iki grubu birleştirin ve sıfır çiftlerini çıkarın. @fig:iad-counters-sum, açılış sorusundaki $-7 + 4$ toplamını gösteriyor.

::: figure fig:iad-counters-sum {fig=s10-iad-counters-sum width=0.75}
Pullarla $-7 + 4$ toplamı: 7 negatif pul ve 4 pozitif pul. Dört sıfır çiftinin değeri 0'dır ve 3 negatif pul kalır. Böylece $-7 + 4 = -3$ olur.
:::

::: example ex:iad-counters (Pullarla toplama)
$-7 + 4$ toplamını pullarla bulun.

Adım 1. İlk sayıyı gösterin. $-7$ için 7 negatif pul koyun.

Adım 2. İkinci sayıyı gösterin. $4$ için 4 pozitif pul koyun.

Adım 3. Sıfır çiftleri oluşturun. Her pozitif pul bir negatif pulla eşleşir. Böylece 4 sıfır çifti oluşur.

Adım 4. Sıfır çiftlerini çıkarın ve kalanları sayın. Geriye değeri $-3$ olan 3 negatif pul kalır. Böylece, Mai'nin termometreyle bulduğu gibi, $-7 + 4 = -3$ olur.
:::

::: pitfall pit:iad-left-over (Geriye kalan pulların işaretini koruyun)
Sıfır çiftlerini çıkardıktan sonra geriye kalan pulların türüne bakın. @fig:iad-counters-sum içinde 3 pul kalır ve bunlar negatiftir. Bu yüzden toplam 3 değil, $-3$'tür. Geriye kalan pulların türü, toplamın işaretini verir.
:::

::: check chk:iad-zero-pairs
1. $9 + (-9)$, $-0.4 + 0.4$ ve $-12 + 12$ toplamlarını bulun.
2. İçinde 6 pul bulunan ve değeri $-2$ olan bir pul grubu çizin.
3. $5 + (-8)$ ve $-6 + 2$ toplamlarını pullarla bulun.
4. Bir grupta 7 pozitif ve 4 negatif pul var. 3 sıfır çifti daha ekliyorsunuz. Grubun değeri şimdi nedir?
:::
