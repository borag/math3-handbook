---
title: Bir bölümün işareti
source: content/S10-integers-and-rational-numbers/06-dividing-integers/02-sign-of-a-quotient.md
source_hash: "a47ee9ee"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

$(-18) \div (-6)$ kaçtır? Çarpma sorusunu sorun: “$-6$ ile hangi sayının çarpımı $-18$ eder?” Sayı doğrusunda $-6$'lık bir hareket 6 birim sola gider. Bu hareketlerden kaç tanesi sizi 0'dan $-18$'e götürür? @fig:idv-how-many içindeki gibi üç hareket. Gerçekten de $3 \times (-6) = -18$. Böylece $(-18) \div (-6) = 3$ olur, yani pozitif bir sayı.

::: figure fig:idv-how-many {fig=s10-idv-how-many width=0.8}
$-6$'lık üç hareket 0'ı $-18$'e götürür. Böylece $3 \times (-6) = -18$ ve $(-18) \div (-6) = 3$ olur.
:::

Tablo, 12 ve 3'ün bütün işaret seçimleriyle elde edilen dört bölümünü gösteriyor. Her bölüm, çarpma yapılarak kontrol ediliyor.

| Bölüm | Değer | Kontrol |
| --- | --- | --- |
| $12 \div 3$ | $4$ | $4 \times 3 = 12$ |
| $(-12) \div 3$ | $-4$ | $(-4) \times 3 = -12$ |
| $12 \div (-3)$ | $-4$ | $(-4) \times (-3) = 12$ |
| $(-12) \div (-3)$ | $4$ | $4 \times (-3) = -12$ |

Büyüklük her zaman 4'tür. Yalnızca işaret değişir. Sonraki teorem, bunun bütün sayılar için doğru olduğunu gösterir.

::: theorem thm:idv-sign-rules (Bölmede işaret kuralları)
$a$ ve $b$ iki sayı, $b$ de 0'dan farklı olsun. O zaman
$$(-a) \div b = -(a \div b), \qquad a \div (-b) = -(a \div b), \qquad (-a) \div (-b) = a \div b.$$
:::

::: proof
$c = a \div b$ olsun, böylece $c \times b = a$ olur. Bölüm 5'teki işaret kurallarını kullanıyoruz.

Birinci kural için $(-c) \times b = -(c \times b) = -a$. Yani $-c$ çarpı $b$, $-a$ verir ve @prop:idv-one-quotient gereğince $(-a) \div b = -c$ olur.

İkinci kural için $(-c) \times (-b) = c \times b = a$. Yani $-c$ çarpı $-b$, $a$ verir ve $a \div (-b) = -c$ olur.

Üçüncü kural için $c \times (-b) = -(c \times b) = -a$. Yani $c$ çarpı $-b$, $-a$ verir ve $(-a) \div (-b) = c$ olur.
:::

Sözle ifade edersek: iki sayıyı bölmek için bu sayıların [[absolute-value-as-distance|mutlak değerlerini]] bölün. İki işaret aynıysa bölüm pozitif, farklıysa negatiftir. Bu kurallar çarpımlardaki kurallarla aynıdır. Bu bir rastlantı değildir: bölüm, verilmeyen bir çarpandır, bu yüzden çarpım kurallarına uymak zorundadır.

::: example ex:idv-sign-rules (Kuralları kullanmak)
1. $(-18) \div (-6) = 18 \div 6 = 3$.
2. $(-56) \div 8 = -7$ ve $56 \div (-8) = -7$.
3. $(-4.8) \div (-1.2) = 4$.
4. $9 \div (-0.5) = -18$.
5. $(-1) \div (-1) = 1$ ve her $a$ sayısı için $a \div (-1) = -a$.
:::

::: example ex:idv-sign-rules-non (Örnek olmayan bir durum)
Leo $(-18) \div (-6) = -3$ yazıyor ve şöyle diyor: “İki sayı da negatif, öyleyse cevap negatif.” Kontrol ediyor: $(-3) \times (-6) = 18$. Ama $-18$ bulması gerekir. Demek ki $-3$ yanlıştır. Aynı işaretli iki sayı pozitif bir bölüm verir: $(-18) \div (-6) = 3$.
:::

Kesir çizgisi de bölme anlamına gelir. Bu yüzden $\tfrac{-12}{3} = (-12) \div 3 = -4$ ve $\tfrac{12}{-3} = 12 \div (-3) = -4$. Bölüm 9, negatif kesirleri üç biçimde yazmak için bundan yararlanır.

## Her bölme işlemi için bir yöntem

::: example ex:idv-method-signs (İşaretli iki sayıyı bölmek)
$(-84) \div (-12)$ ve $(-84) \div 12$ bölümlerini bulun.

Adım 1. İşareti belirleyin. $(-84) \div (-12)$ işleminde işaretler aynıdır, bu yüzden bölüm pozitiftir. $(-84) \div 12$ işleminde işaretler farklıdır, bu yüzden bölüm negatiftir.

Adım 2. Mutlak değerleri bölün: $84 \div 12 = 7$.

Adım 3. İşaretle büyüklüğü birleştirin: $(-84) \div (-12) = 7$ ve $(-84) \div 12 = -7$.

Adım 4. Çarpma yaparak kontrol edin: $7 \times (-12) = -84$ ve $(-7) \times 12 = -84$.
:::

Çarpımlar ve bölümler birlikte geldiğinde aynı düşünce işe yarar. $((-6) \times 4) \div (-3)$ işleminde önce $(-6) \times 4 = -24$, sonra $(-24) \div (-3) = 8$ olur. Sayılardan ikisi negatif olduğu için sonuç pozitiftir.

::: pitfall pit:idv-smaller (Bölmek bir sayıyı her zaman küçültmez)
Pozitif sayılarda 3'e bölmek sayıyı küçültür: $12 \div 3 = 4$. Negatif bir sayıda ise küçültmez. $(-12) \div 3 = -4$ olur ve $-4$, sayı doğrusunda $-12$'nin sağında olduğu için $-12$'den büyüktür. 3'e bölmek bir sayıyı 0'a yaklaştırır.
:::

::: check chk:idv-sign-of-a-quotient
1. $(-42) \div (-7)$, $(-42) \div 7$ ve $42 \div (-7)$ bölümlerini bulun.
2. $(-2.4) \div 0.6$ ve $(-2.4) \div (-0.6)$ bölümlerini bulun.
3. @thm:idv-sign-rules içindeki ispatı kullanarak neden $20 \div (-4) = -5$ olduğunu açıklayın.
4. $((-8) \times (-3)) \div (-6)$ değerini bulun.
:::
