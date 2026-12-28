---
title: Toplamın karesi
source: content/S15-polynomials-and-quadratic-equations/04-special-products/01-sp-square-sum.md
source_hash: "036fc3d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'te [[polynomial|polinomları]] bir ızgarayla çarptık. Bazı çarpımlar o kadar sık karşımıza çıkar ki sonucunu ızgara kullanmadan hemen bilmek isteriz. Bunların ilki toplamın karesidir: $(a + b)^2 = (a + b)(a + b)$.

::: definition def:sp-special-product (Özdeşlik ve özel çarpım)
Harflerinin bütün değerleri için doğru olan eşitliğe özdeşlik denir. Belirli bir biçimdeki bir çarpımın açılımını veren özdeşliğe **özel çarpım** da denir. Bu özdeşlikleri ezbere öğreniriz ve harflerin yerine herhangi bir sayı ya da ifade koyarak kullanırız.
:::

Örneğin $2(a + b) = 2a + 2b$ eşitliği bir özdeşliktir. $a + 1 = 5$ eşitliği ise özdeşlik değildir: yalnızca $a = 4$ için geçerlidir.

## Toplamın ve farkın kareleri

::: theorem thm:sp-square-sum (Toplamın ve farkın karesi)
Bütün $a$ ve $b$ sayıları için
$$ (a + b)^2 = a^2 + 2ab + b^2, \qquad (a - b)^2 = a^2 - 2ab + b^2. $$
:::

Birinci formül **toplamın karesi**dir: birincinin karesi, artı çarpımın iki katı, artı ikincinin karesi. İkinci formül farkın karesidir. Birinciden yalnızca orta terimin işaretiyle ayrılır.

::: proof
Bölüm 3'teki gibi dağılma özelliğiyle açarız.

| Adım | Gerekçe |
| --- | --- |
| $(a + b)^2 = (a + b)(a + b)$ | karenin tanımı |
| $= a \cdot a + a \cdot b + b \cdot a + b \cdot b$ | her terim her terimle çarpılır |
| $= a^2 + ab + ab + b^2$ | $b \cdot a = a \cdot b$ |
| $= a^2 + 2ab + b^2$ | benzer terimleri toplarız |

Fark için, birinci formülde $b$ yerine $-b$ koyun. $(-b)^2 = b^2$ ve $2a(-b) = -2ab$ olduğundan
$$ (a - b)^2 = \left(a + (-b)\right)^2 = a^2 + 2a(-b) + (-b)^2 = a^2 - 2ab + b^2. $$
:::

İkinci formülün ispatı, tekrar tekrar kullanacağımız bir yöntemi gösterir. Harflerle yazılmış bir formül bütün sayılar için geçerlidir, bu yüzden bir harfin yerine herhangi bir sayı ya da ifade koyabiliriz.

@fig:sp-square-sum birinci formülü pozitif $a$ ve $b$ için gösterir. Kenarı $a + b$ olan bir kare; bir $a^2$ karesine, bir $b^2$ karesine ve iki $ab$ dikdörtgenine ayrılır.

::: figure fig:sp-square-sum {fig=s15-sp-square-sum width=0.5}
Kenarı $a + b$ olan bir kare. Alanı $a^2$ olan bir kareye, alanı $b^2$ olan bir kareye ve alanı $ab$ olan iki dikdörtgene (boyalı) ayrılır. Böylece $(a + b)^2 = a^2 + 2ab + b^2$.
:::

@fig:sp-square-diff ikinci formülü $a > b > 0$ için gösterir. $a^2$ karesinden kenarları $a$ ve $b$ olan iki şerit keseriz. Şeritler köşedeki küçük $b^2$ karesinde üst üste biner. Onu iki kez kestiğimiz için bir kez geri vermemiz gerekir.

::: figure fig:sp-square-diff {fig=s15-sp-square-diff width=0.5}
Kenarı $a$ olan bir karenin köşesindeki, kenarı $a - b$ olan kare (boyalı). Sağdan kenarları $a$ ve $b$ olan bir şeridi, üstten de kenarları $a$ ve $b$ olan bir şeridi çıkarın. İki şerit köşedeki küçük $b^2$ karesinde üst üste biner, bu yüzden $(a - b)^2 = a^2 - 2ab + b^2$.
:::

## Formülleri kullanmak

Bir formülü kullanmak için önce neyin $a$, neyin $b$ rolünü oynadığına karar verin. Sonra formülün her parçasını parantezle yazın.

::: example ex:sp-square-sum
(a) $(x + 5)^2 = x^2 + 2 \cdot x \cdot 5 + 5^2 = x^2 + 10x + 25$.

(b) $(2x + 3)^2 = (2x)^2 + 2 \cdot 2x \cdot 3 + 3^2 = 4x^2 + 12x + 9$.

(c) $(3x - 2y)^2 = (3x)^2 - 2 \cdot 3x \cdot 2y + (2y)^2 = 9x^2 - 12xy + 4y^2$.

(d) $\left(x - \frac{1}{2}\right)^2 = x^2 - x + \frac{1}{4}$.

(e) $\left(x^2 + 1\right)^2 = x^4 + 2x^2 + 1$.

(f) $\left(1 + \sqrt{2}\right)^2 = 1 + 2\sqrt{2} + 2 = 3 + 2\sqrt{2}$.
:::

::: example ex:sp-square-numbers
Formüller, yuvarlak bir sayıya yakın sayıların karesini almamızı sağlar.

(a) $102^2 = (100 + 2)^2 = 10\,000 + 400 + 4 = 10\,404$.

(b) $99^2 = (100 - 1)^2 = 10\,000 - 200 + 1 = 9801$.

(c) $4.1^2 = (4 + 0.1)^2 = 16 + 0.8 + 0.01 = 16.81$.

(d) Sonu 5 ile biten bir sayıyı $10n + 5$ diye yazın. O zaman $(10n + 5)^2 = 100n^2 + 100n + 25 = 100n(n + 1) + 25$ olur. Böylece $35^2$, $3 \cdot 4 = 12$ yüzlük ve 25'tir, yani 1225'tir. $85^2$ de 7225'tir.
:::

::: pitfall pit:sp-square-sum
Bu kitaptaki en yaygın hata $(a + b)^2 = a^2 + b^2$ yazmaktır. Bu yazımda orta terim $2ab$ unutulmuştur. Sayılarla yapılan bir deneme hatayı hemen gösterir: $(1 + 1)^2 = 4$ ama $1^2 + 1^2 = 2$. @fig:sp-square-sum içindeki resimde boyalı iki dikdörtgen eksiktir. Aynı hata $(x + 3)^2 = x^2 + 9$ ve $(x - 3)^2 = x^2 - 9$ biçimlerinde de görülür. Doğru biçimler $x^2 + 6x + 9$ ve $x^2 - 6x + 9$'dur.
:::

Farkın karesi sıraya bağlı değildir: $(b - a)^2 = (a - b)^2$, çünkü $b - a = -(a - b)$ ve bir sayıyla ters işaretlisinin karesi aynıdır. Ayrıca $(-a - b)^2 = (a + b)^2$. Böylece $(5 - x)^2 = (x - 5)^2 = x^2 - 10x + 25$.

## Formülü tersten okumak

$a^2 + 2ab + b^2$ biçimindeki bir polinom bir karedir. O zaman onu $(a + b)^2$ diye yazabiliriz. Böyle bir polinoma tam kare denir.

::: example ex:sp-perfect-square
(a) $x^2 + 6x + 9 = x^2 + 2 \cdot x \cdot 3 + 3^2 = (x + 3)^2$.

(b) $4x^2 - 20x + 25 = (2x)^2 - 2 \cdot 2x \cdot 5 + 5^2 = (2x - 5)^2$.

(c) $x^2 + 6x + 10$ bir tam kare değildir ama bir kareye 1 eklenmiş hâlidir: $x^2 + 6x + 10 = (x + 3)^2 + 1$. Bu yüzden değeri hiçbir zaman 1'den küçük olmaz.
:::

\(c) şıkkı, Bölüm 7'deki yöntem olan tam kareye tamamlamaya ilk bakıştır. $x^2 + px + q$ ifadesinin tam kare olup olmadığını anlamak için $q$'yu $\left(\frac{p}{2}\right)^2$ ile karşılaştırın. $x^2 + 6x + 9$ için 6'nın yarısı 3'tür ve $3^2 = 9$'dur.

## Ardışık kareler

Formül, karelerdeki bir örüntüyü açıklar. Ardışık karelerin farkları tek sayılardır:
$$ 1 - 0 = 1, \quad 4 - 1 = 3, \quad 9 - 4 = 5, \quad 16 - 9 = 7, \quad \ldots $$
Gerçekten de $(n + 1)^2 - n^2 = n^2 + 2n + 1 - n^2 = 2n + 1$. @fig:sp-odd-numbers aynı şeyi bir resimle gösterir: kenarı $n$ olan bir kareden kenarı $n + 1$ olan bir kareye geçmek için $n + n + 1 = 2n + 1$ küçük karelik L biçiminde bir katman ekleriz. Böylece ilk $n$ tek sayının toplamı bir karedir: $1 + 3 + 5 + \cdots + (2n - 1) = n^2$.

::: figure fig:sp-odd-numbers {fig=s15-sp-odd-numbers width=0.45}
5 × 5 noktadan oluşan bir kare; 1, 3, 5, 7 ve 9 noktalık L biçiminde katmanlara ayrılmıştır. Her katman kenarı $n$ olan bir kareyi kenarı $n + 1$ olan bir kareye dönüştürür ve $2n + 1$ nokta içerir. Böylece $1 + 3 + 5 + 7 + 9 = 25 = 5^2$.
:::

::: check chk:sp-square-sum
1. $(x + 4)^2$, $(3x - 1)^2$ ve $\left(2a + \frac{1}{2}b\right)^2$ ifadelerini açın.
2. $201^2$ ve $98^2$ değerlerini zihinden hesaplayın.
3. $x^2 - 8x + 16$ bir tam kare midir? $x^2 - 8x - 16$ bir tam kare midir?
4. Bir öğrenci $(x - 7)^2 = x^2 - 49$ yazıyor. Hatayı $x = 0$ ile bulun.
:::
