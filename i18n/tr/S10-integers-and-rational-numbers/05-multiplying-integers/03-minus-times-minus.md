---
title: Eksi çarpı eksi
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/03-minus-times-minus.md
source_hash: "34a4f6b7"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Şimdi asıl soru: $(-3) \times (-4)$ kaçtır? Tekrarlı toplama buna cevap veremez. Değişme özelliği de yardımcı olmaz, çünkü iki çarpan da negatiftir. Önce bir örüntüye bakın. Tabloda ikinci çarpan her satırda 1 azalıyor, çarpım ise 3 artıyor.

| Çarpım | Değer |
| --- | --- |
| $(-3) \times 3$ | $-9$ |
| $(-3) \times 2$ | $-6$ |
| $(-3) \times 1$ | $-3$ |
| $(-3) \times 0$ | $0$ |
| $(-3) \times (-1)$ | $?$ |
| $(-3) \times (-2)$ | $?$ |

Örüntü sürerse sonraki değerler 3 ve 6 olur. Açılıştaki su deposu da aynı türden bir cevap verir: $(-3) \times (-4) = 12$. Ama bir örüntü ispat değildir. Örüntü neden sürmek zorundadır? İspat, dağılma özelliğinden gelir.

## İspat

::: theorem thm:imu-minus-one-squared (Eksi bir çarpı eksi bir)
$$(-1) \times (-1) = 1.$$
:::

::: proof
@prop:imu-zero ve değişme özelliği gereğince $(-1) \times 0 = 0$. 0'ı $1 + (-1)$ biçiminde yazın. O zaman dağılma özelliğiyle
$$0 = (-1) \times (1 + (-1)) = (-1) \times 1 + (-1) \times (-1),$$
olur. Etkisiz eleman özelliği gereğince $(-1) \times 1 = -1$. Böylece $0 = -1 + (-1) \times (-1)$ elde ederiz. Bu eşitlik, $(-1) \times (-1)$ ifadesinin $-1$ ile toplandığında 0 veren bir sayı olduğunu söyler. Bunu yapan tek sayı, $-1$'in ters işaretli sayısı olan 1'dir. Öyleyse $(-1) \times (-1) = 1$.
:::

İspat yalnızca Bölüm 3'teki özellikleri ve kuralları kullanır. Negatif sayılar için de bu özelliklerin geçerli olması isteniyorsa başka seçenek yoktur: $(-1) \times (-1)$, 1 olmalıdır. Bununla işaretli sayıların bütün çarpımları bulunur.

::: theorem thm:imu-sign-rules (İşaret kuralları)
Bütün $a$ ve $b$ sayıları için
$$(-a) \times b = -(a \times b), \qquad a \times (-b) = -(a \times b), \qquad (-a) \times (-b) = a \times b.$$
:::

::: proof
@prop:imu-minus-one gereğince $-a = (-1) \times a$ ve $-b = (-1) \times b$. Birinci kural için birleşme özelliğine göre $(-a) \times b = ((-1) \times a) \times b = (-1) \times (a \times b)$ olur ve @prop:imu-minus-one gereğince bu da $-(a \times b)$ eder. İkinci kural, değişme özelliğiyle birinci kuraldan çıkar. Üçüncü kural için değişme ve birleşme özellikleri iki $-1$ çarpanını bir araya getirmemizi sağlar:
$$(-a) \times (-b) = ((-1) \times a) \times ((-1) \times b) = ((-1) \times (-1)) \times (a \times b) = 1 \times (a \times b) = a \times b.$$
Son adımlarda @thm:imu-minus-one-squared ve etkisiz eleman özelliği kullanılır.
:::

Sözle ifade edersek: iki sayıyı çarpmak için sayıların [[absolute-value-as-distance|mutlak değerlerini]] çarpın. İşaretler aynıysa çarpım pozitif, farklıysa negatiftir. @fig:imu-grid, $-3$ ile 3 arasındaki sayıların çarpımlarını gösterir. Negatif çarpımlar, çarpanların işaretlerinin farklı olduğu iki köşeyi doldurur.

::: figure fig:imu-grid {fig=s10-imu-grid width=0.65}
$-3$ ile 3 arasındaki $a$ ve $b$ sayıları için $a \times b$ çarpımları. Taralı hücrelerin çarpımları negatiftir. Bunlar, bir çarpanın negatif, diğerinin pozitif olduğu iki köşededir.
:::

::: example ex:imu-sign-rules (Kuralları kullanmak)
1. $(-2) \times (-5) = 2 \times 5 = 10$.
2. $(-4) \times (-6) = 24$.
3. $(-4) \times 3 = -12$ ve $4 \times (-3) = -12$.
4. $(-1.5) \times (-4) = 6$.
5. $(-\tfrac{2}{3}) \times \tfrac{3}{4} = -\tfrac{6}{12} = -\tfrac{1}{2}$.
:::

::: example ex:imu-sign-rules-non (Örnek olmayan bir durum)
Leo, $(-2) \times (-5) = -10$ yazıyor. Şöyle diyor: “İşaretler aynı, işareti koru.” Ama bu toplama kuralıdır: $-2 + (-5) = -7$. Çarpmada ise aynı işaretli iki çarpanın çarpımı pozitiftir. Öyleyse $(-2) \times (-5) = 10$.
:::

## İki sayının çarpımı için bir yöntem

::: example ex:imu-method-two (İşaretli iki sayıyı çarpmak)
$(-12) \times (-15)$ ve $(-12) \times 15$ çarpımlarını bulun.

Adım 1. İşareti belirleyin. $(-12) \times (-15)$ çarpımında işaretler aynıdır, bu yüzden çarpım pozitiftir. $(-12) \times 15$ çarpımında işaretler farklıdır, bu yüzden çarpım negatiftir.

Adım 2. Mutlak değerleri çarpın: $12 \times 15 = 180$.

Adım 3. İşaretle mutlak değeri birleştirin: $(-12) \times (-15) = 180$ ve $(-12) \times 15 = -180$.

Adım 4. Dağılma özelliğiyle kontrol edin: $(-12) \times (-15) + (-12) \times 15 = (-12) \times 0 = 0$. İki çarpım, olması gerektiği gibi, ters işaretli sayılardır.
:::

::: pitfall pit:imu-addition-rule (Toplama kuralları çarpma kuralları değildir)
Toplamada $-2 + (-5)$ işleminde işaret korunur ve sonuç $-7$ olur. Çarpmada $(-2) \times (-5)$ pozitiftir ve 10 eder. Bir kuralı kullanmadan önce hangi işlem için olduğunu sesli söyleyin.
:::

::: check chk:imu-minus-times-minus
1. $(-6) \times (-7)$, $(-6) \times 7$ ve $6 \times (-7)$ çarpımlarını bulun.
2. $(-0.5) \times (-12)$ ve $(-\tfrac{1}{2}) \times (-\tfrac{2}{5})$ çarpımlarını bulun.
3. Bu kısmın başındaki tabloyu tamamlayın ve kurallarla kontrol edin.
4. @thm:imu-minus-one-squared için verilen ispatta 0'ı neden $1 + (-1)$ biçiminde yazabiliriz?
:::
