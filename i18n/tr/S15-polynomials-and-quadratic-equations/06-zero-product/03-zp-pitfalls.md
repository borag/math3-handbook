---
title: Kök kaybettiren ya da kök ekleyen adımlar
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/03-zp-pitfalls.md
source_hash: "b046a76d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir denklemi çözerken onu adım adım daha basit denklemlere dönüştürürüz. S11'de aynı çözümlere sahip iki denkleme denk denklemler demiştik ve bazı adımların çözümleri koruduğunu, bazılarının ise korumadığını görmüştük (@sec:steps-that-change-solutions). Her iki tarafa aynı sayıyı eklemek güvenlidir. Her iki tarafı aynı sayıyla çarpmak, sayı 0 değilse güvenlidir. İkinci dereceden denklemlerde üç başka adım daha çekici gelir ve her biri çözümleri değiştirebilir. Bu kısım her birine bakar ve onların yerine kullanılacak güvenli bir adım verir.

## Bir ifadeye bölmek

$x^2 = 3x$ denklemine bakın. Aceleci bir öğrenci her iki tarafı $x$'e böler ve $x = 3$ bulur. 3 bir köktür, çünkü $9 = 9$. Ama 0 da bir köktür, çünkü $0 = 0$. Aceleci öğrenci onu kaybetmiştir.

Hata bölmededir. Her iki tarafı $x$'e ancak $x \ne 0$ ise bölebiliriz, öğrenci ise $x$'in 0 olup olmadığını bilmiyordu. Güvenli yöntem bütün terimleri bir tarafa taşır ve çarpanlarına ayırır:
$$ x^2 - 3x = 0, \qquad x(x - 3) = 0, \qquad x = 0 \ \text{ya da} \ x = 3. $$
@fig:zp-lost-root içinde iki kök, $y = x^2$ ve $y = 3x$ grafiklerinin kesiştiği iki nokta olarak gösterilmiştir.

::: figure fig:zp-lost-root {fig=s15-zp-lost-root width=0.5}
$y = x^2$ parabolü ve $y = 3x$ doğrusu iki noktada, $x = 0$ ve $x = 3$ noktalarında kesişir. $x$'e bölmek yalnızca $(3, 9)$ noktasını bulur.
:::

::: pitfall pit:zp-divide (Bilinmeyene bölmeyin)
Bir denklemin her iki tarafını bilinmeyen içeren bir ifadeye bölmeyin. İfade 0 olabiliyorsa, bölme onu 0 yapan kökleri kaybettirir. Bütün terimleri bir tarafa taşıyın ve ifadeyi ortak çarpan olarak dışarı alın.
:::

Sıradaki önerme, iki tarafın ortak bir çarpanı olduğunda tam olarak ne olduğunu söyler.

::: proposition prop:zp-cancel (Ortak çarpanı sadeleştirmek)
$A$, $B$ ve $C$ gerçek sayılar olsun. O zaman ancak ve ancak $A = B$ ya da $C = 0$ ise $AC = BC$ olur.
:::

::: proof
Denklemi farklı bir biçimde yazarız ve sıfır çarpım özelliğini kullanırız.

| Adım | Gerekçe |
|---|---|
| $AC = BC$ doğrudur ancak ve ancak $AC - BC = 0$ ise | her iki taraftan $BC$ çıkarın ya da geri ekleyin |
| $AC - BC = (A - B)C$ | dağılma özelliği |
| ancak ve ancak $A - B = 0$ ya da $C = 0$ ise $(A - B)C = 0$ olur | @thm:zp-zero-product |
| ancak ve ancak $A = B$ ise $A - B = 0$ olur | her iki tarafa $B$ ekleyin ya da çıkarın |

Dört satır birlikte şunu verir: ancak ve ancak $A = B$ ya da $C = 0$ ise $AC = BC$ olur.
:::

Yani $C$'yi sadeleştirdiğimizde $A = B$ denkleminin çözümlerini koruruz ama $C = 0$ denkleminin çözümlerini elle eklememiz gerekir.

::: example ex:zp-cancel-1
$x(x - 5) = 2(x - 5)$ denklemini çözün.

Ortak çarpan $C = x - 5$'tir. @prop:zp-cancel uyarınca $x = 2$ ya da $x - 5 = 0$ olur. Yani kökler 2 ve 5'tir. Kontrol edin: $2 \cdot (-3) = 2 \cdot (-3)$ ve $5 \cdot 0 = 2 \cdot 0$.

$x - 5$'e bölen aceleci öğrenci yalnızca 2'yi bulur.
:::

::: example ex:zp-cancel-2
$(x + 1)^2 = 4(x + 1)$ denklemini çözün.

Sol tarafı $(x + 1)(x + 1)$ diye yazın. @prop:zp-cancel uyarınca $x + 1 = 4$ ya da $x + 1 = 0$ olur. Yani $x = 3$ ya da $x = -1$. Kontrol edin: $16 = 4 \cdot 4$ ve $0 = 4 \cdot 0$.
:::

## Sıfır olmayan bir çarpımı sıfır çarpım gibi görmek

Sıfır çarpım özelliği yalnızca 0 sayısı hakkındadır. Şu denkleme bakın:
$$ (x - 2)(x + 3) = 6. $$
Kısım 1'deki yöntemi kopyalayan bir öğrenci “$x - 2 = 6$ ya da $x + 3 = 6$” yazar ve 8 ile 3'ü bulur. Bunları deneyin. $x = 8$ için çarpım $6 \cdot 11 = 66$ olur, 6 değil. $x = 3$ için çarpım $1 \cdot 6 = 6$ olur, yani 3 bir köktür. Ama bu mantık değil, şanstır: çarpımın 6 olması, bir çarpanın 6 olduğunu söylemez. Çarpım $2 \cdot 3$ olabilir, $12 \cdot \frac{1}{2}$ olabilir, $(-1) \cdot (-6)$ olabilir ve böyle sürer.

Güvenli yöntem önce sağ tarafı 0 yapar:
$$ x^2 + x - 6 = 6, \qquad x^2 + x - 12 = 0, \qquad (x + 4)(x - 3) = 0. $$
Yani $x = -4$ ya da $x = 3$. $x = -4$'ü kontrol edin: $(-6) \cdot (-1) = 6$. 8 ve 3 yazan öğrenci $-4$ kökünü kaybetmiş ve yanlış kök olan 8'i eklemiştir.

@fig:zp-product-six içinde kökler, $y = (x - 2)(x + 3)$ grafiğinin $y = 6$ doğrusuyla kesiştiği noktalar olarak gösterilmiştir.

::: figure fig:zp-product-six {fig=s15-zp-product-six width=0.5}
$y = (x - 2)(x + 3)$ grafiği $y = 6$ doğrusuyla $x = -4$ ve $x = 3$ noktalarında kesişir. Yanlış yöntemden gelen 8 sayısı orada yoktur.
:::

::: pitfall pit:zp-not-zero (Yalnızca sıfır çarpım ayrılır)
$PQ = 6$ ifadesinden “$P = 6$ ya da $Q = 6$” diyemezsiniz. Sıfır çarpım özelliği bir çarpımı yalnızca 0'a eşit olduğunda ayırır. Önce bütün terimleri bir tarafa taşıyın ki öbür taraf 0 olsun, sonra açın ve yeniden çarpanlarına ayırın.
:::

## Her iki tarafın karesini almak

Üçüncü adım ters yöne gider: kök kaybettirmez ama kök ekleyebilir. $A = B$ ise $A^2 = B^2$ olur. Ama $A^2 = B^2$ ifadesi $A = B$ vermez: örneğin $3^2 = (-3)^2$. Sıradaki önerme $A^2 = B^2$ ifadesinin tam olarak ne verdiğini söyler.

::: proposition prop:zp-squaring (Eşit kareler)
$A$ ve $B$ gerçek sayılar olsun. O zaman ancak ve ancak $A = B$ ya da $A = -B$ ise $A^2 = B^2$ olur.
:::

::: proof
| Adım | Gerekçe |
|---|---|
| $A^2 = B^2$ doğrudur ancak ve ancak $A^2 - B^2 = 0$ ise | her iki taraftan $B^2$ çıkarın ya da geri ekleyin |
| $A^2 - B^2 = (A - B)(A + B)$ | iki kare farkı (Bölüm 4) |
| ancak ve ancak $A - B = 0$ ya da $A + B = 0$ ise $(A - B)(A + B) = 0$ olur | @thm:zp-zero-product |
| ancak ve ancak $A = B$ ise $A - B = 0$ olur; ancak ve ancak $A = -B$ ise $A + B = 0$ olur | her iki tarafa $B$ ekleyin ya da çıkarın |

Yani ancak ve ancak $A = B$ ya da $A = -B$ ise $A^2 = B^2$ olur.
:::

Yani $A = B$ denkleminin her iki tarafının karesini aldığımızda $A = B$ denkleminin çözümlerini ve ayrıca $A = -B$ denkleminin çözümlerini de elde ederiz. Bu fazladan çözümler ilk denklemin çözümü değildir.

::: example ex:zp-squaring
$x = \sqrt{2x + 3}$ denklemini çözün.

Her iki tarafın karesini alın: $x^2 = 2x + 3$, yani $x^2 - 2x - 3 = 0$ ve $(x - 3)(x + 1) = 0$. Bu, $x = 3$ ya da $x = -1$ verir.

Şimdi kontrol etmeliyiz, çünkü kare alma kök ekleyebilir. $x = 3$ için: $\sqrt{9} = 3$, yani 3 bir köktür. $x = -1$ için: $\sqrt{1} = 1$ ve bu $-1$ değildir. Yani $-1$ bir kök değildir. O, $x = -\sqrt{2x + 3}$ denkleminin, yani @prop:zp-squaring içindeki $A = -B$ denkleminin köküdür. Tek kök 3'tür.
:::

@fig:zp-extra-root nedenini gösterir. $y = x$ doğrusu düz çizgili $y = \sqrt{2x + 3}$ eğrisiyle yalnızca bir kez kesişir. Kare alma, kesik çizgili $y = -\sqrt{2x + 3}$ eğrisini de hesaba katar ve doğru bu eğriyle yanlış kökte kesişir.

::: figure fig:zp-extra-root {fig=s15-zp-extra-root width=0.5}
$y = x$ doğrusu $y = \sqrt{2x + 3}$ eğrisiyle (düz çizgili) $(3, 3)$ noktasında kesişir. $(-1, -1)$ noktası (içi boş) kesik çizgili $y = -\sqrt{2x + 3}$ eğrisi üzerindedir, bu yüzden $-1$, kare almanın eklediği fazladan bir köktür.
:::

::: pitfall pit:zp-check-squares (Kare aldıktan sonra kontrol edin)
Her iki tarafın karesini aldıktan sonra 5. adımdaki kontrol isteğe bağlı değildir. Bulduğunuz her sayıyı ilk denkleme geri koymalı ve kontrolden geçmeyen sayıları atmalısınız.
:::

## Adımların tablosu

Tablo, bu kısmın ve S11'in adımlarını bir araya getirir.

| Her iki tarafa uygulanan adım | Çözümlere etkisi |
|---|---|
| aynı ifadeyi eklemek ya da çıkarmak | değişmez |
| sıfır olmayan bir sayıyla çarpmak ya da bölmek | değişmez |
| bilinmeyen içeren bir ifadeye bölmek | onu 0 yapan kökleri kaybettirebilir |
| $k \ne 0$ iken $PQ = k$ ifadesini $P = k$ ya da $Q = k$ diye ayırmak | yanlıştır: kök kaybettirebilir ve yanlış kök ekleyebilir |
| her iki tarafın karesini almak | $A = -B$ denkleminin köklerini ekleyebilir |

İlk iki satır güvenli adımlardır. Son üç satırdan bir adım attıktan sonra yeniden düşünün: kaybolan kökleri @prop:zp-cancel ile bulun ya da her kökü ilk denklemde kontrol edin.

::: check chk:zp-pitfalls
1. Bir öğrenci $x^2 = 5x$ denklemini çözüyor ve yalnızca $x = 5$ buluyor. Hangi kök eksik ve neden?
2. $x(x + 4) = 3(x + 4)$ denklemini çözün.
3. $(x - 1)(x + 2) = 4$ denklemini çözün.
4. $x = \sqrt{x + 6}$ denklemini çözün. Hangi sayı kontrolden geçmez?
:::
