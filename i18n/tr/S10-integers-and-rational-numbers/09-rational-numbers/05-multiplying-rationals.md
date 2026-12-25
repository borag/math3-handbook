---
title: Rasyonel sayılarla çarpma ve bölme
source: content/S10-integers-and-rational-numbers/09-rational-numbers/05-multiplying-rationals.md
source_hash: "eb88a8f1"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Kurak bir yazda gölün seviyesi her hafta $\tfrac{3}{4}$ metre düşer. Bu yüzden haftalık değişimi $-\tfrac{3}{4}$ metredir. 2 haftada seviye $2 \times (-\tfrac{3}{4}) = -\tfrac{3}{2}$ metre değişir. 2 hafta önce seviye bugüne göre nasıldı? Geçmişteki zaman negatiftir, bu yüzden $(-2) \times (-\tfrac{3}{4})$ işlemine ihtiyacımız var. İki hafta önce su $\tfrac{3}{2}$ metre daha yüksekti. Bölüm 5'teki işaret kurallarının da söylediği gibi $(-2) \times (-\tfrac{3}{4}) = \tfrac{3}{2}$ olur.

::: proposition prop:rq-multiply (Rasyonel sayıları çarpmak)
$a$ ve $c$ tam sayıları ile 0'dan farklı $b$ ve $d$ doğal sayıları için
$$\frac{a}{b} \times \frac{c}{d} = \frac{a \times c}{b \times d}.$$
Böylece işaret kuralları geçerlidir: aynı işaretli iki sayının çarpımı pozitif, farklı işaretli iki sayının çarpımı negatiftir.
:::

::: proof
$a$ ve $c$ doğal sayıları için bu, önceki kitaplarda verilen kesirlerle çarpma kuralıdır. Bölüm 5'te işaret kuralları aritmetiğin özelliklerinden elde edilmişti: değişme, birleşme ve dağılma özellikleri ile $q + (-q) = 0$. Bu özellikler bütün rasyonel sayılar için geçerlidir, bu yüzden işaret kuralları da geçerlidir. Böylece $(-\tfrac{a}{b}) \times \tfrac{c}{d} = -(\tfrac{a}{b} \times \tfrac{c}{d})$ ve $(-\tfrac{a}{b}) \times (-\tfrac{c}{d}) = \tfrac{a}{b} \times \tfrac{c}{d}$ olur. $-\tfrac{a}{b} = \tfrac{-a}{b}$ eşitliğiyle birlikte bu, formülün payı negatif olan hâlidir.
:::

::: example ex:rq-multiply (Çarpımlar)
1. $(-\tfrac{2}{3}) \times (-\tfrac{9}{4}) = \tfrac{18}{12} = \tfrac{3}{2}$. İşaretler aynı olduğu için çarpım pozitiftir.
2. $\tfrac{5}{6} \times (-\tfrac{3}{10}) = -\tfrac{15}{60} = -\tfrac{1}{4}$.
3. $(-1.2) \times 0.5 = -0.6$, çünkü $1.2 \times 0.5 = 0.6$.
4. $(-\tfrac{1}{2}) \times (-\tfrac{1}{2}) \times (-\tfrac{1}{2}) = -\tfrac{1}{8}$: üç negatif çarpan negatif bir çarpım verir.
:::

## Çarpmaya göre tersler

Çarpımları 1 olan iki sayı birbirinin çarpmaya göre tersidir; $\tfrac{2}{3}$ ve $\tfrac{3}{2}$ gibi. $-2$'nin çarpmaya göre tersi nedir? $-2$ ile çarpıldığında 1 veren bir sayı arıyoruz. Çarpım pozitif olmalıdır, bu yüzden sayı negatif olmalıdır. Bu sayı $-\tfrac{1}{2}$'dir, çünkü $(-2) \times (-\tfrac{1}{2}) = 1$.

::: definition def:rq-reciprocal (Çarpmaya göre ters) {lean="none: the school word for the inverse of a rational number that is not 0; Mathlib has Rat.inv and mul_inv_cancel"}
0'dan farklı bir $p$ rasyonel sayısının çarpmaya göre tersi, $p \times r = 1$ eşitliğini sağlayan $r$ sayısıdır.
:::

::: proposition prop:rq-reciprocal-sign (Negatif bir sayının çarpmaya göre tersi)
0'dan farklı $a$ ve $b$ doğal sayıları için $-\tfrac{a}{b}$ sayısının çarpmaya göre tersi $-\tfrac{b}{a}$'dir. Bir sayı ile çarpmaya göre tersi her zaman aynı işaretlidir.
:::

::: proof
@prop:rq-multiply gereğince, $(-\tfrac{a}{b}) \times (-\tfrac{b}{a}) = \tfrac{a \times b}{b \times a} = 1$. Bu yüzden $-\tfrac{b}{a}$, $-\tfrac{a}{b}$ sayısının çarpmaya göre tersidir. $p \times r = 1$ ise çarpım pozitiftir, dolayısıyla $p$ ve $r$ aynı işaretlidir. 0 sayısının çarpmaya göre tersi yoktur, çünkü her $r$ için $0 \times r = 0$ olur.
:::

@fig:rq-reciprocal, sayı doğrusunda bazı sayıları çarpmaya göre tersleriyle birleştirir. Yaylar hiçbir zaman 0'ı geçmez. 1 ve $-1$ sayılarının çarpmaya göre tersi yine kendileridir.

::: figure fig:rq-reciprocal {fig=s10-rq-reciprocal width=0.9}
Her yay bir sayıyı çarpmaya göre tersiyle birleştirir: 2 ve $\tfrac{1}{2}$, 3 ve $\tfrac{1}{3}$, $-2$ ve $-\tfrac{1}{2}$, $-3$ ve $-\tfrac{1}{3}$. İçi boş noktalarla gösterilen 1 ve $-1$ sayılarının çarpmaya göre tersi kendileridir.
:::

::: example ex:rq-reciprocal-non (Örnek olmayan bir durum)
Leo, $-\tfrac{2}{3}$ sayısının çarpmaya göre tersinin $\tfrac{3}{2}$ olduğunu söylüyor. Kontrol ediyor: $(-\tfrac{2}{3}) \times \tfrac{3}{2} = -1$, 1 değil. Kesri ters çevirmek işareti değiştirmez. Çarpmaya göre tersi $-\tfrac{3}{2}$'tür.
:::

## Bölme

::: proposition prop:rq-divide (Bölmek, çarpmaya göre tersle çarpmaktır)
$p$ ve $q$ rasyonel sayıları için, $q$ 0'dan farklı olmak üzere, $p \div q = p \times r$ eşitliği geçerlidir; burada $r$, $q$ sayısının çarpmaya göre tersidir.
:::

::: proof
Bölüm 6'ya göre $p \div q$, $c \times q = p$ eşitliğini sağlayan tek $c$ sayısıdır. $c = p \times r$ deneyin. Birleşme özelliği gereğince $(p \times r) \times q = p \times (r \times q) = p \times 1 = p$. Böylece $p \times r$ koşulu sağlar ve bölüm yalnızca bir tanedir.
:::

Böylece Bölüm 6'daki bölme için işaret kuralları da bütün rasyonel sayılarda geçerlidir. Örneğin, $(-\tfrac{3}{4}) \div (-\tfrac{1}{2}) = (-\tfrac{3}{4}) \times (-2) = \tfrac{3}{2}$.

## Her bölme işlemi için bir yöntem

::: example ex:rq-method-divide (İki rasyonel sayıyı bölmek)
$(-\tfrac{5}{6}) \div \tfrac{10}{9}$ işleminin sonucunu bulun.

Adım 1. İşareti belirleyin. İşaretler farklı olduğu için bölüm negatiftir.

Adım 2. Bölmeyi, $\tfrac{10}{9}$ sayısının çarpmaya göre tersi olan $\tfrac{9}{10}$ ile çarpmaya dönüştürün.

Adım 3. Mutlak değerleri çarpın: $\tfrac{5}{6} \times \tfrac{9}{10} = \tfrac{45}{60} = \tfrac{3}{4}$.

Adım 4. Böylece $(-\tfrac{5}{6}) \div \tfrac{10}{9} = -\tfrac{3}{4}$. Kontrol: $(-\tfrac{3}{4}) \times \tfrac{10}{9} = -\tfrac{30}{36} = -\tfrac{5}{6}$.
:::

::: pitfall pit:rq-reciprocal-opposite (Çarpmaya göre ters, ters işaretli sayı değildir)
$-2$ ile 2 ters işaretli sayılardır, çünkü $(-2) + 2 = 0$. $-2$'nin çarpmaya göre tersi $-\tfrac{1}{2}$'dir, çünkü $(-2) \times (-\tfrac{1}{2}) = 1$. Ters işaretli sayıya geçmek işareti değiştirir ve mutlak değeri korur. Çarpmaya göre ters ise işareti korur ve kesri ters çevirir.
:::

::: check chk:rq-multiplying-rationals
1. $(-\tfrac{4}{9}) \times \tfrac{3}{8}$ ve $(-\tfrac{4}{9}) \times (-\tfrac{3}{8})$ işlemlerinin sonucunu bulun.
2. $-5$, $-\tfrac{3}{7}$ ve $-0.25$ sayılarının çarpmaya göre terslerini bulun.
3. $\tfrac{2}{3} \div (-\tfrac{4}{9})$ işleminin sonucunu bulun.
4. Bir dalgıç 4 eşit adımın her birinde 1.5 metre aşağı iner. Toplam değişimi bir çarpım olarak yazın ve sonucu bulun.
:::
